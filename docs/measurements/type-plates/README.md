# Measurement record: type plates

## 1. Header

| Item | Value |
| --- | --- |
| Vehicle | VW T6 California, model year 2018 (vehicle of Daniel; confirmed by Daniel on 22 December 2026 that the photo shows this vehicle) |
| Date of the photo | not recorded (the photo carries no date in its metadata); sent on 22 December 2026 |
| Method | photograph through the service opening of the fridge |
| Evidence class | M (type plate read from the photo) |

## 2. Fridge compressor and compressor electronics

| Item | Reading | Remark |
| --- | --- | --- |
| Compressor | Secop **BD35F**, 12/24 V DC, "Thermally protected system" | confirms the forum statement and the external report (Pozzi) for this vehicle |
| Compressor electronics | Secop **101N0650**, 12/24 Vdc, approval mark E1 10R-057800 | |
| Terminals printed on the electronics | `−`, `+` (supply); `+`, `F`, `D/I`, `C`, `P`, `T` | `D/I` instead of `D`: function to be taken from the datasheet of 101N0650 |
| Connections seen | a black and a red wire at the connector on the side labelled `C P T`; a yellow and a red wire to a small white connector at the bottom | which wires go to which terminal is not readable on the photo |

## 3. Manufacturer data for the electronics 101N0650 (source, Q)

Source: Secop, "Controllers for BD compressors, Operating instructions (BD P-Housing)", covering
101N0212, 101N0340, 101N0390, 101N0420, 101N0510 and 101N0650 ("Automotive, 12/24 V DC"), July 2016,
DES.S.100.F2.02:
https://www.secop.com/fileadmin/user_upload/technical-literature/operating-instructions/bd_controllers_101n0212-340-390-420-510-650_operating_instructions_07-2016_dess100f202.pdf
(not stored in the repository).

| Terminals | Function according to the source |
| --- | --- |
| `−`, `+` | supply, 12 V or 24 V DC nominal, range 9.0 to 32 V DC |
| `+`, `F` | fan, maximum 5 W, always a 12 V fan |
| `D/I` | either an error LED between `+` and `D/I` (driven with 10 mA constant current, shows the error codes), or a communication interface (Tool4Cool gateway or customer controller) between `D/I` and `C` |
| `C`, `P` | battery protection resistor R2 (selects the cut-out voltage); 220 kΩ enables solar mode |
| `C`, `T` | mechanical thermostat (on/off), a mechanical thermostat in series with the speed resistor R1, or an NTC (Epcos M800/5K) |

| Item | Value according to the source |
| --- | --- |
| Speed (mode 1: thermostat in series with R1 between `C` and `T`; valid for 101N0650) | 0 Ω: 2000 rpm; 277 Ω: 2500 rpm; 692 Ω: 3000 rpm; 1523 Ω: 3500 rpm. Alternatively a constant current or a PWM signal (open collector, 5 kHz) |
| Start | 2500 rpm fixed for at least 30 s, then the requested speed |
| Battery protection with R2 between `C` and `P` | 0 Ω: cut-out 9.6 V, cut-in 10.9 V (12 V system); up to 82 kΩ: 11.3 V / 12.5 V; default without programming 10.4 V cut-out, 1.3 V cut-in difference |
| Error codes ("Actual error", also shown by the LED on `D/I`) | 1 voltage, 2 fan, 3 motor, 4 speed, 5 thermal, 6 NTC sensor, 7 communication |
| Leakage current 101N0650 | ≤ 150 µA at 12 V |

## 4. Consequences for this vehicle (hypotheses, not measured)

- The speed resistor table in `docs/reference/Research_Camping_Unit.md` section 5 applies to the
  installed 101N0650 (the source lists 101N0650 with 101N0212 and 101N0510).
- The request from the E153 (T32b/10, relay K4 in J1029) probably closes `C`–`T` through a resistor R1
  in J1029, which fixes the speed. The value of R1 is not known.
- The battery protection 9.6 V / 10.9 V reported by M. Pozzi corresponds to R2 = 0 Ω (`C` bridged to
  `P`), the lowest setting. The low-voltage cut-out of the camping unit is therefore the effective
  protection, as Pozzi states.
- `D/I` is the diagnostic output read by the E153 on T32b/9 (`docs/FRIDGE.md`). The source gives the
  meaning of codes 1 to 7 and a constant current of 10 mA into an LED, but no flash timing.

## 5. Open

- Resistance between `C` and `T` with the request active (value of R1 in J1029), and between `C` and `P` (R2).
- Flash timing on `D/I` (not in the source); level on T32b/9.
- Which wires of J1029 go to which terminal of the electronics.
- Type plates of the fridge itself and of J1029 (7H7 068 455 E).

## 6. Photos

| File | Content |
| --- | --- |
| `01_fridge_compressor_electronics.jpg` | Service opening of the fridge: electronics 101N0650 (yellow label) and compressor BD35F |
