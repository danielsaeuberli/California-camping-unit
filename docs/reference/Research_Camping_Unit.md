# Research Camping Unit: online sources

As of 27 October 2026 | Vehicle: VW T6 California 2.0 TDI 4Motion, model year 2018 | Supplements *E153_Pin_Check_Nr133.md*

Forum posts are empirical values from users, not manufacturer specifications. They are marked accordingly.

## 1. Pin assignment E153: independently confirmed

In the VW California Club, a user (vbk1975) posted an assignment from the T6 wiring diagrams in 2021. It matches our comparison of Nr. 133 pin for pin: T6ap 1–6, T32b 3, 7–12, 14–22, 25–32 and T2p 1–2. This makes two readings of the same VW source consistent. This does not replace a measurement on the vehicle.

The same thread shows: a replacement of E153 was considered there (Bluetooth, own MCU), but not completed. A Raspberry Pi was judged there to draw too much power.

## 2. What E153 itself monitors (fault codes)

The hidden diagnostic codes show which connections E153 treats as inputs and outputs:

| Code | Meaning | Conclusion for the pin assignment |
| --- | --- | --- |
| 1100 / 1110 | Short circuit roof output "open" / "close" | Pins 11/12 are outputs of E153 with current monitoring |
| 1101 / 1111 | Fuse roof output | same |
| 2100 / 2101 | Short circuit / fuse heater output on/off | S+ (T6ap/3) is a monitored output |
| 2001 | Open circuit heater input 30 | Terminal 30 via T6ap/1 is checked |
| 3100 / 3101 | Short circuit / open circuit fridge output | Pin 10 is a monitored output |
| 3001 | Input fault fridge J698 | Pin 9 (terminal D) is read as a fault signal |
| 3010 / 3011 | Short circuit / open circuit fridge sensor | G817 at pins 7/8 is checked for open and short circuit |
| 4000/4001, 5000/5001 | Short circuit to ground / positive, water level sender | Tank senders are resistive senders with plausibility check |
| 6000 / 6001 | same, outside temperature | G249 likewise |
| 7001 | Open circuit input D+ | E153 reads a D+ signal (engine running). Hypothesis: this is pin 29 from J519. Check on the vehicle. |

For the replacement this means: E153 presumably supplies the outputs 10, 11, 12 and T6ap/3 itself as semiconductor outputs with current measurement. A relay contact replaces this as long as level and current match. Polarity (switches to positive or to ground) must still be measured.

## 3. Roof (J768)

- Forum: E153 is only the user interface. J768 controls the pump and reads four sensors on the hydraulic cylinders.
- The four wires E153–J768 are interpreted there as two requests (open/close) and two feedback signals. A serial bus was suspected but is not proven. The fault codes 1100–1111 rather indicate simple switched outputs.
- Sensors: presumably two-wire Hall switches (type HAL566 or similar), approximately 3 mA or 14 mA depending on cylinder position. Assumption of one user based on measurements.
- Known failure patterns: roof does not move, or pump continues to run after lowering when J768 does not detect the end position.

## 4. Parking heater (J604, Eberspächer Airtronic)

Assignment of connector T10ba at J604 according to two threads in the TX-Board. The colours match Nr. 133/6:

| T10ba | Colour | Function (forum) | Comes from E153 |
| --- | --- | --- | --- |
| 9 | ge | S+ switch-on signal | T6ap/3 |
| 2 | rs | to roof control panel, function unresolved | T6ap/2 |
| 7 | gr/rt | to roof control panel, function unresolved | T2p/1 |
| 10 | br/sw | to roof control panel, function unresolved | T2p/2 |
| 3 | bl/ws | Diagnostics | – |
| 4 | rt | +12 V from second battery (25 A) | – |
| 8 | br | Ground | – |
| 5 / 6 | br / gn/br | Metering pump | – |

