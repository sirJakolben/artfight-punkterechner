# Artfight-Punkterechner

## Idee und Motivation
Beim jährlichen Artfight auf dem Kunst-Server zeichnen zwei Teams Charaktere des jeweils anderen Teams. Die Punkte pro Bild werden nach einem festen Schema berechnet (Style, Shading, Color, Body pro Charakter, dazu Background, Thema und Friendly-Fire-Abzug pro Bild). Das von Hand zu rechnen ist fehleranfällig – die Web-App soll es live im Browser erledigen und das Ergebnis zum Posten kopierbar machen.

Artfight 2026/27 läuft in den Winterferien (Dez. 2026 / Jan. 2027), deshalb mit Winter-Look. Teamnamen stehen noch nicht fest (Schneesturm vs. Kaminfeuer, Arktis vs. Tannenwälder oder Eisgeister vs. Weihnachtselfen).

## Stand
11.12.2026: Projekt angelegt, Feature-Spec geschrieben.
12.12.2026: Eigene Referenzzeichnung fürs Handy-Layout eingearbeitet (Tabs Drawing/Painting/3D, Body-Wegweiser mit Silhouette, Charakter-Anzahl, Ergebnisleiste); am PC Karten nebeneinander. Noch kein Code, offene Fragen stehen in der Spec.

## Weg und Quellen
- Anforderungen und Schaubild des Punkteschemas 2025 vom Nutzer, Claude-Code-Sitzung `6406b88b-b231-4c31-976d-421c84afe960` (Projektstart).
- Spec: [docs/feature-spec.md](docs/feature-spec.md)
- Schema-Vorlage: [docs/punkteschema-vorlage-2025.webp](docs/punkteschema-vorlage-2025.webp)
- Layout-Referenz Handy (eigene Zeichnung): [docs/referenz-handy.webp](docs/referenz-handy.webp)

## Aufbau
- `index.html` – die App (folgt), eine einzige Datei ohne Build
- `docs/` – Spec und Vorlage
- `CLAUDE.md` – Hinweise für Claude

## Nächste Schritte
1. Offene Fragen (Q1–Q12 in der Spec) klären, v. a. Friendly-Fire-Berechnung, Rundung, gemischte Charaktere und Teamnamen.
2. `index.html` nach Spec umsetzen.
3. Auf dem Handy testen, ggf. über GitHub Pages veröffentlichen.
