# Artfight-Punkterechner

Web-App: Punkte für Artfight-Angriffe berechnen. Eine `index.html`, nur Browser, Oberfläche Deutsch, handytauglich.

## Dateien
| Datei | Inhalt | lesen wenn |
|---|---|---|
| `index.html` | App; oben `TEAMS` + `SCHEMA` + `GRAFIKEN`, darunter UI-Code | jede Umsetzungsaufgabe |
| `grafiken/` | Body-Figuren (WebP) | Grafiken tauschen |
| `docs/feature-spec.md` | Punkteschema, Features F, UI U, Technik T, Testfälle, offene Fragen Q | jede Umsetzungs- oder Feature-Aufgabe |
| `docs/referenz-handy.webp` | Nutzerzeichnung Handy-Layout = Optik-Vorgabe | UI bauen oder Optik prüfen |
| `docs/punkteschema-vorlage-2025.webp` | Schaubild 2025 = Schema-Werte | Schemawerte prüfen |
| `README.md` | Projekt-Doku für Menschen | Stand/nächste Schritte nachtragen |

## Regeln
- Testen: `python3 -m http.server 8765 --directory .` → `http://127.0.0.1:8765/`; Rechnung über `window.Rechner.berechne` mit Testfällen aus spec prüfen.
- Werte nur in `SCHEMA`/`TEAMS` (spec T2), nie im UI-Code.
- Offene Fragen (spec Q) nicht selbst entscheiden; Vorschlag umsetzen nur, wenn Nutzer zugestimmt hat oder dort „Vorschlag“ als Default steht, und im Bericht nennen.
- Erledigte Fragen in spec als entschieden eintragen.
