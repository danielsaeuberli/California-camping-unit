# Cali Camping Unit – Hardware

Version 2.3 | 22 December 2026 | Replaces version 1.0 (Pi 5 + XIAO). Change from 2.2: option I/O board M. Pozzi instead of the Sequent cards (appendix C, O24–O28). Change from 2.1: findings from the Viewe repositories (section 6.1): display connector FPC1 without touch INT, reset and backlight; no driver for the 6.8"; dimming not required (decision by Daniel, 2 November 2026). Change from 2.0: Viewe board and Viewe MIPI display instead of Waveshare + Newhaven, no dedicated adapter board. Basis: pin check Nr. 133, Hardware 1.0, wiring plan draft 0.1

Prices are budget values in CHF, not quotations. Status "Confirm/Request/Check" means: clarify before ordering.

## 0. Architecture decision 1 November 2026: ESP32-P4 controls and displays

An ESP32-P4 takes over control, display and the Victron connection. Pi 5, XIAO ESP32-S3, DCDC-USB, HDMI driver board and the UART connection Pi ↔ XIAO are removed. Board and display both come from Viewe and are connected with an FPC cable.

| Topic | Decision |
| --- | --- |
| Computer | Viewe ESP32-P4-Pi-VIEWE (P4 + ESP32-C6 for WLAN, Ethernet, 2-lane DSI, 40-pin header with Pi pin assignment, 85 × 56 mm). Runs continuously. |
| Control | The P4 is the only master for all outputs: fridge thermostat, heater (S+, setpoint ladder), roof including release by ignition + standstill. |
| Display | Viewe 6.8" 480 × 1280, MIPI DSI version with capacitive touch via I²C. Same panel as the HDMI version planned up to now, outside dimensions 181 × 66.6 mm. Touch: Viewe wiki "Cap (I2C)", one Viewe product page "no touch"; clarify the variant with touch via the order number (O15). The display connector FPC1 of the board carries only DSI (2 lanes), I²C and 3.3 V (section 6.1). Viewe's repositories contain no driver and no init sequence for the 6.8" (O15). |
| Wake-up | Display and backlight off when not operated; touch remains supplied. The buzzer acknowledges the first touch; it does not trigger any operation. **Open:** Touch INT is not on FPC1. Either a dedicated INT line, if the panel brings it out, or poll touch cyclically via I²C from Light Sleep (quiescent current, O19). Decision after Viewe's answer (O15). |
| Ignition | via DI10 of the SM-I-009 (optocoupler). No 12 V signal directly to a GPIO. |
| I²C | Bus 0: SM-H-001 and SM-I-009. Bus 1: touch via FPC1 on GPIO7 (SDA) / GPIO8 (SCL); in the Viewe BSP the audio codecs are also connected there. The P4 is the only master on both. |
| Sequent cards | Option under evaluation: I/O board by M. Pozzi instead of the Sequent cards, the relay module and the setpoint ladder (appendix C). Until a decision: remote-mounted as before. Option: plug the SM-H-001 directly onto the Pi-compatible header; back-feeding as with the Pi does not occur, because board and cards are connected to the same permanent supply rail (O20). |
| Software | ESP-IDF (C), user interface in LVGL based on the template `Camping_Unit_Oberflaeche_v2.html`. `SOFTWARE_SPEC_v1_0.md` must be rewritten. |
| Network | WLAN (C6) on the access point of the Cerbo for MQTT; Ethernet of the P4 on the LAN port of the camper router for remote access when the router is on. |
| Interior sensors | Bluetooth LE sensors (temperature, humidity), received by the ESP32-C6 of the Viewe board (decision by Daniel, 23 December 2026; SOFTWARE_SPEC 7.8). Model open (O30), reception to be confirmed on the bench (O29). |

**Consequences:**
- No dedicated board for the display, provided Viewe solves the supply and the switching off of the backlight without additional lines. FPC1 carries only 3.3 V; the Viewe BSP switches the backlight via GPIO23 and the LCD reset via GPIO22, neither of them on FPC1 (O15).
- Dimming is not required (decision by Daniel, 2 November 2026). Only on/off of the backlight is required (quiescent current O19, glare at night).
- Fallback if Viewe does not confirm 2-lane operation: Newhaven NHD-6.8 with a dedicated adapter board (appendix A) or Waveshare 7.9" (207.8 × 69.8 mm, larger front bezel).
- Fallback 2 if the installation space is not sufficient for 181 mm outside width (measurement B1, maximum 18 cm): EastRising ER-TFT062-1, 6.2" 360 × 960, outside dimensions 156 × 59.9 mm, with RGB interface and adapter (appendix B).
- The user interface is rebuilt in LVGL; the React user interface is removed. Remote access only via a simple web interface on the P4.
- **Quiescent current:** The target remains below 1 W when parked with active control. The P4 with permanently active WLAN exceeds this without power-saving mode. Light Sleep of the P4 and Modem Sleep of the C6 are therefore mandatory. Measure on the test bench before the installation is fixed.

