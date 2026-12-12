# Feature-Spec: Artfight-Punkterechner

Inhalt: Kontext · Punkteschema (S) · Features (F) · Oberfläche (U) · Technik (T) · Testfälle · Nicht-Ziele · offene Fragen (Q)

## Kontext
- Artfight = jährliches Event auf Kunst-Server; Mitglieder in 2 Teams.
- **Angriff** = Bild eines Charakters eines Mitglieds aus dem gegnerischen Team.
- 2026/27: Winterferien (Dez. 2026 / Jan. 2027) → Winter-Theme. Frühere Themes: 2022 Heroes vs. Villains, 2024 Scientists vs. Mages, 2025 Dystopia vs. Utopia.
- Zweck: Teilnehmende wählen Merkmale ihres Angriffs, App berechnet Punkte nach offiziellem Schema.
- Vorlagen: `docs/punkteschema-vorlage-2025.webp` (Schema-Werte), `docs/referenz-handy.webp` (Layout + Optik, Nutzerzeichnung 12.12.2026).

## Punkteschema (aus Vorlage 2025)
„/“ in der Vorlage = 0 Punkte.

### S1 Pro Charakter: Pfad durch Reihen, Punkte addieren
Style-Optionen sind in 3 Tabs gruppiert (Referenz):

| Tab | Style (Punkte) | folgende Reihen |
|---|---|---|
| Drawing | Rough Sketch 5 · Clean Sketch 15 · Lineart 25 | Shading → Color → Body |
| Painting | Rough Painting/Render 20 · Painting/Render 35 | Color → Body |
| 3D | 3D Rough 20 · 3D Clean 35 | Texture → Body |

| Reihe | Optionen (Punkte); UI-Label laut Referenz in Klammern |
|---|---|
| Shading | No Shading 0 · Flat Shading +5 · Detailed Shading +10 („detailed“) |
| Color | Black & White 0 („Monochrome“) · Greyscale mit/ohne Akzentfarbe +5 („Greyscale“) · Color +15 |
| Texture | No Texture 0 · Textured +15 |
| Body | Head +5 („Portrait“) · Half Body +15 · 3/4 Body +20 · Fullbody +25 („Full Body“) · Chibi +15 |

Ergebnis Charakter: min 10, max 75 (alle drei Max-Pfade ergeben 75 → Plausibilitätsprüfung).

### S2 Pro Bild
- Background: kein 0 · Simple Background +5 („rough“) · Detailed Background +15 („detailiert“)
- Thema: nicht im Thema 0 · im Thema +5 (Label „im Theme“)
- Attack (Multiplikator): normaler Angriff ×1 · Friendly Fire ×0,75

### S3 Gesamt
`Gesamt = (Charakter × Anzahl + Background + Thema) × Attack` — Annahme, Q1. Rundung: Q2.

## Features
| ID | Feature | Status |
|---|---|---|
| F1 | Charakter-Karte: Tab wählen (Drawing/Painting/3D), dann je Reihe genau 1 Option; nur Reihen des Tabs sichtbar | entschieden |
| F2 | Tab- oder Style-Wechsel setzt Auswahl in nicht mehr sichtbaren Reihen zurück; sichtbare Auswahl bleibt | Empfehlung |
| F3 | Charakter-Anzahl per Stepper „− N Charaktere +“ (min 1); alle Charaktere zählen mit derselben Auswahl, Charakterpunkte × N | entschieden (Referenz); gemischte Charaktere Q4 |
| F4 | Pro-Bild-Karte: Background (2 Optionen, erneut tippen = abwählen = kein Background), „im Theme“-Schalter, „Friendly Fire“-Schalter | entschieden (Referenz) |
| F5 | Live-Berechnung bei jeder Änderung, ohne Button | entschieden |
| F6 | Aufschlüsselung über Punkte-Badges: je Reihe Punkte der Auswahl, Body-Punkte, „× N“, Background „+X“, Thema „+X“, Attack „× 1 / × 0,75“ | entschieden (Referenz) |
| F7 | Unvollständiger Charakter: Teilsumme, Badge leer, Hinweis „noch unvollständig“, Kopieren trotzdem möglich mit Markierung | Empfehlung |
| F8 | Ergebnisleiste unten: Gesamtpunkte + Kopier-Symbol; kopiert Klartext mit Aufschlüsselung (`navigator.clipboard`, Fallback `execCommand('copy')`), Bestätigung „Kopiert!“ | entschieden; Format Q5 |
| F9 | Button „Zurücksetzen“ | Empfehlung; Platz offen (nicht in Referenz) |
| F10 | Optionale Namensfelder (Künstler:in, Angegriffene:r, Charakter) im Kopiertext | Q6 |
| F11 | Team-Konfig zentral: Name, Farbe(n), Icon je Team; aktives Team-Paar per eine Zeile umstellbar | entschieden |

