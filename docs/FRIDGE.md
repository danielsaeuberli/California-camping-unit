# Fridge – evidence, status and open points

Status 22 December 2026 (addendum: external measurements M. Pozzi, edition check P1.1). Originally 1 November 2026. Basis: handover "Fridge and heater setpoint" (Daniel, 1 November 2026), existing material in the repository (`docs/E153_Pin_Check_Nr133.md`, `docs/reference/Research_*.md`, `docs/HARDWARE.md`, `docs/SOFTWARE_SPEC.md`). No new check on the vehicle, no new check of the original documents.

**Evidence classes:** **Q** = source (wiring diagram, datasheet, forum; with reference) · **M** = measured on the vehicle · **H** = hypothesis/design assumption · **U** = unknown.
For the fridge there is to date **not a single M value**. The external measurements of M. Pozzi (`reference/External_Measurements_Pozzi_2026-12.md`) come from another vehicle and count as Q.

## 1. Connections and components

| Connection / component | Statement | Class | Reference, date | Open |
| --- | --- | --- | --- | --- |
| T32b/7, T32b/8 | G817 fridge temperature sensor (/7 ws/br → G817 pin 2, /8 gn/br → G817 pin 1) | Q | Wiring diagram Nr. 133, sheet 9 (`E153_Pin_Check_Nr133.md`, rows 07/08), transcript of 30 October 2026 | Sensor type, characteristic curve, resistance per temperature |
| G817 resistance | "just over 500 Ω at the connector", temperature not stated | H (forum statement, no own measurement) | VW California Club, quoted in `reference/Research_Camping_Unit.md` | unusable as a characteristic curve; do not use |
| G817 type | NTC 10 kΩ; one point 20.7 kΩ at 9 °C, from which B ≈ 3950 | Q (external measurement, one vehicle, one point) | `reference/External_Measurements_Pozzi_2026-12.md`, December 2026 | characteristic curve with at least 3 points on our own sensor; not into the profile |
| G817 spare part | Dometic 296.9711.01 | H | ditto | find the datasheet of this part; similar sensors do not count as evidence |
| T32b/9 | Diagnostic line, terminal D of the fridge electronics (J698) | Q | Nr. 133/9 (`E153_Pin_Check_Nr133.md`, row 09) | Level, output type, reference potential, load capacity, coding |
| T32b/9 "active low" | Diagnostic pulses pull to ground | H | Working hypothesis from Secop standard | measure on the vehicle |
| T32b/9 codes | Codes of the installed electronics 101N0650 ("Actual error", also shown on `D/I`): 1 voltage, 2 fan, 3 motor, 4 speed, 5 thermal, 6 NTC sensor, 7 communication. Pulse timing (approximately 250 ms, approximately 4 s pause) only from the generic statement | Q (codes), H (timing) | Secop operating instructions July 2016 (`measurements/type-plates/README.md` section 3); timing from `reference/Research_VW_Wiring_Diagrams_2026-10-30.md` | code 6 refers to an NTC on `C`–`T` of the Secop electronics, not to G817 at the E153; record the timing on the vehicle |
| T32b/10 | Cooling request to J1029 (part number 7H7 068 455 E), terminal K4; a resistor bridges it to the minus line of J698 | Q | Nr. 133/9 (`E153_Pin_Check_Nr133.md`, row 10) | Polarity, voltage, current, idle state. Value of the bridging resistor not noted in the transcription; presumably a pull-down of the request line (H), not the speed resistor |
| Compressor speed | fixed by a resistor R1 in series with the switching contact between `C` and `T` of the Secop electronics, presumably inside J1029; the E153 only switches the request on and off | H | Secop operating instructions (R1 table, valid for 101N0650); J1029 between T32b/10 and `C`/`T`; no value found in the repository, the transcription of Nr. 133 or online (22 December 2026) | measure `C`–`T` with the compressor running; expected approximately 0, 277, 692 or 1523 Ω (2000 to 3500 rpm). Relevant for the energy budget, not for the firmware logic |
| T32b/10 "+12 V" | E153 switches +12 V | **H** (design assumption) | earlier HARDWARE tables | do **not** activate a 12 V driver for this reason alone |
| T32b/10 high side and load | The control panel applies +12 V. Load: coil of the K4 relay in J1029, 74 Ω to ground, approximately 160 mA when driven. +12 V applied directly starts the compressor | Q (external measurement, one vehicle) | `reference/External_Measurements_Pozzi_2026-12.md`, 22 December 2026 (corrects 42.7 kΩ from 14 December 2026) | supports the assumption above; `drive` stays `TODO_MEASURE` until our own measurement. Inductive load: freewheeling path needed |
| E153 output pin 10 | monitored output (fault codes 3100/3101 short circuit/open circuit) | Q | `reference/Research_Camping_Unit.md`, fault code table | whether J1029 accepts a relay contact without a fault message: open |
| E153 thermostat | evaluates G817 (fault codes 3010/3011 sensor short/open) and switches the request | Q (function), U (values) | ditto | Setpoint range, hysteresis, switching times |
| Compressor / electronics | Compressor Secop BD35F 12/24 V DC; electronics Secop 101N0650 (terminals −, +, +, F, D/I, C, P, T) | M (type plate photo, own vehicle) | `measurements/type-plates/README.md`; earlier forum and external measurement Pozzi | manufacturer data recorded in `measurements/type-plates/README.md` section 3 (Q); R1, R2 and the D/I flash timing on this vehicle still to be measured |
| Contact C–T as request | from the possible Secop electronics architecture | H | Secop datasheet (general) | check only on the identified electronics type; do **not** equate with T32b/10 |
| J698 / J1029 / J472 | Designations from the diagram and earlier notes | Q (J698, J1029 in diagram Nr. 133), U (J472) | J472 does not occur in the repository | resolve against the diagram and the type plate of the installed variant; do not treat as interchangeable |
| Compressor supply | separate, not via the Camping Unit | H | earlier notes | confirm supply path and fusing against the diagram |
| Temperature selection via resistor ladder | as for the heater | U | not found | – |
| Thermostat without setpoint line | The E153 is the thermostat; levels 1 to 7 are switching thresholds; only the request goes to the fridge | Q (external measurement, one vehicle) | `reference/External_Measurements_Pozzi_2026-12.md` | thresholds per level |

