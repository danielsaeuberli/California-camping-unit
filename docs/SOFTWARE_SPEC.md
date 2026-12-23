# Cali Camping Unit – Software Specification

Version 2.2 | 1 November 2026 | Vehicle: VW T6 California 2.0 TDI 4Motion, model year 2018, camping equipment A8L/A8R

Version 2.2 (M2): MultiPlus switching back in scope (5.1, decision by Daniel, 1 November 2026), all pages of the web interface in the simulator, day/night (9).

Version 2.1 (implementation M1): roof by tap with STOP (7.1, S3), fridge separated by evidence (7.2, `docs/FRIDGE.md`), output type per channel and release per function in the profile (6), heater setpoint separated by source value/estimate (7.3), the template for the user interface is the current web interface from v1 (9), alternator power read (5).

Replaces version 1.0 (Raspberry Pi 5, Python, React, wake MCU). New: one firmware on an ESP32-P4 in C with ESP-IDF, user interface in LVGL. Domain logic, safety rules, measuring mode and user interface concept remain the same in content.

Hardware: `docs/HARDWARE.md` (= `HARDWARE_v2_0.md`, version 2.1). Pin assignment and calibration values: `profiles/t6-california-a8l-2018.json`.

---

## 1. Scope

The unit replaces the control panel E153. The original control units remain in the vehicle and are only controlled:

| Device | VW designation | What the unit does |
| --- | --- | --- |
| Roof hydraulics | J768 | Movement request OPEN/CLOSE (K1/K2), read feedback signals |
| Fridge | J698 / J1029 (compressor electronics unconfirmed, hypothesis Secop BD35F) | Cooling request (K3), thermostat on G817, record diagnostics T32b/9 (`docs/FRIDGE.md`) |
| Parking heater | J604, Eberspächer Airtronic | On/off via S+ (K4), setpoint via resistor ladder (H1–H4), read operating indicator |
| Tanks | G120 fresh water, G126 waste water | Display levels |
| Temperature sensors | G817 fridge, G249 outside | Display |
| Victron | Cerbo GX, MultiPlus Compact 12/1600/70-16 | Display battery, charging, 230 V; switch MultiPlus mode and shore current limit (5.1) |
| Vehicle | 15a, 86s, D+, 58d, speed | Operating states, lock while driving, night mode |

**Not in scope of v2:** CAN/LIN to the vehicle, access from the internet, writing to the Cerbo except MultiPlus mode and shore current limit (5.1), light dimmer, battery management.

---

## 2. Platform

### 2.1 Hardware (summary)

| Part | Model | Connection |
| --- | --- | --- |
| Computer | Viewe ESP32-P4-Pi-VIEWE (ESP32-P4 + ESP32-C6) | – |
| Display | Viewe 6.8" 480 × 1280, MIPI DSI 2 lanes, CTP | DSI via FPC; touch I²C 1 + INT via FPC |
| Outputs, analogue | Sequent SM-H-001 | I²C 0 |
| Digital inputs | Sequent SM-I-009, address 0x27 | I²C 0 |
| Heater setpoint | 4-channel relay module H1–H4 | 4 GPIO |
| Buzzer | active, via transistor | 1 GPIO |
| Victron | Cerbo GX | WLAN (C6) on the access point of the Cerbo, MQTT |
| Service | Router in the camper | Ethernet of the board |

Still open with Viewe (hardware O15, HARDWARE 6.2): order number of the MIPI version with touch, touch INT and LCD reset (not on the display connector FPC1), supply and on/off of the backlight, init sequence for the 6.8" (not present in Viewe's repositories). Fallback: Newhaven NHD-6.8 (driver NV3051F-L, touch FT5426G). The display driver must therefore sit behind its own interface (chapter 3).

### 2.2 Tools

