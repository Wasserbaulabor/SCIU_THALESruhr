# Technische Dokumentation: SCIU THALESruhr

Stand: Dezember 2026

Dieses Repository erfasst und bewertet automatisch die Messdaten des Sensornetzes von THALESruhr Transferprojekt 1 (Hochschule Bochum, Lehrgebiet Wasserbau und Hydromechanik). Radar-Füllstandssensoren an Tiefpunkten im Straßenraum von Bochum und Hattingen messen den Abstand zur Fahrbahn. Steht Wasser auf der Straße, wird dieser Abstand kürzer. Die Pipeline holt die Messwerte, bereinigt sie, erkennt Überflutungsereignisse, gleicht sie mit Radarniederschlag des Deutschen Wetterdienstes ab und veröffentlicht alles auf einem Dashboard.

Diese Datei erklärt, was in welchem Schritt passiert und nach welchen Regeln. Betrieb, Zugänge und Fehlerbehebung sind in der separaten Übergabe-Anleitung beschrieben.

---

## 1. Überblick

```
Datenquellen                 Verarbeitung                          Ergebnisse
────────────                 ────────────                          ──────────
NIVUS DataKiosk  ──►  fetch_nivus.R     ──►  level_analysis.R  ──►  bereinigte Wasserstände
DWD RADOLAN YW   ──►  fetch_radolan.R   ──►  Niederschlag je Sensor (5 min / stündlich)
Open-Meteo       ──►  fetch_forecast.R  ──►  Vorhersage je Sensor

                      event_detection.R ──►  correlate_events.R ──►  Ereignisarchiv
                      retrospective_event_analysis.R (täglich)
                      lag_analysis.R           ──►  Versatz Regen / Wasserstand
                      check_sensor_health.R    ──►  Sensorstatus
                      check_risk.R             ──►  Starkregenrisiko

                      scripts/visualization/   ──►  Grafiken, Karte, Dashboard (docs/)
                      update_readme.R          ──►  README
                      notifications.yml        ──►  E-Mail
```

Alles läuft in GitHub Actions. Es gibt keinen eigenen Server und keine Datenbank: Daten und Ergebnisse liegen als CSV-, Markdown- und HTML-Dateien im Repository und werden bei jedem Lauf automatisch committet.

---

## 2. Zeitplan und Ablauf

Der Workflow `.github/workflows/fetch_data.yml` startet alle 6 Stunden (00, 06, 12, 18 Uhr UTC) und kann unter „Actions“ manuell gestartet werden.

1. **Wettervorhersage holen.** Läuft immer.
2. **Entscheiden, ob neue Sensordaten geholt werden.** Sensordaten und Radarniederschlag werden nur abgerufen, wenn
   - der Lauf im täglichen Fenster 05 bis 09 Uhr UTC liegt (also einmal täglich, beim 06-Uhr-Lauf), oder
   - die Vorhersage Regen enthält, oder
   - der Lauf manuell gestartet wurde.

   So bleiben trockene Tage sparsam, bei Regen wird alle 6 Stunden aktualisiert.
3. **Sensordaten, Radarniederschlag, Bereinigung, Grafiken** (nur wenn Schritt 2 „ja“ ergibt).
4. **Ereigniserkennung und Abgleich mit Niederschlag.** Läuft immer, damit kein Ereignis verloren geht.
5. **Rückblickende Analyse und Fortschreibung des Ereignisarchivs.** Nur im täglichen Fenster.
6. **Sensorstatus, Risikoabschätzung, README, Dashboard.** Läuft immer.
7. **Commit und Push** aller geänderten Dateien als „GitHub Actions“.

Nach jedem erfolgreichen Lauf verschickt `.github/workflows/notifications.yml` einen Statusbericht per E-Mail und, falls nötig, eine Starkregenwarnung.

Zwei weitere Workflows werden nur von Hand gestartet:

| Workflow | Zweck |
| --- | --- |
| `regenerate_plots.yml` | Grafiken und Karte neu erzeugen, ohne neue Daten zu holen (z. B. nach Änderungen an der Darstellung) |
| `retrospective_analysis.yml` | Gesamte Messhistorie neu abrufen und neu auswerten (z. B. nach Änderungen an Filtern oder Schwellenwerten) |

---

## 3. Datenquellen

### 3.1 Sensordaten: NIVUS DataKiosk

`scripts/api/fetch_nivus.R`

