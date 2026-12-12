# Feedback Zwettler (Korrektur 23.11.2026), Umsetzung in der deutschen Fassung

Stand: 28.11.2026. Sicherung der Fassung vor der Überarbeitung: `thesis/_backup_vor_feedback_GZ/`.
Die englische Fassung (`thesis_en/`) ist noch **nicht** angepasst.
Legende: ✅ umgesetzt · 🟡 umgesetzt, aber mit `\todo{}` im PDF (rot) · ❓ braucht Input von dir

## Zusammenfassende Punkte
| Punkt | Status | Wo |
|---|---|---|
| Material geht kaum auf Bilddaten und Train/Val/Test ein | 🟡 | `material.tex`: Tab. 4.1 (Aufteilung), 4.1.1–4.1.3, Bildstatistik (Tab. 4.2), Beispielraster (Abb. 4.1, 4.2), Testvideo-Tabelle (Tab. 4.3), Versuchsaufbau (Abb. 4.3) |
| Keine Eval zu generierten Bildern / Teilaspekten | ✅ | Helligkeit/Kontrast der Trainingsbilder im Vergleich zu den Testvideos (Tab. 4.2); neue Ablation Objektverfolgung inkl. ID-Wechsel (7.4.2); Heatmap der Parameterreihe (Abb. 7.10); Limitation zu Realismus und Bias (8.3) |
| Algorithmen nicht erläutert (Pseudocode) | ✅ | 5 Algorithmen in `methodik.tex` (Landmarken→Rahmen, Bildgenerierung, Ausschnitt, Zustandsupdate, Klappenentscheidung) + Gleichungen für Graustufen, Ausschnitt, Mittelwert |
| ICH-Form, dramaturgische Wendungen | ✅ | in allen Kapiteln entfernt (Grep auf ich/wir/uns/unser/leider/Achtung = 0 Treffer) |
| Inhalte im falschen Kapitel | ✅ | BA-spezifisches aus Grundlagen → Methodik; Softwareumgebung → Implementierung; Klassennamen/Speicherlecks → Implementierung; Testdatensatz → Material |

