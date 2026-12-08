# NVIDIA Cumulus Linux — Provision, read, and remove an EVPN-VXLAN segment

Adds a Layer 2 or Layer 3 tenant segment to a Cumulus Linux switch, reads it back, and removes it,
using NVUE (`nv set`, `nv unset`, `nv config apply`). Cumulus Linux runs FRR as its EVPN control
plane, so the same intent can also be expressed in `vtysh`, but NVUE is the path this procedure
follows. Execution mechanism: an SSH or console session on the switch. NVUE changes take effect
only after `nv config apply`.

Source: NVIDIA Cumulus Linux 5.12 user guide, pages "Ethernet Virtual Private Network - EVPN",
"VXLAN Devices", and "Inter-subnet Routing", retrieved 2026-12-08. A newer release exists; confirm
syntax against the installed version.

Status vocabulary: `SUCCESS`, `REJECTED_PREREQUISITE`, `REJECTED_NOT_CONFIRMED`, `FAILED`. A
command error or a rejected `nv config apply`, in any step, stops the procedure: report `FAILED`
with the error text and do not continue to the next step.

## Common Sequences

- **New Layer 2 segment:** Check prerequisites → Create the Layer 2 segment → Read back.
- **New tenant (Layer 3 segment) with routed subnets:** Check prerequisites → Create the Layer 2
  segments → Create the tenant VRF and gateways → Map the Layer 3 VNI → Advertise tenant prefixes →
  Read back.
- **Remove a segment:** Read back (record what exists) → Remove the segment, after operator
  confirmation.

## Operational procedure

### 1. Check prerequisites

This procedure does not build the underlay or the BGP peering: if any item is missing, report
`REJECTED_PREREQUISITE` and name it. The NVUE forms show the expected state.

- A loopback address for the VTEP, advertised in the underlay, used as the VXLAN source address:
  `nv set interface lo ip address <vtep-ip>/32`, `nv set nve vxlan source address <vtep-ip>`.
- EVPN is enabled and the BGP peers carry the EVPN address family:
  `nv set evpn enable on`, `nv set router bgp autonomous-system <asn>`,
  `nv set router bgp router-id <vtep-ip>`, and for the peer group (or neighbor)
  `nv set vrf default router bgp peer-group <group> address-family l2vpn-evpn enable on`.
- A VLAN-aware bridge exists (`br_default` by default); step 2 attaches host ports.
- VXLAN device type: Cumulus supports one VXLAN device for all VNIs on a VLAN-aware bridge
  (up to 4000 VNIs) or one device per VNI (up to 2000 VNIs, configurable only by editing the
  interfaces file, not through NVUE). The two types cannot be mixed, and the single-device model is
  recommended. This procedure uses the single-device model.
- For Layer 3 segments, a switch on Spectrum-A1 or later (symmetric routing is not supported on
  earlier ASICs).

### 2. Create the Layer 2 segment

Map each VLAN to a VNI, then attach host ports:

```
nv set bridge domain br_default vlan <vlan> vni <vni>
nv set interface <port> bridge domain br_default access <vlan>
nv config apply
```

For many VLANs, automatic mapping derives the VNI from the VLAN ID, optionally shifted by an
offset (an offset of 10000 maps VLAN 10 to VNI 10010):

```
nv set bridge domain br_default vlan <vlan-list> vni auto
nv set bridge domain br_default vlan-vni-offset <offset>
```

The offset is useful for isolating tenants that reuse VLAN IDs on separate bridges. Do not give a
Layer 2 VNI the same number as any Layer 3 VNI: Cumulus does not create the Layer 2 VNI in that
case.

Success: `nv config apply` completes without error and the VNI appears as a mapping on the bridge.
Cumulus turns off data-plane MAC learning on VXLAN interfaces by default; leave it off, since EVPN
installs remote MACs.

### 3. Create the tenant VRF and gateways