- Schnittstelle: `https://datakiosk-api.nivusweb.com/api/v2/`. Anmeldung über das Secret `NIVUS_API_KEY`.
- Das Skript fragt alle Stationen des Kontos ab. Ausgenommen sind Stationen, deren Name mit „2407“ beginnt, und die alte Station „Wasserbaulabor“ (ohne „2“).
- Je Station werden nur die Kanäle **`level`** (Wasserstand, vom Sensor berechnet) und **`distance`** (gemessener Abstand) geladen.
- Neue Werte werden an die vorhandene Datei angehängt: `data/raw/sensor_exports/<Station>_merged_export.csv`.

### 3.2 Niederschlag: DWD RADOLAN YW

`scripts/api/fetch_radolan.R`, `scripts/api/radolan_utils.R`

- Produkt RADOLAN **YW**: Radarkomposit des DWD, 5-Minuten-Auflösung, 1 km Raster, nicht an Bodenstationen angeeicht. Einheit mm je 5 min.
- Quelle: DWD-Opendata, frei zugänglich, kein Zugang nötig. Tagesarchive aus `.../5_minutes/radolan/recent/`, für die letzten Stunden Einzeldateien aus `.../weather/radar/radolan/yw/`.
- Für jede Sensorkoordinate (`data/metadata/sensor_metadata.csv`) wird der Wert der Rasterzelle ausgelesen. Gelesen werden die Binärdateien mit dem R-Paket `dwdradar`.
- Ausgaben:
  - `data/processed/precipitation_at_sensors.csv`: 5-Minuten-Werte, nur die letzten 7 Tage
  - `data/processed/precipitation_hourly_at_sensors.csv`: Stundensummen, dauerhaft
- Bereits verarbeitete Zeitpunkte werden übersprungen, die Dateien wachsen also schrittweise.

### 3.3 Wettervorhersage: Open-Meteo

`scripts/api/fetch_forecast.R`

Stündliche Vorhersage für jeden Sensorstandort, gespeichert in `data/processed/weather_forecast.csv`. Sie wird genutzt, um zu entscheiden, ob Sensordaten geholt werden (Abschnitt 2), für die Risikoabschätzung (Abschnitt 7) und für den Wetterausblick in der README.

---

## 4. Bereinigung der Wasserstände

`scripts/analysis/level_analysis.R` → `data/processed/cleaned_analysis/<Station>_merged_export_cleaned.csv`

Der Sensor liefert den Wasserstand (`level`) direkt. Die Bereinigung entfernt Werte, die nicht von Wasser stammen, in vier Schritten:

1. **Unrealistische Werte.** Werte über 40 cm werden auf 0 gesetzt. Sie entstehen durch Hindernisse im Messstrahl, zum Beispiel hohe Fahrzeuge. Die Grenze lässt sich je Station in `STATION_MAX_LEVEL` ändern.
2. **Gleitender Median über 3 Punkte.** Ersetzt jeden Wert durch den Median aus Vorgänger, Wert und Nachfolger. Einzelne Ausreißer (vorbeifahrende Autos, Erschütterungen) verschwinden, mehrere aufeinanderfolgende erhöhte Werte (echtes Wasser) bleiben erhalten.
3. **Beidseitiger Spike-Filter.** Ein Punkt wird entfernt, wenn er sich von beiden Nachbarn um mehr als 5 cm unterscheidet.
4. **Nahecho-Kennzeichnung** (siehe 4.1).

### 4.1 Nahecho

`scripts/utils/nahecho.R`

Der Sensor an der Wasserstraße misst bei nasser Fahrbahn manchmal statt der freien Strecke zur Straße (etwa 7,15 m) einen festen Abstand von etwa 0,82 m. In diesen Phasen ist kein Wasserstand messbar. Der Zustand zeigt aber zuverlässig an, dass es am Standort nass ist.

- Eine Messung gilt als Nahecho, wenn der Abstand zwischen 0,1 m und dem Stationsgrenzwert liegt (Wasserstraße: 1,0 m). Für diese Messungen wird der Wasserstand auf „fehlend“ gesetzt, und die Spalte `nahecho` wird markiert.
- Nahecho-Messungen mit weniger als 60 min Abstand bilden eine Phase. Phasen mit weniger als 3 Messungen werden ignoriert.
- Weitere Stationen lassen sich in `NAHECHO_STATIONS` ergänzen.

---

## 5. Ereigniserkennung

`scripts/analysis/event_detection.R` → `data/processed/detected_events.csv`

### 5.1 Nulllinie je Station

Jeder Sensor hat eine eigene Trockenlinie. Als Nulllinie dient der häufigste Wasserstandswert der Station (Modus, auf Millimeter gerundet). Alle Schwellen gelten relativ zu dieser Nulllinie. So sind Sensoren mit unterschiedlicher Werkseinstellung vergleichbar.

