# External measurements M. Pozzi (December 2026)

Source: emails from Matteo Pozzi to Daniel, 14 December 2026 and 22 December 2026. Measured on one
VW California Coast, year 2019, with a **manually operated roof**. Published with his consent and his
name; his own classification: "single vehicle, not confirmed".
Only vehicle measurements and statements about the vehicle are recorded here. Details of his own
hardware and firmware are intentionally not included.

**Classification:** all values come from **one other vehicle** and have **not been checked by us**.
Evidence class **Q** (source with reference), not **M**. They narrow down open points but do not replace
a measurement on our vehicle. **No value is transferred to the profile
`profiles/t6-california-a8l-2018.json`**; `TODO_MEASURE` stays.

**Wiring diagram edition:** a California built in 2019 can fall under "Grundausstattung ab Juni 2015"
(K0058981600) or under the successor "Grundausstattung ab Mai 2019" (N0058981700). The production
date of his vehicle is not known. Differences between the two editions are not checked.

**Method:** back-probing with thin needle probes from the wire side of the connectors, with the
original E153 plugged in and running. Comparison with the hidden diagnostic menu of the original E153
(section 6).

## 1. Connector designations

Matteo uses the names A1, A2 and A3. He confirmed the assignment on 22 December 2026:

| Matteo | VW (Nr. 133) |
| --- | --- |
| A1 | T6ap |
| A2 | T32b |
| A3 | T2p |

## 2. Heater (J604)

| Point | His statement | Our check |
| --- | --- | --- |
| S+ (T6ap/3, ws/ge) | +12 V from the control panel. 4.4 kΩ measured as resistance with the heater disconnected. 7 mA to 8 mA measured with the heater control unit powered | The two values do not belong to the same state. The input is probably not a plain resistor. He will measure the current again with S+ switched on |
| Operating indication (T6ap/2, ge/gr) | approximately +12 V while the heater is running; rises approximately 15 s after S+ | – |
| Setpoint line (T2p/1–T2p/2) | The heater control unit feeds approximately 4.9 V through approximately 2.06 kΩ | Source model; gives R = 2.06 kΩ · U / (4.9 V − U) |
| Voltage with the original E153 | 0.7 V (level 1), 1.7 V (level 5), 2.5 V (level 10) | measured as voltage, not as resistance |
| Resistance per level | approximately 344 Ω / 1100 Ω / 2150 Ω for level 1 / 5 / 10, **calculated** from the voltages with the source model. The value 738 Ω for level 4 from his first email is **interpolated, not measured** | Recalculated: 343 Ω / 1094 Ω / 2146 Ω. Level 5 deviates from the forum value 839 Ω (level 1: 333 Ω, level 10: 1993 Ω). Possible causes: different level counting or the source model. Heater part number and software version are requested |
| Short circuit on the setpoint line | the heater switches off | – |
| Further measurements | levels 1 to 10 with the original E153 in one session, announced | open |

## 3. Fridge

| Point | His statement | Our check |
| --- | --- | --- |
| T32b/10 | High side: the control panel applies +12 V | supports the design assumption "+12 V"; does not prove it for our vehicle (O22) |
| Load on T32b/10 | **74 Ω to ground** with the connector plugged in: coil of the K4 relay in J1029. Approximately 160 mA when the control panel drives it. Correction of 22 December 2026: the value 42.7 kΩ from his first email was wrong | 12 V / 74 Ω = 162 mA, consistent. Inductive load: the output stage needs a freewheeling path for the relay coil |
| +12 V applied directly to T32b/10 | the compressor starts | – |
| Thermostat | The control panel is the thermostat. Levels 1 to 7 are switching thresholds. There is no setpoint line to the fridge | matches the model in v2 (`fridge_step`); thresholds per level still missing |
| Compressor | Secop BD35F, through J1029 | second source for the forum statement |
| Secop battery protection | set to 9.6 V / 10.9 V; the low-voltage cut-off is therefore done by the control panel | – |
| G817 | NTC 10 kΩ; one point: 20.7 kΩ at 9 °C, from which B ≈ 3950 | One point only, no characteristic curve. With B = 3950, 9 °C gives 21.2 kΩ (approximately 2 % deviation) |

