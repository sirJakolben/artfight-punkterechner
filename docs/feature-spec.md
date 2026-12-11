# Feature-Spec: Artfight-Punkterechner

Inhalt: Kontext · Punkteschema (S) · Features (F) · Oberfläche (U) · Technik (T) · Testfälle · Nicht-Ziele · offene Fragen (Q)

## Kontext
- Artfight = jährliches Event auf Kunst-Server; Mitglieder in 2 Teams.
- **Angriff** = Bild eines Charakters eines Mitglieds aus dem gegnerischen Team.
- 2026/27: Winterferien (Dez. 2026 / Jan. 2027) → Winter-Theme. Frühere Themes: 2022 Heroes vs. Villains, 2024 Scientists vs. Mages, 2025 Dystopia vs. Utopia.
- Zweck: Teilnehmende wählen Merkmale ihres Angriffs, App berechnet Punkte nach offiziellem Schema.
- Optische und inhaltliche Vorlage: `docs/punkteschema-vorlage-2025.webp` (Schaubild 2025).

## Punkteschema (aus Vorlage 2025)
„/“ in der Vorlage = 0 Punkte.

### S1 Pro Charakter: Pfad durch 4 Stufen, Punkte addieren
| Style | Punkte | weiter zu |
|---|---|---|
| Rough Sketch | 5 | Shading |
| Clean Sketch | 15 | Shading |
| Lineart | 25 | Shading |
| Rough Painting/Render | 20 | Color (kein Shading) |
| Painting/Render | 35 | Color (kein Shading) |
| 3D Rough | 20 | Texture (statt Shading + Color) |
| 3D Clean | 35 | Texture (statt Shading + Color) |

| Stufe | Optionen (Punkte) | weiter zu |
|---|---|---|
| Shading | No Shading 0 · Flat Shading +5 · Detailed Shading +10 | Color |
| Color | Black & White 0 · Greyscale mit/ohne Akzentfarbe +5 · Color +15 | Body |
| Texture | No Texture 0 · Textured +15 | Body |
| Body | Head +5 · Half Body +15 · 3/4 Body +20 · Fullbody +25 · Chibi +15 | Ende |

Ergebnis Charakter: min 10, max 75 (alle drei Max-Pfade ergeben 75 → Plausibilitätsprüfung).

### S2 Pro Bild
- Background: No Background 0 · Simple Background +5 · Detailed Background +15
- Thema: Nicht im Thema 0 · Im Thema +5 (Vorlage 2025: „Utopia vs. Dystopia“; Bezeichnung kommt aus Team-Konfig, Q3)
- Attack (Multiplikator): Normaler Angriff aufs Gegner-Team ×1 · Friendly Fire ×0,75

### S3 Gesamt
`Gesamt = (Σ Charaktere + Background + Thema) × Attack` — Annahme, Q1. Rundung: Q2.

## Features
| ID | Feature | Status |
|---|---|---|
| F1 | Charakter-Karte: Stufen der Reihe nach wählen, je Stufe genau 1 Option; nicht erreichbare Stufen ausgeblendet (z. B. 3D → Shading/Color weg, Texture sichtbar) | entschieden |
| F2 | Style-Wechsel setzt Auswahl in nicht mehr erreichbaren Stufen zurück; erreichbare Auswahl bleibt | Empfehlung |
| F3 | Mehrere Charaktere pro Bild: „+ Charakter“, Karte entfernen; Start mit 1 Karte | Empfehlung (Q4) |
| F4 | Pro-Bild-Block: Background, Thema, Attack | entschieden |
| F5 | Live-Berechnung bei jeder Änderung, ohne Button | entschieden |
| F6 | Aufschlüsselung: jede Auswahl mit Punkten, Zwischensumme pro Charakter, Bild-Boni, Multiplikator, Gesamt | entschieden |
| F7 | Unvollständiger Charakter: Teilsumme zeigen, Hinweis „noch unvollständig“, Kopieren trotzdem möglich mit Markierung | Empfehlung |
| F8 | Button „Ergebnis kopieren“: Klartext mit Aufschlüsselung in Zwischenablage (`navigator.clipboard`, Fallback `execCommand('copy')`), Bestätigung „Kopiert!“ | entschieden; Format Q5 |
| F9 | Button „Zurücksetzen“ | Empfehlung |
| F10 | Optionale Textfelder für Kopiertext: Künstler:in, angegriffene Person, Charaktername | Vorschlag (Q6) |
| F11 | Team-Konfig zentral: Name, Farbe(n), Icon je Team; aktives Team-Paar per eine Zeile umstellbar | entschieden |

### F8 Kopiertext (Entwurf)
```
❄ Artfight 2026/27 – Angriff
Charakter 1: Lineart 25 + Flat Shading 5 + Color 15 + Fullbody 25 = 70
Background: Simple +5
Thema: Im Thema +5
Attack: Normaler Angriff ×1
Gesamt: 80 Punkte
```

