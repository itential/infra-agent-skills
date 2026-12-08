# FRRouting on Linux — Provision, read, and remove an EVPN-VXLAN segment

Adds a Layer 2 or Layer 3 tenant segment to a Linux host or switch that runs FRR as its EVPN-VXLAN
control plane, reads it back, and removes it. The kernel owns the network interfaces and FRR only
reads them through netlink, so every segment has a Linux half (bridge, VXLAN device, VRF, gateway interface,
configured with `ip` and `bridge`) and an FRR half (configured in `vtysh`). Execution mechanism:
a shell session with sufficient privilege, plus a `vtysh` session.

Source: FRRouting user guide, "EVPN" chapter, docs `latest` branch, retrieved 2026-12-08. The
branch is not pinned to a release, so confirm command forms against the installed version.

Status vocabulary: `SUCCESS`, `REJECTED_PREREQUISITE`, `REJECTED_NOT_CONFIRMED`, `FAILED`. Any
command that returns an error, in any step, stops the procedure: report `FAILED` with the error
text and do not continue to the next step.

## Common Sequences

- **New Layer 2 segment:** Check prerequisites → Create the Layer 2 segment → Attach a host port →
  Read back.
- **New tenant (Layer 3 segment) with one subnet:** Check prerequisites → Create the tenant VRF and
  Layer 3 VNI → Create the Layer 2 segment → Add the gateway for the segment → Advertise tenant
  prefixes → Read back.
- **Remove a segment:** Read back (record what exists) → Remove the segment, after operator
  confirmation.

## Operational procedure

This procedure uses one bridge that is VLAN-aware and one VXLAN device that carries every VNI (a
"single VXLAN device"). The older model, one bridge and one VXLAN device per VNI, is described under
Patterns.

### 1. Check prerequisites

Confirm each of these on the switch. This procedure does not build the underlay, the bridge and
VXLAN device, or the BGP peering: if any is missing, report `REJECTED_PREREQUISITE` and name it.
The command forms below show the expected state.

- The VTEP address is configured on `lo` and is reachable from the other VTEPs through the underlay.
- A VLAN-aware bridge exists (`vlan_filtering 1`, `vlan_default_pvid 0`) with a VXLAN device
  enslaved to it, created with `external vnifilter nolearning`, with `vlan_tunnel on`,
  `neigh_suppress on`, and `learning off` set on that device as a bridge port. Expected form:

  ```
  ip link add br0 type bridge vlan_filtering 1 vlan_default_pvid 0
  ip link add vxlan0 type vxlan dstport 4789 local <vtep-ip> nolearning external vnifilter
  ip link set vxlan0 master br0
  bridge link set dev vxlan0 vlan_tunnel on neigh_suppress on learning off
  ```

  Creating a second `external` VXLAN device without `vnifilter` fails with
  `A VXLAN device with the specified VNI already exists`; reuse the existing device.
- In the FRR default-VRF BGP instance, the `l2vpn evpn` address family has `advertise-all-vni`
  enabled and each EVPN peer activated:

  ```
  router bgp <asn>
   address-family l2vpn evpn
    neighbor <peer> activate
    advertise-all-vni
  ```

- For a Layer 3 segment, a router MAC is set on the bridge and the VXLAN device (one MAC per VTEP,
  advertised with Type-2 and Type-5 routes): `ip link set br0 address <router-mac>` and
  `ip link set vxlan0 address <router-mac>`. Step 4 gives the same MAC to the Layer 3 interface.

### 2. Create the Layer 2 segment

Map VLAN `<vlan>` to VNI `<vni>` on the VXLAN device:

```
bridge vlan add dev br0 vid <vlan> self
bridge vlan add dev vxlan0 vid <vlan>
bridge vni add dev vxlan0 vni <vni>
bridge vlan add dev vxlan0 vid <vlan> tunnel_info id <vni>
```

Success: the VNI appears in `show evpn vni` in `vtysh`, with context L2. Depending on the Linux
version the second command may be unnecessary; the documentation says it can be omitted on some
versions.

Unrouted segments only: a gateway interface is needed for routing or ARP/ND suppression, so an
unrouted segment gets one only for suppression, with forwarding switched off. For a routed segment,
skip this block and use step 5 instead:

```
ip link add vlan<vlan> link br0 type vlan id <vlan>
sysctl -w net.ipv4.conf.vlan<vlan>.forwarding=0
sysctl -w net.ipv6.conf.vlan<vlan>.forwarding=0
ip link set vlan<vlan> up
```

### 3. Attach a host port