### 5.2 Ereignisse finden

1. Alle Messungen oberhalb der **unteren Schwelle** (Standard 0,2 cm über Nulllinie) gelten als „erhöht“.
2. Erhöhte Messungen mit weniger als **60 min** Abstand werden zu einem Kandidaten zusammengefasst.
3. Ein Kandidat zählt nur, wenn sein Höchstwert die **obere Schwelle** überschreitet (Standard 0,4 cm über Nulllinie).
4. Je Ereignis werden berechnet: Beginn, Ende, Dauer, Höchstwert (cm über Nulllinie), Zeitpunkt des Höchstwerts, Anstiegs- und Abfalldauer, mittlerer Anstieg (cm/min), Zahl lokaler Spitzen, Plateau-Anteil, Anteil aktiver Messpunkte.

Stationsspezifische Schwellen (`STATION_THRESHOLDS`):

| Station | Obere Schwelle | Untere Schwelle | Mindestanteil aktiver Punkte |
| --- | --- | --- | --- |
| Standard | 0,4 cm | 0,2 cm | 50 % |
| Königsallee Springorum | 0,2 cm | 0,1 cm | 30 % |
| An der Kost | 0,2 cm | 0,1 cm | 30 % |

### 5.3 Plausibilitätsfilter

Ein Kandidat wird verworfen, wenn eine der folgenden Bedingungen zutrifft. Die Filter trennen Wasser von Störsignalen wie Fahrzeugen, Spritzwasser oder Signalketten.

| Prüfung | Grenze | Filtert |
| --- | --- | --- |
| Dauer | unter 5 min oder über 24 h | Einzelspitzen, Dauerstörungen |
| Anstieg bis zum Höchstwert | unter 3 min | sprunghafte Signale |
| Abfall nach dem Höchstwert | unter 3 min | sprunghafte Signale |
| Lokale Spitzen | mehr als 10 je angefangene Stunde | Ketten einzelner Pulse |
| Plateau-Anteil (Werte ≥ 85 % des Höchstwerts) | über 50 % | kastenförmige Signale |
| Anteil aktiver Messpunkte im Zeitfenster | unter Mindestanteil (s. o.) | Ketten einzelner Spitzen mit Nullwerten dazwischen |
| Höchstwert des gleitenden 3-Punkt-Medians | unter 0,2 cm | isolierte Spitzen |

### 5.4 Abgleich mit Radarniederschlag

Für jedes Ereignis wird der RADOLAN-Niederschlag an der Sensorzelle von **3 Stunden vor Beginn bis zum Ende** summiert. Gespeichert werden Summe (mm) und höchste Intensität (mm/h, aus dem höchsten 5-Minuten-Wert × 12).

- `radolan_verified = TRUE`, wenn die Summe größer als 0 ist.
- **Nur bestätigte Ereignisse bleiben erhalten.** Ohne Regen gibt es hydrologisch keine Überflutung, solche Signale gelten als Störung.
- Ausnahme: Der Innensensor „Wasserbaulabor 2“ wird nicht gegen Niederschlag geprüft (`correlate_events.R`).

### 5.5 Sonderfall Wasserstraße

- **Reflexions-Artefakt:** Liegt der Höchstwert an der Wasserstraße zwischen 60 und 100 cm, ist der Wert nicht als Wasserstand verwertbar (Regen erzeugt bei schräger Ausrichtung ein Scheinsignal). Das Ereignis bleibt erhalten, wird aber mit `level_reliable = FALSE` gekennzeichnet.
- **Indirekte Ereignisse über Nahecho:** RADOLAN-Stundenwerte ab 0,1 mm werden zu Regenereignissen zusammengefasst (Lücken bis 3 h, Mindestsumme 0,5 mm). Beginnt ein solches Regenereignis zwischen 3 h vor und dem Ende einer Nahecho-Phase, wird ein Ereignis ohne Wasserstand eingetragen („Ereignis erkannt (Nahecho, Pegel nicht messbar)“). Überschneidet es sich mit einem regulären Ereignis, hat das reguläre Vorrang.

### 5.6 Einordnung

| Ereignistyp | Regel |
| --- | --- |
| Ereignis erkannt (Pegel unzuverlässig) | Reflexions-Artefakt (5.5) |
| Sturzflut-Ereignis | mittlerer Anstieg über 0,5 cm/min **oder** Dauer unter 45 min bei Höchstwert über 2 cm |
| Regenereignis / Natürlich | Höchstwert ab 2 cm |
| Leichter Regen / Unterhalb DWD-Schwelle | alle übrigen (Höchstwert unter 2 cm) |

