# Artfight-Punkterechner

Web-App: Punkte für Artfight-Angriffe berechnen. `index.html` + `grafiken/`, nur Browser, Oberfläche Deutsch, handytauglich.

## Dateien
| Datei | Inhalt | lesen wenn |
|---|---|---|
| `index.html` | App; oben `SCHEMA` + `DISCORD` + `GRAFIKEN`, darunter UI-Code | jede Umsetzungsaufgabe |
| `grafiken/` | Body-Figuren (WebP) | Grafiken tauschen |
| `docs/feature-spec.md` | Punkteschema, Features F, UI U, Technik T, Testfälle, offene Fragen Q | jede Umsetzungs- oder Feature-Aufgabe |
| `docs/referenz-knoepfe.webp` | Nutzerskizze einheitlicher Knopf-Stil | Knöpfe/Schilder ändern |
| `docs/referenz-bild-karte.webp` | Nutzerskizze Bild-Karte = Optik-Vorgabe | Bild-Karte ändern |
| `docs/referenz-handy.webp` | Nutzerzeichnung Handy-Layout = Optik-Vorgabe | UI bauen oder Optik prüfen |
| `docs/punkteschema-vorlage-2025.webp` | Schaubild 2025 = Schema-Werte | Schemawerte prüfen |
| `backup-vor-knopfstil.html` | Sicherung alter Stand (Punktboxen), nicht weiterentwickeln | nur auf Nachfrage |
| `README.md` | Projekt-Doku für Menschen | Stand/nächste Schritte nachtragen |

## Regeln
- Testen: `python3 -m http.server 8765 --directory .` → `http://127.0.0.1:8765/`; Rechnung über `window.Rechner.berechne` mit Testfällen aus spec prüfen.
- Werte nur in den Konfig-Blöcken (spec T2), nie im UI-Code. Keine Team-/Event-Anzeige (spec E10).
- Offene Fragen (spec Q) nicht selbst entscheiden; Vorschlag umsetzen nur, wenn Nutzer zugestimmt hat oder dort „Vorschlag“ als Default steht, und im Bericht nennen.
- Erledigte Fragen in spec als entschieden eintragen.
