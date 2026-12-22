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
| Engine | running, therefore terminal 15 on |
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
after-run (statement Daniel). The order of photos 01 to 05 relative to the switching of the heater is
not recorded. Values marked "?" are hard to read on the photo.

| Field | 01 | 02 | 03 | 04 | 05 | 06 |
| --- | --- | --- | --- | --- | --- | --- |
| Heater | on, level 2 | on, level 2 | on, level 2 | on, level 2 | on, level 2 | off, after-run? |
| AN0 | 212 | 213 | 213 | 212 | 212 | 212 |
| AN1 | 126? | 126 | 126 | 126 | 126 | 126 |
| AN2 | 170 | 171 | 170 | 170 | 170 | 171 |
| AN3 | 213 | 212 | 212 | 213 | 213 | 212 |
| AN4 | 214 | 214 | 214 | 214 | 213 | 214 |
| AN5 | 186 | 186 | 186 | 186 | 186 | 186 |
| AN6 | 105 | 105 | 105 | 105 | 105 | 105 |
| AN7 | 0 | 0 | 0 | 0 | 0 | 0 |
| AN8 | 255 | 255 | 255 | 255 | 255 | 255 |
| AN9 | 255 | 255 | 255 | 255 | 255 | 255 |
| Ub | 13.40 | 13.40 | 13.40 | 13.40 | 13.40 | 13.40 |
| I | 0.28? | 0.2A? | 0.2A? | 0.2A? | 0.2A? | 0.2A? |
| PortF | 52 | 42 | 42 | 42 | 42 | 42 |
| PortH | 33? | 22 | 22 | 22 | 22 | 22 |
| Shft1 | 8D | 8D | 8D | 8D | 8D | 8D |
| Shft2 | FF | FF | FF | FF | FF | FD |

## 4. Observations and hypotheses

| Observation | Hypothesis (H) | Check |
| --- | --- | --- |
| Shft2 changes from FF to FD (bit 1) when the heater is switched off; nothing else changes | Shft1/Shft2 are the output shift registers of the E153; Shft2 bit 1 is the heater S+ output or follows it | switch the heater on and off several times; back-probe T6ap/3 at the same time |
| PortF changes from 52 to 42 (bit 4) and PortH possibly from 33 to 22 between photo 01 and photo 02 | input change; cause unknown, because the action between the photos is not recorded | repeat with one action per photo |
| Ub = 13.40 with the engine running | Ub is the supply voltage at T6ap/1 in volts | compare with a multimeter at T6ap/1 |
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

Metadata was removed from the photos before they were added to the repository.