```
nv set vrf <VRF>
nv set interface vlan<vlan> ip vrf <VRF>
nv set interface vlan<vlan> ip address <switch-ip>/<prefix>
nv set interface vlan<vlan> ip vrr address <gateway-ip>/<prefix>
nv set interface vlan<vlan> ip vrr mac-address <gateway-mac>
nv set interface vlan<vlan> ip vrr state up
```

Placing the VLAN interface in the VRF is what ties the Layer 2 segment to the tenant. The VRR
address is the shared gateway: use the same gateway IP and MAC for the subnet on every VTEP that has
it, which makes hosts independent of which VTEP they attach to. ARP/ND suppression is on by default
for VNIs; `nv set nve vxlan arp-nd-suppress on` sets it explicitly.

For centralized routing (only designated VTEPs route), the gateway VTEPs additionally run
`nv set evpn route-advertise default-gateway on`.

### 4. Map the Layer 3 VNI

```
nv set vrf <VRF> evpn vni <l3-vni>
nv config apply
```

The mapping is one VRF to one Layer 3 VNI, and it must be identical on every VTEP that carries the
tenant. NVUE builds the plumbing itself: a Layer 3 bridge with a separate VXLAN device and a VLAN
interface (named with an `_l3` suffix) in the VRF, with the VLAN taken automatically from a
reserved range. Do not list that VLAN in the Layer 2 bridge's VLAN list.

With MLAG the plumbing differs: NVUE places the Layer 3 VLAN and VNI on the main bridge (the one
with the peerlink) and takes the VLAN from the globally reserved Layer 3 VNI VLAN range
(`nv set system global reserved vlan l3-vni-vlan` changes the range). With VXLAN active-active, set
the same anycast MAC on both switches of the pair (`nv set system global anycast-mac <mac>`), and
give the Layer 3 VNI's VLAN interface the same address-virtual MAC on both, using the MLAG system
MAC. Unverified: the NVUE form of the last setting is not documented.

Route distinguisher and route targets default from the VNI. Override only for interoperability or
when the default route targets do not match the rest of the fabric:

```
nv set vrf <VRF> router bgp rd <rd>
nv set vrf <VRF> router bgp route-import from-evpn route-target <asn>:<value>
nv set vrf <VRF> router bgp route-export to-evpn route-target <asn>:<value>
```

These are tenant-VRF values and are different from the route targets of a Layer 2 VNI.

### 5. Advertise tenant prefixes (Type-5)

Give the tenant VRF its own BGP instance and enable Type-5 export:

```
nv set vrf <VRF> router bgp autonomous-system <asn>
nv set vrf <VRF> router bgp router-id <vtep-ip>
nv set vrf <VRF> router bgp address-family ipv4-unicast redistribute connected enable on
nv set vrf <VRF> router bgp address-family ipv4-unicast route-export to-evpn enable on
nv config apply
```

Prefixes must be present in the VRF's BGP table (here through redistributed connected routes).
Originating subnet prefixes as Type-5 routes is meant for fabrics with silent hosts, because host
routes alone cannot reach a host that has not yet sent traffic. Limit it to one VTEP per subnet, or
two for redundancy. Optional controls: a route map on export
(`... route-export to-evpn route-map <name>`), and a default Type-5 route from a border leaf
(`... route-export to-evpn default-route-origination on`).

Type-5 import needs the same Layer 3 VNI mapping as symmetric routing (step 4); without it, remote
prefixes are not installed.

### 6. Read back

- Switch config: the bridge VLAN-VNI mappings and VRF `evpn vni` entries as set above.
- EVPN routes in `vtysh`: `show bgp l2vpn evpn route type prefix` — each Type-5 route with its route
  target (for example `RT:<asn>:<l3-vni>`), the router MAC, and the next hop.
- Linux routing table of the tenant: `ip route show vrf <VRF> <prefix>` — a remote prefix shows an
  `encap ip id <l3-vni>` toward the remote VTEP, over the Layer 3 VXLAN device.

Success for a new tenant: remote prefixes appear tagged with the expected Layer 3 VNI, and local
prefixes appear on the other VTEPs. If routes are missing, compare route targets between the
switches; if routes arrive but traffic is lost, compare the Layer 3 VNI mapping.

