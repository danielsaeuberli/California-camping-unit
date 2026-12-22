# Cali Camping Unit – Parts list and sources

As of 2 November 2026. Items, quantities and budget prices from [HARDWARE.md](HARDWARE.md) chapter 3 (version 2.1); in case of discrepancies, HARDWARE.md applies. Prices are budget values in CHF, not quotations. Shop links researched on 2 November 2026; prices and stock levels may differ. "(search)" leads to a search at the retailer, otherwise to a product page.

Status: **Order** = model is fixed. **Clarify first** = "Confirm", "Request", "Check", "Coordinate" or "Planned" in HARDWARE.md; resolve the open question (O number) before ordering. **Do not order** = value depends on a missing measurement.

| Item | Group | Component | Model | Qty | CHF | Status | Where to buy | Note |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| 1 | Computer | ESP32-P4 board with C6, Ethernet, 2-lane DSI | Viewe ESP32-P4-Pi-VIEWE | 1 | 18.00 | Order | [Viewe (manufacturer)](https://viewedisplay.com/)<br>[Documentation and schematics (Gitee)](https://gitee.com/VIEWESMART/ESP32-P4-Pi)<br>[AliExpress](https://www.aliexpress.com/w/wholesale-ESP32-P4-Pi-VIEWE.html) (search) | 17.99 USD in the Viewe shop, approximately 33 USD including shipping on AliExpress (as of March 2026) |
| 3 | Computer | microSD 32 GB High Endurance | A1 | 1 | 18.00 | Clarify first | [Galaxus](https://www.galaxus.ch/de/search?q=microSD%2032GB%20High%20Endurance) (search) | Check card slot on the board |
| 4 | Computer | RTC battery or rechargeable cell | matching the board | 1 | 6.00 | Clarify first | – | Check RTC on the board; type only after that |
| 5 | Display | 6.8" 480×1280 IPS, MIPI DSI, CTP via I²C | Viewe, order number requested | 1 | 45.00 | Clarify first | [Ask Viewe](https://viewedisplay.com/) | O15. Not the HDMI version UEDX48128068L-HMD-H that is listed by retailers |
| 6 | Display | FPC or intermediate cable board ↔ display | Viewe | 1 | 5.00 | Clarify first | [Ask Viewe](https://viewedisplay.com/) | O15; length per installation |
| 11 | I/O | Home Automation HAT | Sequent SM-H-001 | 1 | 80.00 | Clarify first | [Sequent Microsystems](https://sequentmicrosystems.com/products/home-automation-raspberry-pi-hat) | Planned; remote mounting (O17, O20) |
| 12 | Power | DC/DC 12 → 5 V, 3 A, low quiescent current | Pololu D36V28F5 | 1 | 30.00 | Clarify first | [Pololu #3782](https://www.pololu.com/product/3782)<br>[EXP Tech (DE)](https://exp-tech.de/en/products/5v-32a-step-down-voltage-regulator-d36v28f5)<br>[Opencircuit (NL)](https://opencircuit.shop/Product/5V-3.2A-Step-Down-Voltage-Regulator-D36V28F5) | Proposal. 5.3–50 V input, 3.2 A, quiescent current maximum 3 mA according to Pololu; check efficiency at low load (O19) |
| 13 | I/O | 16 LV digital inputs (3–24 V) | Sequent SM-I-009 | 1 | 60.00 | Clarify first | [Sequent Microsystems](https://sequentmicrosystems.com/products/sixteen-lv-digital-inputs-card-for-raspberry-pi) | Planned; address 0x27, interrupt pin (O17) |
| 14 | Heater | 4-channel relay module, separate COM/NC/NO | Purecrea 420053 | 1 | 12.90 | Clarify first | [Bastelgarage](https://www.bastelgarage.ch/4-channel-relay-module)<br>[Digitec](https://www.digitec.ch/en/s1/product/purecrea-4-channel-relay-module-development-boards-kits-34239687) | CHF 12.90 at Bastelgarage. Does it switch with 3.3 V logic? (O18) |
| 15 | Controls | Buzzer 5 V + transistor | Active piezo | 1 | 4.00 | Order | [Distrelec](https://www.distrelec.ch/de/search?q=Piezo%20Summer%20aktiv%205V) (search)<br>[Bastelgarage](https://www.bastelgarage.ch/search?search=buzzer) (search) |  |
| 16 | Heater | Precision resistor, base of the setpoint ladder | Metal film 0.1 % | 1 | 4.00 | **Do not order** | – | Value only after measuring T2p per level (O23). 1750 Ω is an unvalidated draft |
| 17 | Heater | Precision resistors, segments H1–H4 | Metal film 0.1 % | 1 | 8.00 | **Do not order** | – | Same as above; 27.4 / 54.9 / 110 / 237 Ω belong to the unvalidated draft |
| 18 | Vehicle | Mating connector T32b | VW, read coding on the E153 | 1 | 35.00 | Clarify first | [VW parts trade](https://www.ebay.de/sch/i.html?_nkw=T32b%20Stecker%20California) (search) | Part number after photo of the housing |
| 19 | Vehicle | MQS contacts/repair wires | 32 + 6 spare | 38 | 83.60 | Order | [eBay: VW repair wire MQS](https://www.ebay.de/sch/i.html?_nkw=VW%20Reparaturleitung%20MQS) (search)<br>[VW garage (part number)](https://www.oemwolf.com/) | Select part number to match the connector; 000979009E is not reliably MQS |
| 20 | Vehicle | Mating connector T6ap complete | VW | 1 | 18.00 | Clarify first | [VW garage](https://www.ebay.de/sch/i.html?_nkw=VW%206%20polig%20Stecker%20Standheizung) (search) | Heater, ignition |
| 21 | Vehicle | Mating connector T2p complete | VW | 1 | 10.00 | Clarify first | [VW garage](https://www.ebay.de/sch/i.html?_nkw=VW%202%20polig%20Stecker%20Reparatursatz) (search) | Heater setpoint |
| 22 | Breakout | 8-pin panel feed-through | Phoenix DFK-MSTB 2,5/8-GF-5,08 | 5 | 110.00 | Order | [Distrelec](https://www.distrelec.ch/de/search?q=DFK-MSTB%202%2C5%2F8-GF-5%2C08) (search)<br>[RS Online](https://de.rs-online.com/web/p/leiterplattensteckverbinder/2205083) | X1–X4 T32b, X5 T6ap + T2p |
| 23 | Breakout | 8-pin mating connector | Phoenix MSTB 2,5/8-STF-5,08 | 10 | 100.00 | Order | [Distrelec](https://www.distrelec.ch/de/search?q=MSTB%202%2C5%2F8-STF-5%2C08) (search)<br>[element14](https://cn.element14.com/phoenix-contact/mstb-2-5-8-stf-5-08/-8-12awg/dp/2671289) | 5 inside, 5 outside |
| 24 | Wiring | FLRY-B 0.35 mm², coloured | Metres | 25 | 30.00 | Order | [Conrad](https://www.conrad.ch/de/search.html?search=FLRY-B%200%2C35) (search)<br>[Distrelec](https://www.distrelec.ch/de/search?q=FLRY-B%200.35) (search) | Signal wires |
| 25 | Wiring | FLRY-B 1.0 mm² red/brown | Metres | 5 | 10.00 | Order | [Conrad](https://www.conrad.ch/de/search.html?search=FLRY-B%201%2C0) (search) | Supply, ground |
| 26 | Wiring | Wire markers 01–32 + heat-shrink tubing | Set | 1 | 22.00 | Order | [Conrad](https://www.conrad.ch/de/search.html?search=Kabelmarkierer%20Ziffern) (search) | Labelling on both ends |
| 27 | Wiring | Micro-Fit service connector 12-pin | Molex Micro-Fit 3.0 | 3 | 36.00 | Order | [Distrelec](https://www.distrelec.ch/de/search?q=Molex%20Micro-Fit%2012) (search) | Modules separable; order housing, pin header and contacts together |
| 28 | Power | ATO fuse holder + 7.5 A | Inline | 1 | 12.00 | Order | [Conrad](https://www.conrad.ch/de/search.html?search=Flachsicherungshalter%20inline) (search) | F1, dedicated supply line, not via SH21 |
| 29 | Power | Load-dump TVS | Littelfuse SLD15-018 | 1 | 22.00 | Clarify first | [Littelfuse](https://www.littelfuse.com/products/overvoltage-protection/tvs-diodes/automotive-tvs-diodes/sld/sld15-018)<br>[Digi-Key](https://www.digikey.ch/en/products/detail/littelfuse-inc/SLD15-018/4556561)<br>[Octopart (price comparison)](https://octopart.com/part/littelfuse/SLD15-018) | Bidirectional, 15 V standoff, P600. Match the clamping voltage to the converter (item 12, maximum 50 V input); lead time in some cases 12 weeks |
| 30 | Power | Reverse-polarity protection 10 A | Ideal diode module | 1 | 35.00 | Clarify first | [Pololu Ideal Diode 4–60 V](https://www.pololu.com/search?query=ideal+diode+reverse+voltage+protector) (search)<br>[RobotShop (12 A version)](https://eu.robotshop.com/products/pololu-ideal-diode-reverse-voltage-protector-4-60v-12a) | Proposal: Pololu module 10 A or 12 A (LM74700-Q1); check heat at continuous current |
| 36 | Service | Panel USB-C extension | with cap | 1 | 18.00 | Order | [Distrelec](https://www.distrelec.ch/de/search?q=USB-C%20Einbaubuchse%20Panel%20Kappe) (search) | Flashing, service |
| 41 | I/O | I²C cable to both Sequent cards | LiYCY 4×0.25 mm² + 2×20 adapter | 1 | 15.00 | Clarify first | [Conrad](https://www.conrad.ch/de/search.html?search=LiYCY%204x0%2C25) (search) | maximum approximately 30 cm; pull-ups 2.2 kΩ (O17) |
| 42 | Network | Patch cable Cat 6, flat | Length per installation | 1 | 8.00 | Order | [Galaxus](https://www.galaxus.ch/de/search?q=Patchkabel%20Cat6%20flach) (search) | P4 ↔ camper router |
| 43 | Measurement | Measurement network: pull-ups, dividers, BAT54S | Metal film 0.1 %, assortment | 1 | 12.00 | Order | [Distrelec](https://www.distrelec.ch/de/search?q=BAT54S) (search) | AI1–AI8 |
| 44 | Power | ATO fuse holder + 2 A | Inline | 1 | 6.00 | Order | [Conrad](https://www.conrad.ch/de/search.html?search=Flachsicherungshalter%20inline) (search) | F2, COM K1–K4 |
| | | **Subtotal** | | | **873.50** | | | |
| | | Contingency 15 % | | | 131.03 | | | |
| | | **Planning budget** | | | **1004.53** | | | |

Of this, orderable now (status Order): CHF 469.60.

## Test bench (not in the vehicle)

| Part | Purpose | CHF | Where to buy |
| --- | --- | ---: | --- |
| Laboratory power supply 0–15 V / 5 A | Unit on the bench, test undervoltage | available? | [Galaxus](https://www.galaxus.ch/de/search?q=Labornetzteil%2015V%205A) (search) |
| Test board: 8 toggle switches (12 V), 4 potentiometers 0–2 kΩ, 4 LEDs | Simulate DI, tank sender/NTC and K1–K4 | 25.00 | [Bastelgarage](https://www.bastelgarage.ch/) |
| USB logic analyser 8 channels (optional) | Record pulses and truth table | 20.00 | [Galaxus](https://www.galaxus.ch/de/search?q=Logic%20Analyzer%208%20Kanal) (search) |
| USB power meter or shunt measurement 12 V | Measure quiescent current (O19) | 25.00 | [Galaxus](https://www.galaxus.ch/de/search?q=USB%20Leistungsmesser) (search) |

## Notes from the research

- Item 1: 17.99 USD in the Viewe shop, approximately 33 USD including shipping on AliExpress (as of March 2026, [CNX Software](https://www.cnx-software.com/2026/03/27/esp32-p4-pi-viewe-raspberry-pi-esp32-p4-esp32-c6-board/)).
- Item 5: Retailers list only the HDMI version UEDX48128068L-HMD-H. The MIPI version only on request from Viewe (O15).
- Item 19: The common VW repair wire 000979009E is not reliably identified as MQS. Check the part number on the connector before ordering.
- Item 29: Lead time in some cases 12 weeks. The old v1 link list named SLD15U-017; according to HARDWARE.md, SLD15-018 (bidirectional) applies.
- Not yet budgeted (quantity after survey of the installation space): items 31–35 and 37–40, guide value approximately CHF 400, see HARDWARE.md.
