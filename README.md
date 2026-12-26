# Artfight-Punkterechner

**Live:** https://sirjakolben.github.io/artfight-punkterechner/

## Idee und Motivation
Beim jährlichen Artfight auf dem Kunst-Server zeichnen zwei Teams Charaktere des jeweils anderen Teams. Die Punkte pro Bild werden nach einem festen Schema berechnet (Style, Shading, Color, Body pro Charakter, dazu Background, Thema und Friendly-Fire-Abzug pro Bild). Das von Hand zu rechnen ist fehleranfällig – die Web-App soll es live im Browser erledigen und das Ergebnis zum Posten kopierbar machen.

Artfight 2026/27 läuft in den Winterferien (Dez. 2026 / Jan. 2027), Teams: **Winterwald vs. Eiswüste**. Die App selbst bleibt neutral (keine Team- oder Jahresanzeige), damit sie auch in späteren Jahren nutzbar ist.

## Stand
11.12.2026: Projekt angelegt, Feature-Spec geschrieben.
12.12.2026: Eigene Referenzzeichnung fürs Handy-Layout eingearbeitet (Tabs Drawing/Painting/3D, Body-Wegweiser mit Silhouette, Charakter-Anzahl, Ergebnisleiste); am PC Karten nebeneinander.
12.12.2026: Erste Version von `index.html` gebaut: alle Karten, Pfad-Linie, Handy- und PC-Layout, Kopieren als Formelzeile. Body-Figuren sind noch Platzhalter (Pille, Kreis). Rechnung mit 8 Testfällen geprüft. Offene Fragen stehen in der Spec.

12.12.2026: Body-Grafiken (Mensch, Chibi) vom Nutzer eingebaut. Repo öffentlich, GitHub Pages aktiv, Discord-Activity-Anbindung mit Application ID 1581136509048848408.
13.12.2026: Bild-Karte nach neuer Skizze (Background-Leiste, Knöpfe, Story +5), Team-Zeile entfernt, Schild-Schrift immer über der Linie.
17.12.2026: Design als SVG für Figma exportiert (Handy + PC), damit es dort neu gestaltet werden kann. Export-Skript und SVGs liegen im Google-Drive-Ordner `Artfight26/Artfight-Punkterechner/`.
23.12.2026: Erste Design-Übernahme aus dem Prototyp von fehliqs (https://fehliqs.github.io/Artfight-calculator/): dunklere Hintergründe, heller Kopfbereich mit Platz für den Banner, Schriften Luckiest Guy (Überschriften, freie Alternative zu Poster Cut Neue) und Inter (im Repo unter `schriften/`), am PC ab 1280px rechts eine Punkte-Spalte mit Aufschlüsselung.
23.12.2026: Bildkarten Drawing/Painting/3D statt Tabs (wie Prototyp), Achteck-Knöpfe mit Punktestreifen; Design-Arbeit jetzt in FigCraft (per KI angebunden).
24.12.2026: Neuer Knopf-Stil aus eigenem FigCraft-Entwurf für alle Knöpfe, mit „?“-Erklärung an jeder Reihe. Nur noch zwei Karten: Style (inkl. Background) und Bild (Charakteranzahl, Body, Extras). Statt roter Pflicht-Umrandung ist jetzt das Einfachste vorausgewählt (Rough Sketch, No Shading, Monochrome, No Background). Die gezeichnete Pfad-Linie ist entfernt.
26.12.2026: Fertiger Banner (Winterwald vs. Eiswüste) im Kopfbereich eingebaut (`grafiken/banner.webp`).
26.12.2026: Bilder in den Style-Karten aus der Style-Übersicht 2025: Drawing = Kugel mit Flat Shading, Painting = Kugel in Farbe, 3D = 3D rough (gleich danach ersetzt durch gerenderte graue Kugel, Skript `Skripte/ball3d.py` im Drive).

## Weg und Quellen
- Anforderungen und Schaubild des Punkteschemas 2025 vom Nutzer, Claude-Code-Sitzung `6406b88b-b231-4c31-976d-421c84afe960` (Projektstart).
- Spec: [docs/feature-spec.md](docs/feature-spec.md)
- Schema-Vorlage: [docs/punkteschema-vorlage-2025.webp](docs/punkteschema-vorlage-2025.webp)
- Layout-Referenz Handy (eigene Zeichnung): [docs/referenz-handy.webp](docs/referenz-handy.webp)

## Aufbau
- `backup-vor-knopfstil.html` – Sicherung des Stands vor dem einheitlichen Knopf-Stil (13.12.2026), live aufrufbar; exakter Stand auch als Git-Tag `backup-vor-knopfstil` / Branch `backup/vor-knopfstil`
- `index.html` – die App ohne Build; oben `SCHEMA`, `DISCORD` und `GRAFIKEN` (auch Banner) zum Anpassen
- `schriften/` – Inter und Luckiest Guy als WOFF2, Lizenzen in `LIZENZ.md`
- `grafiken/` – Body-Figuren (Mensch je Body-Auswahl, Chibi an/aus) Banner und Style-Bilder (`art-*.webp`) als WebP
- `docs/` – Spec und Vorlage
- `CLAUDE.md` – Hinweise für Claude

## Nächste Schritte
1. Offene Fragen klären (Bedeutung „Im Thema“, Story-Bonus genau +5?).
2. Im Discord Developer Portal URL Mappings + Activity-Einstellungen setzen, App auf dem Server installieren.
3. Auf echtem Handy und in Discord testen (v. a. Kopieren).
