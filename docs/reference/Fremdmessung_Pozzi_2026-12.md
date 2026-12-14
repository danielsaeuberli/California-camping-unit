# Fremdmessung M. Pozzi (erhalten Dezember 2026)

Quelle: E-Mail von Matteo Pozzi an Daniel, Dezember 2026. Gemessen an einem T6 California mit
**manuellem Dach**. Modelljahr und FIN-Bereich unbekannt (nachgefragt).
Nur Messwerte am Fahrzeug; Angaben zu seiner eigenen Hardware und Firmware sind bewusst nicht aufgenommen. Heizung: Eberspächer Airtronic M D3 Plus (seine Angabe).

**Einordnung:** Alle Werte stammen von **einem fremden Fahrzeug** und sind **nicht von uns
nachgeprüft**. Evidenzklasse **Q** (Quelle mit Fundstelle), nicht **M**. Sie engen offene Punkte ein,
ersetzen aber keine Messung an unserem Fahrzeug. **Kein Wert wird ins Profil
`profiles/t6-california-a8l-2018.json` übernommen**; `TODO_MEASURE` bleibt.

## 1. Steckerbezeichnungen

Matteo nennt die Stecker A1, A2, A3. Die Pins und Aderfarben passen zu unseren VW-Bezeichnungen:

| Matteo | vermutlich (Nr. 133) | Grund | Stand |
| --- | --- | --- | --- |
| A1 | T6ap | A1-3 ws/ge = S+, A1-2 ge/gr = Betriebsanzeige; gleiche Farben wie T6ap/3, T6ap/2 | **bei ihm nachgefragt** |
| A2 | T32b | A2-10 = Kühlanforderung (T32b/10), A2-16/17 = Aussenfühler (T32b/16/17 = G249) | dito |
| A3 | T2p | A3-1/A3-2 = Sollwert Heizung (T2p/1–2) | dito |

## 2. Heizung (J604)

| Punkt | Seine Angabe | Unsere Prüfung |
| --- | --- | --- |
| S+ (A1-3, ws/ge) | +12 V vom Bedienteil; Eingang ca. 4,4 kΩ, ca. 7–8 mA | **widersprüchlich:** 12 V / 4,4 kΩ ≈ 2,7 mA. Nachgefragt |
| Betriebsanzeige (A1-2, ge/gr) | ca. +12 V bei laufender Heizung, steigt ca. 15 s nach S+ | – |
| Sollwertleitung (A3-1/A3-2) | Steuergerät speist ca. 4,9 V über ca. 2,06 kΩ ein | Quellenmodell, ergibt R = 2,06 kΩ · U / (4,9 V − U) |
| Spannung am Original | 0,7 V (Stufe 1), 1,7 V (Stufe 5), 2,5 V (Stufe 10) | nachgerechnet 343 / 1094 / 2146 Ω, passt zu seinen Werten |
| Widerstand je Stufe | ca. 344 / 738 / 1100 / 2150 Ω für Stufe 1 / 4 / 5 / 10 | Stufe 5 weicht vom Forumswert 839 Ω ab (Stufe 1: 333, Stufe 10: 1993). Andere Zählung oder Heizungsversion? Nachgefragt |
| Kurzschluss Sollwert | Heizung schaltet aus | – |

## 3. Kühlbox

| Punkt | Seine Angabe | Unsere Prüfung |
| --- | --- | --- |
| A2-10 (T32b/10) | High-Side: Bedienteil legt +12 V an | Stützt die Entwurfsannahme «+12 V», belegt sie aber nicht für unser Fahrzeug (O22) |
| Last an A2-10 | 42,7 kΩ gegen Masse bei gezogenem Stecker | bei 12 V ca. 0,3 mA |
| Direkt +12 V an A2-10 | Kompressor startet | – |
| Thermostat | Das Bedienteil ist der Thermostat; Stufen 1–7 sind Schaltschwellen, keine Sollwertleitung zur Kühlbox | passt zum Modell in v2 (`fridge_step`); Schwellen je Stufe fehlen weiter |
| Kompressor | Secop BD35F über J1029 | – |
| Batterieschutz Secop | auf 9,6 / 10,9 V eingestellt; Unterspannungsabschaltung macht deshalb das Bedienteil | – |
| G817 | NTC 10 kΩ; ein Punkt: 20,7 kΩ bei 9 °C, daraus B ≈ 3950 | Nur ein Punkt, keine Kennlinie. Mit B 3950 ergäben 9 °C 21,2 kΩ (ca. 2 % Abweichung) |

## 4. Tanks und Sensoren

| Sensor | Seine Werte | Bemerkung |
| --- | --- | --- |
| G120 Frischwasser | 6,16 / 2,02 / 0,86 / 0,465 kΩ (leer bis voll) | vier Stufen wie erwartet |
| G126 Abwasser | ca. 6,17 kΩ nicht voll, ca. 0,44 kΩ voll | – |
| G249 Aussen (A2-16/17) | 1,98 kΩ bei 5 °C; R25 ≈ 779 Ω, B ≈ 3870 | ein Punkt; nachgerechnet konsistent (1981 Ω) |
| N162 Shunt | 2 mΩ | von ihm selbst als unbestätigt bezeichnet |

## 5. Messmethode: Diagnosemenü des Original-E153

Zurück-Taste halten und Drehknopf ca. 2 s drücken, dann «Diagnose» → «Hardware List». Zeigt
die Rohwerte AN0–AN5. Damit lassen sich Tank- und Temperaturfühler am eingebauten Original
ablesen, ohne Leitungen zu trennen. Zuordnung AN0–AN5 zu den Pins ist offen.

## 6. Was das für unsere offenen Punkte heisst

| Punkt | Wirkung |
| --- | --- |
| O22 / K1 Ausgangsart Kühlbox | starker Hinweis auf High-Side +12 V, Last ca. 0,3 mA. Profil bleibt `TODO_MEASURE` |
| MESSBLATT 2: Zuordnung T6ap/2, /3 | bei einem Fahrzeug: T6ap/3 = S+, T6ap/2 = Betriebsanzeige (falls A1 = T6ap) |
| O23 Heizungs-Sollwert | Quellenmodell 4,9 V / 2,06 kΩ; Stufen 2–3 und 6–9 fehlen; Stufe 5 widersprüchlich |
| O7 Kennlinien | Startwerte für G120, G126; je ein Punkt für G817 und G249 |
| O21 Kühlbox | Thermostat ohne Sollwertleitung; Kompressor Secop BD35F (zweite Quelle) |
| Dach (O6) | keine Aussage, manuelles Dach |