### F8 Kopiertext (Entwurf)
```
Artfight 2026/27 – Angriff
Charakter ×2: Clean Sketch 15 + Flat Shading 5 + Color 15 + Half Body 15 = 50 × 2 = 100
Background: Detailed +15
Thema: im Thema +5
Attack: Friendly Fire × 0,75
Gesamt: 90 Punkte
```

## Oberfläche
Maßgeblich: `docs/referenz-handy.webp`. Die Zeichnung legt Layout, Formen und Farben fest; Handschrift-Optik der Labels siehe Q11.

### U1 Optik
- Hintergrund dunkles Warmgrau; Karten etwas heller, große Rundung.
- Titel „Artfight Rechner“ oben links, Serif, Orange.
- Überschriften (Tabs, „Body“, „Background“, „im Theme“, „Friendly Fire“) in Orange.
- Optionen: blaugrau mit schwarzer Schrift; gewählt = orange gefüllt.
- Punkte-Badges: hellgrau, abgerundet, schwarze Zahl.
- Farbwerte (aus Zeichnung abgelesen, ungefähr): Hintergrund `#2f2c2a`, Karte `#3a3734`, Akzent `#f9ad55`, Option `#8ca4ae`, Badge `#d9d9d9`.

### U2 Karte „Charakter“ (Handy, von oben)
- Tabs Drawing · Painting · 3D als Reiter oben in der Karte; aktiver Reiter verschmilzt mit Karte, inaktive gedimmt.
- Pro Reihe: Badge (Punkte) links, rechts Segmentleiste mit 2–3 Optionen (schwarze Umrandung, Trennstriche).
- Zwischen den Reihen „+“ links unter dem Badge.
- **Pfad-Linie:** geschwungene orange Linie von gewählter Option zur gewählten Option der nächsten Reihe, weiter bis in die Body-Karte zum gewählten Schild.

### U3 Karte „Body“
- Überschrift „Body“ + Badge (Body-Punkte).
- Mitte: Wegweiser-Schilder (Pfeil nach links) an senkrechtem Pfosten: Portrait, Half Body, 3/4 Body, Full Body.
- Rechts: menschliche Silhouette; der gewählte Bereich ist orange (Portrait = Kopf, Half = bis Hüfte, 3/4 = bis Knie, Full = ganz), der Rest dunkel.
- Links: Chibi-Silhouette darüber, Schild „Chibi“ darunter (Sechseck-/Doppelpfeilform). Ist Chibi gewählt, wird die Chibi-Silhouette orange und die menschliche Silhouette dunkel.
- Unten: Badge „× N“ und Stepper „− N Charaktere +“ (Pfeilform, blaugrau, Enden hellgrau).

### U4 Karte „Pro Bild“
- 3 Spalten: Background (2 gestapelte Optionen „rough“/„detailiert“) · im Theme (1 Schalter) · Friendly Fire (1 Schalter).
- Darunter Badges: „+ [BG]“ „+ [Thema]“ „× [Faktor]“.