## Einzelkommentare im PDF
| Seite (EN-PDF) | Kommentar | Status |
|---|---|---|
| Titel | „Temporally Robust … Using Deep Learning“ (EN-Titel) | ❓ betrifft nur EN-Fassung |
| Titel | Betreuer voller Name laut FH-Homepage | ✅ DI (FH) Dr. Gerald Adam Zwettler, MSc |
| i | Rechte abgetreten (CC-Lizenz) | ✅ `\license{strict}` |
| ii | Eidesstattliche Erklärung EN erlaubt? / Datum | ✅ DE-Fassung hat deutsche Erklärung; ✅ Datum 28.11.2026 |
| iii | Offizielle FH-OÖ-AI-Declaration verwenden | ✅ `aiusagedetails` (FH-Vorlage), Literatursuche: Claude |
| iv–vi | keine List of Figures/Tables/Code | ✅ Abbildungs-, Tabellen-, Algorithmen- und Listingverzeichnis |
| v | Outlook ohne Sub-Kapitel | ✅ |
| vi | kein roter Faden bzgl. Subkapitel | ✅ Überschriften ohne Code/Klammern, Abschnitte neu gegliedert |
| vii | class + localization statt Segmentierung? | ✅ Begründung in 5.6 |
| vii | „tatsächlich 2.0?“ | ✅ 2,01 s |
| viii | „Die vorliegende“ | ✅ |
| 1 | zu direkter Einstieg, zuerst Motivation | ✅ |
| 1 | ICH-Form, „studies“ = Herumprobieren | ✅ |
| 1 | zu konkret, Strategie in Abgrenzung zum Stand der Technik | ✅ |
| 3–6 | Foundation losgelöst vom BA-Kontext, Lehrbuchstil | ✅ BA-Bezüge entfernt |
| 3 | Transfer Learning: Rechenaufwand/GPU | ✅ |
| 3 | „YOLO gut geeignet für diese Arbeit“ hier suboptimal | ✅ nach 5.3 verschoben |
| 4 | schlechte Satzverbindung, „vgl. zuvor“ | ✅ |
| 4 | Kalman „für jede Katze“ = Methodik | ✅ generisch „Objekt“ |
| 4 | Zitat [14, 29] bei Beute-Satz falsch | ✅ Satz entfernt |
| 5 | schlüssige Argumentation für Segmentierung | ✅ 5.6 |
| 5 | Fuzziness / mehrere Klassen | ✅ |
| 5 | Metriken mit Abbildungen | ✅ IoU-Abbildung (Abb. 2.3), Tracking-Ablauf (Abb. 2.1), Ampel-FSM (Abb. 2.2) |
| 6 | Gleichungen referenzieren | ✅ |
| 6 | „mAP50 …“ kein zulässiger Satzanfang | ✅ |
| 8 | Related Work: klar hervorheben, was besser ist | ✅ Vergleichstabelle 3.1 |
| 10 | Material ultra schlecht / Statistik, 4×4-Beispiele, Abmessungen, Kontrast, Tageszeit | ✅ Beute 406/51/50 + 300 Negativbeispiele, Gesichter 8.385/1.665 (kein Test) |
| 10 | Softwareumgebung gehört in Implementierung | ✅ |
| 10 | verwaiste Fragmente / OVERFULL | ✅ 0 Overfull-Warnungen |
| 11 | Illustration Aufbau, Zoom, FOV | ✅ OV5647, 130° FOV, IR-LEDs |
| 13 | technische Details = Implementation | ✅ |
| 13 | Algorithmus zur Rahmenbildung im Detail | ✅ Algorithmus 5.1 |
| 13 | Trainingsaufbau, welche Daten für Training/Test | ✅ Tab. 4.1, 4.1.3 |
| 13 | wie Downscaling, welche Interpolation | ✅ Letterbox, bilinear (5.2) |
| 14 | kein Glück/Unglück, ICH-Form, Wendungen | ✅ |
| 14 | Algorithmus (Bildgenerierung) beschrieben? | ✅ Algorithmus 5.2 |
| 18 | magic numbers (0.56, −0.47, 1.06) | ✅ Gl. 5.2 + Herleitung (Zuschnitt so, dass die Beute vollständig enthalten ist) |
| 20 | Überschrift mit Klammern | ✅ |
| 2x | Schrift 20 % größer | ✅ Ultralytics-Plots größer eingebunden (+25–33 %); Neu-Rendern nicht möglich, `results.csv` fehlen lokal |
| 2x | verwirrende Tabelle mit „–“ | ✅ zwei Tabellen 7.1/7.2 |
| 3x | Tabelle → Chart | ✅ Heatmap Abb. 7.10 |
| 3x | 0,00 s Entscheidungszeit erklären | ✅ Metrikdefinition + Captions |
| 3x | Reihenfolge 12,6 → 0 | ✅ finale Konfiguration jeweils zuerst |
| 3x | Bias/Realismus KI-Bilder | ✅ 8.3 Punkt 1 |
| Lit. | DE oder EN? | ✅ DE-Fassung durchgehend deutsch |
| Lit. | URL → zuletzt besucht | ✅ `urldate` bei allen URLs; ✅ 28.11.2026 |
| Lit. | Jahreszahlen in Klammern / jede Quelle validieren | ✅ Einträge vereinheitlicht, Jahr bei Artikeln ohne Klammern, Primärquelle Zhang et al. 2008 ergänzt |

## Gefundene Abweichungen zwischen Text und Code
- `methodik.tex`: „offizielle Gemini-API“ → `gemini_automator.py` steuert die Weboberfläche; Text jetzt neutral („Algorithmus … fordert Bilder an“).
- Early-Stopping-Patience: Text hatte 10, `src/face_detection/train.py` hat 20 → Text auf 20 geändert. ❓ bitte für den finalen Lauf bestätigen.
- TFLite-Auswertung (`two_stage_track_grayscale_tflite_h30_t0.3.csv`) ist leer (Lauf abgebrochen) → nicht berichtet; Diskussion sagt jetzt, dass der Einfluss der Quantisierung nicht ausgewertet wurde.

## Offene `\todo{}` im PDF
`grep -n todo thesis/*.tex thesis/front/*.tex`