## 4. Roof

His vehicle has a manually operated roof. No measurements of the command lines.

| Point | His statement | Classification |
| --- | --- | --- |
| T32b/14, T32b/15 | The diagnostic menu shows them as analog values: 255 at idle, approximately 106 to 108 at the end position, 0 with ignition off | Q, raw values of the diagnostic menu, not voltages. How an end position is reached on a vehicle with a manual roof is not stated; question sent |
| T32b/12 = open, T32b/11 = close | level commands, +12 V for the whole movement | **H**: his working assumption, not measured. Our pin check lists T32b/11 as command A and T32b/12 as command B without direction |

## 5. Tanks, sensors, other pins

| Sensor or pin | His values | Remark |
| --- | --- | --- |
| G120 fresh water | 6.16 kΩ / 2.02 kΩ / 0.86 kΩ / 0.465 kΩ (empty to full) | four levels. A T5 forum post gives approximately 6 kΩ / 2 kΩ / 900 Ω / 500 Ω (`Research_Camping_Unit.md` is not updated with it yet) |
| G126 waste water | approximately 6.17 kΩ not full, approximately 0.44 kΩ full; only these two values were ever seen | behaves as a switch, not as a ladder. The T4 wiki gives approximately 6.2 kΩ when **full**, which is the reverse; the T4 is a different generation |
| G249 outside (T32b/16–17) | 1.98 kΩ at 5 °C; R25 ≈ 779 Ω, B ≈ 3870 | one point; recalculated consistent (1981 Ω). A table of raw readings next to the dashboard temperature during a drive is announced |
| N162 shunt | 2 mΩ | marked by himself as unconfirmed |
| T32b/22 | "230 V" | his function label; basis not stated. Our pin check: status of the charger A11, meaning open |
| T32b/29 | J519 | matches our pin check |
| T6ap/1 | +30, supply and voltage measurement | our pin check: 30a via SC54 |

## 6. Measuring aid: diagnostic menu of the original E153

Hold the back key and press the rotary knob for approximately 2 s, then "Diagnose" → "Hardware List".
The menu shows raw values AN0 to AN5. This allows readings from the tank and temperature sensors on
the installed original without disconnecting wires. The assignment of AN0 to AN5 to the pins is open.

## 7. Connector housings

According to Matteo, identical on T5, T5.1 and T6. Not checked by us.

| Connector | VW part number of the housing |
| --- | --- |
| T32b (32-pin) | 1J0 972 977 |
| T6ap (6-pin) | 4B0 971 833 |
| T2p (2-pin) | 8D0 972 623 |

The part numbers of the terminals are not known yet.

## 8. Effect on our open points

| Point | Effect |
| --- | --- |
| O22 output type, fridge | strong indication of a high-side +12 V output driving a relay coil of 74 Ω (approximately 160 mA). Profile stays `TODO_MEASURE` |
| MEASUREMENTS.md 2: assignment T6ap/2, T6ap/3 | on one vehicle: T6ap/3 = S+, T6ap/2 = operating indication |
| O23 heater setpoint | source model 4.9 V / 2.06 kΩ; levels 1, 5 and 10 calculated from voltages; levels 2 to 4 and 6 to 9 missing; level 5 contradicts the forum value |
| O7 characteristics | starting values for G120 and G126; one point each for G817 and G249 |
| O21 fridge | thermostat without setpoint line; compressor Secop BD35F (second source) |
| O6 roof | raw values of the diagnostic menu for T32b/14, T32b/15; no command levels |
| Y-cable / breakout adapter | back-probing is an alternative without an adapter; housing part numbers for building an adapter (section 7) |