### U5 Ergebnisleiste
- Breite hellgraue Leiste am Ende, rechts Kopier-Symbol. Inhalt: Gesamtpunkte groß; Platz für Kurzaufschlüsselung (Empfehlung).
- Handy: Empfehlung fest am unteren Rand (sticky), damit Gesamt immer sichtbar.

### U6 Layout nach Bildschirm
| Breite | Layout |
|---|---|
| < 700px (Handy) | Karten untereinander: Charakter → Body → Pro Bild → Ergebnisleiste (wie Referenz) |
| 700–1099px (Tablet / schmales Fenster) | Charakter + Body nebeneinander, Pro Bild + Ergebnisleiste darunter volle Breite (Empfehlung) |
| ≥ 1100px (PC, Ziel 16:9) | Charakter · Body · Pro Bild nebeneinander, Ergebnisleiste darunter volle Breite (entschieden: Karten nebeneinander) |
- Pfad-Linie auf PC über Kartengrenze Charakter → Body weiterführen (Empfehlung; sonst nur innerhalb der Karte).
- PC ohne Seitenscrollen bei 1920 × 1080 (Empfehlung).

### U7 Allgemein
- Oberfläche Deutsch; Schema-Begriffe auf Englisch wie Referenz (Lineart, Half Body …).
- Optionen als Radio-Gruppen, Schalter als Checkbox → per Tastatur bedienbar; Tap-Ziele ≥ 44px.
- Winter-Elemente (Schneefall, Frost) und Team-Farben: Q10.

## Technik
- **T1** Eine Datei `index.html`, Vanilla HTML/CSS/JS, kein Build, kein Framework, kein Backend, kein Login.
- **T2** Am Dateianfang zwei Datenblöcke, getrennt von UI-Code: `TEAMS` (Paare, aktives Paar) und `SCHEMA`. Werte ändern = nur diese Blöcke editieren.
- **T3** `SCHEMA`-Form (Entwurf):
```js
const SCHEMA = {
  character: {
    tabs: [ { id: "drawing", label: "Drawing" },
            { id: "painting", label: "Painting" },
            { id: "3d", label: "3D" } ],
    start: "style",
    steps: {
      style:   { label: "Style", options: [
        { id: "clean-sketch", label: "Clean Sketch", tab: "drawing",  points: 15, next: "shading" },
        { id: "painting",     label: "Painting/Render", tab: "painting", points: 35, next: "color" },
        { id: "3d-clean",     label: "3D Clean", tab: "3d", points: 35, next: "texture" } /* … */ ] },
      shading: { label: "Shading", options: [ /* … next: "color" */ ] },
      color:   { label: "Color",   options: [ /* … next: "body" */ ] },
      texture: { label: "Texture", options: [ /* … next: "body" */ ] },
      body:    { label: "Body",    options: [ /* … next: null */ ] }
    }
  },
  image: {
    add:      [ { id: "background", label: "Background", optional: true, options: [...] },
                { id: "theme",      label: "im Theme",   toggle: true, points: 5 } ],
    multiply: { id: "attack", label: "Friendly Fire", toggle: true, factor: 0.75 }
  }
};
```
  `next` pro Option bildet den Pfad-Graphen; UI und Rechnung lesen nur `SCHEMA`. Body-Reihe hat eigene Darstellung (U3), alle anderen Reihen nutzen die Segmentleiste.
- **T4** Reine Rechenfunktion `berechne(zustand, SCHEMA)` → `{ charakter, anzahl, bild[], faktor, gesamt }`; Badges, Ergebnisleiste und Kopiertext nutzen dieselbe Ausgabe.
- **T5** Silhouetten (Mensch, Chibi) als Inline-SVG mit getrennten Bereichen (Kopf, Oberkörper, Oberschenkel, Unterschenkel), damit sie einzeln eingefärbt werden können.
- **T6** Externe Abhängigkeiten höchstens Webfont; Systemschrift-Fallback, App funktioniert offline aus Datei.
- **T7** Hosting: GitHub Pages aus `main` (Empfehlung; bei Free-Konto nur mit öffentlichem Repo).