## Oberfläche
- **U1 Look nach Vorlage:** dunkler Anthrazit-Hintergrund, goldene Serif-Überschriften, Optionen als blaugraue „Pillen“ mit hellem Punktefeld rechts (Label | Punkte), helle Verbindungslinien zwischen Stufen.
- **U2 Pfad-Hervorhebung:** gewählte Optionen + Linien dazwischen leuchten (Team-Akzent bzw. Gold); nicht gewählte gedimmt.
- **U3 Winter:** Frost-/Eiskanten an Pillen, dezenter Schneefall im Hintergrund, aus bei `prefers-reduced-motion`.
- **U4 Desktop (≥ ~900px):** Stufen als Spalten nebeneinander wie Vorlage, Linien als SVG. Pro-Bild-Block rechts oder darunter.
- **U5 Handy:** Stufen untereinander, Optionen als umbrechende Pillen-Reihe, keine Verbindungslinien (stattdessen Pfeil/Stufen-Nummer). Gesamtpunkte in fester Leiste unten, antippen → Aufschlüsselung; Kopier-Button dort erreichbar. Tap-Ziele ≥ 44px.
- **U6** Oberfläche komplett Deutsch; Schema-Optionen behalten die Vorlagenbegriffe (Lineart, Fullbody …).
- **U7** Bedienbar per Tastatur; Optionen als Radio-Gruppen (Barrierefreiheit gratis).
- **U8 Team-Farben (Vorschlag, in Konfig):** Schneesturm Eisblau / Kaminfeuer Glutorange · Arktis Eisweiß-Cyan / Tannenwälder Tannengrün · Eisgeister Geisterviolett / Weihnachtselfen Rot-Grün.

## Technik
- **T1** Eine Datei `index.html`, Vanilla HTML/CSS/JS, kein Build, kein Framework, kein Backend, kein Login.
- **T2** Am Dateianfang zwei Datenblöcke, getrennt von UI-Code: `TEAMS` (Paare, aktives Paar) und `SCHEMA`. Werte ändern = nur diese Blöcke editieren.
- **T3** `SCHEMA`-Form (Entwurf):
```js
const SCHEMA = {
  character: {
    start: "style",
    steps: {
      style:   { label: "Style", options: [
        { id: "rough-sketch", label: "Rough Sketch", points: 5, next: "shading" },
        { id: "painting",     label: "Painting/Render", points: 35, next: "color" },
        { id: "3d-clean",     label: "3D Clean", points: 35, next: "texture" } /* … */ ] },
      shading: { label: "Shading", options: [ /* … next: "color" */ ] },
      color:   { label: "Color",   options: [ /* … next: "body" */ ] },
      texture: { label: "Texture", options: [ /* … next: "body" */ ] },
      body:    { label: "Body",    options: [ /* … next: null */ ] }
    }
  },
  image: {
    add:      [ { id: "background", label: "Background", options: [...] },
                { id: "theme",      label: "Thema",      options: [...] } ],
    multiply: { id: "attack", label: "Attack", options: [
                { id: "normal", label: "Normaler Angriff", factor: 1 },
                { id: "friendly-fire", label: "Friendly Fire", factor: 0.75 } ] }
  }
};
```
  `next` pro Option bildet den Pfad-Graphen; UI und Rechnung lesen nur `SCHEMA`, keine Stufennamen im Code hart verdrahtet.
- **T4** Reine Rechenfunktion `berechne(zustand, SCHEMA)` → `{ charaktere[], bild[], faktor, gesamt }`; UI und Kopiertext nutzen dieselbe Ausgabe.
- **T5** Externe Abhängigkeiten höchstens Google Font (Serif); Systemschrift-Fallback, App funktioniert offline aus Datei.
- **T6** Hosting: GitHub Pages aus `main` (Empfehlung; bei Free-Konto nur mit öffentlichem Repo).

## Testfälle (Rechnung)
| # | Eingabe | erwartet |
|---|---|---|
| 1 | Lineart + Flat + Color + Fullbody; Simple BG; Im Thema; Normal | 70 + 5 + 5 = 80 |
| 2 | wie 1, Friendly Fire | 80 × 0,75 = 60 |
| 3 | Rough Sketch + No Shading + B&W + Head; kein BG; nicht im Thema | 10 |
| 4 | 3D Clean + Textured + Fullbody | 75 (Shading/Color nicht gefragt) |
| 5 | Painting/Render + Color + Fullbody | 75 |
| 6 | Char A Test 3 (10) + Char B Clean Sketch + Detailed + Greyscale + Half Body (45); Detailed BG; Friendly Fire | (55 + 15) × 0,75 = 52,5 → Q2 |
| 7 | Style Lineart → Shading gewählt → Style auf 3D Rough | Shading/Color weg, Texture offen, Summe nur 20 + Body |

## Nicht-Ziele (erste Version)
- Speichern von Angriffen, Ranglisten, Team-Gesamtstände
- Server-/Discord-Anbindung, Bild-Upload
- Mehrsprachigkeit

## Offene Fragen
| ID | Frage | Vorschlag |
|---|---|---|
| Q1 | Gilt Friendly Fire ×0,75 auf das ganze Ergebnis (inkl. Charaktere) oder nur auf Pro-Bild-Teil? Vorlage: „Ergebnis x 0,75“ | ganzes Ergebnis |
| Q2 | Rundung bei Kommawerten (52,5)? | nicht runden, mit Komma anzeigen |
| Q3 | Was heißt „Im Thema“ 2026/27: Winter allgemein oder Thema des eigenen Teams? Label-Text? | Label aus Team-Konfig |
| Q4 | Gemischtes Bild (gegnerischer + eigener Charakter): Friendly Fire pro Charakter oder pro Bild? | pro Bild wie Vorlage |
| Q5 | Kopierformat: Discord-Markdown (fett, Codeblock) oder Klartext? | Klartext wie F8-Entwurf |
| Q6 | Namensfelder (F10) gewünscht? | ja, optional |
| Q7 | Welches Team-Paar? (Schneesturm/Kaminfeuer · Arktis/Tannenwälder · Eisgeister/Weihnachtselfen) | offen, Konfig-Default Schneesturm/Kaminfeuer |
| Q8 | Schema 2026/27 = Schema 2025 oder Wertänderungen? | Werte aus Vorlage 2025 |
| Q9 | Repo öffentlich machen für GitHub Pages? | offen |