- ESP-IDF, current stable version with ESP32-P4 support. Define it during setup and pin it in `README.md` and `.devcontainer` or `tools/idf-version`.
- C11, no dynamic memory allocation in the control path after start-up.
- LVGL 9 via the ESP Component Manager (`idf_component.yml`, versions pinned).
- WLAN of the C6 via `esp_wifi_remote` / `esp_hosted` (as in the Espressif examples for P4 + C6).
- MQTT: `esp-mqtt`. Web server: `esp_http_server`. File system: FAT on microSD for measurement data, LittleFS in flash for profile and settings.
- Host build for tests and simulator (chapter 3.4).

### 2.3 Targets

| Quantity | Target |
| --- | --- |
| Cold start to operable user interface | ≤ 2 s |
| Touch on dark display to operable | ≤ 300 ms |
| Control cycle | DI 20 ms, AI 100 ms, modules 50 ms |
| Quiescent current parked, display off, control active | Target < 1 W at 12 V (measure, hardware O19) |
| Flash write accesses | only on change of settings and profile |

---

## 3. Architecture

### 3.1 Overview

```
Vehicle ── Breakout X1–X5 ─ SM-H-001 / SM-I-009 / H1–H4
                                   │ I²C 0, GPIO
Cerbo GX ─ WLAN (C6), MQTT ─┐      │
Touch ─ I²C 1 + INT ───────┐│      │
                           ▼▼      ▼
            Firmware (ESP-IDF, FreeRTOS)
              hal → signals → modules → state_bus
              ui (LVGL) · webui (HTTP) · measure (SD) · power
                           │ DSI
                           ▼
                    Viewe 6.8", landscape 1280 × 480
```

### 3.2 Components (`components/`)

| Component | Task |
| --- | --- |
| `hal` | Interface `hal_io_t` with `read_di()`, `read_ai()`, `write_relay(ch,on)`, `write_ladder(bits)`, `read_edges(ch)`. Implementations: `hal_sim`, `hal_sequent` (SM-H-001 + SM-I-009 via I²C 0), `hal_ladder` (GPIO H1–H4). |
| `display` | Interface `display_t` with `init()`, `on()`, `off()`, `set_brightness(pct)`. Implementations: `display_viewe68`, fallback `display_nhd68`, and `display_sdl` for the host. |
| `touch` | Driver behind `touch_t`, INT as wake-up source. |
| `profile` | Loads and validates `profile.json` (default in flash, changes in LittleFS). Unknown keys → error. Value `"TODO_MEASURE"` → "not calibrated". |
| `signals` | Raw value → value with timestamp and quality: `ok`, `stale`, `open`, `short`, `implausible`, `uncalibrated`. Debouncing, median, edges, frequency. |
| `modules` | State machines `roof`, `fridge`, `heater`, `tanks`, `climate`, `vehicle`, `energy`. Pure C without I/O and without FreeRTOS, clock as a parameter. |
| `state_bus` | One state object with a version counter; UI and web UI read snapshots, commands go through a queue into the control task. |
| `cerbo` | MQTT client, read only (chapter 5). |
| `power` | Operating states, display on/off, Light Sleep, undervoltage (chapter 10). |
| `measure` | Measuring mode, logger on SD, calibration assistant (chapter 8). |
| `ui` | LVGL user interface (chapter 9). |
| `webui` | Small service page via Ethernet/WLAN: state, profile download and upload, measurement files, OTA. |
| `safety` | Checks safety rules and holds the output state (chapter 6). |

### 3.3 Tasks

| Task | Priority | Cycle | Function |
| --- | --- | --- | --- |
| `io` | high | 20 ms | Read inputs, write outputs, safety check |
| `logic` | high | 50 ms | Compute modules, apply commands from the queue |
| `ui` | medium | LVGL tick | Display, touch |
| `net` | low | event | MQTT, web UI |
| `measure` | low | buffer | SD writing |

Only the `io` task writes outputs. The UI exclusively sends commands to the queue (like the requests from the Pi in the earlier architecture).

### 3.4 Host build and simulator

- `host/` builds `signals`, `modules`, `safety`, `profile` and the `ui` with `hal_sim` and `display_sdl` on macOS/Linux. This replaces `make dev` from version 1.0.
- Simulator control panel (keyboard or small additional window): ignition, driving, DI levels, AI values, Cerbo values.
- Unit tests with Unity or another small C test framework, run without hardware: `make test`.

