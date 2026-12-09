---
name: evpn-vxlan-segment-provisioning
description: Provision, read, and remove a tenant network segment on an EVPN-VXLAN leaf-spine fabric whose switches are configured directly (not through a fabric controller) — a Layer 2 segment (VLAN mapped to a VNI), or a Layer 3 segment (VRF with a Layer 3 VNI, gateway interface, and IP prefix advertisement as EVPN Type-5 routes). Covers FRRouting on Linux and NVIDIA Cumulus Linux. Use when a VLAN, subnet, or tenant VRF must be added to, inspected on, or taken out of such a fabric. Assumes shell or CLI access to the target switch and an underlay, a VTEP address, a bridge with a VXLAN device, and BGP EVPN peering already in place; this skill builds none of them. Does not cover controller-managed fabrics (Cisco ACI, VMware NSX, Juniper Apstra), EVPN over MPLS, EVPN multihoming, or fault diagnosis. See references/INDEX.md for the current platform list.
argument-hint: "[platform] [action: create_l2_segment|create_l3_segment|read_segment|delete_segment] [vlan, vni, vrf, gateway address]"
---

# EVPN-VXLAN Segment Provisioning

Adds, inspects, or removes a tenant segment on a switch that takes part in an EVPN-VXLAN fabric,
following that platform's own documented procedure exactly. A segment is either Layer 2 (a VLAN
carried over the fabric as a VNI) or Layer 3 (a tenant VRF with its own VNI, routing between that
tenant's segments and advertising prefixes into EVPN).

## When to use this skill

- A new VLAN has to be stretched across the fabric, a tenant VRF and its gateway have to be created,
  a segment has to be checked on a switch, or a segment has to be removed from a switch.
- The fabric's switches are configured one by one (CLI, NVUE, or Linux networking tools). If a
  controller owns the fabric's configuration, changes made on the switch can be overwritten, so this
  skill does not apply.
- Not for building the underlay, the VTEP address, the bridge and VXLAN device, or the BGP
  sessions (all must already exist), and not for diagnosing a segment that is
  already provisioned but misbehaving. Not for EVPN over MPLS, EVPN multihoming, or fabric
  controllers.

## Universal concepts

This capability has an underlying standard (RFC 7432 and RFC 8365 for EVPN, RFC 7348 for VXLAN), but
each platform's configuration model differs, so only the following is claimed across the platforms
in `references/INDEX.md`, and only where each documents it:

- **A Layer 2 segment is one VLAN on a bridge plus one VNI mapped to it.** The VLAN is local to the
  switch and the VNI is what travels in the VXLAN header.
- **A Layer 3 segment is one tenant VRF plus one Layer 3 VNI.** Layer 2 segments join the tenant by
  having their gateway interface placed in that VRF.
- **Route targets, not VNIs, decide which EVPN routes a switch imports.** Both platforms derive a
  default route target from the VNI, so VNIs that agree usually mean route targets that agree, but
  a mismatch in either place shows up differently: missing routes versus routes that arrive and
  are then dropped.
- **The switch learns remote MAC addresses from EVPN, not from the data plane.** Dynamic MAC
  learning stays off on the VXLAN interface.
- **The VTEP address is a loopback address that the underlay must advertise.**
- **IP prefixes in a tenant VRF reach other switches as EVPN Type-5 routes only after that
  advertisement is explicitly enabled for the VRF.**
- **Removing a segment is service-affecting and is gated on operator confirmation** in each
  platform procedure.

Both listed platforms run FRR as the EVPN control plane.

## Procedure

1. **Identify the target platform** — from the caller's request or the `platform` argument. If it
   isn't in `references/INDEX.md`, stop: this skill doesn't cover it and does not improvise a
   procedure for an unsupported platform.
2. **Open `references/<platform>/procedure.md`** and follow it exactly. It holds the platform's
   full sequence, error handling, patterns, known limitations, tools, and verification checklist.
   The steps live per platform because the configuration models genuinely differ.
3. **Report the outcome** using that procedure's own status vocabulary — don't normalize it away.

## Known limitations

- Platform coverage is exactly the rows in `references/INDEX.md`.
- Covers one switch at a time. A segment spans the fabric only once every switch that carries it
  has been provisioned, and the mapping values must be chosen consistently by the caller.
- Does not cover underlay routing, BGP session setup, EVPN multihoming, tenant-routed multicast,
  or controller-managed fabrics.

## Contributing to this skill

**`SKILL.md` only changes for two reasons: a bug in the universal concepts or router logic above,
or adding a pointer to a newly supported platform.** Platform-specific changes belong in that
platform's own files under `references/<platform>/`.

## Tools

Each platform assumes an authenticated shell or CLI session on the target switch. See
`references/INDEX.md` and that platform's `procedure.md` for the mechanism.

## Verification checklist

- [ ] Target platform confirmed against `references/INDEX.md` before proceeding
- [ ] That platform's `procedure.md` was followed, including its confirmation gates
- [ ] Outcome reported using the platform procedure's own status vocabulary
