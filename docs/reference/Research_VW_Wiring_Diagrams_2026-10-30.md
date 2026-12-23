# Research VW wiring diagrams and installation drawings (result 30 October 2026)

Source: VW "Stromlaufpläne" (wiring diagrams) Nr. 133/2–10 and "Einbauseite" (installation page) 805/3. The diagrams confirm wiring routes very well, but do not state most voltages, currents and characteristic curves. These values must be measured on our own vehicle (model year 2018). Several values of the previous planning were assumptions and remain provisional.

## Parking heater J604

| Pin | Confirmed |
| --- | --- |
| T2p/1 | rt/ws 0.35 mm² → J604 T10ba/7 |
| T2p/2 | br/ws 0.35 mm² → J604 T10ba/10 |
| T6ap/3 | ws/ge 0.35 mm² → J604 T10ba/9 |
| T6ap/2 | ge/gr 0.35 mm² → J604 T10ba/2 |

Not published: the ten resistance levels at T2p; whether more resistance means warmer or colder; voltage/current at T6ap/3; voltage and behaviour of T6ap/2 during start, heating and run-on. The planned ladder 1750–2179 Ω and the S+ relay to +12 V are therefore not validated. Order the final resistors only after measurement on the original E153.

### Addition 23 December 2026: heater diagram Nr. 62 (temperature sensor G18)

Source: VW wiring diagram K0058981600 "Grundausstattung ab Juni 2015", Nr. 62 "Zusatzluftheizung (7VA), (7VF), (7VG), (7VM), ab Juni 2015", sheets 62/2 to 62/5 (edition 11.2017). Sheets 62/4 and 62/5 show J604 together with E153, so Nr. 62 applies to vehicles with camping equipment. Values only; the diagram itself is licensed and is not stored in the repository.

| Item | Sheet | Content |
| --- | --- | --- |
| G18 "Temperaturfühler" (temperature sensor) | 62/2 | two wires 0.22 mm² bl from J604 directly to G18, without a connector in between; not marked as a variant (no asterisk) |
| T10ba/4 | 62/2 | supply 2.5 mm² rt ← fuse SH11 25 A ← A1 second battery |
| T10ba/8 | 62/2 | ground 2.5 mm² br → ground point 35 under the front passenger seat |
| T10ba/3 | 62/2 | diagnosis 0.35 mm² bl/ws → B444 → diagnostic connector U31, T16/7 |
| T10ba/5, /6 | 62/2 | dosing pump V54 (vehicles without auxiliary water heater) or V386 (with) |
| T2dh, T2de | 62/2 | glow plug Q9 and combustion air blower V6, on J604 directly |

The legend gives no mounting place for G18 (for comparison, G249 is listed as "am Fahrzeugboden", on the vehicle floor). The short direct 0.22 mm² connection without a connector suggests a sensor close to the heater, but where it measures (heater air intake or cabin) is not stated (H). G18 is connected only to J604, not to E153: the E153 cannot read it, and the interior temperature is not available on the E153 lines. Check: find G18 at the heater under the front passenger seat and see whether it sits in the intake air stream.

## Fridge J698/J1029

- T32b/10 ge 0.5 mm² → control input T6bj/3
- T32b/9 ge/rt 0.5 mm² → diagnostic terminal D, T6bj/4
- G817: T32b/8 gn/br, T32b/7 ws/br
- Both variants J698 and J1029 exist; the type plate decides.

Standard Secop BD35F at terminal D: 1–5 flash pulses, approximately 250 ms per pulse, approximately 4 s between groups: 1 battery protection, 2 fan overcurrent, 3 motor start, 4 minimum speed, 5 electronics overtemperature. **Code 6 is not defined for the standard BD35F**; addition of 22 December 2026: for the installed electronics 101N0650 the Secop operating instructions of July 2016 define 6 = NTC sensor failure (an NTC on `C`–`T` of the electronics) and 7 = communication error (`../measurements/type-plates/README.md`); "G817 disconnected = code 6" would be a VW-specific design (J698/J1029 or E153), test.