---

## 4. Drivers

### 4.1 SM-I-009 (Sixteen LV Digital Inputs, hardware ≥ 3.0)

Source: `github.com/SequentMicrosystems/16inpind-rpi`, `src/data.h`. Address `(0x20 + Stacklevel) ^ 0x07`, level 0 = 0x27. Multi-byte values little-endian.

| Register | Length | Content |
| --- | --- | --- |
| 8 | 2 | Inputs 1–16 as bit mask (bit 0 = DI1) |
| 10 | 2 | Inputs with AC voltage |
| 18 / 20 | 2 / 2 | Enable rising / falling edge counting, one bit per channel |
| 22 | 1 | Reset counter (channel number) |
| 25 | 16 × 4 | Edge counter per channel |
| 157 / 159 / 160 | 2 / 1 / 2 | Diagnostics 3.3 V mV, temperature, 5 V mV |
| 202 and following | | Watchdog (read at start and deactivate if active) |
| 222 | 2 | Interrupt on change, one bit per channel |
| 251–254 | 1 each | Hardware and firmware version |

At start, read the version and log it. Evaluate DI6 (speed) via the edge counter, not via polling.

### 4.2 SM-H-001 (Home Automation HAT)

Port the register map from the open Sequent repository for the Home Automation Card (relays, analogue inputs, version). Address according to the stack jumper; it must differ from 0x27. At start, read the board version: analogue inputs maximum 3.0 V, v3 with built-in 15 kΩ pull-up (HARDWARE 4.3).

**Important:** The card has its own processor and holds the relays when the P4 restarts. Hence rules S1 and S11.

### 4.3 Setpoint ladder

H1–H4 via GPIO; de-energised = all segments bridged = base resistance. Which bit combination gives which of the ten levels is defined in `heater.level_bits` (`TODO_MEASURE`); until then the ladder stays de-energised. For resistance values see 7.3 and HARDWARE 4.1 (O23); the earlier ladder 1750 Ω + 27.4 / 54.9 / 110 / 237 Ω is an unvalidated draft.

### 4.4 Display and touch

- Viewe component `esp_lcd_dsi` with the init sequence for the 6.8" panel. Native 480 × 1280 portrait; LVGL works in landscape at 1280 × 480. Rotation via the PPA of the P4 or the rotation of the panel, depending on what the init sequence offers.
- Backlight: on/off is sufficient (decision by Daniel, 2 November 2026, dimming not needed). `set_brightness` dims only if the panel can do so without additional effort. Wake-up: touch INT only with its own line (HARDWARE 6.1); otherwise poll touch cyclically from Light Sleep.
- Touch: controller according to the Viewe data sheet, INT as wake-up source from Light Sleep.

---

## 5. Victron Cerbo GX (MQTT)

- WLAN station on the access point of the Cerbo. SSID, password and broker IP in the profile. Reconnect with backoff 1–30 s.
- Portal ID at start from `N/+/system/0/Serial`. VE.Bus instance from `N/<id>/vebus/+/ProductId`.
- Keepalive: every 30 s `R/<id>/keepalive` (payload according to the dbus-flashmq README of the installed Venus OS version; link it in the code).
- Read:
  - `system/0/Dc/Battery/{Soc,Voltage,Current,Power}`, `system/0/Dc/Pv/Power`, `system/0/Dc/Charger/Power`, `system/0/Dc/Alternator/Power` (Orion XS, confirmed on the Cerbo in v1)
  - `vebus/<inst>/{State,Mode,Ac/ActiveIn/ActiveInput,Ac/ActiveIn/L1/{V,I,F,P},Ac/Out/L1/{V,I,F,P,S},Ac/PowerMeasurementType,Dc/0/Power}`
  - `vebus/<inst>/Alarms/{L1/Overload,LowBattery,HighTemperature,L1/Ripple}`
