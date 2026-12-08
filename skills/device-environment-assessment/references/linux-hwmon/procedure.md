# Linux hwmon — Assess temperatures, fans, and power on a Linux host

Reads the kernel's hardware-monitoring (hwmon) interface on one Linux host and reports a finding per
sensor. Read-only. Execution mechanism: a shell session on the host reading files under
`/sys/class/hwmon/`, or the `sensors` command from lm-sensors, which reads the same interface.

Source: Linux kernel documentation, "Naming and data format standards for sysfs files" (hwmon
sysfs interface), `latest` branch, retrieved 2026-12-08. Which attributes exist depends on the
hardware and its drivers.

## Common Sequences

- **Full assessment:** Discover the sensor chips → Temperatures → Fans → Power → Voltages and
  chassis intrusion → Report.
- **Quick check:** Run `sensors`, then read the alarm and fault attributes for any sensor that
  looks wrong.

## Decision tree

### 1. Discover the sensor chips

Each sensor chip has a directory reachable through `/sys/class/hwmon/hwmon*`. Read `name` (the
chip name, always present) and, where present, `label` in each. Sensors are exposed as files named
`<type><number>_<item>`: the types are `in` (voltage), `temp`, `fan`, `curr`, `power`, and `humidity`,
and the items include `input` (measured value), `min` and `max` (low and high limits), `crit`,
`label`, and `alarm`. All entries except `name` are optional and appear only when the hardware
supports them. Each file holds a single number, and files are world readable.

Raw values often need conversion, labels, and hiding of unused inputs, which the `sensors`
command applies from its configuration; reading the files directly leaves that work to the reader. Identify a sensor by its label, not its number: there is no standard guaranteeing that the
second temperature sensor is the CPU, for example.

### 2. Temperatures

For each `temp<N>`: read `temp<N>_input` (millidegrees Celsius) and the limits that exist:
`temp<N>_max`, `temp<N>_crit`, `temp<N>_emergency` on the high side and `temp<N>_min`,
`temp<N>_lcrit` on the low side.

- `temp<N>_alarm`, or a limit alarm such as `temp<N>_crit_alarm`, equals 1: finding at the severity
  the limit implies (`max`, `crit`, `emergency`).
- No alarm attribute present: compare the reading with that sensor's own limits. The drivers do not
  compare readings with limits themselves, so an alarm exists only when the chip reports it.
- `temp<N>_fault` equals 1: the measurement is not to be trusted (for example an open sensor);
  finding is "sensor fault", not a temperature finding.
- Some chips report temperature as a voltage (millivolts) because the conversion needs functions the
  kernel lacks; those need user-space conversion, which `sensors` provides.

### 3. Fans

For each `fan<N>`: read `fan<N>_input` and, where present, `fan<N>_min`, `fan<N>_max`.

- `fan<N>_alarm` or `fan<N>_min_alarm` equals 1: finding.
- `fan<N>_fault` equals 1: the measurement is not to be trusted (for example an unconnected fan):
  finding is "sensor fault".
- A reading of 0 with no alarm or fault attribute: report with the value; the interface does not
  say whether that fan is expected to be present.

### 4. Power

Where a power meter exists, `power<N>_input` is the instantaneous power and `power<N>_average` the
average, in microwatts. Limits that may exist: `power<N>_cap` (the level above which the system
should act to reduce power), `power<N>_max`, `power<N>_crit` (the level at which drastic action,
such as shutdown, is expected), and `power<N>_rated_max`. Energy counters use microjoules.

- `power<N>_crit_alarm`, `power<N>_max_alarm`, or `power<N>_cap_alarm` equals 1: finding.
- Input above the exposed `cap` or `max`: finding, reported with the numbers.
- Headroom against `power<N>_rated_max` or `power<N>_cap`, where they exist, is derived from the
  reported values. A host without a power meter has no power data here: report not available.
- Power supply state and redundancy are not part of this interface; report them as not available
  (use a management-controller interface for them).

### 5. Voltages, currents, and chassis intrusion

Voltage (`in<N>`, numbered from 0) and current (`curr<N>`) readings carry limits and alarms in the
same pattern. Voltages are often scaled by board-specific resistors, so a raw value needs
conversion from the `sensors` configuration before comparison. `intrusion<N>_alarm` equals 1 means
chassis intrusion was detected.

### 6. Report

For each sensor: chip name, label, reading with units, limits, alarm or fault flags, and the finding
or "no finding". List sensors that return no data as not available.

## Patterns

- **Alarm semantics.** An alarm is the chip's own indication, and the exact condition (reach versus
  exceed the limit) depends on the chip.
- **Hysteresis.** Limits can have hysteresis attributes (for example `temp<N>_max_hyst`); a reading
  between the limit and its hysteresis value can keep an alarm raised.
- **History.** Where `lowest` and `highest` attributes exist, they hold historical extremes; their
  `reset_history` attributes are writable and are not used by this procedure.

## Known limitations

- The interface exposes what the hardware and drivers expose. Not documented in this interface: fan
  or PSU inventory and PSU redundancy.
- Sensor numbering and meaning vary between boards.
- Not documented: a vendor-neutral way to judge a reading when no limit or alarm attribute exists.
- Out of scope: writing limits, PWM or fan control, and history resets.

## Tools

| Operation | Description | Category |
|---|---|---|
| Shell session on the host | Read attribute files under `/sys/class/hwmon/` | Execution |
| `sensors` (lm-sensors) | Read the same interface with conversion and labels | Read |

## Verification checklist

- [ ] Each hwmon chip identified by `name` and `label`
- [ ] Temperature, fan, and power sensors each read, or listed as not available
- [ ] Alarm and fault attributes read for every sensor that has them
- [ ] Sensor faults reported as faults, not as readings
- [ ] Nothing was written under `/sys/class/hwmon/`