## 2. What the software does with this (status v2)

- **Profile** (`profiles/t6-california-a8l-2018.json`): `curves.g817`, `analog.fridge_temp.pullup_ohm`, target range and hysteresis (`fridge.target_*`, `on_above_c`, `off_below_c`), `fridge.diag_polarity` and the output type `outputs.fridge.drive` are `TODO_MEASURE`. `fridge.diag_decoder` is `none`. No standard NTC curve, no beta value.
- **Separate parts** (`firmware/components`): temperature acquisition (raw voltage AI1, ohms, temperature with quality and timestamp), thermostat (`fridge_step`), cooling request as output (`control.c`, only with confirmed output type and release), diagnostics (raw recording of level changes at all times; decoder only with a selected profile).
- **States:** "Thermostat not calibrated", "Sensor fault", "Compressor protection: pause/minimum run", "Temperature reached", "Cooling requested". Request (thermostat) and driven output K3 are kept separate; the **compressor status is always "unknown"**, because there is no feedback.
- **Without characteristic curve:** no temperature, only the raw voltage. Stale or missing values are never shown as current temperature.
- **Sensor fault, data loss:** the thermostat no longer requests cooling (after the S6 minimum run time has elapsed), message "Fridge sensor has no valid reading".
- **Restart:** request off, then the S6 minimum pause applies. The user's choice "fridge on" is not stored yet (settings in LittleFS, later milestone).
- **Commands:** only via the internal queue with an increasing sequence number; there are no MQTT commands in v2. Victron is only read (SPEC 5).
- **Simulation:** `profiles/sim/sim-overrides.json` sets invented values marked as simulation (characteristic curve, hysteresis 1.5/1.0 °C, target range 1–10 °C, output type, decoder `secop_hypothesis`). The user interface then shows the note "Simulation". These values are not vehicle data.
- **S6** (minimum run time 2 min, minimum pause 3 min) is a SPEC requirement for compressor protection, not a measurement; compare it with the datasheet of the identified electronics.

