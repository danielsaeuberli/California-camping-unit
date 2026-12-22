# Vehicle measurement sheet (to be filled in)

Measurement tasks, **no measurements carried out**. Enter values only after the measurement, then transfer them to the profile (replace `TODO_MEASURE`) and name them in the commit.
Measure resistances on the electrically disconnected component. Always state voltages with their reference point. For currents, state the measuring point and setup. Where possible, store raw recordings (logic analyser, oscilloscope) under `docs/measurements/<date>/`.

Aid: the original E153 shows raw values in its hidden diagnostic menu (hold the back key, press the rotary knob for approximately 2 s, "Diagnose" → "Hardware List"). Reported by M. Pozzi. On our E153 (part number 7E7 906 453 C, software 10.03) the page shows AN0 to AN9, Ub, I, PortF, PortH, Shft1 and Shft2 (record `measurements/2026-12-22/`). First clarify which raw value belongs to which pin, then record the raw value together with the measured resistance or voltage. Change one thing at a time and photograph the page after each change.

Header per measurement: date · vehicle (end of VIN, MY, PR codes) · measuring instrument · ambient temperature · original E153 connected yes/no.

## Overview: what is still missing (status 22 December 2026)

Without these values the respective part stays `TODO_MEASURE` in the real profile and does not switch.
Order = priority. **No pin value has been measured on our vehicle yet.** First readings of the diagnostic menu: `measurements/2026-12-22/` (raw values, assignment open). The column "External hint" lists
values from one other vehicle (M. Pozzi, evidence class Q, `reference/External_Measurements_Pozzi_2026-12.md`).
They narrow down the measurement but do not replace it.

Almost everything must be measured **with the original E153 plugged in and running**. Method: back-probing
with thin needle probes from the wire side of the plugged-in connectors (method used by M. Pozzi), compared
with the raw values of the hidden diagnostic menu. A Y-cable or breakout adapter is not required. To build an
adapter later: housing part numbers according to M. Pozzi, not checked: T32b 1J0 972 977, T6ap 4B0 971 833,
T2p 8D0 972 623. The terminal part numbers are not known yet.

| Priority | Function | Pins | Missing | External hint (Q) | Profile value |
| --- | --- | --- | --- | --- | --- |
| 1 | Fridge output | T32b/10 to /31 | Signal level when off / on without demand / cooling, control current, switch-off transition | high side +12 V; load is the K4 relay coil in J1029, 74 Ω, approximately 160 mA | `outputs.fridge.drive` |
| 1 | Heater S+ / operating indication | T6ap/2, /3 | Which pin is S+; level off, start, heating, after-run; current on S+ | T6ap/3 = S+, T6ap/2 = operating indication; S+ current contradictory, repeat measurement announced. Own diagnostic menu (M, 22 December 2026): Shft2 bit 1 clears when the heater is switched off | `outputs.heater.drive` |
| 1 | Heater setpoint | T2p/1–2 | Resistance of all ten levels, control direction, temperature per level | source approximately 4.9 V through 2.06 kΩ; levels 1, 5, 10 calculated from voltages; full table announced | `heater.level_ohm`, `level_bits`, `level_to_c` |
| 2 | Roof command | T32b/11, /12 | Level and polarity when opening and closing | none (manual roof); assignment /12 open, /11 close is a hypothesis | `outputs.roof_a/b.*` |
| 2 | Roof feedback | T32b/14, /15 | Truth table closed / opening / open / closing; pump after-run. Precondition: defective roof sensor on our vehicle repaired | diagnostic menu: 255 at idle, approximately 106 to 108 at the end position, 0 with ignition off; question sent. Own diagnostic menu: AN8 = AN9 = 255 with the engine running, roof state not recorded | `roof.truth_table`, `pump_afterrun_s` |
| 3 | Fridge sensor, thermostat | T32b/7–8 | G817 at three or more temperatures; switch-on/switch-off temperature per level 1–7 | NTC 10 kΩ, one point: 20.7 kΩ at 9 °C; levels 1–7 are switching thresholds. Own diagnostic menu (M, 22 December 2026): AN5 rises from 115 to 131 while the fridge cools (the values 185 to 186 of the morning are disregarded, decision Daniel); AN5 is very probably G817, raw value rising when colder (H). Calibration of AN5 against the compartment temperature (M, 22–23 December 2026): 16 points from 0 °C to +13.5 °C while warming and cooling, coldest point AN5 154 at −5 °C to −3 °C; curve T ≈ 55.74 − 0.3681 × AN5 (0.53 °C RMS), separate lines for warming and cooling in section 5.3, extrapolated AN5 ≈ 97 at +20 °C (`measurements/2026-12-22/README.md` section 5.2). E153 raw value, not the G817 resistance curve | `curves.g817`, `fridge.*` |
| 3 | Fridge diagnostics | T32b/9 | Level, polarity, raw recording start/stop/fault | none | `fridge.diag_polarity` |
| 3 | Tanks, outside temperature sensor | T32b/16–21 | G120 per level, G126 switching direction, G249 characteristic curve | G120 6.16 / 2.02 / 0.86 / 0.465 kΩ; G126 6.17 kΩ not full, 0.44 kΩ full; G249 1.98 kΩ at 5 °C | `curves.g120_steps_ohm`, `g126_full_below_ohm`, `g249` |
| 4 | Speed | T32b/3 | Pulses per km or frequency | none | `speed.moving_min_edges` |
| 4 | Vehicle signals | T32b/27–30, T6ap/4 | 86s, D+ (O8), 15a; which 58d line is used | none | – |
| 4 | Energy | T32b/22, /25–26, /32 | Status A11 (O5), shunt N162 value and sign, voltage drop across SH21 | shunt 2 mΩ, unconfirmed | – |
| – | without pin | – | Type plates fridge/compressor/electronics/heater, installation space B1, Victron minimum input current | compressor Secop BD35F | `victron.current_limit_a.min` |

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
| Secop electronics `C`–`T` | Compressor running (request active) | Resistance R1 (speed): expected approximately 0, 277, 692 or 1523 Ω = 2000, 2500, 3000, 3500 rpm | | |
| Secop electronics `C`–`P` | Fridge off | Resistance R2 (battery protection); 0 Ω = cut-out 9.6 V, cut-in 10.9 V | | |
| Secop electronics `D/I` or T32b/9 | Fault present | Flash timing (pulse width, pause, repetition) | | |
| Type plates | Fridge, compressor, electronics | Photos, part numbers, revisions | compressor BD35F and electronics 101N0650 photographed (`measurements/type-plates/`) | fridge, J1029 open |

