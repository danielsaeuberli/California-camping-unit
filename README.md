# Cali Camping Unit (v2)

Replacement for the camping control panel E153 in a VW T6 California (MY 2018).
**v2:** one ESP32-P4 board (Viewe ESP32-P4-Pi-VIEWE) controls roof, fridge and heater and
shows the 1280 × 480 touch UI in LVGL. The previous Raspberry Pi/XIAO design is on branch
[`v1`](../../tree/v1).

**Demonstrator:** https://danielsaeuberli.github.io/California-camping-unit/ – the firmware UI
compiled to WebAssembly with the simulator panel (simulated values). The old v1 web UI:
https://danielsaeuberli.github.io/California-camping-unit/v1/

Start with `CLAUDE.md`, `docs/SOFTWARE_SPEC.md`, `docs/HARDWARE.md`. Open work: `docs/TODO.md`.

## Open measurements on the vehicle

Nothing switches in the real profile until these are measured. **No pin value has been measured on our
vehicle yet**; first raw readings of the diagnostic menu are in [`docs/measurements/2026-12-22/`](docs/measurements/2026-12-22/). Details and blank fields: [`docs/MEASUREMENTS.md`](docs/MEASUREMENTS.md).
Pins: T32b = 32-pin, T6ap = 6-pin, T2p = 2-pin at the E153.

| Function | Pins | Still missing | External hint (one other vehicle) |
| --- | --- | --- | --- |
| Fridge | T32b/10, /9, /7–8 | Demand output level and current (off, on, cooling); diagnostic line D; G817 curve (3+ points); switching temperatures per level | T32b/10 drives a 74 Ω relay coil, approximately 160 mA; G817 one point |
| Heater | T2p, T6ap/2–3 | Setpoint resistance for all ten levels; which pin is S+ and which the operating indication; S+ current; temperature per level | T6ap/3 = S+; levels 1, 5, 10 calculated from voltages |
| Roof | T32b/11, /12, /14, /15 | Command level and polarity; feedback truth table in all four states; pump run-on time. One roof sensor on our vehicle is defective and must be repaired first | none (manual roof) |
| Vehicle | T32b/3, /27–30, T6ap/4 | Speed pulses per km; 86s, D+, 15a; which 58d line is fitted | none |
| Tanks, sensors | T32b/16–21, /25–26 | G120 per level, G126 switching direction, G249 curve, shunt N162 value and sign | G120 four levels, G126 two values, G249 one point |

External hints: [`docs/reference/External_Measurements_Pozzi_2026-12.md`](docs/reference/External_Measurements_Pozzi_2026-12.md)
(M. Pozzi, single vehicle, not confirmed). Most values have to be measured with the original E153 plugged in
and running, by back-probing from the wire side of the connectors. The roof can only be measured on a van
with the electric roof. Measurements from other T6 Californias (MY 2016–2019) are welcome, with vehicle and method.

## Build

Host (macOS/Linux) needs CMake ≥ 3.20, Ninja, a C compiler, Python 3 and SDL2
(`brew install cmake ninja sdl2` / `apt install cmake ninja-build libsdl2-dev`).
Dependencies (LVGL 9.2.2, Unity 2.6.0, cJSON 1.7.18) are fetched at pinned versions.

```
make test       # logic and safety tests on the host (Unity)
make sim        # simulator: device UI 1280 × 480 plus a control panel (ignition, driving, DI, AI)
make sim-shot   # headless screenshots into build/
make build      # firmware, needs ESP-IDF >= 5.4 with ESP32-P4 support (idf.py)
make flash
```

The simulator uses `profiles/sim/sim-overrides.json`: invented values so every function can be
shown, marked «Simulation» in the UI. The real profile `profiles/t6-california-a8l-2018.json`
keeps every unmeasured value as `TODO_MEASURE`; with it nothing switches
(`build/host/camping_sim --profile real`).

## Layout

```
docs/       SOFTWARE_SPEC.md, HARDWARE.md, FRIDGE.md, MEASUREMENTS.md, PARTS_LIST.md, TODO.md, reference/
profiles/   vehicle profile (JSON + schema), sim overlay
firmware/   ESP-IDF project: main/, components/ (logic shared with the host, ui, device stubs)
host/       host build: tests, LVGL/SDL simulator, hal_sim
tests/      unit/, safety/ (one file per S rule)
ui/         reference/ (web_v1 = current UI template), i18n/de.json, fonts/
tools/      i18n_gen.py, gen_fonts.sh
```
