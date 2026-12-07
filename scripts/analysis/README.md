# Analyse-Skripte

Ausführliche Beschreibung der Verfahren: [DOKUMENTATION.md](../../DOKUMENTATION.md)

Teil der automatischen Pipeline:

- `level_analysis.R`: Bereinigung der Wasserstände (Grenzwert, gleitender Median, Spike-Filter, Nahecho)
- `event_detection.R`: Ereigniserkennung mit Plausibilitätsfiltern und RADOLAN-Abgleich
- `correlate_events.R`: Filtert bestätigte Ereignisse und schreibt das Ereignisarchiv fort
- `retrospective_event_analysis.R`: Tägliche Auswertung der gesamten Historie, Excel-Ereignisliste
- `lag_analysis.R`: Zeitversatz zwischen Niederschlag und Wasserstand
- `check_sensor_health.R`: Meldet Stationen ohne Daten seit mehr als 24 h
- `check_risk.R`: Starkregenrisiko aus Vorhersage und bisherigen Ereignissen

Einzelauswertungen (manuell, nicht Teil der Pipeline):

- `analyze_experiment.R`: Laborversuche mit dem Testsensor (Wasserbaulabor 2)
- `analyze_recent_events.R`: Schnellauswertung der Ereignisse der letzten 3 Tage
- `correlate_schillerschule.R`, `schillerschule_comparison.R`: Vergleich mit Niederschlagsdaten der Station Schillerschule
- `wasserstrasse_false_readings.R`, `wasserstrasse_echte_ereignisse.R`, `wasserstrasse_combined_events.R`: Untersuchung der Nahecho-Fehlmessungen an der Wasserstraße (Ergebnis umgesetzt in `scripts/utils/nahecho.R`)