## 3. TODO (handover P0–P4)

| No. | Task | Status |
| --- | --- | --- |
| P0.1 | Search existing material for G817, T32b, J698, J1029, J472, BD35F, fridge | done (table 1) |
| P0.2 | Mark every electrical statement with Q/M/H/U | done for the fridge (table 1); HARDWARE.md 4 refers to this document |
| P0.3 | Remove +12 V drive, G817 curves, diagnostic codes from the active configuration | done: `drive`, curve, polarity `TODO_MEASURE`, decoder `none` |
| P0.4 | List missing documents | done (section 4) |
| P1.1 | Check the matching VW wiring diagram, trace T32b/7–10 to the destination | done 14 December 2026: diagram K0058981600 "Grundausstattung ab Juni 2015" (base equipment from June 2015), Nr. 133 "Campingausrüstung (A8L),(A8R) ab Juni 2017" (camping equipment from June 2017), PDF pages 1036–1046, issue 12.2019. It applies to vehicles from June 2017 until the successor "Grundausstattung ab Mai 2019" (N0058981700), and therefore to our MY 2018 (VIN …7HZJ…, first registration 20 November 2018). The transcript matches the sheet numbers and components |
| P1.2 | Type plates of fridge, compressor, electronics | compressor and electronics done (`measurements/type-plates/`); fridge and J1029 open |
| P1.3 | Manufacturer documents of the identified electronics, compare C/T/D | open, depends on P1.2. Candidate (H): Secop BD35F, datasheet link in `reference/Research_Camping_Unit.md` |
| P1.4 | G817 characteristic curve from original/manufacturer data | open; spare part number Dometic 296.9711.01 as a starting point for the search |
| P1.5 | Define the output stage (relay, potential-free contact, open drain …) | open, only after P1.1–P1.3 and measurement of T32b/10 |
| P2 | Measurement sheet | done: `docs/MEASUREMENTS.md`, section Fridge |
| P3.1–P3.11 | Software with explicit interfaces | done in v2 (section 2), tests `tests/unit/test_fridge.c`, `tests/safety/test_s6_fridge_min_times.c`, user interface fridge page |
| P4.1 | Checks: thresholds, data loss, sensor fault, restart | done with synthetic data (`make test`) |
| P4.2 | Unconfirmed profiles do not drive outputs; request ≠ actual status | done (`test_fridge.c`) |
| P4.3 | Check with raw recordings from the vehicle | open, as soon as measurements are available |

## 4. Missing documents

- Type plate of the fridge itself and of J1029 (compressor BD35F and electronics 101N0650: done, `measurements/type-plates/`).
- Datasheet of the installed electronics 101N0650: found (Secop operating instructions July 2016, link in `measurements/type-plates/README.md`); flash timing on `D/I` not contained.
- Datasheet or spare part data for G817 (characteristic curve), for example for Dometic 296.9711.01.
- Documents for J1029 (7H7 068 455 E): input circuit K4, monitoring.
- Mentioned in earlier conversations, not present in the repository: `Camping_Unit_modulare_Stueckliste.xlsx`, `Cali_Pinmatrix_und_Messplan_v1.md`, `Camping_Unit_Cali_Gesamtplanung_v1.md`. The VW wiring diagrams (`K0058981600-…`, `N0058981700-…`) are with Daniel; as licensed erWin documents they are not stored in the repository.
