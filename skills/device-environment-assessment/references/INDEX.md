# Device Environment Assessment — Vendor Index

One row per supported platform. Each platform directory holds its own `procedure.md`, a decision
tree keyed by component (temperature, fans, power supplies, power budget), not a linear operation.
The Redfish procedure is REST-driven and has an `endpoints.md`; the others are CLI or file-read
driven and keep their commands inline.

| Vendor / Platform | Directory | Scope | Notes |
|---|---|---|---|
| NVIDIA Cumulus Linux | `nvidia-cumulus-linux/` | Switch temperatures, fans (state, speed, airflow direction), PSU state, voltage, overall health | Mechanism is NVUE `nv show` plus `smonctl` and `sensors` over SSH. Documents no power budget, power draw, or PSU redundancy status. Based on release 5.12. |
| DMTF Redfish | `dmtf-redfish/` | Chassis temperatures (summary and sensors with thresholds), fans and fan redundancy, power supplies and redundancy, power capacity and allocation | REST over HTTPS to a management controller's Redfish service; applies to servers and enclosures, and to any device that exposes Redfish. Legacy thermal and power resources are covered as a fallback. Resource availability varies by service; OEM extensions are not covered. |
| Linux hwmon | `linux-hwmon/` | Host temperatures, fans, power meter, voltages, chassis intrusion, with alarm and fault flags | Reads the kernel hwmon interface (or `sensors`). Exposes no PSU state, fan inventory, or redundancy; use a management-controller interface for those. Sensor sets depend on hardware and drivers. |

Not covered by any row: Arista EOS, Cisco IOS-XE and NX-OS, Juniper Junos, IPMI, and vendor
management controllers' OEM resources.
