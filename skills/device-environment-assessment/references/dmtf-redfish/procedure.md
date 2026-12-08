# DMTF Redfish — Assess chassis temperatures, fans, power supplies, and power budget

Reads the thermal and power resources of a chassis through a Redfish service (typically a server's
or enclosure's management controller) and reports a finding per component. Read-only: every call is
a retrieval. The mechanism is HTTPS requests to the service; the literal paths, headers, and base
URL pattern are in `endpoints.md`. Follow the links each resource returns instead of constructing
paths by hand.

Source: DMTF Redfish Resource and Schema Guide (DSP2046) version 2024.4 and the Redfish
Specification (DSP0266), retrieved 2026-12-08. A given service implements a subset of these
resources and versions; a missing resource is expected, not an error in the service.

## Common Sequences

- **Full assessment:** Find the chassis → Overall status → Thermal → Fans → Power supplies → Power
  budget → Report.
- **Power headroom check:** Find the chassis → Power budget → Power supplies (redundancy and
  per-supply capacity).
- **Older management controller:** Find the chassis → Legacy thermal and power resources.

## Decision tree

### 1. Find the chassis

Retrieve the chassis collection from the service root and select the chassis the caller named, or
every member if none was named. A server with blades or an enclosure has several; assess each one
separately and say which chassis each finding belongs to.

### 2. Overall status

Retrieve the chassis resource and read its status: the health (`OK`, `Warning`, `Critical`) and the
state, plus the health rollup, which also reflects subordinate resources. Any value other than `OK`
is a finding; the steps below identify which component.

### 3. Temperatures

Retrieve the thermal subsystem. Its status gives the subsystem's health. Retrieve the thermal
metrics resource for the temperature summary: ambient, intake, exhaust, and internal temperatures
in degrees Celsius, each with a reading. The metrics resource also lists individual temperature
readings, each pointing at a sensor resource.

For each sensor resource, read: the reading, the reading units, the sensor's status, and its
thresholds. The thresholds, where present, are upper and lower pairs named caution, critical, and
fatal, each carrying a threshold value and an activation direction.

- Sensor health not `OK`: finding with the reading and thresholds.
- Reading beyond a threshold of that same sensor, in the direction given by that threshold's
  activation setting: finding named after the threshold (caution, critical, or fatal). The
  comparison is derived from the reported values and uses only the sensor's own thresholds; a
  sensor with none is judged by its health alone.
- Reading or a threshold is `null`: the service has no value; report as not available.

### 4. Fans

Retrieve the fan collection of the thermal subsystem and each fan. A fan's resource gives its
status and its speed reading as a percentage (and, where the service provides it, in RPM), plus its
location. The thermal subsystem also lists fan redundancy groups, each with a redundancy type, the
minimum number of fans needed, the maximum supported, the group members, and a status.

- Fan state `Absent`: the fan bay is empty; finding when the bay is expected to be populated.
- Fan health not `OK`: finding for that fan.
- A redundancy group whose status is not `OK`, or whose enabled members are fewer than the minimum
  needed: finding for the group (redundancy lost or cooling at risk).

### 5. Power supplies

Retrieve the power subsystem and its power supply collection, then each supply. A supply's resource
gives its status, its rated capacity in watts, and the line input status: `Normal`, `OutOfRange`
(input voltage or current outside the normal range), or `LossOfInput` (no power at the input). Its
metrics resource gives the measured input and output power.

- Supply health not `OK`: finding for that supply.
- Line input status `LossOfInput` (the service detects no power at the input) or `OutOfRange`
  (input voltage or current outside normal operation): finding for the supply, quoting the status.
  Inference, not stated by the service: `LossOfInput` points at the feed to the supply rather than
  the supply itself.
- The power subsystem lists supply redundancy groups with a type, the number of supplies needed,
  the maximum supported, the members, and a status. A group not `OK`, or with fewer working
  supplies than the minimum needed: finding (redundancy lost).

### 6. Power budget

Read from the power subsystem: the capacity in watts (either total supply capacity or a budget
handed down by an upstream chassis), the power allocated to this chassis, and the power it has
requested. Requested power is a forward-looking figure and can sit above what the chassis draws
right now.

- Allocated or requested watts above the capacity: finding, power oversubscribed (derived by
  comparing the three reported values).
- Capacity minus allocated is the headroom; report it with the three source values.
- Any of the values is `null`: report that budget is not available for this chassis. Assumption:
  supply ratings are not a substitute for a budget.

### 7. Older management controllers

If the thermal subsystem and power subsystem resources are not present, retrieve the older thermal
and power resources, which are deprecated but still common. The thermal resource lists temperature
entries (reading in Celsius, upper and lower non-critical, critical, and fatal thresholds, status)
and fan entries (reading, units, thresholds, status). The power resource lists supplies (status,
capacity, line input voltage, last power output) and power control entries with consumed, capacity,
allocated, and available watts. Apply the same rules as steps 3 to 6 using these fields.

### 8. Report

For each component: the chassis, the component name and location, the reading with units, the
service-reported status, and the finding or "no finding". List components whose resources were
missing or returned `null` as not available.

## Patterns

- **Health values.** `OK`, `Warning`, and `Critical` are the only health values; states such as
  `Enabled`, `Absent`, `UnavailableOffline`, `StandbyOffline`, `Degraded`, and `Disabled` say
  whether the component is present and usable.
- **Authentication.** A Redfish service accepts HTTP Basic authentication or a session token sent in
  a header. Which is enabled depends on the service.
- **Sensor excerpts.** Several resources embed a sensor value as an excerpt that carries the
  reading and a link to the full sensor resource; the sensor resource holds the thresholds.
- **Units.** The sensor resource states its units; a fan can be reported in percent and in RPM.

## Known limitations

- Not documented: request rate limits; treat HTTP 429 or a service-specific throttle as a signal
  to slow down and honor any `Retry-After` header.
- Resource availability and versions vary by service and by vendor; vendor-specific (OEM)
  extensions are not covered.
- Out of scope: changing thresholds, fan modes, or power caps (all of which are writable).

## Tools

| Operation | Description | Category |
|---|---|---|
| Authenticated HTTPS session to the Redfish service | Retrieve resources | Execution |
| Get chassis collection | List chassis | Read |
| Get thermal subsystem, metrics, fans | Read temperatures and cooling | Read |
| Get power subsystem, power supplies, supply metrics | Read supplies and budget | Read |
| Get sensor | Read one sensor with its thresholds | Read |

## Verification checklist

- [ ] Every chassis in scope identified, and findings attributed to a chassis
- [ ] Chassis health and rollup read
- [ ] Temperatures, fans, supplies, and budget each read, or listed as not available
- [ ] Thresholds used for a finding came from the same sensor
- [ ] Only retrievals were issued; nothing was changed
