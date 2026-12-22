# TODO (as of 1 November 2026)

## Software

| Milestone | Content | Status |
| --- | --- | --- |
| M1 | Repo, profile + schema, signals/modules/safety/state_bus/control, host tests, simulator with overview and roof | **done** (plus fridge page); `make test` green |
| M2 | complete user interface in the simulator according to `ui/reference/web_v1`, day/night; MultiPlus switching (logic + user interface) | **done** |
| M3 | Device: board, display, touch, backlight | waiting for hardware and Viewe reply (O15, O16) |
| M4 | Drivers SM-I-009, SM-H-001, setpoint ladder; Cerbo MQTT | waiting for hardware on the bench |
| M5 | Measurement mode, SD logger, calibration assistant, web UI | open |
| M6 | (Daniel) Measurements on the vehicle → `docs/MEASUREMENTS.md` (overview at the top; method: back-probing, no Y-cable needed) | open |
| M7 | Operating states, light sleep, undervoltage, quiescent current | open |
| M8 | Enable switching functions (heater, fridge, roof) | only after M6 |
| M9 | OTA, event log, finishing | open |

Minor items:
- Store settings (fridge on/off, setpoint, heater level) in LittleFS; define behaviour after restart.
- Time of day: RTC/SNTP (until then, the header shows the uptime).
- Implement and test S8 (no display off while roof/pump is running) with the power module; S9, S10 on the device.
- Store settings (brightness, appearance, return time) and network (LittleFS) and apply them on the device (M4).
- Show portal ID in the expert view (cerbo component, M4).
- MultiPlus: enter the minimum value of the shore power current limit (VEConfigure), then enable `victron.control` deliberately.
- Firmware build in CI as soon as ESP-IDF with P4 is available in the container.

## Hardware blockers (measurements, documents)

- Fridge: type plates of fridge/compressor/electronics, levels T32b/9 and /10, G817 characteristic curve, setpoint range/hysteresis on the E153 (`docs/FRIDGE.md`, O21).
- Output type K1–K4 (O22).
- Heater: ten levels at T2p, control direction, assignment T6ap/2 and /3 (O23).
- Roof: truth table T32b/14/15, direction K1/K2, pump run-on (O6).
- Speed T32b/3, D+ T32b/29, 58d, tank senders G120/G126, G249.
- Viewe: MIPI version with touch, touch INT and LCD reset (not on FPC1), backlight on/off, init sequence 6.8" (O15, request HARDWARE 6.2).
- Cerbo: MQTT via the access point (O10).