- **This confirms T6ap/3 = S+.** T6ap/2 remains the feedback (operating indicator). T2p/1 and /2 are the setpoint sender.
- Eberspächer: setpoint adjustable between **+10 °C and +30 °C**. After switching off, the blower runs on for approximately **4 minutes**, the glow plug for approximately 40 s for burn-off. The supply must not be disconnected during this time.
- **Resistance values of the setpoint sender cannot be found online.** The 1750–2179 Ω from the workbook remain unconfirmed. Measure.

## 5. Fridge (J698) and control unit J1029

- According to the forum, the California fridge contains a Danfoss/Secop **BD35F** (replaces Frigomatic 1E50960). Check the type plate.
- Speed resistor R1 according to the Secop datasheet (electronics 101N0242/0510/0680; other values for AEO variants). The Secop operating instructions of July 2016 (DES.S.100.F2.02) list the same table for 101N0650, the electronics installed in our vehicle (`../measurements/type-plates/README.md`):

| R1 | Speed |
| --- | --- |
| 0 Ω | 2000 rpm |
| 277 Ω | 2500 rpm |
| 692 Ω | 3000 rpm |
| 1523 Ω | 3500 rpm |

- LED fault codes at terminal D according to Secop: 1 battery protection, 2 too many start attempts / fan overcurrent, 3 motor start (blocked), 4 minimum speed not maintained, 5 electronics overtemperature, 6 thermostat fault. The hypothesis in the workbook (1–5 flash pulses, frame of 4 s) is consistent with this. Add code 6.
- J1029 (7H7 068 455 E) sits between E153 pin 10 and the terminals C/P/T of the fridge. It presumably contains the speed resistor. With J1029 in place, a relay on pin 10 is sufficient.

## 6. Water tanks

- Fresh water G120: float with 3 reed contacts and resistor network, therefore **4 levels** (empty, 1, 2, 3). Spare part 7E7 068 257 B (stainless steel tube; old plastic tubes crack and falsify the resistance).
- Waste water G126: according to users, effectively only **empty / full**.
- Resistance values per level are not documented online. Measure.

## What must still be measured after this

1. Resistance across T2p on the original panel at minimum and maximum (+10 / +30 °C)
2. Level and polarity at pins 10, 11, 12 and T6ap/3 during operation
3. Signal at pin 29 with the engine running (D+ hypothesis)
4. Resistance of G120 per level, G126 empty/full, characteristic curve of G817 and G249
5. Type plate of compressor and electronics in the fridge

## Sources

- VW California Club, "Redesigning control panel": https://mail.vwcaliforniaclub.com/goto/post?id=517624
- VW California Club, "Control Panel Diagnostics": https://mail.vwcaliforniaclub.com/threads/control-panel-diagnostics.32662/latest
- VW California Club, "Error Codes for the VW Cali": https://vwcaliforniaclub.com/goto/post?id=230437
- VW California Club, "Roof code 1000": https://mail.vwcaliforniaclub.com/goto/post?id=557757. Code 1000 is not in the code table of "Control Panel Diagnostics" (group 1 = roof); the thread reports it with a roof that refuses to operate, cause not confirmed
- VW California Club, "Fresh water level sensor for T5": https://mail.vwcaliforniaclub.com/goto/post?id=571273
- VW California Club, "Water Sensors": https://mail.vwcaliforniaclub.com/goto/post?id=204454
- TX-Board, T10ba assignment Airtronic: https://tx-board.de/threads/hilfe-bei-kabelbelegung-von-t10ba-stecker-von-eberspaecher-airtronic-m-d3-plus-mit-easystart-timer.116767/
- TX-Board, pin assignment Airtronic M D3 Plus: https://tx-board.de/threads/schaltplan-kabelbelegung-pinbelegung-kabelbaum-eberspaecher-airtronic-m-d3-plus.55226/
- Eberspächer Airtronic technical description: https://eberspacherdirect.com/wp-content/uploads/2020/09/Eberspacher-Airtronic-D2-Manual-Technical-Description.pdf
- Secop BD35F datasheet: https://selector.secop.com/fileadmin/user_upload/SEPS/datasheets/en/bd35f_101z0204_r134a_12-24vdc_01-2024_desd100p722.pdf
- minitools, repair of control panel T5/T6 California: https://www.minitools.com/volkswagen-t5-t6-california-camper-control-panel-repair/