- Each value with its reception time. Age > 10 s → display grey with age. Missing value → empty, never a substitute value.
- Writing to `W/…` only according to 5.1.
- Additionally read (adopted from v1): `vebus/<inst>/Ac/In/1/{CurrentLimit,CurrentLimitIsAdjustable}`, `system/0/Dc/System/Power`, `solarcharger/+/State`, `alternator/+/{State,Dc/In/V}` (charging phase MPPT/Orion XS, starter battery), `vebus/<inst>/Dc/0/Power` (charging power of the MultiPlus).

### 5.1 Switching the MultiPlus

- **Only two values are ever written:** `W/<id>/vebus/<inst>/Mode` (1 Charger only, 3 On, 4 Off; permitted modes in `victron.modes`) and `W/<id>/vebus/<inst>/Ac/In/1/CurrentLimit` (limits `victron.current_limit_a`; `max` 16 A according to the type plate, `min` `TODO_MEASURE` → current limit locked until then). The function `victron_write_topic` knows no other topics.
- Only on user operation (tap twice), only with `victron.control: true` (default `false`), at most every `min_interval_s`, never with the Cerbo disconnected; pending commands expire when the connection is lost.
- Confirmation by reading back within `confirm_s`; otherwise the message "MultiPlus did not accept the change" (switch on the unit, BMS, panel). Current limit only if `CurrentLimitIsAdjustable = 1`.
- Location: module `victron_ctl` (pure C, tests `tests/unit/test_victron_control.c`); the user interface has the mode switch on "Battery & power" and the current limit in the expert view (MultiPlus).
- Power saving: allow Modem Sleep of the C6; align the keepalive interval with it.

---

## 6. Safety rules (with tests, before any hardware release)

| No. | Rule |
| --- | --- |
| S1 | First action after every start, before UI and network: K1–K4 off (SM-H-001), H1–H4 de-energised. Within 500 ms after reset. |
| S2 | K1 and K2 never at the same time. Change of direction only after 300 ms with both off. |
| S3 | The roof relay drops out if no run message comes from the user interface for 300 ms (finger lifted while holding, STOP or touch during tap operation, touch fault, UI task hangs) or if 60 s run time per movement is reached (profile). In tap operation, the user interface confirms the movement every 100 ms until end position, STOP or any touch. After a stop caused by a lock or a timeout, a new tap or a new press is required. |
| S4 | Opening the roof is locked while the vehicle is moving (edge counter DI6, threshold in the profile). Closing remains permitted. If opening is in progress when the vehicle starts moving: stop immediately. |
| S5 | If the SM-I-009 fails (3 consecutive I²C errors): DI values `stale`, roof locked, message. |
| S6 | Fridge: minimum run time 2 min, minimum pause 3 min (profile). |
| S7 | Heater level: switch the H relays one at a time, 50 ms interval. |
| S8 | Never switch the display off or enter Light Sleep while the roof is moving. |
| S9 | A failure of the Cerbo changes nothing for roof, fridge and heater. |
| S10 | ESP-IDF task watchdog on `io` and `logic` (1 s). If a task hangs: restart; S1 then applies. |
| S11 | If the SM-H-001 fails (3 consecutive I²C errors): roof locked, message, keep trying to switch off K1/K2. Open point: does the card offer a relay shutdown when communication stops? If yes, enable it with 1 s. |

Every rule has at least one host test in `tests/safety/`, named after the number (`test_s3_roof_hold_timeout.c`).

**Release and output type per channel (profile):** `release.roof/fridge/heater` (false = measurement pending) and `outputs.<channel>.drive` (`relay_plus`, `relay_ground`, `open_drain`, `dry_contact` or `TODO_MEASURE`). A channel switches only with release **and** a confirmed output type; otherwise it stays off and the function runs only in the simulator. Test: `tests/safety/test_release_gate.c`, `tests/unit/test_fridge.c`.

---

## 7. Function modules

Content as in version 1.0, chapter 7. Summary:

