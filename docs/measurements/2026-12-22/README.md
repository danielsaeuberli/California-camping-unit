# Measurement record 22 December 2026: diagnostic menu of the original E153

Evidence class M (measured on our vehicle). Raw values only. The assignment of the menu fields to pins
and functions is not known; every interpretation in section 4 is a hypothesis (H).

## 1. Header

| Item | Value |
| --- | --- |
| Date | 22 December 2026, time not recorded |
| Vehicle | VW T6 California, VIN …7HZJ…, MY 2018, first registration 20 November 2018 |
| Control panel E153 | part number 7E7 906 453 C, software 10.03 (shown in the menu, photos 07 and 08) |
| Measuring instrument | none; values read from the display of the original E153 and photographed |
| Method | hidden diagnostic menu, "Hardware List" page |
| Original E153 connected | yes |
| Engine | photos 01 to 06: running, therefore terminal 15 on (statement Daniel). Photo 09: engine off, ignition on (statement Daniel) |
| Ambient temperature | not recorded |
| Roof | state not recorded. Daniel reports that one roof sensor is defective; which sensor is not recorded |
| Fridge | state not recorded |
| Mains connection | not recorded |

## 2. Fields shown

The "Hardware List" page on our E153 shows more fields than reported by M. Pozzi (AN0 to AN5):
AN0 to AN9, Ub, I, PortF, PortH, Shft1, Shft2. Ub is shown with two decimals, I with one or two decimals
and a unit character that is hard to read, PortF, PortH, Shft1 and Shft2 as two hexadecimal digits.

## 3. Readings

Photos 01 to 05: heater on, level 2 (statement Daniel). Photo 06: heater switched off, possibly in
after-run (statement Daniel). Photo 09: engine off, ignition on; heater state not recorded. Photo 11: fridge on level 3, heater off (heater key lit red, fridge symbol lit orange), engine state not recorded. The fridge was switched on just before the photo (statement Daniel); whether the compressor was running is not recorded. The
order of photos 01 to 05 relative to the switching of the heater and to starting the engine is not recorded. Values marked "?" are hard to read on the photo.

| Field | 01 | 02 | 03 | 04 | 05 | 06 | 09 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Heater | on, level 2 | on, level 2 | on, level 2 | on, level 2 | on, level 2 | off, after-run? | not recorded | off; fridge level 3 |
| AN0 | 212 | 213 | 213 | 212 | 212 | 212 | 212 | 211 |
| AN1 | 126? | 126 | 126 | 126 | 126 | 126 | 126 | 126 |
| AN2 | 170 | 171 | 170 | 170 | 170 | 171 | 171 | 169 |
| AN3 | 213 | 212 | 212 | 213 | 213 | 212 | 213 | 213? |
| AN4 | 214 | 214 | 214 | 214 | 213 | 214 | 214 | 213? |
| AN5 | 186 | 186 | 186 | 186 | 186 | 186 | 186 | 185 |
| AN6 | 105 | 105 | 105 | 105 | 105 | 105 | 105 | 104? |
| AN7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| AN8 | 255 | 255 | 255 | 255 | 255 | 255 | 255 | 255 |
| AN9 | 255 | 255 | 255 | 255 | 255 | 255 | 255 | 255 |
| Ub | 13.40 | 13.40 | 13.40 | 13.40 | 13.40 | 13.40 | 13.40 | 13.30 |
| I | 0.28? | 0.2A? | 0.2A? | 0.2A? | 0.2A? | 0.2A? | -0.2A? | -0.2A? |
| PortF | 52 | 42 | 42 | 42 | 42 | 42 | 52 | 42 |
| PortH | 33? | 22 | 22 | 22 | 22 | 22 | 33 | 33? |
| Shft1 | 8D | 8D | 8D | 8D | 8D | 8D | 8D | 8D |
| Shft2 | FF | FF | FF | FF | FF | FD | ED | ED |

### Fault memory

The diagnostic menu also has a page "DIAGNOSTIC CODES" (photo 10). It shows the entry `1000` and the
instruction "ERASE: PRESS ESC 5S". The fault memory was not erased. The back key did not erase it when pressed (duration not recorded). Forum: erase by pressing the centre of the rotary knob, or hold the back key and press the rotary knob for 5 s; then switch the panel off with the I/O key, wait 30 s, switch on. Not checked. Engine and ignition state for this
photo not recorded.

