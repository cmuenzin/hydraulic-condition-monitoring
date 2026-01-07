# Hydraulik-Zustandsüberwachung: Datenaufbereitung

Kursprojekt im Bachelor (Herbst 2025): Aufbereitung des
[UCI-Datensatzes „Condition monitoring of hydraulic systems“](https://archive.ics.uci.edu/dataset/447/condition+monitoring+of+hydraulic+systems)
als Grundlage für Predictive Maintenance.

## Ausgangslage

Ein Hydraulik-Prüfstand wurde 2.205-mal je 60 Sekunden gefahren, 17 Sensoren
haben dabei mitgeschrieben (Druck, Temperatur, Durchfluss, Vibration,
Motorleistung, Kühleffizienz). Je nach Sensor mit 1, 10 oder 100 Hz, zusammen
43.680 Messwerte pro Zyklus. Zu jedem Zyklus gibt es fünf Zielgrößen: Zustand
von Kühler, Ventil, Pumpe (Leckage) und Druckspeicher sowie ein Flag, ob das
System stabil lief.

![Rohdaten der ersten fünf Zyklen für Druck, Temperatur, Kühleffizienz und Vibration](docs/img/rohdaten-zeitreihen.png)

## Vorgehen

`prep_corrected.py` verdichtet jede Zeitreihe pro Zyklus auf acht Kennwerte
(Mittelwert, Median, Standardabweichung, Minimum, Maximum, 25- und
75-%-Quantil, Spannweite). Aus 43.680 Messwerten werden so 136 Features. Das
Skript berechnet dazu Statistiken, eine Korrelationsmatrix und die Mutual
Information der Features zum Kühlerzustand und legt alles unter `out/` ab.

Die Notebooks gehen tiefer: `01_data_exploration.ipynb` prüft fehlende Werte,
Plausibilität und Korrelationen, `02_data_exploration.ipynb` ergänzt einen
Qualitätscheck der Rohdaten vor der Aggregation und eine Feature-Auswahl
(die zehn wichtigsten Features je Zielgröße).

## Ausführen

Die Sensordaten liegen nicht im Repo. Die 17 `.txt`-Dateien aus dem
UCI-Download gehören nach `data/`, die Zielgrößen (`profile.txt`) liegen
schon unter `docs/`.

```bash
pip install -r requirements.txt
python prep_corrected.py
```