## 1. Overview

```
12 V second battery ── F1 7.5 A ── reverse-polarity protection ── TVS ──┬── DC/DC 5 V 3 A (always on) ──┬── ESP32-P4-Pi-VIEWE ── FPC1 (DSI 2 lanes, I²C, 3.3 V) ── Viewe 6.8" MIPI
                                                                        │                               ├── SM-H-001, SM-I-009 (I²C 0)
                                                                        │                               └── relay module H1–H4
                                                                        └── F2 2 A ── COM K1–K4
Vehicle T32b / T6ap / T2p ── breakout X1–X5 ── SM-H-001 (K1–K4, AI1–AI8) / SM-I-009 (DI1–DI16) / H1–H4
P4 WLAN (C6) ── access point Cerbo GX (MQTT)
P4 Ethernet ── LAN port camper router (only when router on)
Touch ── I²C 1 (GPIO7/8) via FPC1 ── P4; touch INT, LCD reset, backlight: path open (O15)
```

## 2. Already in the vehicle (do not buy)

| Device | Role | To check |
| --- | --- | --- |
| Victron Cerbo GX | Data source for battery, charging, 230 V via MQTT | Enable MQTT; leave the access point on; test MQTT via the access point (O10) |
| Camper router (WLAN) | Remote access, only on at times | Model and free LAN port |
| Victron MultiPlus Compact (assumption 12/1600/70) | Inverter, charger, mains transfer | Rating plate |
| Battery monitor (SmartShunt/BMV?) | SoC | Present? Without a shunt, no SoC |
| J768, J698/J1029, J604, G817, G249, G120, G126 | VW original devices, remain | – |
| A11 VW charger | possibly replaced by the MultiPlus | installed or not (O5) |
| N162 VW shunt | no longer needed | T32b/25, /26 to breakout only |

## 3. Bill of materials

Sources per item: [PARTS_LIST.md](PARTS_LIST.md).

