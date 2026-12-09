---
name: device-environment-assessment
description: Assess the physical environment of a network switch or server — temperatures, fans and cooling, power supply state and redundancy, and power draw against capacity or budget where the platform reports it — and report a finding per component with the supporting readings. Read-only. Covers NVIDIA Cumulus Linux switches, servers and chassis managed through a Redfish service (DMTF Redfish, as exposed by a BMC), and Linux hosts through the kernel hardware-monitoring interface. Use after a change, an alarm, an unexpected reboot or thermal shutdown, or before adding load to a rack. Assumes an authenticated session to the device or its management controller already exists; this skill does not provision credentials or change thresholds, fan control, or power limits. Does not cover CPU, memory, or log screening, or reading historical metrics from a monitoring system. See references/INDEX.md for the current platform list.
argument-hint: "[platform] [scope: all|temperature|fans|power-supplies|power-budget] [device or chassis identifier]"
---

# Device Environment Assessment

Reads the environmental sensors and hardware state of one device and reports which components are
healthy, which need attention, and which could not be read, following that platform's own
documented procedure.

## When to use this skill

- After a change, an alarm, an unexpected reboot, or a suspected thermal or power problem, to check
  temperatures, fans, power supplies, and power headroom on one switch or server.
- Before adding load to a device or rack, to see current draw against capacity where the platform
  reports it.
- Not for CPU, memory, log, core-file, or crashinfo screening, or for running pyATS health-check
  processors as part of a pre- or post-change job — see `network-health-verification`. Not for trend
  or historical data held in a monitoring system. Not for changing anything: thresholds, fan speed,
  and power limits are not modified.

## Why this skill is read-only

This skill reads state and maps it to a finding, so the procedures are decision trees keyed by
component (temperature, fans, power supplies, power budget) and not create or delete sequences. No
step changes the device, so there are no confirmation gates. Platforms expose writable settings
beside the readings (limits, fan control, power caps); using them is outside this skill, and any
such step would need its own confirmation gate.

## Universal concepts (hedged to the platforms listed in `references/INDEX.md`)

No standard governs this across all three platforms, so only the following is claimed, and only
where each platform documents it:

- **A reading and a verdict are different things.** Each platform reports a measured value and,
  separately, a state or alarm. The finding follows the platform's own state or alarm, or a
  comparison of the reading with that same sensor's own published limits; thresholds the
  platform does not publish are not invented.
- **Sensor identity comes from the label or location, not the number.** Sensor numbering is not
  guaranteed to map to the same component on different hardware, and sensors that a model lacks
  are simply absent.
- **A missing or unreadable sensor is its own finding.** It is reported as not available, not as
  healthy.
- **Power budget is not universal.** Some platforms report capacity and allocation, some only
  draw or limits, and some report neither; say which was available.

## Procedure

1. **Identify the target platform** from the caller's request or the `platform` argument. If it is
   not in `references/INDEX.md`, stop: this skill does not cover it and does not improvise.
2. **Open `references/<platform>/procedure.md`** and follow it exactly: it holds the commands or
   operations, how to read each result, the likely cause or next check for each finding, and the
   verification checklist.
3. **Report the findings** per component, using the platform's own state names, with the reading
   that supports each finding. State which components could not be read.

## Known limitations

- Platform coverage is exactly the rows in `references/INDEX.md`. Cisco IOS XE and NX-OS have no procedure here.
- Assesses one device at a time. It does not correlate across devices or racks.
- Thresholds, sensor sets, and state names differ by hardware; the procedures say where a value
  must come from the device itself.

## Contributing to this skill

**`SKILL.md` only changes for two reasons: a bug in the universal concepts or router logic above,
or adding a pointer to a newly supported platform.** Platform-specific changes belong in that
platform's own files under `references/<platform>/`.

## Tools

Each platform assumes its own authenticated access (a shell or CLI session, or an authenticated
HTTPS session to a management controller). See `references/INDEX.md` and that platform's
`procedure.md`.

## Verification checklist

- [ ] Target platform confirmed against `references/INDEX.md` before proceeding
- [ ] That platform's `procedure.md` was followed for each requested scope
- [ ] Each finding names the component, the reading, and the platform's own state
- [ ] Components that could not be read are listed as such, not omitted
