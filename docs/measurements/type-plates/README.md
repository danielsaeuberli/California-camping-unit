# Measurement record: type plates

## 1. Header

| Item | Value |
| --- | --- |
| Vehicle | VW T6 California, model year 2018 (vehicle of Daniel; to be confirmed that the photo shows this vehicle) |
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

## 3. Consequences (hypotheses, not confirmed)

- The speed resistor table in `docs/reference/Research_Camping_Unit.md` section 5 is taken from the
  datasheet for the electronics 101N0242, 101N0510 and 101N0680. The installed unit 101N0650 is not in
  that list. Whether the same table applies must be taken from the datasheet of 101N0650.
- The diagnostic code table for terminal D (1 to 6 flashes) is the generic Secop statement. Whether it
  applies to `D/I` of 101N0650 must be checked against the same datasheet.

## 4. Open

- Confirm that the photo shows the own vehicle.
- Datasheet of the electronics 101N0650: terminal functions (`D/I`, `C`, `P`, `T`), speed setting,
  diagnostic output.
- Which wires of J1029 go to which terminal of the electronics.
- Type plates of the fridge itself and of J1029 (7H7 068 455 E).

## 5. Photos

| File | Content |
| --- | --- |
| `01_fridge_compressor_electronics.jpg` | Service opening of the fridge: electronics 101N0650 (yellow label) and compressor BD35F |