## Testfälle (Rechnung)
| # | Eingabe | erwartet |
|---|---|---|
| 1 | Drawing: Lineart + Flat + Color + Full Body; ×1; rough; im Theme; kein FF | 70 + 5 + 5 = 80 |
| 2 | wie 1, Friendly Fire | 80 × 0,75 = 60 |
| 3 | Drawing: Rough Sketch + No Shading + Monochrome + Portrait; ×1; kein BG; nicht im Theme | 10 |
| 4 | 3D: 3D Clean + Textured + Full Body | 75 (keine Shading-/Color-Reihe) |
| 5 | Painting: Painting/Render + Color + Full Body | 75 (keine Shading-Reihe) |
| 6 | Drawing: Clean Sketch + Flat + Color + Half Body (50); ×2; detailiert; im Theme; Friendly Fire | (100 + 15 + 5) × 0,75 = 90 |
| 7 | Clean Sketch + Detailed + Greyscale + Half Body (45); ×1; detailiert; Friendly Fire | 60 × 0,75 = 45 |
| 8 | wie 7, aber ×3 | (135 + 15) × 0,75 = 112,5 → Q2 |
| 9 | Drawing mit Shading gewählt → Tab 3D | Shading/Color weg, Texture-Reihe offen, Summe nur Style + Body |
| 10 | Background „rough“ erneut tippen | abgewählt, BG-Badge +0 |

## Nicht-Ziele (erste Version)
- Speichern von Angriffen, Ranglisten, Team-Gesamtstände
- Server-/Discord-Anbindung, Bild-Upload
- Mehrsprachigkeit

## Offene Fragen
| ID | Frage | Vorschlag |
|---|---|---|
| Q1 | Gilt Friendly Fire ×0,75 auf das ganze Ergebnis (inkl. Charaktere) oder nur auf Pro-Bild-Teil? Vorlage: „Ergebnis x 0,75“ | ganzes Ergebnis |
| Q2 | Rundung bei Kommawerten (112,5)? | nicht runden, mit Komma anzeigen |
| Q3 | Was heißt „im Theme“ 2026/27: Winter allgemein oder Thema des eigenen Teams? | Label aus Team-Konfig |
| Q4 | Bild mit unterschiedlichen Charakteren (z. B. einer Full Body, einer Portrait) — wie eingeben? Referenz kennt nur Anzahl × gleiche Auswahl | später: mehrere Charakter-Karten; erste Version nur Stepper |
| Q5 | Kopierformat: Discord-Markdown (fett, Codeblock) oder Klartext? | Klartext wie F8-Entwurf |
| Q6 | Namensfelder (F10) gewünscht? Nicht in Referenz | weglassen |
| Q7 | Welches Team-Paar? (Schneesturm/Kaminfeuer · Arktis/Tannenwälder · Eisgeister/Weihnachtselfen) | Konfig-Default Schneesturm/Kaminfeuer |
| Q8 | Schema 2026/27 = Schema 2025 oder Wertänderungen? | Werte aus Vorlage 2025 |
| Q9 | Repo öffentlich machen für GitHub Pages? | offen |
| Q10 | Referenz ist orange/blaugrau ohne Winter-Deko: zusätzlich Schneefall/Frost? Akzentfarbe fest Orange oder Team-Farbe? | Orange fest, dezenter Schneefall |
| Q11 | Labels in Handschrift-Optik wie Zeichnung (Handschrift-Webfont) oder normale Schrift? | Handschrift-Webfont, Titel Serif |
| Q12 | UI-Labels „Monochrome“, „Portrait“, „rough“ = offizielle Begriffe „Black & White“, „Head“, „Simple Background“? | ja, nur Umbenennung |