Hinweis: Der Name der letzten Klasse ist historisch. Sie wird über den **Wasserstand** bestimmt (Höchstwert unter 2 cm), nicht über die Regenmenge. Wie viele Ereignisse tatsächlich bei Niederschlag unterhalb der DWD-Warnschwellen auftraten, lässt sich über die Spalten `max_intensity_mm_h` und `total_precip_mm` prüfen (Schwellen siehe Abschnitt 7).

---

## 6. Ereignisarchiv und rückblickende Analyse

### 6.1 Laufende Fortschreibung

`scripts/analysis/correlate_events.R`

- Filtert die neu erkannten Ereignisse (nur RADOLAN-bestätigte, Labor immer) und überschreibt damit `data/processed/detected_events.csv`. Diese Datei enthält **nur die jüngsten Ereignisse**.
- Hängt neue Ereignisse an das **dauerhafte Archiv** `data/metadata/historical_verified_events.csv` an. Als neu gilt ein Ereignis, wenn die Kombination aus Station und Beginn noch nicht im Archiv steht.

### 6.2 Tägliche rückblickende Analyse

`scripts/analysis/retrospective_event_analysis.R`

Läuft einmal täglich über die **gesamte** Messhistorie mit etwas strengeren Regeln: höchstens 3 h Dauer, höchstens 2 lokale Spitzen. Ereignisse ohne verfügbare RADOLAN-Daten bleiben hier erhalten, damit keine echten Ereignisse verloren gehen. Ergebnisse:

- `data/processed/retrospective_events.csv` und `.md`
- je Station: `data/processed/events_by_station/`
- Ergänzung des Archivs um neue Einträge
- `data/output/all_detected_events.xlsx` (Blätter: alle Ereignisse, Stationsübersicht, 20 intensivste Ereignisse) und `data/output/events_summary_table.md`

---

## 7. Starkregenrisiko

`scripts/analysis/check_risk.R` → `data/processed/risk_report.md`

Die Vorhersage für die nächsten Stunden wird je Sensor mit dessen bisherigen Ereignissen verglichen.

1. **Erfahrungsbasiert:** Aus allen RADOLAN-bestätigten Ereignissen einer Station werden der Median der Regenintensität (mindestens 2 mm/h) und der Median der Regensumme (mindestens 1,5 mm) als Schwellen abgeleitet. Die Summe wird über die typische Ereignisdauer der Station gebildet. Eine Warnung entsteht, wenn die Vorhersage eine der beiden Schwellen erreicht und die Regenwahrscheinlichkeit mindestens 30 % beträgt.
2. **Ersatzweise DWD-Schwellen,** solange für eine Station noch keine Ereignisse vorliegen:

| Stufe | 1 Stunde | 6 Stunden |
| --- | --- | --- |
| 2: Markantes Wetter | 15 mm | 20 mm |
| 3: Unwetter | 25 mm | 35 mm |
| 4: Extremes Unwetter | 40 mm | 60 mm |

Gibt es einen Risikobericht, verschickt `notifications.yml` eine Warnmail.

---

## 8. Weitere Auswertungen

| Skript | Was es tut | Ausgabe |
| --- | --- | --- |
| `scripts/analysis/lag_analysis.R` | Zeit zwischen Regenbeginn (erste Stunde ≥ 0,5 mm/h) und Ereignisbeginn sowie zwischen Regenspitze und Wasserstandsspitze. Werte über 6 h oder unter −60 min werden verworfen. Statistik je Station und Ereignistyp, Regression Versatz gegen Intensität. | `data/processed/lag_analysis.csv`, `lag_report.md`, `data/output/plots/lag_*.png` |
| `scripts/analysis/check_sensor_health.R` | Meldet Stationen, deren letzte Messung älter als 24 h ist. | `data/processed/sensor_health_report.md` |
| `scripts/automation/generate_daily_report.R` | Fasst Status und neue Ereignisse für die tägliche E-Mail zusammen. | `data/processed/daily_summary.md` |
| `scripts/analysis/analyze_experiment.R`, `scripts/visualization/plot_experiment*.R` | Auswertung der Laborversuche mit dem Testsensor (manuell). | `data/output/experiments/` |

---

## 9. Darstellung und Dashboard