| Item | Group | Component | Model | Quantity | Status | CHF/unit | CHF | Function | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Computer | ESP32-P4 board with C6, Ethernet, 2-lane DSI | Viewe ESP32-P4-Pi-VIEWE | 1 | Order | 18.00 | 18.00 | Control, display, network | 17.99 USD; schematics on GitHub |
| 3 | Computer | microSD 32 GB High Endurance | A1 | 1 | Confirm | 18.00 | 18.00 | Measurement data, event log | Check card slot on the board |
| 4 | Computer | RTC battery or rechargeable cell | to suit the board | 1 | Confirm | 6.00 | 6.00 | Time of day without network | Check RTC on the board |
| 5 | Display | 6.8" 480×1280 IPS, MIPI DSI, CTP via I²C | Viewe, order number requested | 1 | Request | 45.00 | 45.00 | Display and operation | not the -HMD-H version |
| 6 | Display | FPC or intermediate cable board ↔ display | Viewe | 1 | Request | 5.00 | 5.00 | DSI, I²C, 3.3 V | Length according to installation; additional lines INT/reset/backlight? (O15) |
| 11 | I/O | Home Automation HAT | Sequent SM-H-001 | 1 | Planned | 80.00 | 80.00 | K1–K4, AI1–AI8 | remote-mounted, not stacked |
| 12 | Power | DC/DC 12 → 5 V, 3 A, low quiescent current | Pololu D36V28F5 (proposal) | 1 | Check | 30.00 | 30.00 | 5 V permanent | Check quiescent current and efficiency at low load |
| 13 | I/O | 16 LV digital inputs | Sequent SM-I-009 | 1 | Planned | 60.00 | 60.00 | DI1–DI16 (3–24 V) | Address 0x27 (level 0) |
| 14 | Heater | 4-channel relay module, separate COM/NC/NO | Purecrea 420053 | 1 | Planned | 12.90 | 12.90 | H1–H4 setpoint ladder | Check switch-on level with 3.3 V logic |
| 15 | Operation | Buzzer 5 V + transistor | Active piezo | 1 | Order | 4.00 | 4.00 | Touch acknowledgement | |
| 16 | Heater | Precision resistor, base of the setpoint ladder | Metal film 0.1 % | 1 | **Do not order** | 4.00 | 4.00 | Base of the setpoint ladder | Value only after measuring T2p at each step (O23). The earlier value 1750 Ω is an unvalidated draft |
| 17 | Heater | Precision resistors, segments H1–H4 | Metal film 0.1 % | 1 | **Do not order** | 8.00 | 8.00 | Segments H1–H4 | Same as above; 27.4 / 54.9 / 110 / 237 Ω belong to the unvalidated draft |
| 18 | Vehicle | Mating connector T32b | VW, read the coding on the E153 | 1 | Confirm | 35.00 | 35.00 | Original wiring harness | Part number from housing photo |
| 19 | Vehicle | MQS contacts/repair wires | 32 + 6 spare | 38 | Order | 2.20 | 83.60 | All 32 pins | |
| 20 | Vehicle | Mating connector T6ap, complete | VW | 1 | Confirm | 18.00 | 18.00 | Heater, ignition | |
| 21 | Vehicle | Mating connector T2p, complete | VW | 1 | Confirm | 10.00 | 10.00 | Heater setpoint | |
| 22 | Breakout | 8-pole panel feed-through | Phoenix DFK-MSTB 2,5/8 | 5 | Order | 22.00 | 110.00 | X1–X4 T32b, X5 T6ap + T2p | X5 new |
| 23 | Breakout | 8-pole mating plug | Phoenix MSTB 2,5/8-STF-5,08 | 10 | Order | 10.00 | 100.00 | 5 inside, 5 outside | |
| 24 | Wiring | FLRY-B 0.35 mm², coloured | Metre | 25 | Order | 1.20 | 30.00 | Signal wires | |
| 25 | Wiring | FLRY-B 1.0 mm² red/brown | Metre | 5 | Order | 2.00 | 10.00 | Supply, ground | |
| 26 | Wiring | Wire markers 01–32 + heat-shrink tubing | Set | 1 | Order | 22.00 | 22.00 | Labelling at both ends | |
| 27 | Wiring | Micro-Fit service connector, 12-pole | Molex | 3 | Order | 12.00 | 36.00 | Modules separable | |
| 28 | Power | ATO fuse holder + 7.5 A | Inline | 1 | Order | 12.00 | 12.00 | 12 V supply line of the unit (F1) | Dedicated supply line, not via SH21 |
| 29 | Power | Load-dump TVS | Littelfuse SLD15-018 | 1 | Coordinate | 22.00 | 22.00 | 12 V input | Match the clamping voltage to the converter |
| 30 | Power | Reverse-polarity protection 10 A | Ideal-diode module | 1 | Confirm | 35.00 | 35.00 | 12 V input | |
| 36 | Service | Panel-mount USB-C extension | With cap | 1 | Order | 18.00 | 18.00 | Flashing, service | |
| 41 | I/O | I²C cable to both Sequent cards | LiYCY 4×0.25 mm² + 2×20 adapter | 1 | Confirm | 15.00 | 15.00 | I²C 0 | Maximum approximately 30 cm; pull-ups 2.2 kΩ |
| 42 | Network | Patch cable Cat 6, flat | Length according to installation | 1 | Order | 8.00 | 8.00 | P4 ↔ camper router | |
| 43 | Measurement | Measurement network: pull-ups, dividers, BAT54S | Metal film 0.1 %, assortment | 1 | Order | 12.00 | 12.00 | AI1–AI8 | |
| 44 | Power | ATO fuse holder + 2 A | Inline | 1 | Order | 6.00 | 6.00 | COM K1–K4 (F2) | |
| | | **Subtotal** | | | | | **873.50** | | |
| | | Contingency 15 % | | | | | 131.03 | | |
| | | **Planning budget** | | | | | **1004.53** | | |

Removed compared with 1.0: Raspberry Pi 5, Active Cooler, HDMI driver board, separate touch panel, Micro-HDMI cable, DCDC-USB, Pololu D36V6F5, XIAO ESP32-S3. Removed compared with 2.0: Waveshare ESP32-P4-NANO, Newhaven display, DSI adapter board, LED driver, 3.3 V regulator, Molex connectors.

Not yet budgeted (quantity only after the survey of the installation space): items 31 aluminium carrier, 32 enclosure, 33 front bezel for the E153 cutout, 34 standoffs, 35 EPDM seal, 37 test sockets, 38 cable protection, 39 solder tag strips, 40 MQS crimp tool. Guide value for all of these together approximately CHF 400.

### Test bench (for development, not in the vehicle)

| Part | Purpose | CHF |
| --- | --- | --- |
| Laboratory power supply 0–15 V / 5 A | Unit on the bench, test undervoltage | Available? |
| Test board: 8 toggle switches (12 V), 4 potentiometers 0–2 kΩ, 4 LEDs with series resistor | Emulate DI, tank senders/NTC and K1–K4 | 25 |
| USB logic analyser, 8 channels (optional) | Record pulses and truth table | 20 |
| USB power meter or shunt measurement 12 V | Measure quiescent current | 25 |

## 4. Channel assignment