## Addendum 30 October 2026: search for the missing measured values

Searched in VW SSP, forums (VW California Club, TX-Board, T6-Forum, YBW) and GitHub.

### Found

| Topic | Result | Source | Reliability |
| --- | --- | --- | --- |
| Roof enable | E153 requires **ignition on and vehicle stationary** ("Ignition on? Vehicle Stationary?"). Standstill comes via the speed signal J285 (T32b/3). Software must replicate this. | VW California Club, "Electric Roof fault code" | Forum, plausible with Nr. 133 |
| Roof sensors G491–G494 | GMR/Hall sensors with 12 V supply from J768, approximately 3 mA with and 13 mA without magnetic field. Connected only to J768, not to E153. | VW California Club, "roof end-switches" | Forum, measured |
| Roof logic | J768 reports the state "open/closed" to E153; lowering only with button held and interlock check (bed down, blind open, window open). | VW SSP 329 (T5 California) | VW training document, T5 |
| Heater | E153 offers **10 temperature levels** (air auxiliary heater without time limit). Indicates 10 setpoint resistors, not 16. | VW SSP 329 | VW, T5; measure for T6 |
| Fridge sensor G817 | NTC, according to a user "just over 500 Ω" measured at the connector (temperature not stated). Spare part Dometic 296.9711.01. | VW California Club, "Cool box does not stop cooling" | Forum, more likely T5; measure for T6 |
| Water tanks | G120: 3 switching levels, display 3/3, 2/3, 1/3, empty. G126: only full/empty. | VW SSP 329 | VW |
| Diagnostics on the original | The hidden workshop menu of E153 (hold Escape > 1 s and press the rotary knob) shows faults and, according to the forum, input values in raw format. | SSP 329, VW California Club | use before E153 is removed |

### Not found (remains a measurement)

* Resistance T2p (heater setpoint): The Espar/Eberspächer manuals that probably contain it could not be retrieved (Bergstrom "Airtronic D2/D4 Installation, Troubleshooting & Parts Manual", DKSI "Espar D2-D4 Manual"). Download locally and put them in the T6 folder.
* Level and polarity at T32b/10, /11, /12, T6ap/3
* Truth table T32b/14, /15
* T32b/29 (D+ hypothesis)
* Resistances G120 per level, G126 full/empty
* Characteristic curve G249 (no part number or table found)
* Characteristic curve G817 over temperature
* GitHub: Only one project for the T7 (ckeller42/open-california, BLE). Nothing public for T5/T6 E153.

### Measurement proposal with the original E153

1. Open the workshop menu, record raw values of fridge, outside temperature and tanks at known states (tank empty/full, fridge cold/warm). At the same time, measure the resistance at the disconnected sender. This produces the characteristic curve without laboratory work.
2. Heater: step through all 10 levels on the panel, measure the resistance at T2p per level (E153 side, T2p disconnected).
3. Roof: record T32b/11, /12, /14, /15 with a multimeter or logic analyser (via divider) during opening, closing and in the end positions.

### Additional sources

- VW SSP 329 California 2004: https://www.poptop.nl/wp-content/uploads/2016/02/ssp_329-T5-english.pdf
- VW California Club, "Cool box does not stop cooling": https://mail.vwcaliforniaclub.com/goto/post?id=156757
- VW California Club, "Electric Roof fault code": https://vwcaliforniaclub.com/goto/post?id=427684
- VW California Club, "roof end-switches": https://mail.vwcaliforniaclub.com/threads/roof-end-switches.33358
- GitHub open-california (T7): https://github.com/ckeller42/open-california
- Bergstrom Airtronic D2/D4 Manual: https://bergstrominc.com/us/wp-content/uploads/2025/04/Airtronic_D2-D4_Manual-1.pdf
- DKSI Espar D2/D4 Manual: https://dksi.com/wp-content/uploads/2020/03/Espar-D2-D4-Manual.pdf