| Skript | Ergebnis |
| --- | --- |
| `plot_sensors.R` | Statische Grafiken der letzten Tage je Station (`data/output/plots/`) |
| `generate_interactive_map.R` | Leaflet-Karte mit Sensoren und 7-Tage-Grafiken im Popup (`data/output/sensor_map.html`, `data/output/graphs/`) |
| `plot_full_timeseries.R` | Gesamte Zeitreihe je Station mit Niederschlag und Nahecho-Phasen (`data/output/graphs/<Station>_full.html`) |
| `plot_events.R` | Grafik je Ereignis, 6 h vor bis 2 h nach dem Ereignis (`data/output/event_plots/`) |
| `generate_static_map.R` | Statische Übersichtskarte für die README (manuell, `data/output/sensor_static_map.png`) |
| `update_readme.R` | Schreibt den Bereich zwischen `<!-- LATEST_EVENTS_START -->` und `<!-- LATEST_EVENTS_END -->` in der README neu |

Das Dashboard ist `docs/index.html` und wird über GitHub Pages aus dem Ordner `docs/` veröffentlicht. Die Pipeline kopiert Karte, Grafiken und Ereignisgrafiken bei jedem Lauf nach `docs/`. Die interaktiven Grafiken werden als eigene HTML-Dateien per iframe geladen, damit sich die Skripte von Karte und Grafiken nicht stören.

---

## 10. Dateien im Überblick

| Pfad | Inhalt | Von Hand ändern? |
| --- | --- | --- |
| `data/metadata/sensor_metadata.csv` | Stationsnamen, Koordinaten, Beschriftung | ja, bei neuen Sensoren |
| `data/metadata/historical_verified_events.csv` | Dauerhaftes Ereignisarchiv | nein |
| `data/raw/sensor_exports/` | Rohdaten je Station | nein |
| `data/processed/cleaned_analysis/` | Bereinigte Wasserstände | nein |
| `data/processed/` (übrige) | Zwischenergebnisse und Berichte | nein |
| `data/output/` | Grafiken, Karte, Excel-Liste | nein |
| `docs/` | Dashboard | nur `index.html`, `map.html` |
| `scripts/` | Alle Auswerteskripte | ja |
| `.github/workflows/` | Automatische Abläufe | ja |
| `README.md` | Startseite des Repositorys | nur außerhalb des automatisch erzeugten Bereichs |

Alle CSV-Dateien werden als UTF-8 mit BOM geschrieben, damit Excel Umlaute richtig anzeigt.

---

## 11. Parameter anpassen

| Was | Datei | Variable |
| --- | --- | --- |
| Grenze für unrealistische Werte | `level_analysis.R` | `STATION_MAX_LEVEL` (Standard 0,4 m) |
| Schwellen der Ereigniserkennung | `event_detection.R` | `THRESHOLD`, `LOW_THRESHOLD`, `STATION_THRESHOLDS` |
| Plausibilitätsfilter | `event_detection.R` | `MIN_DURATION_MINS` bis `MIN_ROLLING_MEDIAN` |
| Regen-Vorlauf für den Abgleich | `event_detection.R` | `LEAD_IN_HOURS` (3 h) |
| Nahecho-Stationen und Grenzwerte | `scripts/utils/nahecho.R` | `NAHECHO_STATIONS` und folgende |
| Schwellen der rückblickenden Analyse | `retrospective_event_analysis.R` | Konstanten am Dateianfang |
| Risikoabschätzung | `check_risk.R` | `DWD_THRESHOLDS`, Mindestschwellen 2 mm/h und 1,5 mm |
| Grenze für „Sensor inaktiv“ | `check_sensor_health.R` | `HEALTH_THRESHOLD_HOURS` (24 h) |
| Zeitplan | `.github/workflows/fetch_data.yml` | `cron` |

Nach einer Änderung an Filtern oder Schwellen den Workflow „Retrospective Event Analysis“ manuell starten, damit die gesamte Historie mit den neuen Regeln ausgewertet wird.

---

## 12. Lokale Nutzung

Für Arbeiten am Code kann die Pipeline lokal laufen (R 4.4, Pakete wie im Workflow `fetch_data.yml`). Der API-Schlüssel muss dann als Umgebungsvariable `NIVUS_API_KEY` gesetzt sein. Die Skripte werden vom Hauptordner des Repositorys aus aufgerufen, zum Beispiel:

```
Rscript scripts/api/fetch_nivus.R
Rscript scripts/analysis/level_analysis.R
Rscript scripts/analysis/event_detection.R
```

Unter Windows fasst `scripts/automation/automate_fetch.ps1` die Schritte zusammen.