The source of truth for the software is `profiles/t6-california-a8l-2018.json`. This table must match it. The vehicle side is unchanged compared with 1.0.

### 4.1 Outputs

| Channel | Card | VW pin | Device | Switches | Remark |
| --- | --- | --- | --- | --- | --- |
| K1 | SM-H-001 relay 1 | T32b/11 | J768 roof command A | +12 V via COM (assumption) | Measure direction and level (O6) |
| K2 | SM-H-001 relay 2 | T32b/12 | J768 roof command B | +12 V | Same as above |
| K3 | SM-H-001 relay 3 | T32b/10 | J1029 cooling request (terminal K4) | **unknown** (+12 V was a design assumption) | Output type only after measurement and the electronics datasheet (`docs/FRIDGE.md`) |
| K4 | SM-H-001 relay 4 | T6ap/3 | J604 S+ | +12 V | Measure the assignment relative to T6ap/2 |
| K5–K8 | SM-H-001 relays 5–8 | – | free | – | not for the setpoint ladder (common COM) |
| H1 | Relay module IN1, P4 GPIO | T2p | Segment, value open (O23) | NC bridged | Relay on = segment effective |
| H2 | Relay module IN2, P4 GPIO | T2p | Segment, value open (O23) | NC | |
| H3 | Relay module IN3, P4 GPIO | T2p | Segment, value open (O23) | NC | |
| H4 | Relay module IN4, P4 GPIO | T2p | Segment, value open (O23) | NC | Values only after measurement |

**COM K1–K4:** The four relays share one COM. Assumption: all of them switch +12 V via F2 (2 A). If the measurement shows that an input must be switched to ground, this channel needs a relay from the second group (K5–K8) with COM on ground.