### 7. Remove a segment

Stop and confirm with the operator before running any `nv unset` command, so no removal is left
staged where a later `nv config apply` would execute it: removal drops
tenant traffic on this switch and withdraws the segment's EVPN routes from the fabric. Confirm
the VLANs, VNIs, VRF, and host ports affected, and say that the tenant removal order below is an
unverified assumption. If not confirmed, report `REJECTED_NOT_CONFIRMED`.

For a Layer 2 segment, the documentation removes configuration with `nv unset` in the reverse of
the creation order. Omit the bridge name when unsetting a port's bridge membership, and omit
`auto` when unsetting an automatic VNI mapping:

```
nv unset bridge domain br_default vlan-vni-offset
nv unset bridge domain br_default vlan <vlan-list> vni
nv unset interface vlan<vlan>
nv unset bridge domain br_default vlan <vlan-list>
nv unset interface <port> bridge domain
nv config apply
```

Not documented: tenant and Layer 3 VNI removal. Assumption, unverified: remove the
Layer 2 segments of the tenant first, then `nv unset vrf <VRF> evpn vni`, then the VRF's BGP
settings, then `nv unset vrf <VRF>`, and apply.

Success: the mappings no longer show in the configuration, and the VRF's routes are gone from other
switches.

## Patterns

- **Missing routes versus misdelivered traffic.** A symmetric-routing route carries two route
  targets (Layer 2 and Layer 3) and two VNIs. The Layer 3 route target associates the route with the
  tenant VRF, and by default it is derived from the Layer 3 VNI.
- **Layer 3 VNI IDs.** Never reuse a Layer 2 VNI number for a Layer 3 VNI, and keep the VRF-to-VNI
  mapping the same across all VTEPs.
- **Same gateway IP on every rack.** A ping between switch SVI addresses cannot verify connectivity
  between VTEPs when all of them hold the same address; test host to host instead. A host with an
  ARP entry for a remote gateway may get no reply from the local one.
- **Centralized routing and ARP suppression.** When the Layer 2 network extends beyond the VTEPs
  (for example a host running bridges), the gateway's MAC may not refresh in the network if ARP
  suppression is on at the gateway. Disable ARP suppression on the centralized gateway.
- **Advertise-primary-IP in active-active.** Type-2 host routes use the anycast IP and MAC, while
  Type-5 routes use the VTEP's unique system IP and router MAC. This is the default and protects
  against sending traffic to a leaf that lacks the destination route after a failure.
- **Tenant routed multicast is not supported.**

## Known limitations

- Not documented: tenant and Layer 3 VNI removal; step 7 marks those parts as assumptions.
- The traditional one-device-per-VNI model cannot be configured through NVUE and is not covered.
- Documentation is for release 5.12; confirm against the installed release.
- Out of scope: underlay routing, BGP neighbor creation beyond the EVPN address family, multihoming
  (Ethernet segments), downstream VNI.
- Irreversible step: removal in step 7 (needs operator confirmation).

## Tools

| Operation | Description | Category |
|---|---|---|
| SSH or console session with NVUE | Run `nv set`, `nv unset`, and `nv config apply` | Execution |
| `vtysh` session | Read EVPN route state from the FRR control plane | Execution |
| Linux shell | Read the tenant routing table (`ip route show vrf`) | Execution |

## Verification checklist

- [ ] Prerequisites in step 1 satisfied (VTEP source address, EVPN enabled, peers carry EVPN)
- [ ] VLAN-to-VNI mapping applied and each Layer 2 VNI differs from every Layer 3 VNI
- [ ] Gateway interfaces sit in the tenant VRF with the shared gateway IP and MAC
- [ ] VRF has a Layer 3 VNI mapping identical to the other VTEPs
- [ ] Type-5 export enabled and prefixes in the VRF's BGP table
- [ ] `show bgp l2vpn evpn route type prefix` shows the expected route targets and VNI-tagged next hops
- [ ] For removal, operator confirmation obtained before `nv config apply`