### 7.1 Roof (`roof`)
- Inputs DI1 (T32b/15), DI2 (T32b/14), driving from DI6, ignition DI10. Outputs K1 (T32b/11), K2 (T32b/12); which direction K1/K2 mean is defined as `outputs.roof_a/b.meaning` in the profile (`TODO_MEASURE`, O6).
- **Tap operation** (`roof.tap_to_run`, decision by Daniel): one tap moves the roof to the end position; during the movement a red STOP button replaces both buttons, and every touch stops immediately. Tap operation only with a measured truth table and direction; otherwise holding (hold-to-run) as fallback.
- Moves only with ignition on (`roof.require_ignition`, like the original). Opening locked while driving (S4).
- **Pump run-on** (`roof.pump_afterrun_s`, `TODO_MEASURE`): change of direction only after the run-on; during the run-on "Pump running on" applies and the display does not switch off (S8). Without a measured value, only the 300 ms from S2.
- Truth table in the profile (`roof.truth_table`, `TODO_MEASURE`). Without a table: position `unknown`, holding only.
- **Acceptance:** S2, S3, S4 green. In the simulator: tap Open → K1 on, STOP visible; end position → off.

### 7.2 Fridge (`fridge`)
Evidence and open points: `docs/FRIDGE.md`. Measurement tasks: `docs/MEASUREMENTS.md`.
- **Separate parts:** temperature (raw voltage AI1 → ohms → °C with quality and timestamp), thermostat, cooling request as output K3, diagnostics T32b/9.
- **Thermostat:** on at `temp ≥ setpoint + fridge.on_above_c`, off at `temp ≤ setpoint − fridge.off_below_c`, setpoint range `fridge.target_min_c … target_max_c`. **None of these values is substantiated for the E153; all are set to `TODO_MEASURE`**; without them the thermostat requests nothing ("Thermostat not calibrated"). The simulation values (1.5 / 1.0 °C, 1–10 °C) are only in `profiles/sim/`.
- G817 without a measured characteristic curve: no temperature, raw value only. `open`/`short`/`stale`/`uncalibrated` → no request (after the S6 minimum run time), message.
- **Request ≠ output ≠ compressor:** the thermostat demand, the output actually driven (only with release and confirmed output type) and the compressor status are kept separately. The compressor status is "unknown" as long as there is no feedback.
- **Diagnostics T32b/9:** level changes are always recorded raw. A decoder runs only with a selected profile (`fridge.diag_decoder`) and measured polarity. The existing decoder `secop_hypothesis` (1–5 pulses of approximately 250 ms each, approximately 4 s pause, code after two identical sequences) is a hypothesis, not a vehicle protocol; code 6 is unsubstantiated.
- **Restart:** request off, S6 minimum pause applies. **Data loss:** handled like a sensor fault. No old commands: commands come only through the internal queue.
- Display "Cooling requested", never "Compressor running".
- **Acceptance:** S6; `tests/unit/test_fridge.c` (unconfirmed profile does not switch, request and output separate, data loss, restart, raw recording without decoder); decoder test with synthetic sequences for the hypothesis.

### 7.3 Parking heater (`heater`)
- K4 = S+ (T6ap/3), DI4 = operating indicator (T6ap/2); assignment still to be measured.
- Phases `off` → `start` → (DI4 on) `heating` → (off) `afterrun` → (DI4 off) `off`. `start` without DI4 after 120 s → `fault`.
- **10 levels** (Daniel, SSP 329). Setpoint via T2p/1–T2p/2. Source values with a reference exist only for level 1 = 333 Ω, 5 = 839 Ω, 10 = 1993 Ω (Pekaway forum, no evidence from the vehicle); intermediate values are earlier estimates and are not used (`heater.level_ohm`, `docs/MEASUREMENTS.md` 2). Which relay combination gives which level (`heater.level_bits`) follows only from measurement and the ladder design; until then the ladder stays de-energised and the level stays fixed.
- Display in levels until `heater.level_to_c` is calibrated.
- **Acceptance:** S7; phase changes in the simulator including run-on.

### 7.4 Tanks, 7.5 Temperatures, 7.6 Vehicle, 7.7 Energy
As in version 1.0. Change in 7.6: speed via the edge counter of the SM-I-009, window 1 s, "moving" at or above `speed.moving_min_edges`.

### 7.8 Climate with Bluetooth interior sensors (`climate`, planned)