**Setpoint ladder (T2p/1–T2p/2, 10 steps):** Documented source values exist only for step 1 = 333 Ω, step 5 = 839 Ω, step 10 = 1993 Ω (Tristan, Pekaway forum, section "Eberspächer", https://forum.pekaway.de/t/webasto-und-der-w-bus-erklart-und-viele-gerate-implementieren/1897; no evidence for this vehicle). The intermediate steps 2–4 and 6–9 (approximately 439, 558, 690, 1008, 1201, 1424, 1685 Ω) are earlier, undocumented estimates and are not used. **Unvalidated other draft:** ladder 1750 Ω + segments 27.4 / 54.9 / 110 / 237 Ω (1750–2179.3 Ω, 16 combinations); it does not match the range 333–1993 Ω and is not a ten-step table. Ladder design only after measuring all ten steps at the E153-side T2p (`docs/MEASUREMENTS.md` 2): compare the target resistance and the resistance actually produced at each step. When de-energised, the NC contacts bridge all segments.

### 4.2 Digital inputs (SM-I-009, 3–24 V, address 0x27)

| Channel | VW pin | Signal | Remark |
| --- | --- | --- | --- |
| DI1 | T32b/15 | J768 feedback A | |
| DI2 | T32b/14 | J768 feedback B | |
| DI3 | T32b/9 | Fridge diagnostics terminal D | Polarity and protocol unknown ("active low" is a hypothesis); for now raw recording only |
| DI4 | T6ap/2 | J604 operating indicator | |
| DI5 | T32b/22 | A11 charger status | possibly without function (O5) |
| DI6 | T32b/3 | Speed signal J285 | Edge counter of the card (registers 25 onward) instead of polling; resolves O14 |
| DI7 | T32b/27 | Terminal 58d (dimmable instrument lighting) | |
| DI8 | T32b/28 | Terminal 86s | |
| DI9 | T32b/29 | J519 T73a/3, hypothesis D+ | measure |
| DI10 | T32b/30 | Ignition 15a (SC34) | only ignition input of the P4 |
| DI11 | T6ap/4 | 58d variant without dimmable lighting | only if populated |
| DI12 | T6ap/6 | 15a variant (SC32) | Spare |
| DI13–16 | – | free | |

### 4.3 Analogue inputs (SM-H-001, maximum 3.0 V)

The analogue inputs of the SM-H-001 measure 0–3.3 V, according to the V4 dealer specification maximum 3 V. No protection diodes; v3 has a built-in 15 kΩ pull-up to 3.3 V on each channel. Pull-ups only from 3.3 V, all 12 V dividers to ≤ 3.0 V (for example 47 kΩ / 10 kΩ), series resistor plus clamping diode to 3.3 V (BAT54S). Check the board version and the built-in pull-up before dimensioning.

| Channel | VW pin | Sender | Measurement network |
| --- | --- | --- | --- |
| AI1 | T32b/7 (A), /8 (B) | G817 fridge sensor (type and characteristic unknown) | Pull-up after measurement (`TODO_MEASURE`) |
| AI2 | T32b/20, /21 | G120 fresh water, 4 steps | Pull-up after measuring the step resistances |
| AI3 | T32b/18, /19 | G126 waste water, full/not full | Same as above |
| AI4 | T32b/16, /17 | G249 NTC outside | Same as above |
| AI5 | – | Reference 3.3 V rail (ratiometric) | Divider to ≤ 3.0 V |
| AI6 | T32b/11 | Roof command A (measurement mode) | Divider 16 V → ≤ 3.0 V + clamping diode |
| AI7 | T32b/12 | Roof command B (measurement mode) | Same as above |
| AI8 | T32b/32 | Battery voltage, fallback without Cerbo | Same as above |

**Caution, measurement mode:** As long as the original E153 is connected, no pull-ups on AI1–AI4. In measurement mode, disconnect the pull-ups via the patch connectors and only monitor at high impedance.

### 4.4 GPIO budget ESP32-P4

Define the GPIO numbers according to the pinout of the ESP32-P4-Pi-VIEWE. For the display signals on FPC1, see section 6.1; GPIO22/23 are the assignment in the Viewe BSP.

| Function | Direction | Target | Remark |
| --- | --- | --- | --- |
| I2C0 SDA, SCL | Bidirectional | SM-H-001, SM-I-009 | Pull-ups 2.2 kΩ to 3.3 V |
| I2C1 SDA, SCL | Bidirectional | Touch | GPIO7 / GPIO8, on FPC1; shared with the audio codecs in the BSP |
| Touch INT | In | Touch | not on FPC1; dedicated line only if the panel brings out INT (O15). Otherwise polling via I²C |
| Touch RST | Out | Touch | not assigned in the BSP |
| Display Reset | Out | Panel | GPIO22 in the BSP, not on FPC1 (O15) |
| Backlight on/off | Out | Panel | GPIO23 in the BSP (LEDC), not on FPC1; dimming not required (O15) |
| H1–H4 | Out | Relay module | Idle state de-energised |
| Buzzer | Out | Transistor | |
| SM-I-009 INT | In | Card | optional, pin according to the schematic |
| **Total** | | | **approximately 14 pins** plus DSI |

## 5. Power supply

### 5.1 Power budget 5 V

| Load | Typical A | Peak A | Remark |
| --- | --- | --- | --- |
| ESP32-P4-Pi-VIEWE including C6 | 0.25 | 0.60 | lower with power-saving mode |
| SM-H-001 | 0.15 | 0.60 | 8 relays on |
| SM-I-009 | 0.05 | 0.10 | |
| Relay module H1–H4 | 0.00 | 0.30 | |
| Display including backlight | 0.35 | 0.50 | Estimate; wait for the datasheet of the MIPI version. Only when the display is on. FPC1 supplies only 3.3 V; supply path open (O15) |
| Touch | 0.01 | 0.02 | permanently supplied |
| Buzzer | 0.00 | 0.03 | |
| **Total** | **0.81** | **2.15** | Display on |

Parked with dark display and no energised relays: P4, touch, cards. Estimate 0.3–0.5 A at 5 V (1.5–2.5 W) without power-saving mode. With Light Sleep and Modem Sleep, target below 1 W. Measure on the test bench.

### 5.2 Rules

- Dedicated 12 V supply line with 7.5 A (F1). T32b/32 (via SH21, 5 A, 0.5 mm²) only as a measuring point.
- Never connect any 12 V signal directly to a GPIO. Ignition via DI10 of the SM-I-009.
- Ground of the unit to T32b/31 and T6ap/5 and to the supply line ground, in star topology.
- Supply the P4 board via the 5 V pins of the header (confirm according to the schematic) or via USB-C, not both at the same time. USB-C only for service with the unit disconnected or with a diode.

### 5.3 Network

- The Ethernet port of the Cerbo stays connected to the camper router. Remote access to the Cerbo (VRM, Remote Console) as today.
- P4 ↔ Cerbo via WLAN (ESP32-C6) on the access point of the Cerbo. The access point is always on.
- P4 Ethernet on the LAN port of the router for remote access to the web interface when the router is on.
- Bluetooth of the C6 off.
- **O10:** Check whether MQTT responds via the access point. If not: small unmanaged switch (Cerbo, router, P4), additional consumption 0.5–1.5 W.

## 6. Display connection

One FPC cable from the display connector FPC1 of the ESP32-P4-Pi-VIEWE to the display. Whether touch INT, LCD reset and backlight need additional lines depends on Viewe's answer (O15). No dedicated board as long as this works without additional circuitry.

### 6.1 Findings from the Viewe repositories (2 November 2026)

Source: github.com/VIEWESMART, repositories `ESP32-P4-Core` (schematic `SCH_ESP32-ESP32-P4-Pi-VIEWE-V1.1_2025-10-23.pdf`), `ESP32-P4-Pi` (examples), `Viewe-esp32-components` (BSP `bsp/esp32_p4_pi`), `wiki` (product tables). Read, not checked on the device.

| Topic | Finding | Consequence |
| --- | --- | --- |
| Display connector FPC1 | 15-pin, 1.0 mm, assignment as on the DSI connector of the Raspberry Pi: DSI D0, D1, CLK (2 lanes), I²C SCL GPIO8 / SDA GPIO7, 3.3 V, ground. No touch INT, no reset, no backlight, no 5 V | Wake-up via touch INT only with a dedicated line; clarify the backlight supply |
| BSP `esp32_p4_pi` | Touch GT911 via I²C; touch INT and RST "not connected"; backlight GPIO23 (LEDC), LCD reset GPIO22; audio codecs on the same I²C | Pin assignment GPIO22/23 as the starting point; share I²C bus 1 |
| Supported panels | only 7" 1024 × 600 (EK79007) and 800 × 1280 (ILI9881C) | Driver and init sequence for the 6.8" are missing (O15) |
| DSI | BSP: 2 lanes, 600 Mbit/s per lane | sufficient for 480 × 1280 at 60 Hz |
| 6.8" MIPI | Wiki table: 480 × 1280, touch "Cap (I2C)", for RPi and P4, touch signals via the FPC. One Viewe product page, by contrast, states no touch | Clarify the variant with touch via the order number |
| 6.8" HDMI | UEDX48128068L-HMD: touch via USB, 300 cd/m², AA 60 × 160 mm, outside dimensions 66 × 181 mm | not for this project |
| Further documents | Schematic of the board and of the core module, 3D model of the core module, datasheets of all chips, LVGL 9 example (`12_7inch_lvgl_demo_v9`) | Template for M3 |

### 6.2 Questions to Viewe (O15)

First request sent (order number with touch, 2 lanes, FPC, backlight, touch INT, ESP-IDF component, datasheet). Follow-up request after the findings in 6.1: items 1–5. All items are open until Viewe answers.

1. Order number of the 6.8" MIPI version **with** capacitive touch; touch IC and I²C address
2. Does the panel bring out touch INT, and how is it connected to the ESP32-P4-Pi-VIEWE, given that FPC1 does not carry it?
3. Backlight supply, given that FPC1 carries only 3.3 V; on/off via GPIO; current consumption with backlight on and off. Dimming not required
4. LCD reset: via FPC1 or a dedicated line?
5. Driver IC, init sequence and timing for ESP-IDF `esp_lcd` with 2 lanes
6. Does the FPC fit FPC1 directly, or is an intermediate cable required; datasheet and drawing with the FPC pin assignment
7. Price and delivery time

Fallback in case of a negative answer: Newhaven NHD-6.8 with adapter board according to appendix A. If the installation space is too narrow for 181 mm: EastRising ER-TFT062-1 according to appendix B.

## 7. Measure before installation (Daniel)

1. Resistance of T2p on the original panel at minimum and maximum
2. Level and polarity at T32b/10, /11, /12 and T6ap/3 in operation
3. Truth table of T32b/14 and /15 during opening and closing
4. T32b/29 with engine off and on (D+?)
5. Resistances of G120 at each step, G126 empty/full, characteristics of G817 and G249
6. Rating plate of the fridge compressor and of the fridge electronics
7. Rating plate of the MultiPlus; battery monitor present?
8. Installation space behind the E153 cutout (maximum 18 cm width)
9. MQTT via the access point of the Cerbo (O10); router model and free LAN port
10. Assignment of T6ap/2 and /3 (S+ or operating indicator)

## 8. Open points

| Number | Question | Default until clarified |
| --- | --- | --- |
| O5 | Is A11 still installed? | Log DI5 only |
| O6 | Truth table of the roof, levels of all inputs/outputs | from measurement mode |
| O7 | Characteristics of G817, G249, G120, G126, heater setpoint. Starting values: external measurement Pozzi (Q, one vehicle): `reference/External_Measurements_Pozzi_2026-12.md` | `TODO_MEASURE` |
| O8 | D+ on T32b/29? | log only |
| O10 | MQTT via the access point of the Cerbo | Fallback switch |
| O14 | Speed signal | Edge counter SM-I-009 (resolved, confirm on the vehicle) |
| O15 | Viewe: order number of the MIPI version with touch, touch INT and LCD reset (not on FPC1), supply and on/off of the backlight, init sequence 6.8" (section 6.2) | Request sent, follow-up request according to 6.2; fallback Newhaven + adapter |
| O16 | 5 V supply of the ESP32-P4-Pi-VIEWE via the header | FPC1 assignment clarified (6.1); check the supply in the schematic |
| O17 | Do the Sequent cards need 3.3 V from the header? Own pull-ups on SDA/SCL? Address of the SM-H-001, interrupt pin of the SM-I-009 | Sequent schematics |
| O18 | Does the relay module switch reliably with 3.3 V logic? | check on the bench; otherwise transistor stage |
| O19 | Quiescent current of the P4 with WLAN in parked mode | Test bench; target below 1 W |
| O20 | Plug the SM-H-001 directly onto the header of the P4 board? Does the card occupy pins that the board uses differently? | mount remotely until clarified |
| O21 | Fridge: electronics type, levels at T32b/9 and /10, G817 characteristic, target range and hysteresis | simulation only; `docs/FRIDGE.md` |
| O22 | Output type K1–K4 (+12 V, ground, open drain, potential-free contact). Fridge: indication of high side +12 V into a 74 Ω relay coil (approximately 160 mA), external measurement Pozzi | `drive: TODO_MEASURE`, channel does not switch |
| O23 | Heater setpoint: measure ten steps at T2p, control direction, ladder design. External measurement Pozzi: source approximately 4.9 V through 2.06 kΩ; levels 1, 5, 10 calculated from voltages | Ladder de-energised, do not order items 16/17 |
| O24 | Option I/O board Pozzi: does Matteo Pozzi permit a driver for his board in this repository (I²C map, channel assignment)? | no driver code; only this appendix C |
| O25 | Option I/O board Pozzi: header pinout, I²C addresses, 5 V output current of the board compared with the 5 V budget (section 5.1) | requested from Matteo Pozzi |
| O26 | Option I/O board Pozzi: mechanical arrangement; the board sits in the original E153 housing, the P4 and the 6.8" display are mounted separately; cable length of I²C and 5 V | to be clarified after measurement B1 |
| O27 | Option I/O board Pozzi: quiescent current measured on the real board | design value only; measure on the test bench |
| O28 | Option I/O board Pozzi: roof outputs only after the roof measurement on our vehicle (O6); the command assignment T32b/11 and T32b/12 is a hypothesis | roof outputs not connected |
| O29 | Bluetooth LE through the ESP32-C6 with the host on the P4 (ESP-Hosted): supported with our ESP-IDF version? Coexistence with WLAN to the Cerbo; additional current while scanning | check on the bench; no BLE code before that |
| O30 | Interior sensor model: BTHome v2 or Ruuvi format 5, temperature and humidity, battery life, number and mounting positions (living area, roof bed) | none selected, not budgeted |
| O31 | Presence sensor (proposal Daniel, 23 December 2026): PIR motion or mmWave radar (detects people asleep), received over BLE if available, otherwise wired; position | none selected, not budgeted |

## Appendix A: Fallback Newhaven NHD-6.8 with DSI adapter board

Only if Viewe does not confirm 2-lane operation. The board maps the DSI connector of the board to the 40-pin FFC of the Newhaven (Molex 54132-4062) and generates the supply: 3.3 V with enable for VDD (55 mA typical) and a boost LED driver 18 V / 170 mA with PWM (for example TI TPS61169, sense resistor approximately 1.2 Ω). Additional demand at 5 V with the display on: approximately 0.8 A.

| Newhaven pin | Signal | Connection |
| --- | --- | --- |
| 1 / 2 | LED_K / LED_A | LED driver |
| 4 | VDD 3.3 V | Regulator, enable from the P4 |
| 6 / 7 | MIPI D0− / D0+ | Board DSI |
| 9 / 10 | MIPI D1− / D1+ | Board DSI |
| 12 / 13 | MIPI CLK− / CLK+ | Board DSI |
| 5, 8, 11, 14, 23, 26, 29, 32, 35, 38 | GND | Ground plane |
| 19 | TE | optional to GPIO |
| 20 | RESX (active low) | GPIO, 10 kΩ pull-down |
| 21 | IM0 | GND; 3.3 V swaps all pairs |
| 22 | BIST_EN | GND |
| 15–18, LVDS, 3, 39, 40 | SPI, LVDS, NC, VPP_OTP | open |

Touch connector (6-pin, 1.0 mm, Molex 52271-0679): 1 VDD (3.3 V permanent), 2 GND, 3 SCL, 4 SDA (each with 4.7 kΩ pull-up), 5 /INT, 6 /RESET. Request the init code for the NV3051F-L with 2 lanes from Newhaven.

Layout: 4 layers, impedance-controlled, continuous ground plane, DSI pairs 100 Ω differential, length-matched, shorter than 5 cm, boost driver physically separated.

## Appendix B: Fallback 2 – narrower display EastRising ER-TFT062-1

Only if the installation space behind the E153 cutout does not allow the 181 mm outside width of the 6.8" (measurement B1). Research 2 November 2026: no manufacturer (Viewe, Newhaven, DisplayMan, Wisecoco, Raystar) offers a bar display with MIPI DSI smaller than 6.8". This is the only smaller display with the same aspect ratio 3:8.

| Property | Value | Source |
| --- | --- | --- |
| Model | EastRising (BuyDisplay) ER-TFT062-1 | Dealer page, content only from search results (page blocked) |
| Size, resolution | 6.2", 360 × 960, IPS | Same as above |
| Outside dimensions | 156 × 59.9 × 2.3 mm (instead of 181 × 66.6 mm) | Same as above |
| Driver, interface | GC9503V; parallel RGB, initialisation via SPI | Same as above |
| Touch | capacitive, optional; controller and INT unchecked | Same as above |
| Brightness, temperature range | unchecked | Request datasheet |

**Consequences, if selected:**
- Parallel RGB needs approximately 20 GPIOs (RGB565 + PCLK, HSYNC, VSYNC, DE) plus SPI for the initialisation. Together with the approximately 14 pins from 4.4, the header of the ESP32-P4-Pi-VIEWE is not sufficient for this. An adapter board is required, for example with an I²C port expander for H1–H4 and the buzzer.
- The computer remains; display driver behind `display_t` (SPEC chapter 3), logic unchanged.
- The user interface is scaled from 1280 × 480 to 960 × 360 (factor 0.75). Regenerate the fonts (`tools/gen_fonts.sh`), check the layout.
- Before ordering: have the manufacturer confirm the datasheet with pin assignment, the touch controller with INT, the brightness and the temperature range.

Rejected: Waveshare 6.25" DSI (720 × 1560, approximately 159 × 75 mm; aspect ratio 2.2:1, driver only for Raspberry Pi, original version discontinued), CDTech 5.8" 800 × 320 (TN panel), bar displays 480 × 128 (insufficient resolution).

## Appendix C: Option – I/O board by M. Pozzi instead of the Sequent cards

Status 22 December 2026. Under evaluation, not decided. Matteo Pozzi (Vicenza) is developing an I/O board
for the same E153 replacement. He offered to send a board of version v0.3 (email of 22 December 2026).
Details of his design were shared privately and are not documented here. This appendix records only
what is needed to evaluate the option. Source: his statements; nothing is checked by us.

**Properties relevant for this project:**

| Topic | Statement (Matteo Pozzi, 22 December 2026) | Consequence for this project |
| --- | --- | --- |
| Vehicle connection | Plugs into the three VW connectors T32b, T6ap and T2p. The original wiring harness stays unchanged; the original E153 can be refitted | Mating connectors, MQS contacts and breakout (items 18–23) are not needed |
| Pins | Every wired pin of the three connectors, from v0.3 including the roof lines T32b/11, /12, /14 and /15 | Covers the channel assignment of chapter 4 |
| Controller | No microcontroller of its own. All functions are reached via I²C at 3.3 V | The P4 can be the only master, as required in chapter 0. A driver behind `hal_io_t` is needed; the logic is unchanged (CLAUDE.md, Code) |
| Supply | Generates 5 V from 12 V and can supply the controller through its header | Check against the 5 V budget (section 5.1) and against item 12 (O25) |
| Outputs | Protected high-side switches for fridge, S+ and roof; all outputs off at power-up and after a watchdog reset | Matches the external measurement of T32b/10 (relay coil 74 Ω, approximately 160 mA). Release rules S1–S11 stay in our firmware |
| Heater setpoint | From v0.3 a floating ladder of precision resistors between T2p/1 and T2p/2, switched by relays | Same principle as our design (items 14, 16, 17) |
| Size | 159.5 × 52 mm, same as the original E153 printed circuit board; fits into the original housing | Mechanical arrangement with the 6.8" display open (O26) |
| Quiescent current | Design value only, not measured | O27 |

**Items of the bill of materials that the board would replace:** 11, 13, 14, 16, 17, 18, 19, 20, 21,
22, 23, 41, 43 and 44, together CHF 554.50 in the current budget. Items 12 and 28 to 30 (5 V converter,
fuse, protection) remain to be checked against the board. The price of the board is not known yet.

**Conditions before a decision:**
1. Matteo Pozzi permits a driver for his board in this public repository (O24).
2. Header pinout and I²C map are available (O25).
3. The roof is measured on our vehicle with the original E153 (O6). The roof outputs of the board are connected only after that (O28).
4. Quiescent current measured on a real board (O27).
5. Price and delivery of the board are known.

Until then the Sequent configuration of chapters 3 and 4 applies. No device code for the board is written
before it is on the bench (CLAUDE.md, Workflow).
