# Algorithmusfreie soziale Medien

**Wie die Kurationslogik des Feeds wahrgenommene Autonomie und Nutzungsverhalten beeinflusst**

Mini-Masterarbeit im Modul *Wissenschaftliches Projekt*, M.Sc. Medieninformatik, TH Brandenburg, WS 2026/27
Ferdinand Stadler

## Aufbau

| Pfad | Inhalt |
|---|---|
| `main.tex` | Hauptdokument (Präambel, Titelseite, Kapitelreihenfolge) |
| `kapitel/` | Ein `.tex` pro Kapitel |
| `literatur.bib` | Literatur (biblatex, APA 7) |
| `abbildungen/` | Abbildungen; `experimentdesign.tex` ist die TikZ-Quelle von Abb. 4.1 |

## PDF erzeugen

Voraussetzung: TeX-Distribution (z. B. MacTeX) mit `latexmk` und `biber`.

```bash
latexmk -pdf main.tex
```

In VS Code mit der Extension *LaTeX Workshop*: Datei speichern, das PDF wird automatisch gebaut.

Arbeitsnotizen (orange TODO-Kästen) blendet `\notesfalse` in `main.tex` aus.

## KI-Nutzung

Der Einsatz von KI-Werkzeugen ist in Abschnitt 1.6 der Arbeit offengelegt.