Access port: `ip link set <port> master br0`, then
`bridge vlan add dev <port> vid <vlan> pvid untagged`. Trunk port: the same, with
`bridge vlan add dev <port> vid <vlan>` for each carried VLAN.

### 4. Create the tenant VRF and Layer 3 VNI

Linux half:

```
ip link add <vrf> type vrf table <table-id>
ip link set <vrf> up
bridge vlan add dev br0 vid <l3-vlan> self
bridge vlan add dev vxlan0 vid <l3-vlan>
bridge vni add dev vxlan0 vni <l3-vni>
bridge vlan add dev vxlan0 vid <l3-vlan> tunnel_info id <l3-vni>
ip link add <vrf>br link br0 type vlan id <l3-vlan>
ip link set <vrf>br address <router-mac> addrgenmode none
ip link set <vrf>br master <vrf>
ip link set <vrf>br up
```

The Layer 3 VLAN is local and never leaves the switch; pick any unused VLAN ID that does not collide
with a Layer 2 VLAN. The Layer 3 interface (`<vrf>br`) gets the router MAC and no IP address, not
even link-local.

FRR half:

```
vrf <vrf>
 vni <l3-vni>
exit-vrf
```

A VNI stays Layer 2 in FRR until this `vni` line is in place. Success: `show vrf vni` lists the
VRF with the VNI, the VXLAN interface, the Layer 3 interface, state `Up`, and the router MAC.

### 5. Add the gateway for a Layer 2 segment (routed segments)

After step 2 (skipping its unrouted-gateway block), create the gateway interface in the tenant VRF:

```
ip link add vlan<vlan> link br0 type vlan id <vlan>
ip link set vlan<vlan> master <vrf>
ip link set vlan<vlan> addr <svi-mac>
ip addr add <gateway-ip>/<prefix> dev vlan<vlan>
ip link set vlan<vlan> up
```

FRR derives which Layer 3 VNI a Layer 2 VNI belongs to from this VRF membership. An interface left
out of any VRF puts the segment in the default VRF.

Anycast gateway (same gateway on every VTEP, recommended for host mobility): instead of a unique
MAC per VTEP, add a private-mode macvlan on the VLAN interface carrying one MAC and the gateway
address, identical on all VTEPs, and add a local FDB entry on the bridge for that MAC so it never
crosses the overlay:

```
ip link add vlan<vlan>agw link vlan<vlan> type macvlan mode private
ip link set vlan<vlan>agw addr <anycast-mac>
ip addr add <gateway-ip>/<prefix> dev vlan<vlan>agw
bridge fdb add <anycast-mac> dev br0 self local
ip link set vlan<vlan>agw up
```

If the VLAN interface itself must be reachable over the overlay, give it a separate unique address.

### 6. Advertise tenant prefixes (Type-5)

Prefixes in the tenant VRF are exported to EVPN only when advertisement is enabled in that VRF's
BGP instance, and only if they are in the VRF's BGP table (for example through `redistribute` or
`network`):

```
router bgp <asn> vrf <vrf>
 address-family ipv4 unicast
  redistribute static
 exit-address-family
 address-family l2vpn evpn
  advertise ipv4 unicast
  advertise ipv6 unicast
 exit-address-family
```

To also originate the switch's own SVI MAC/IP pairs as Type-2 routes, set `advertise-svi-ip` in the
default-VRF `l2vpn evpn` address family. Routes that were imported from EVPN are not exported
again.

### 7. Read back

Run in `vtysh`:

- `show evpn vni` — each VNI and whether FRR sees it as Layer 2 or Layer 3.
- `show vrf vni` (or `show vrf <vrf> vni`) — VRF to Layer 3 VNI mapping, with router MAC.
- `show evpn mac vni <vni> detail` — MAC addresses known in a Layer 2 VNI.
- `show bgp l2vpn evpn neighbors <peer> routes` — EVPN routes received from a peer.

Success for a new segment: the VNI is listed with the intended context, the MACs of attached hosts
are present, and the tenant's prefixes appear on the peers' side.

### 8. Remove a segment

Stop and confirm with the operator before any command in this step: removal drops tenant traffic on
this switch and, if the VNI is advertised, withdraws its routes from the fabric. Confirm the VLAN,
VNI, VRF, and the host ports that will lose connectivity. If not confirmed, report
`REJECTED_NOT_CONFIRMED`.

Not documented: removal. Tell the operator, as part of the confirmation, that the order below is an
unverified assumption (the reverse of creation, with a `no` form for each FRR command):