## 4. Observations and hypotheses

| Observation | Hypothesis (H) | Check |
| --- | --- | --- |
| Shft2 changes from FF to FD (bit 1) when the heater is switched off; nothing else changes | Shft1/Shft2 are the output shift registers of the E153; Shft2 bit 1 is the heater S+ output or follows it | switch the heater on and off several times; back-probe T6ap/3 at the same time |
| PortF changes from 52 to 42 (bit 4) and PortH possibly from 33 to 22 between photo 01 and photo 02 | input change; cause unknown, because the action between the photos is not recorded | repeat with one action per photo |
| Ub = 13.40 with the engine running | Ub is the supply voltage at T6ap/1 in volts | compare with a multimeter at T6ap/1 |
| Photo 09 (engine off): I = -0.2 with a minus sign; photos 02 to 06 (engine running): 0.2 without sign | I is the current through the shunt N162 (discharge negative) | compare with the Victron battery monitor at the same time |
| Photo 09 (engine off): PortF 52, PortH 33; photos 02 to 06 (engine running): PortF 42, PortH 22. Photo 01 shows the same port values as photo 09 | PortF bit 4 and PortH bits 0 and 4 are vehicle inputs that depend on the engine running (D+ or 86s/15a); photo 01 may have been taken before the engine was started | start and stop the engine with nothing else changed |
| Shft2: FF heater on, FD heater off, ED engine off (bit 4 also clear) | bit 4 of Shft2 is an output that the E153 switches with the engine running (for example the charging release) | same as above |
| Fault memory shows `1000` | roof fault: the first digit 1 is the roof group in the code table of the VW California Club thread "Control Panel Diagnostics" (WelshGas, 29 October 2019). Code 1000 itself is not in that table (listed: 1001, 1010, 1100, 1101, 1110, 1111). A separate thread "Roof code 1000" reports the code with a roof that refuses to operate; meaning not confirmed there. Consistent with the defective roof sensor | read again after the roof sensor is repaired, before erasing; ask M. Pozzi which code his E153 shows |
| Photo 11 (fridge level 3): PortF 42 although the engine is off (photo 09: 52) | PortF bit 4 clears when the fridge is switched on (one event). It is then an input that follows the fridge (demand, relay K4 or compressor feedback), not the engine. Photos 02 to 06 would then have been taken with the fridge on; not recorded. The earlier hypothesis "PortF bit 4 depends on the engine" is withdrawn | switch the fridge on and off with the engine off, nothing else changed |
| Photo 11: Shft1 and Shft2 unchanged against photo 09 | the fridge demand output T32b/10 is not in Shft1/Shft2, or it is a separate output not shown on this page | same as above |
| Ub 13.40 (photo 09) to 13.30 (photo 11) with the engine off | battery voltage decaying after the engine stopped | read Ub again after 30 min |
| Ub = 13.40 also with the engine off | surface charge directly after stopping the engine, or charging from mains; mains connection not recorded | read Ub again after 30 min |
| AN8 = AN9 = 255 | matches the idle value 255 reported by M. Pozzi for the roof feedback; on our vehicle one roof sensor is defective, so the value cannot be assigned to a roof state | repeat after repair, in all four roof states |
| AN6 = 105 | close to the end-position value 106 to 108 reported by M. Pozzi; function unknown | record AN6 while the roof moves |
| AN0 to AN5 stable within ±1 count | tank and temperature inputs (assignment unknown) | change one sensor state at a time (fill or drain a tank, heat the fridge sensor) |

None of these values is transferred to the profile.

## 5. Photos

| File | Content |
| --- | --- |
| `01_menu_heater_on_a.jpg` to `05_menu_heater_on_e.jpg` | "Hardware List", heater on, level 2 |
| `06_menu_heater_off.jpg` | "Hardware List", heater off, possibly after-run |
| `07_part_number.jpg` | part number 7E7 906 453 C |
| `08_software_version.jpg` | software 10.03 |
| `09_menu_engine_off_ignition_on.jpg` | "Hardware List", engine off, ignition on |
| `10_diagnostic_codes.jpg` | "DIAGNOSTIC CODES", entry 1000 |
| `11_menu_fridge_level3.jpg` | "Hardware List", fridge level 3, heater off |

Metadata was removed from the photos before they were added to the repository.
