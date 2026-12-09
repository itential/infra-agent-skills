# EVPN-VXLAN Segment Provisioning — Vendor Index

One row per supported platform. Each platform directory holds its own `procedure.md`. The
procedures are CLI-driven, so commands stay inline and there is no `endpoints.md`.

| Vendor / Platform | Directory | Scope | Notes |
|---|---|---|---|
| FRRouting | `frrouting/` | Layer 2 segment (VLAN to VNI), tenant VRF with Layer 3 VNI, gateway (unique or anycast), Type-5 advertisement, read-back, removal | Mechanism is a shell session (`ip`, `bridge`) plus `vtysh`. Covers the single-VXLAN-device model in full and the bridge-per-VNI model in outline. Removal is not documented; the procedure's removal order is marked as an assumption. Docs are the `latest` branch, not pinned to a release. |
| NVIDIA Cumulus Linux | `nvidia-cumulus-linux/` | Layer 2 segment, tenant VRF with Layer 3 VNI, VRR gateway, Type-5 advertisement, read-back, removal | Mechanism is NVUE (`nv set`, `nv unset`, `nv config apply`) over SSH. Layer 2 removal is documented; tenant and Layer 3 VNI removal is marked as an assumption. Traditional one-device-per-VNI mode is not configurable through NVUE and is not covered. Based on release 5.12. |

Both platforms run FRR as the EVPN control plane; they differ in how the switch's interfaces are
configured. On both, the underlay, VTEP address, bridge and VXLAN device, and EVPN peering must
already exist.
Not covered by any row: Arista EOS, Juniper Junos, Cisco NX-OS, controller-managed fabrics,
EVPN-MPLS, and EVPN multihoming.