Open: on/off voltage and current at T32b/10; electrical levels at terminal D (presumably low-side output, not documented for VW); characteristic curve G817; model of compressor and electronics.

## Roof J768

| E153 | Wire | Target |
| --- | --- | --- |
| T32b/12 | ws 0.5 mm² | T6bx/1 → J768 T32d/23 |
| T32b/11 | gn 0.5 mm² | T6bx/2 → J768 T32d/22 |
| T32b/15 | vi/br 0.5 mm² | T6bx/5 → J768 T32d/9 |
| T32b/14 | ge/br 0.5 mm² | T6bx/6 → J768 T32d/10 |

VW states neither which command opens nor the truth table of the feedback signals. "/12 opens, /11 closes" is unconfirmed, as are levels of 4.5/12 V. J768 remains responsible for V118 and G491–G494.

## Vehicle signals

| Pin | Result |
| --- | --- |
| T32b/3 | ws/vi → J285 speed output via B464. Amplitude and pulses/km not stated. |
| T32b/29 | via B478 to J519 T73a/3 and to the coil of the second battery charging relay J713: charging relay / engine running command, not raw D+. Presumably switches to vehicle system voltage when J713 is activated; measure. |
| T32b/28 | B518, "86s": confirmed. Key removed = off, inserted = on; measure. |
| T32b/27 | B341, terminal 58d |
| T6ap/4 | B340, terminal 58d. Both routes shown; the equipment determines which contacts are populated. |
| T32b/30 | 15a via SC34 |
| T6ap/6 | 15a via SC32 |
| T32b/22 | vi 0.5 mm² directly from A11 T6bp/1; polarity undocumented |

58d often carries the dimmed instrument lighting, possibly as PWM: record the waveform.

## Tanks and temperatures

G120 is a multi-contact level sender (discrete levels), G126 effectively binary, G249 and G817 resistive temperature sensors. No reliable resistance values found: measure.

## Power

T32b/32 rt/ge 0.5 mm² via SH21 (5 A). T32b/32 against the battery terminal measures fuse, connector and wire together; measure SH21 alone directly across both fuse terminals. MultiPlus, SmartShunt/BMV and compressor: photograph the type plates; the device list of the Cerbo GX shows the monitor and MultiPlus model.

## SM-H-001

Input circuit with pull-up on the card, reported 15 kΩ: an unused analog input sits near 3.3 V. Record: PCB revision, firmware, open-circuit voltage at each intended analog input.

## Connector position (installation page 805/3, rear of E153)

- T32b: pin 1 top left, 16 top right, 17 bottom left, 32 bottom right
- T6ap: pin 1 top left, 3 top right, 4 bottom left, 6 bottom right
- T2p: vertical, pin 2 above pin 1

No order numbers of the housings: photograph manufacturer markings and coding ribs.

## PR codes and installation space

A8L/A8R select the wiring diagram family "Campingausrüstung" (camping equipment); 9CE/9CI can change lighting and charging branches. Record the PR codes from the data sticker before pins 27–30 are defined. No published dimensions of the cavity behind E153: measure width, height, depth, bending space and brackets.

## Measurement list

1. J604: T2p per display level; T6ap/2 and /3 voltage, current, time profile
2. Fridge: /9 and /10 voltage, current, time profile; G817 characteristic curve; both type plates
3. Roof: /11, /12, /14, /15 simultaneously in all four roof states
4. Vehicle: /3 frequency, /29, /28, both 58d, both 15a
5. Senders: G120, G126, G249
6. Type plates/photos: A11, MultiPlus, Victron monitor, SM-H-001, all three E153 connectors
7. Installation space behind E153

Planning status: output stages for heater, fridge and roof are "measurement pending", not released for construction.
