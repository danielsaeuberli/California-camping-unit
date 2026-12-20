# Vehicle measurement sheet (to be filled in)

Measurement tasks, **no measurements carried out**. Enter values only after the measurement, then transfer them to the profile (replace `TODO_MEASURE`) and name them in the commit.
Measure resistances on the electrically disconnected component. Always state voltages with their reference point. For currents, state the measuring point and setup. Where possible, store raw recordings (logic analyser, oscilloscope) under `docs/measurements/<date>/`.

Header per measurement: date · vehicle (end of VIN, MY, PR codes) · measuring instrument · ambient temperature · original E153 connected yes/no.

## Overview: what is still missing (status 19 December 2026)

Without these values the respective part stays `TODO_MEASURE` in the real profile and does not switch.
Order = priority. Almost everything must be measured **with the original E153 plugged in and running**.
For this, a **Y-cable/breakout adapter for T32b, T6ap and T2p** is still missing (all lines
looped through, measuring points accessible). A ready-made cable is offered, but it is expensive; alternative:
build one ourselves as soon as the VW part numbers of the housings and contacts are known.

| Priority | Function | Pins | Missing | Profile value |
| --- | --- | --- | --- | --- |
| 1 | Fridge output | T32b/10 to /31 | Signal level when off / on without demand / cooling, control current, switch-off transition | `outputs.fridge.drive` |
| 1 | Heater S+ / operating indication | T6ap/2, /3 | Which pin is S+; level off, start, heating, after-run; current on S+ | `outputs.heater.drive` |
| 1 | Heater setpoint | T2p/1–2 | Resistance of all ten levels, control direction, temperature per level | `heater.level_ohm`, `level_bits`, `level_to_c` |
| 2 | Roof command | T32b/11, /12 | Level and polarity when opening and closing | `outputs.roof_a/b.*` |
| 2 | Roof feedback | T32b/14, /15 | Truth table closed / opening / open / closing; pump after-run | `roof.truth_table`, `pump_afterrun_s` |
| 3 | Fridge sensor, thermostat | T32b/7–8 | G817 at three or more temperatures; switch-on/switch-off temperature per level 1–7 | `curves.g817`, `fridge.*` |
| 3 | Fridge diagnostics | T32b/9 | Level, polarity, raw recording start/stop/fault | `fridge.diag_polarity` |
| 3 | Tanks, outside temperature sensor | T32b/16–21 | G120 per level, G126 switching direction, G249 characteristic curve | `curves.g120_steps_ohm`, `g126_full_below_ohm`, `g249` |
| 4 | Speed | T32b/3 | Pulses per km or frequency | `speed.moving_min_edges` |
| 4 | Vehicle signals | T32b/27–30, T6ap/4 | 86s, D+ (O8), 15a; which 58d line is used | – |
| 4 | Energy | T32b/22, /25–26, /32 | Status A11 (O5), shunt N162 value and sign, voltage drop across SH21 | – |
| – | without pin | – | Type plates fridge/compressor/electronics/heater, installation space B1, Victron minimum input current | `victron.current_limit_a.min` |

## 1. Fridge (see `docs/FRIDGE.md`)

| Measuring point | State / measurement | To be recorded | Value | Date |
| --- | --- | --- | --- | --- |
| T32b/10 | Fridge off | Voltage to ground T32b/31, reference point | | |
| T32b/10 | On, without cooling demand | Voltage, reference point | | |
| T32b/10 | Active cooling | Voltage, control current (measuring point, setup) | | |
| T32b/10 | Switching off | Switching transition, if applicable circuit diagram/polarity | | |
| T32b/9 | Normal operation | High/low level, reference | | |
| T32b/9 | Start, stop | Pulse widths, pauses, repetition interval; raw recording | | |
| T32b/9 | Observed faults | Raw pulse sequence; E153 display | | |
| G817 at T32b/7–8 (disconnected) | 0 °C | Resistance, reference temperature, stabilisation time, measuring instrument | | |
| G817 | 5 °C | ditto | | |
| G817 | Room temperature (measured) | ditto | | |
| G817 | Further points as required | ditto | | |
| Fridge compartment and G817 | Several setpoints on the E153, full switch-on/switch-off cycles | Setpoint, temperature at switch-on and at switch-off, times, ambient temperature | | |
| Sensor fault (only if tested deliberately) | Sensor open circuit | Reaction of E153, reaction of compressor, display fault, D signal; **do not assume code 6 in advance** | | |
| Type plates | Fridge, compressor, electronics | Photos, part numbers, revisions | | |

## 2. Heater, setpoint T2p/1–T2p/2

Measure at the **disconnected, E153-side** T2p connector (E153 switched on, set the level on the original). Record the control direction (does it get warmer at a higher level?). Note the Eberspächer/Webasto setting on the original.

| Level | Source value (forum) | Earlier estimate | Measured Ω | Date |
| --- | ---: | ---: | ---: | --- |
| 1 | 333 | – | | |
| 2 | – | approximately 439 | | |
| 3 | – | approximately 558 | | |
| 4 | – | approximately 690 | | |
| 5 | 839 | – | | |
| 6 | – | approximately 1008 | | |
| 7 | – | approximately 1201 | | |
| 8 | – | approximately 1424 | | |
| 9 | – | approximately 1685 | | |
| 10 | 1993 | – | | |

Source of the values 1, 5, 10: Tristan, Pekaway forum, section "Eberspächer", https://forum.pekaway.de/t/webasto-und-der-w-bus-erklart-und-viele-gerate-implementieren/1897 – no evidence for this vehicle. The estimates are not substantiated and are not used.

| Further heater measurement | To be recorded | Value |
| --- | --- | --- |
| T6ap/2 and T6ap/3: which one is S+, which one the operating indicator | Level at off, start, heating, after-run | |
| Operating indicator time profile | Start until "on", after-run until "off" | |
| Installed heater type | Type plate Airtronic/Webasto | |

## 3. Roof, vehicle, tanks, network (from HARDWARE.md chapter 7)

| Measuring point | To be recorded | Value |
| --- | --- | --- |
| T32b/11, /12 | Level and polarity when opening/closing on the original | |
| T32b/14, /15 | Truth table in all four roof states (closed, opening, open, closing) | |
| Pump after-run | Time from end of command until the pump stops | |
| T32b/3 | Speed signal: amplitude, pulses per km or frequency at a known speed | |
| T32b/28, /29, /30 | 86s, D+ (engine off/on), ignition 15a | |
| T32b/27, T6ap/4 | 58d waveform (PWM?) | |
| G120 | Resistance per level (empty, 1/3, 2/3, full) | |
| G126 | Resistance empty/full | |
| G249 | Characteristic curve (at least 3 points) | |
| AI8 / T32b/32 | Battery voltage, voltage drop across SH21 | |
| Cerbo | MQTT via its access point (O10) | |