Decision by Daniel, 23 December 2026: interior temperature sensors are received over Bluetooth Low Energy directly by the main processor board (ESP32-C6 of the Viewe board), not through the Cerbo. Status: planned; not part of milestones M1 to M8. Device code only after the hardware is on the bench (CLAUDE.md).

Background: the heater J604 regulates with its own sensor G18 (wiring diagram Nr. 62/2), which is connected only to J604. The E153 lines carry no interior temperature (`docs/measurements/2026-12-22/README.md`, section 4.1). The unit therefore needs its own interior sensors to regulate the temperature where people are.

- **Reception:** passive BLE advertisements only; no pairing, no connection, nothing is sent to the sensors. The ESP32-P4 has no radio; Bluetooth runs on the ESP32-C6 of the Viewe board, with the host on the P4 (O29).
- **Formats:** BTHome v2 and Ruuvi data format 5. The sensor model is open (O30). Encrypted BTHome only with the key in the profile.
- **Profile:** `climate.sensors[]` with address, format and role (for example `living`, `bed`, `outside_check`); no address in the code. `climate.stale_s` and `climate.step_interval_s` in the profile (`TODO_MEASURE` until set).
- **Quality:** each value carries the time of the last reception. Older than `climate.stale_s`: quality `stale`, display grey, correction off. Sensor battery low: message.
- **Control (cascade):** the heater keeps its own loop. While the heater is in phase `heating`, `climate` changes the heater level by one step at most every `climate.step_interval_s`, between a lower and an upper level set by the user, so that the selected sensor approaches the target temperature. `climate` never switches the heater on or off; on/off remains a user operation or a schedule set by the user. S7 applies to every level change. Requires O23 (control direction and levels) and `release.heater`.
- **Fallback:** without a valid sensor value the heater stays at the level set by the user. A failure of Bluetooth or of the sensors changes nothing else.
- **Presence (proposal Daniel, 23 December 2026):** an optional presence sensor, also received over BLE where possible (BTHome motion or occupancy). Uses: lower heater level while the vehicle is unoccupied (setback within the user limits, never off and never on), and waking the display. A motion sensor (PIR) does not see people who are asleep or sitting still; "unoccupied" may therefore only be concluded from a sensor that detects stationary people (for example mmWave radar) or after a time set by the user, and never at night unless the user enables it. Sensor type open (O31). Presence values stay in the unit and are not sent to the Cerbo or to the web interface history.
- **Further uses, once the sensors are available:** night setback and pre-heating by time, frost warning together with G249, condensation warning from the humidity.
- **Learning (proposal accepted by Daniel, 23 December 2026):** the unit learns parameters from the sensor values during operation, without a connection and without new firmware. The algorithms are fixed in the firmware; only parameters are learned and kept in non-volatile memory (NVS).
  - *Heating behaviour:* time from one interior temperature to another per heater level and outside temperature (G249). Use: pre-heating so that the target temperature is reached at a time set by the user.
  - *Level to temperature:* steady-state temperature at each sensor per heater level. Use: `heater.level_to_c` per sensor position.
  - *Cooling behaviour:* rate of temperature loss with the heater off, per outside temperature. Use: frost warning with lead time.
  - *Fridge curve:* with a sensor placed in the fridge compartment, pairs of sensor temperature and G817 raw value give a proposal for `curves.g817`.
  - *Rules:* learning changes comfort parameters only, never the S rules, the user limits or the rule that `climate` never switches the heater. Every learned value has bounds in the profile (`climate.learn.*`); values outside are rejected. Each learned value is marked "learned" with the number of data points and the date, is shown in the expert view and can be reset to the profile value. Below a minimum number of data points the profile value applies and the display shows "not learned yet". Calibration curves (`curves.*`) are never overwritten silently: the unit shows the proposed curve and the user adopts it with one confirmation; the adopted curve is written to the profile with source "learned" and the date.
  - *Not covered by learning:* new functions and new sensor types need new firmware; it is installed through the web interface (OTA, M9), without a cable. The profile can be changed through the web interface without new firmware (`webui`).
  - *Code structure:* the estimators are pure C with the clock as a parameter and are tested on the host with recorded data.