1. Remove host ports from the VLAN: `bridge vlan del dev <port> vid <vlan>`.
2. Remove the gateway interfaces (`ip link del vlan<vlan>`, and any anycast macvlan with its local
   FDB entry).
3. Remove the mapping: `bridge vlan del dev vxlan0 vid <vlan> tunnel_info id <vni>`,
   `bridge vni del dev vxlan0 vni <vni>`, `bridge vlan del dev vxlan0 vid <vlan>`,
   `bridge vlan del dev br0 vid <vlan> self`.
4. For a tenant with no remaining segments: in `vtysh`, `vrf <vrf>` then `no vni <l3-vni>`; remove
   the VRF's BGP instance and its `advertise` lines (command form not documented; assumed
   `no router bgp <asn> vrf <vrf>`); then delete the Layer 3 interface, the Layer 3
   VNI mapping as in item 3, and finally the VRF (`ip link del <vrf>`).

Success: the VNI no longer appears in `show evpn vni`, and the VRF no longer appears in
`show vrf vni`.

## Patterns

- **Route targets decide import; VNIs only steer the data plane.** A Route Target mismatch looks
  like routes missing from the receiving VRF or segment. A VNI mismatch looks like routes that are
  imported while traffic is dropped or misdelivered.
- **Default route targets work without configuration.** For each Layer 2 and Layer 3 VNI, FRR
  exports the low two bytes of the local AS combined with the VNI, and imports any route target
  whose local part equals the VNI (wildcard on the AS). This lets eBGP fabrics with a different AS
  per leaf interoperate without listing every leaf. Configuring a manual route target for a
  direction removes the automatic one for that direction unless `auto-route-target` is set to
  always-add. Wildcard import is an FRR convenience, not part of the standard.
- **Interoperability with other vendors' route targets.** `auto-route-target ... rfc8365-compatible`
  changes the automatic encoding to put the encapsulation type before the VNI. Unverified for FRR:
  manual route-target and route-distinguisher syntax (assumed to be `rd`, `route-target import`,
  and `route-target export` under the VRF's `l2vpn evpn` address family).
- **ARP/ND suppression is a kernel feature, not an FRR one.** It is toggled per bridge port with
  `neigh_suppress` and belongs only on VXLAN ports.
- **Switch off forwarding on gateway interfaces that do not route.**
- **Static remote VTEPs are never needed.** Remote VTEPs and MACs come from EVPN.
- **Return traffic can leave with the wrong source address.** When a numbered underlay interface
  address differs from the VTEP address, replies are sourced from the underlay address. Remote
  VTEPs that accept VXLAN only from known VTEP addresses (some Juniper devices behave this way) drop
  them. Set the VTEP address as the source of the underlay routes with a zebra route-map.
- **Bridge-per-VNI model (older).** One non-VLAN-aware bridge per segment, which is also its gateway
  interface, and one VXLAN device (`ip link add vni<vni> type vxlan local <vtep-ip> dstport 4789 id
  <vni> nolearning`) enslaved to it. The Layer 3 VNI uses its own bridge with only its VXLAN device
  as a member, placed in the VRF. Carry several segments over one host port with VLAN
  sub-interfaces, each enslaved to its segment's bridge. The documentation recommends the single
  VXLAN device model for all EVPN deployments.

## Known limitations

- Not documented: removal; step 8 is an unverified inference.
- Documentation is for the FRR `latest` branch; release-specific behavior is not pinned.
- Rate limits and size limits for VNI counts are not documented.
- Out of scope: underlay routing, BGP neighbor creation, EVPN multihoming, downstream VNI,
  route-leaking between VRFs.
- Irreversible step: removal in step 8 (needs operator confirmation).

## Tools

| Operation | Description | Category |
|---|---|---|
| Shell session on the switch | Run `ip`, `bridge`, and `sysctl` commands for the Linux half | Execution |
| FRR `vtysh` session | Configure and read the control-plane half | Execution |

## Verification checklist

- [ ] Prerequisites in step 1 checked and satisfied
- [ ] VLAN to VNI mapping present on the VXLAN device, with the VNI visible as Layer 2 in `show evpn vni`
- [ ] For a Layer 3 segment: `show vrf vni` shows the VRF, Layer 3 VNI, state `Up`, and the router MAC
- [ ] Gateway interface sits in the tenant VRF (or no VRF, for the default VRF) and has the intended address
- [ ] Type-5 advertisement enabled in the tenant VRF's BGP instance and prefixes are in its BGP table
- [ ] Hosts' MACs appear in `show evpn mac vni <vni> detail`
- [ ] For removal, operator confirmation obtained, and VNI and VRF no longer listed afterwards
