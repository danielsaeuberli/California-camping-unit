# Camping Unit – working rules

Replacement of the control panel E153 in the VW T6 California (model year 2018). Firmware for an
ESP32-P4 (Viewe ESP32-P4-Pi-VIEWE) in C with ESP-IDF, user interface in LVGL 9.

## Sources of truth
- docs/SOFTWARE_SPEC.md: behaviour, safety rules, milestones
- docs/HARDWARE.md: channel assignment, bill of materials, open points
- docs/E153_Pin_Check_Nr133.md: VW pins and wire colours
- docs/FRIDGE.md: fridge evidence (source/measurement/hypothesis); docs/MEASUREMENTS.md: measurement tasks
- profiles/t6-california-a8l-2018.json: pin assignment and calibration values
If the code and these documents contradict each other, the documents apply. If something deviates,
update docs/ and mention it in the commit.
Documentation in docs/ and in the README is written in English (decision by Daniel, 20 December 2026).

## Safety
- Rules S1–S11 (SOFTWARE_SPEC chapter 6) take precedence over everything else.
- Every S rule has a test in tests/safety/, named after its number.
- Only the io task writes outputs. The UI and the web UI send commands through the queue.
- Never invent a value. If a measured value or a calibration is missing:
  quality "uncalibrated" or "stale", display empty or grey.
- Victron: read; write only vebus/<inst>/Mode (modes from victron.modes) and
  vebus/<inst>/Ac/In/1/CurrentLimit, only on user operation, only with victron.control: true
  in the profile (SPEC 5.1, decision by Daniel, 1 November 2026). No other W/... topics.
- An output switches only with a release (release.*) and a confirmed output type
  (outputs.*.drive); never use design assumptions such as "+12 V" as a device property.
- Simulation values only in profiles/sim/, marked as "Simulation" in the user interface.

## Code
- C11. Logic (signals, modules, safety, profile) without ESP-IDF and without FreeRTOS,
  clock as a parameter, so that it can be tested on the host.
- Hardware only behind interfaces (hal_io_t, display_t, touch_t).
  The display is not confirmed yet; the Newhaven fallback must be possible without changing
  the logic.
- No dynamic memory allocation in the control path after start-up.
- Dependencies through idf_component.yml with pinned versions.

## User interface
- The template is the current web interface from v1: ui/reference/web_v1/ (decision by
  Daniel, 1 November 2026). Adopt layout, colours, navigation and texts.
  ui/reference/Camping_Unit_Oberflaeche_v2.html is the older prototype.
- Texts only from ui/i18n/de.json and ui/i18n/en.json (based on the language files of the
  v1 web interface). Every new text goes into both files with the same placeholders; German in
  Swiss spelling (ss instead of ß). tools/i18n_gen.py generates the C tables and checks
  keys, placeholders and that every character is in the fonts (tools/gen_fonts.sh).

## Workflow
- make test before every commit. Small commits with a clear message.
- Device code (display, touch, Sequent, MQTT) only after Daniel reports
  that the hardware is on the bench.
- Do not guess open hardware questions. Mark them as TODO with a reference to the
  O number from HARDWARE.md.
- At the end of each milestone: a short report on what is finished, what is open,
  and which assumptions were made.