- **Code structure:** the advertisement decoder (bytes in, values with quality out) and the `climate` module are pure C and tested on the host; the scan runs in device code and delivers raw advertisements through the queue.
- **Power:** scan duty cycle as low as the update interval allows; part of O19.

---

## 8. Measuring mode (`measure`)

As in version 1.0, chapter 8, with these changes:
- Storage on microSD (`/sdcard/measure/<date>.csv`), profile changes in LittleFS with backup.
- DI edges with timestamp from the edge counter and from polling (20 ms); 1 ms resolution only if the interrupt of the SM-I-009 is used.
- Evaluation with `tools/plot_measure.py` on the Mac. Download files via the web UI.
- Relays locked as long as `measure.outputs_locked` is set.

---

## 9. User interface (LVGL)

Template: the current web interface from v1, stored in `ui/reference/web_v1/` (demo https://danielsaeuberli.github.io/California-camping-unit/). Adopt layout, colours, navigation and texts from there and rebuild them in LVGL; `ui/reference/Camping_Unit_Oberflaeche_v2.html` is the older click prototype. No web technology on the device.

- Overview as in v1: at the top the wide tile "Battery & power" (battery graphic, status per situation, charging source chip and 230 V chip) and fridge; at the bottom heater, water, roof.
- Pages as in v1: Battery & power (battery, charging per device, MultiPlus with mode switch), Fridge, Heater, Water, Roof, Settings (brightness, Day/Night/Automatic, return time), Expert view with Signals, Connector T32b, MultiPlus, Connection, Network (on-screen keyboard), Measuring mode. Language German/English in the settings as in v1 (texts from `ui/i18n/de.json` and `en.json`; decimal comma in German, decimal point in English).
- Day/night: colours of the v1 web interface; "Automatic" = night when the dashboard lighting (58d) is switched on.

- Canvas 1280 × 480 landscape: header 64 px, content 416 px.
- Navigation: Overview (6 tiles) → detail page → "‹ Overview". Gear icon → Settings → Expert view with the tabs Signals / Connector T32b / MultiPlus / Connection / Measuring mode.
- Return to the overview after 1/2/5 min without user operation (default 2 min), never while the roof is moving.
- Button sizes: plus/minus 112 px, on/off 88 px high, roof buttons full height, otherwise at least 52 px.
- One accent colour; green/yellow/red only for states. Day and night scheme, automatic switching via 58d.
- Texts from `ui/i18n/de.json` and `en.json`, converted into C tables at build time. No texts in the C code.
- Font: generate with `lv_font_conv`, including ä ö ü Ä Ö Ü ° – ‹ and fixed-width digits.
- Roof buttons: a tap starts the movement; the user interface sends the run message at 100 ms intervals until end position, STOP or touch; in the fallback, holding works only as long as the finger stays on the screen (basis for S3).
- First touch after wake-up: buzzer, display on, no operation triggered.
- Brightness: the slider has an effect only if the panel can be dimmed; otherwise on/off (dimming not needed).

**Acceptance:** Every page of the prototype runs in the host simulator. State changes appear within 200 ms. On the device at least 30 frames/s during page changes.

---

## 10. Operating states and power saving

The firmware always runs. No shutdown, no wake MCU.

| State | Entry | Display | Exit |
| --- | --- | --- | --- |
| `drive` | 15a on | on, night mode via 58d | 15a off → `active` |
| `active` | touch, 15a off | on | 60 s without user operation (setting) → `idle` |
| `idle` | – | off, backlight off | touch or 15a on |

- In `idle`, Light Sleep between the cycles as far as the control cycle allows; Modem Sleep of the C6.
- Undervoltage (Cerbo voltage, otherwise AI8 < threshold in the profile, 60 s): cooling request off, message, display stays off. Heater run-on is never interrupted.
- Measure and document the quiescent current in `idle` (hardware O19).

---

## 11. Repository

```
camping-unit/
  CLAUDE.md
  README.md
  docs/            HARDWARE.md, SOFTWARE_SPEC.md, E153_Pin_Check_Nr133.md
  profiles/        t6-california-a8l-2018.json (+ JSON schema)
  firmware/        ESP-IDF project: main/, components/, sdkconfig.defaults, partitions.csv
  host/            simulator and tests (CMake), hal_sim, display_sdl
  tests/           unit/, safety/
  ui/              reference/Camping_Unit_Oberflaeche_v2.html, i18n/de.json + en.json, fonts/
  tools/           plot_measure.py, i18n_gen.py
```

`make test` (host), `make sim` (simulator), `make build` / `make flash` (device).

---

## 12. Milestones

| M | Content | Done when |
| --- | --- | --- |
| M1 | Repository skeleton, profile and schema, `signals`, `modules`, `safety` with host tests, simulator with LVGL via SDL, overview and one detail page | `make test` green, `make sim` shows overview and roof detail, S1–S4 green as tests |
| M2 | Complete user interface in the simulator, i18n, font, day/night | **done** (1 November 2026): all pages of the v1 web interface operable in the simulator |
| M3 | Device: board bring-up, display (Viewe component), touch, backlight | user interface on the device, touch works, start-up time measured |
| M4 | Drivers SM-I-009, SM-H-001, setpoint ladder on the bench; Cerbo MQTT via WLAN | raw values in the expert view, Victron values from the real Cerbo |
| M5 | Measuring mode, SD logger, calibration assistant, web UI with file download | measurement drive with the original E153 possible |
| M6 | (Daniel) measurements on the vehicle, fill in the profile | no `TODO_MEASURE` in mandatory fields |
| M7 | Operating states, Light Sleep, undervoltage | `idle` quiescent current measured and documented |
| M8 | Switching functions heater, fridge, roof; all S tests green | each function released individually on the vehicle |
| M9 | OTA, event log, refinement | installation version 2.0 |

M1 and M2 run without hardware and can start immediately.

---

## 13. Open points

| No. | Question | Default until clarified |
| --- | --- | --- |
| O2 | Does J1029 regulate on its own? | Thermostat in the firmware |
| O5 | Is A11 still installed? | Log DI5 only |
| O6 | Truth table of the roof, levels of all inputs/outputs | From measuring mode |
| O7 | Characteristic curves G817, G249, G120, G126, heater setpoint | `TODO_MEASURE`, "not calibrated" |
| O8 | D+ on T32b/29? | Log only |
| O11 | Undervoltage threshold | 11.8 V for 60 s |
| O15 | Viewe: MIPI version with touch, touch INT, backlight on/off, init sequence 6.8" | `display_t` interface, fallback `display_nhd68` |
| O16 | Assignment of the DSI connector and 5 V supply of the board | Viewe schematic |
| O17 | SM-H-001: address, own pull-ups, 3.3 V from the header, relay shutdown without communication (S11) | Sequent repository and schematic |
| O19 | Quiescent current of the P4 with WLAN | Measure in M7 |
| O20 | Plug the SM-H-001 directly onto the header of the board? | Mounted separately until clarified |
| O21 | Fridge: type of compressor electronics, levels T32b/9 and T32b/10, G817 characteristic curve, setpoint range and hysteresis of the E153 | `TODO_MEASURE`, simulation only (`docs/FRIDGE.md`) |
| O22 | Output type per channel (K1–K4): +12 V, ground, open drain, potential-free contact | `drive: TODO_MEASURE`, channel does not switch |
| O23 | Heater setpoint: resistance per level, control direction, ladder design | Ladder de-energised (`docs/MEASUREMENTS.md` 2) |
| O29 | Bluetooth LE on the Viewe board: BLE through the ESP32-C6 with the host on the P4 (ESP-Hosted), coexistence with WLAN to the Cerbo, current with scanning | `climate` without sensors; heater at the user level |
| O30 | Interior sensor model (BTHome v2 or Ruuvi format 5, temperature and humidity, battery life, number and positions) | none selected |
| O31 | Presence sensor: type (PIR motion or mmWave radar for stationary people), BLE format, position | no presence function |