## 2. Heater, setpoint T2p/1–T2p/2

Measure at the **disconnected, E153-side** T2p connector (E153 switched on, set the level on the original). Record the control direction (does it get warmer at a higher level?). Note the Eberspächer/Webasto setting on the original.

| Level | Source value (forum) | External measurement Pozzi (Q, calculated) | Earlier estimate | Measured Ω | Date |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 | 333 | 344 | – | | |
| 2 | – | – | approximately 439 | | |
| 3 | – | – | approximately 558 | | |
| 4 | – | – | approximately 690 | | |
| 5 | 839 | 1100 | – | | |
| 6 | – | – | approximately 1008 | | |
| 7 | – | – | approximately 1201 | | |
| 8 | – | – | approximately 1424 | | |
| 9 | – | – | approximately 1685 | | |
| 10 | 1993 | 2150 | – | | |

Source of the values 1, 5, 10: Tristan, Pekaway forum, section "Eberspächer", https://forum.pekaway.de/t/webasto-und-der-w-bus-erklart-und-viele-gerate-implementieren/1897 – no evidence for this vehicle. The estimates are not substantiated and are not used.
External measurement Pozzi: other vehicle; voltages measured on the original E153 (0.7 V, 1.7 V, 2.5 V) and resistances calculated with the source model (the heater control unit feeds approximately 4.9 V through approximately 2.06 kΩ). Level 5 contradicts the forum value. See `reference/External_Measurements_Pozzi_2026-12.md`. In addition to the resistance, measure the open-circuit voltage at T2p (E153 disconnected) and the voltage with the original E153 connected, to check the source model.

| Further heater measurement | To be recorded | Value |
| --- | --- | --- |
| T6ap/2 and T6ap/3: which one is S+, which one the operating indicator | Level at off, start, heating, after-run. External measurement (Q): T6ap/3 = S+, T6ap/2 = operating indication | |
| Current on S+ (T6ap/3) | Current at 12 V with S+ switched on and the heater control unit powered. External measurement: 4.4 kΩ with the heater disconnected, 7 mA to 8 mA powered; repeat measurement announced | |
| Operating indicator time profile | Start until "on", after-run until "off" | |
| Installed heater type | Type plate Airtronic/Webasto | |

## 3. Roof, vehicle, tanks, network (from HARDWARE.md chapter 7)

| Measuring point | To be recorded | Value |
| --- | --- | --- |
| T32b/11, /12 | Level and polarity when opening/closing on the original | |
| T32b/14, /15 | Truth table in all four roof states (closed, opening, open, closing). External statement (Q): diagnostic menu shows 255 at idle, approximately 106 to 108 at the end position, 0 with ignition off | |
| Pump after-run | Time from end of command until the pump stops | |
| T32b/3 | Speed signal: amplitude, pulses per km or frequency at a known speed | |
| T32b/28, /29, /30 | 86s, D+ (engine off/on), ignition 15a | |
| T32b/27, T6ap/4 | 58d waveform (PWM?) | |
| G120 | Resistance per level (empty, 1/3, 2/3, full). External measurement (Q): 6.16 / 2.02 / 0.86 / 0.465 kΩ | |
| G126 | Resistance empty/full. External measurement (Q): approximately 6.17 kΩ not full, approximately 0.44 kΩ full | |
| G249 | Characteristic curve (at least 3 points). External measurement (Q): 1.98 kΩ at 5 °C | |
| AI8 / T32b/32 | Battery voltage, voltage drop across SH21 | |
| Cerbo | MQTT via its access point (O10) | |
