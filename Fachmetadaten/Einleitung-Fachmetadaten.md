# Fachspezifische Metadaten

## Hierarchische Metadatensätze

Entsprechend des Konzepts zu einer hierarchischen Annotierung von Datensätzen könnten fachspezifische Metadatensätze ebenfalls hierarchisch angeordnet sein. Beispielsweise könnten Daten aus der Genomsequenzierung folgende Metadaten-Ebenen enthalten:

- Kern-Metadatensatz
  - Metadatensatz für Biologische Daten
    - Metadatensatz für Molekularbiologische Daten
      - Metadatensatz für Daten aus der Genomsequenzierung

während Daten aus der Proteomik die folgenden Metadaten-Ebenen enthalten würden:

- Kern-Metadatensatz
  - Metadatensatz für Biologische Daten
    - Metadatensatz für Molekularbiologische Daten
      - Metadatensatz für Daten aus der Proteomik

Diese beiden Datensätze würden also über mehrere Ebenen hinweg die gleichen "Schnittmengen"-Metadatensätze enthalten, bis sie sich entsprechend der verwendeten Fächersystematik aufspalten (in diesem Fall auf der tiefsten Ebene).

Dies erfordert für jede Fachdisziplin:

- Eine Aufstellung der vorhandenen Metadatenstandards
- Eine Zuordnung der Metadaten in diesen Standards zu den unterschiedlichen Ebenen der zugrunde liegenden Fächersystematik
- Eine Bildung der Schnittmengen dieser Metadaten, um für jede Ebene der zugrunde liegenden Fächersystematik einen Metadatensatz zu erstellen

## Fächersystematik

Eine bereits vorhandene Fächersystematik, die hier zugrunde liegt ist die [DESTATIS Systematik der Fächergruppen, Lehr- und Forschungsbereiche und Fachgebiete](https://www.destatis.de/DE/Methoden/Klassifikationen/_inhalt.html). Die hier verwendete [Version](./DESTATIS_Faechersystematik2023.pdf) wurde 2024 veröffentlicht.

## Organisation von diesen Ordner

Die Unterordnernamen entsprechen der Fächersystematik und enthalten erste Auflistungen von vorhandenen Metadatensätzen, beispielsweise für [Mathematik und Naturwissenschaften](04-MatheNaturwiss/340_Mathematik.md).
