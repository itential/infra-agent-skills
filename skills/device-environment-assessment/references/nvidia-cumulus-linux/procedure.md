# NVIDIA Cumulus Linux — Assess switch temperatures, fans, and power supplies

Reads the hardware state of one Cumulus Linux switch and reports a finding per component. Read-only.
Execution mechanism: an SSH or console session on the switch (NVUE `nv show` commands, plus the
`smonctl` utility, run with `sudo`, and the `sensors` utility).

Source: NVIDIA Cumulus Linux 5.12 user guide, "Monitoring System Hardware", retrieved 2026-12-08. A
newer release exists; confirm command forms against the installed version.

## Common Sequences

- **Full assessment:** Overall health → Temperatures → Fans → Power supplies → Voltage → Report.
- **After an unexpected reboot:** Check the reboot cause in the system log → Fans → Temperatures →
  Power supplies.
- **Power budget request:** report that power budget is not available (see Known limitations), then
  run Power supplies.

## Decision tree

### 1. Overall health

Run `nv show system health`. It returns the switch's overall health with a list of any problems it
detects. Treat any problem it lists as a finding and look for the component in the steps below. A clean result does not
replace steps 2 to 5.

### 2. Temperatures

Run `nv show platform environment temperature`. Each sensor row gives a current reading, low, high, and critical
limits, and a state.

- State is not `ok`: finding for that sensor, with the reading and the limits shown.
- State `ok`: report the current value alongside that sensor's shown limits. No warning margin is
  documented, so none is applied; the limits that count are the ones shown for that sensor.
- Sensors differ by switch model; identify a sensor by its name, not its position in the list.

Raw cross-check: `sensors` (lm-sensors) lists temperatures with low, high, and critical limits per
sensor, and supports `-j` for JSON output. Vendor guidance favors `smond` (step 4) as the primary health source, so
treat `sensors` as supporting detail. Its output varies by switch.

### 3. Fans

Run `nv show platform environment fan`. Each fan shows its state, current, minimum, and maximum
speed, and its airflow direction.

- Fan state is not `ok`: finding for that fan.
- Airflow directions differ between fans: finding. Mixed directions degrade cooling well beyond
  the one switch, and Cumulus writes a syslog message when it sees non-uniform airflow. All fans are
  expected to share one direction.
- Every fan at maximum speed: when only one PSU is plugged in, fans run flat out. Check step 4
  before calling it a fan fault.
- A fan tray pulled from a running switch, or a thermal overload, reboots the switch. Recovery
  takes a power cycle with the tray reseated, or a return to a normal ambient temperature; until
  then no interface comes up. The identifying log entry is a `determine-reset-reason`
  message with the reboot cause `Thermal Overload: ASIC`.

### 4. Power supplies

Run `nv show platform environment psu` for each PSU's name and state, and `sudo smonctl` for the
unit-level view of the fans, PSUs, and temperature sensors that the `smond` service tracks.
`sudo smonctl -s <sensor> -v` gives detail for one unit. `nv show platform inventory` lists fan and
PSU hardware version, model, serial number, state, and type.

- PSU state not `ok` (`smonctl` shows other than `OK`): finding for that PSU.
- `smonctl` shows `BAD` for a PSU on a switch that is powered off: a documented limitation:
  `smonctl` cannot tell an unpowered PSU from a failed one, so `BAD` is inconclusive when the
  switch is off.
- Fewer PSUs reported than the switch model is expected to have: finding, derived from the
  expected PSU count (no redundancy status is documented); also see step 3 for the fan effect.
- PSU fan or PSU temperature sensors (`PSU<n>Fan1`, `PSU<n>Temp1` in `smonctl`) not `OK`: finding
  attributed to that PSU.

### 5. Voltage

Run `nv show platform environment voltage`. Report any sensor whose state is not `ok`. On the
SN3700 and SN3700c, the `PSU-n-12V-RAIL-OUT` sensors are documented to report a fault on those models because of a
hardware limitation; report them as that known condition, not as a new fault.

### 6. Report

For every component list: name, reading and limits where shown, the platform state, and the finding
or "no finding". List components that could not be read (command error, missing sensor) as not
available.

## Patterns

- **LEDs.** `nv show platform environment led` lists the LEDs and their colors; `smond` drives the
  PSU and fan LEDs. Use it to corroborate, not as the primary evidence.
- **Hardware identity.** `nv show platform` gives model, manufacturer, serial number, and system
  MAC, which a finding can cite. `sudo decode-syseeprom` reads the switch EEPROM, with `-t <target>`
  for board, `psu1`, or `psu2`. Its `-s` option writes to the EEPROM and is outside this read-only
  procedure.
- **Hardware watchdog.** `wd_keepalive` is on by default and resets the switch after one minute
  without a write to `/dev/watchdog`. A reset with no thermal cause in the log can come from the watchdog; this
  procedure does not change the watchdog.

## Known limitations

- Not documented: power budget, power draw in watts, and PSU redundancy status. Report these as not
  available on this platform.
- Not documented: how to read a temperature trend; this is a point-in-time assessment.
- Sensor names, counts, and limits vary by switch model.
- Documentation is for release 5.12.

## Tools

| Operation | Description | Category |
|---|---|---|
| SSH or console session | Run `nv show` and utility commands on the switch | Execution |
| NVUE `nv show` | Read platform, environment, and health state | Read |
| `smonctl` | Read unit-level fan, PSU, and temperature state | Read |
| `sensors` | Read raw lm-sensors values with limits | Read |

## Verification checklist

- [ ] `nv show system health` reviewed
- [ ] Temperature, fan, PSU, and voltage sensors each read, or listed as not available
- [ ] Airflow direction checked across all fans
- [ ] PSU count compared with the expected count before declaring redundancy lost
- [ ] Known-limitation conditions reported as such, not as new faults
- [ ] Nothing was written to the switch (no `decode-syseeprom -s`, no configuration changes)
