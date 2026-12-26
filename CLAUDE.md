# Artfight-Punkterechner

Web-App: Punkte für Artfight-Angriffe berechnen. `index.html` + `grafiken/`, nur Browser, Oberfläche Deutsch, handytauglich.

## Dateien
| Datei | Inhalt | lesen wenn |
|---|---|---|
| `index.html` | App; oben `SCHEMA` + `DISCORD` + `GRAFIKEN`, darunter UI-Code | jede Umsetzungsaufgabe |
| `grafiken/` | Body-Figuren, Banner, Style-Bilder (WebP) | Grafiken tauschen |
| `schriften/` | Inter + Luckiest Guy (WOFF2, Lizenzen in `LIZENZ.md`) | Schrift tauschen |
| `docs/feature-spec.md` | Punkteschema, Features F, UI U, Technik T, Testfälle, offene Fragen Q | jede Umsetzungs- oder Feature-Aufgabe |
| `docs/referenz-knoepfe.webp` | Nutzerskizze einheitlicher Knopf-Stil | Knöpfe/Schilder ändern |
| `docs/referenz-bild-karte.webp` | Nutzerskizze Bild-Karte = Optik-Vorgabe | Bild-Karte ändern |
| `docs/referenz-handy.webp` | Nutzerzeichnung Handy-Layout = Optik-Vorgabe | UI bauen oder Optik prüfen |
| `docs/punkteschema-vorlage-2025.webp` | Schaubild 2025 = Schema-Werte | Schemawerte prüfen |
| `backup-vor-knopfstil.html` | Sicherung alter Stand (Punktboxen), nicht weiterentwickeln | nur auf Nachfrage |
| `README.md` | Projekt-Doku für Menschen | Stand/nächste Schritte nachtragen |
| Drive `/mnt/gdrive/Farbe im Blut/Artfight26/Artfight-Punkterechner/` | `Skripte/figma-export.py` (+`.js`) → `Figma-Design/*.svg` (Handy 390, PC 1280) | Design nach/aus Figma übernehmen |

## Ablage
Neue Dateien außerhalb des App-Codes (Skripte, Exporte, Entwürfe) in den Drive-Ordner oben, nicht ins Repo.

## Regeln
- Testen: `python3 -m http.server 8765 --directory .` → `http://127.0.0.1:8765/`; Rechnung über `window.Rechner.berechne` mit Testfällen aus spec prüfen.
- Werte nur in den Konfig-Blöcken (spec T2), nie im UI-Code. Farben und Schriften nur als Variable im `:root`-Block unter „Farben“/„Schriften“, Untergruppe per eigenem Kommentar (wird so zu Figma-Variablen exportiert); im CSS nur `var(--…)`. Keine Team-/Event-Anzeige (spec E10).
- Offene Fragen (spec Q) nicht selbst entscheiden; Vorschlag umsetzen nur, wenn Nutzer zugestimmt hat oder dort „Vorschlag“ als Default steht, und im Bericht nennen.
- Erledigte Fragen in spec als entschieden eintragen.
- Nach jeder Änderung an Optik oder Layout Figma-SVGs neu erzeugen: `python3 Skripte/figma-export.py` im Drive-Ordner (Nutzer 23.12.2026), dann in FigCraft (MCP `figcraft`) die SVGs auf eine neue Seite „App-Stand <Datum> (aus dem Code)“ der offenen Datei importieren (`file.import` mit `data`+`name`). Seiten des Nutzers nie ändern; eigene Seite nur ersetzen, solange der Nutzer dort nichts geändert hat, sonst neue Seite. Erzeugt auch `Variablen *.tokens.json` aus `:root`. Neue Schrift → `GOOGLE` in `Skripte/figma-export.js`; neues Layout → `ANSICHTEN` in `figma-export.py` + `Figma-Design/Anleitung.md`.
