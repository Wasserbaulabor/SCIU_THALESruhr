# Visualisierung

Teil der automatischen Pipeline:

- `plot_sensors.R`: Statische Grafiken der letzten Tage je Station
- `generate_interactive_map.R`: Leaflet-Karte mit 7-Tage-Grafiken im Popup
- `plot_full_timeseries.R`: Gesamte Zeitreihe je Station mit Niederschlag und Nahecho-Phasen
- `plot_events.R`: Grafik je Ereignis (6 h vor bis 2 h nach dem Ereignis)

Manuell:

- `generate_static_map.R`: Statische Übersichtskarte für die README
- `plot_experiment.R`, `plot_experiment_2.R`: Grafiken der Laborversuche (Ausgabe in `data/output/experiments/`)
- `plot_radolan_example.R`: Beispielkarte RADOLAN-Niederschlag
- `plot_schillerschule.R`: Vergleichsgrafiken Station Schillerschule
- `plot_wasserstrasse_episodes.R`: Nahecho-Phasen an der Wasserstraße
