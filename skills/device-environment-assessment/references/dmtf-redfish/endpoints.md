# DMTF Redfish — endpoints for environment assessment

All calls are `GET` and read-only. Base URL pattern: `https://<management-host>` (placeholder; the
service's own address). Send the credential the service expects, either HTTP Basic authentication
or a session token in the `X-Auth-Token` header. Follow each resource's `@odata.id` links; the paths
below are the documented shapes.

Source: DMTF Redfish Resource and Schema Guide (DSP2046) version 2024.4, retrieved 2026-12-08.

| Operation | Method and path | Notes |
|---|---|---|
| Get service root | `GET /redfish/v1/` | Entry point; links to the chassis collection |
| Get chassis collection | `GET /redfish/v1/Chassis` | Members are chassis |
| Get chassis | `GET /redfish/v1/Chassis/{ChassisId}` | `Status.Health`, `Status.HealthRollup`, `Status.State` |
| Get thermal subsystem | `GET /redfish/v1/Chassis/{ChassisId}/ThermalSubsystem` | `Status`, `FanRedundancy`, links to fans and metrics |
| Get thermal metrics | `GET /redfish/v1/Chassis/{ChassisId}/ThermalSubsystem/ThermalMetrics` | `TemperatureSummaryCelsius` (`Ambient`, `Exhaust`, `Intake`, `Internal`), `TemperatureReadingsCelsius` |
| Get fan | `GET /redfish/v1/Chassis/{ChassisId}/ThermalSubsystem/Fans/{FanId}` | `Status`, `SpeedPercent`, `Location` |
| Get power subsystem | `GET /redfish/v1/Chassis/{ChassisId}/PowerSubsystem` | `CapacityWatts`, `Allocation.AllocatedWatts`, `Allocation.RequestedWatts`, `PowerSupplyRedundancy`, `Status` |
| Get power supply | `GET /redfish/v1/Chassis/{ChassisId}/PowerSubsystem/PowerSupplies/{PowerSupplyId}` | `Status`, `PowerCapacityWatts`, `LineInputStatus` (`Normal`, `OutOfRange`, `LossOfInput`), `Metrics` link |
| Get power supply metrics | `GET /redfish/v1/Chassis/{ChassisId}/PowerSubsystem/PowerSupplies/{PowerSupplyId}/Metrics` | `InputPowerWatts`, `OutputPowerWatts` |
| Get sensor | `GET /redfish/v1/Chassis/{ChassisId}/Sensors/{SensorId}` | `Reading`, `ReadingUnits`, `Status`, `Thresholds` (`UpperCaution`, `UpperCritical`, `UpperFatal`, `LowerCaution`, `LowerCritical`, `LowerFatal`, each with `Reading` and `Activation`) |
| Get legacy thermal (deprecated) | `GET /redfish/v1/Chassis/{ChassisId}/Thermal` | `Temperatures[]` (`ReadingCelsius`, `UpperThresholdNonCritical`, `UpperThresholdCritical`, `UpperThresholdFatal`), `Fans[]` (`Reading`, `ReadingUnits`) |
| Get legacy power (deprecated) | `GET /redfish/v1/Chassis/{ChassisId}/Power` | `PowerSupplies[]`, `PowerControl[]` (`PowerConsumedWatts`, `PowerCapacityWatts`, `PowerAllocatedWatts`, `PowerAvailableWatts`) |

Health values: `OK`, `Warning`, `Critical`. Line input values: `Normal`, `OutOfRange`, `LossOfInput`.
Properties documented as nullable return `null` when the service has no value.
