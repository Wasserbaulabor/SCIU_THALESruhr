# SCIU THALESruhr - Sensor Data Management

**[Live-Dashboard & Interaktive Karte](https://anihot.github.io/SCIU_THALESruhr/)**

<table>
<tr>
<td width="60%" valign="top">

<!-- LATEST_EVENTS_START -->
### 🔹 Wetterausblick (48h)
**Leichter bis mäßiger Regen vorhergesagt.**

*(Zeitraum: 31.12. 15:00 bis 02.01. 14:00)*

- Temperatur: **6.1°C** (Min: 1°C | Max: 6.1°C)
- Summe: **25.1 mm** | Max: **3.6 mm/h**
- Max. 6h: **11.8 mm**

*Quelle: Open-Meteo (DWD)*



### 🛠 Sensor-Status-Check

✅ Alle Sensoren senden planmäßig Daten (letzte 24h).


## 🔔 Aktuelle Ereignisse (Letzte 24-30h)
*Stand: 2026-12-31 14:57:35 CET*

Es wurden **1** neue potenzielle Ereignisse erkannt.

|station                 |start_time          | peak_level_cm| duration_min|event_type                                      |
|:-----------------------|:-------------------|-------------:|------------:|:-----------------------------------------------|
|Wasserstraße_Springorum |2026-12-30 23:00:00 |            NA|          120|Ereignis erkannt (Nahecho, Pegel nicht messbar) |

### 📈 Aktuelle Plots der betroffenen Stationen
#### Station: Wasserstraße_Springorum
![Plot Wasserstraße_Springorum](data/output/plots/Wasserstraße_Springorum_merged_export_cleaned.png)


---

<!-- LATEST_EVENTS_END -->

</td>
<td width="40%" valign="top">

<p align="center"><b>📍 Sensor-Netzwerk</b></p>

<img src="data/output/sensor_static_map.png" alt="Static Sensor Map" width="100%">

<p align="center">🔗 <b><a href="https://htmlpreview.github.io/?https://github.com/anihot/SCIU_THALESruhr/blob/main/data/output/sensor_map.html" target="_blank">Interaktive Karte anzeigen</a></b><br>(mit 24h Sensor-Daten Plots)</p>

</td>
</tr>
</table>

---

Dieses Repository erfasst und bewertet automatisch die Messdaten des Sensornetzes von **THALESruhr Transferprojekt 1** (Hochschule Bochum, Lehrgebiet Wasserbau und Hydromechanik). Radar-Füllstandssensoren an Tiefpunkten im Straßenraum von Bochum und Hattingen messen den Abstand zur Fahrbahn. Die Pipeline holt die Messwerte aus dem NIVUS DataKiosk, bereinigt sie, erkennt Überflutungsereignisse, gleicht sie mit Radarniederschlag des DWD (RADOLAN) ab und veröffentlicht die Ergebnisse auf dem Dashboard.

📘 **Wie alles funktioniert (Ablauf, Algorithmen, Schwellenwerte, Dateien): [DOKUMENTATION.md](DOKUMENTATION.md)**

## Aufbau

| Ordner | Inhalt |
| --- | --- |
| `.github/workflows/` | Automatische Abläufe in GitHub Actions |
| `scripts/api/` | Datenabruf: NIVUS DataKiosk, DWD RADOLAN, Open-Meteo |
| `scripts/analysis/` | Bereinigung, Ereigniserkennung, Abgleich mit Niederschlag, Risiko, Sensorstatus |
| `scripts/visualization/` | Grafiken, interaktive Karte, Zeitreihen |
| `scripts/automation/` | README-Aktualisierung, Tagesbericht, lokale Hilfsskripte |
| `scripts/utils/` | Gemeinsame Funktionen (Nahecho-Erkennung) |
| `data/metadata/` | Stationsliste mit Koordinaten, dauerhaftes Ereignisarchiv |
| `data/raw/` | Rohdaten je Station |
| `data/processed/` | Bereinigte Daten, Zwischenergebnisse, Berichte |
| `data/output/` | Grafiken, Karte, Ereignisliste (Excel), Laborgrafiken |
| `docs/` | Dashboard (GitHub Pages) |

## Automatischer Betrieb

Der Workflow „Fetch Nivus Sensor Data“ läuft alle 6 Stunden (00, 06, 12, 18 Uhr UTC). Neue Sensordaten werden einmal täglich (06-Uhr-Lauf) und zusätzlich bei Regenvorhersage abgerufen. Ereigniserkennung, Risikoabschätzung, README und Dashboard werden bei jedem Lauf aktualisiert. Nach jedem erfolgreichen Lauf wird ein Statusbericht per E-Mail verschickt, bei vorhergesagtem Starkregen zusätzlich eine Warnung.

Benötigte Repository-Secrets: `NIVUS_API_KEY`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `NOTIFICATION_EMAIL`.

Der obere Teil dieser README (Wetterausblick, Sensorstatus, neue Ereignisse) wird automatisch erzeugt und nicht von Hand bearbeitet.

## Projekt

THALESruhr Transferprojekt 1 „Resilienz gegen Wasser-Extremereignisse“, gefördert durch das BMFTR im Rahmen der Bund-Länder-Initiative „Innovative Hochschule“. Hochschule Bochum, Lehrgebiet Wasserbau und Hydromechanik (Prof. Dr.-Ing. Christoph Mudersbach).
