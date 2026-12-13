# Feature-Spec: Artfight-Punkterechner

Inhalt: Kontext · Punkteschema (S) · Features (F) · Oberfläche (U) · Technik (T) · Testfälle · Nicht-Ziele · Entscheidungen (E) · offene Fragen (Q)

## Kontext
- Artfight = jährliches Event auf Kunst-Server; Mitglieder in 2 Teams.
- **Angriff** = Bild eines Charakters eines Mitglieds aus dem gegnerischen Team.
- 2026/27: Winterferien (Dez. 2026 / Jan. 2027). Frühere Themes: 2022 Heroes vs. Villains, 2024 Scientists vs. Mages, 2025 Dystopia vs. Utopia.
- Zweck: Teilnehmende wählen Merkmale ihres Angriffs, App berechnet Punkte nach offiziellem Schema.
- Vorlagen: `docs/punkteschema-vorlage-2025.webp` (Schema-Werte + alle Begriffe), `docs/referenz-handy.webp` (Layout + Formen + Farben; Handschrift und Begriffe darin nicht übernehmen, E1/E2).

## Punkteschema (aus Vorlage 2025)
„/“ in der Vorlage = 0 Punkte. Begriffe in der UI exakt wie Vorlage 2025 (E1).

### S1 Pro Charakter: Pfad durch Reihen, Punkte addieren
Style-Optionen sind in 3 Tabs gruppiert:

| Tab | Style (Punkte) | folgende Reihen |
|---|---|---|
| Drawing | Rough Sketch 5 · Clean Sketch 15 · Lineart 25 | Shading → Color → Body |
| Painting | Rough Painting/Render 20 · Painting/Render 35 | Color → Body |
| 3D | 3D Rough 20 · 3D Clean 35 | Texture → Body |

| Reihe | Optionen (Punkte) |
|---|---|
| Shading | No Shading 0 · Flat Shading +5 · Detailed Shading +10 |
| Color | Black & White 0 · Greyscale mit/ohne Akzentfarbe +5 · Color +15 (UI-Labels: „Monochrome“, „Greyscale“, E14) |
| Texture | No Texture 0 · Textured +15 |
| Body | Portrait +5 (früher „Head“, intern id `head`) · Half Body +15 · 3/4 Body +20 · Fullbody +25 · Chibi +15 |

Ergebnis Charakter: min 10, max 75 (alle drei Max-Pfade ergeben 75 → Plausibilitätsprüfung).

### S2 Pro Bild
- Background: NO Background 0 · Simple Background +5 · Detailed Background +15
- Thema: Nicht im Thema 0 · Im Thema +5
- Story: ohne Story 0 · mit Story +5 (Wert laut Nutzer „ich glaube 5“, Q11)
- Attack (Multiplikator): Normaler Angriff ×1 · Friendly Fire ×0,75

### S3 Gesamt
`Gesamt = runden((Σ je Charakter (Reihen + eigenes Body) + Background + Thema + Story) × Attack)`
- Reihen (Style/Shading/Color/Texture) gelten für alle Charaktere gleich; Body je Charakter eigenes Format (E16, ersetzt E4 teilw.). Alle gleich → wie früher Charakter × Anzahl.
- Anzahl multipliziert nur die Charakterpunkte; Background, Thema, Story zählen einmal pro Bild (E12, ersetzt Teil von E7).
- Runden auf ganze Punkte, ,5 aufrunden: 127,5 → 128 (E7).
- Friendly Fire auf ganzes Ergebnis (aus Nutzerbeispiel E7; Q1 damit erledigt).

## Features
| ID | Feature | Status |
|---|---|---|
| F1 | Charakter-Karte: Tab wählen (Drawing/Painting/3D), dann je Reihe genau 1 Option; nur Reihen des Tabs sichtbar | entschieden |
| F2 | Tab- oder Style-Wechsel setzt Auswahl in nicht mehr sichtbaren Reihen zurück; sichtbare Auswahl bleibt | Empfehlung |
| F3 | Charakter-Anzahl per Stepper „− N Charaktere +“ (min 1, max 7; Nutzer 13.12.2026, vorher 20); erst bei gültiger Eingabe bedienbar (sonst gesperrt); Charakterpunkte je Charakter (Bild-Boni nicht); Body je Charakter wählbar (F10) | entschieden (E4, E12, E16) |
| F10 | Body je Charakter: Liste `koerper` (1 Format je Charakter, zuletzt hinzugefügt/geändert am Ende). + = neuer Charakter mit zuletzt gewähltem Format; − = ein Charakter fällt weg; Klick auf ein Format = ein Charakter mit *anderem* Format wechselt dorthin. Welcher: bevorzugt aus einem Format mit Zusatzfeld (≥ 2 Charaktere = weißes Feld), damit kein oranges Format verschwindet; darunter der älteste, also am längsten nicht hinzugefügte/geänderte (`abzugeben`; Nutzer 13.12.2026, vorher der jüngste); mehrmals klicken holt weitere Charaktere; haben alle schon dieses Format, keine Änderung. Alle gewählten Formate leuchten; Mensch-Figur zeigt größtes gewähltes (Fullbody ⊃ 3/4 ⊃ Half ⊃ Portrait), Chibi-Figur orange wenn Chibi dabei | entschieden (E16) |
| F4 | Bild-Karte: Background als Leiste Simple / Detailed (schließen sich aus, erneut tippen = abwählen = NO Background); Knöpfe Im Thema, mit Story, Friendly Fire | entschieden (E5, E11) |
| F5 | Live-Berechnung bei jeder Änderung, ohne Button | entschieden |
| F6 | Aufschlüsselung über Punktefelder in den Knöpfen (U1): je Reihe Punkte der Auswahl (mit +; ohne Auswahl Punktefeld leer, ganze Pfeil-Leiste 3px rot umrandet (`--warnung` #c70106: kräftigstes Rot mit OKLCH-Helligkeit 0,52 = Mitte zwischen Kartenhintergrund 0,34 und Blaugrau 0,70; als größere Pfeilform dahinter, Kanten parallel), weil Pflichtangabe), je Body-Schild und Schalter sein Wert, Background gewählter Wert (ohne Auswahl +0); Formel in Ergebnisleiste. Keine separaten Punktboxen | entschieden (E13) |
| F7 | Unvollständiger Charakter: Teilsumme, Badge leer, Hinweis „unvalide Eingabe“, Kopieren trotzdem möglich mit Markierung | Empfehlung |
| F8 | Ergebnisleiste unten: Gesamtpunkte + Formel + Kopier-Symbol; kopiert eine Zeile (F8 Kopiertext) per `navigator.clipboard`, Fallback `execCommand('copy')`, dann `prompt`; Bestätigung „Kopiert!“ | entschieden (E8) |
| F9 | ~~Button „Zurücksetzen“~~ entfernt (E15) | entschieden |
| F10 | Optionale Namensfelder (Künstler:in, Angegriffene:r, Charakter) im Kopiertext | Q6 |

### F8 Kopiertext (E8)
```
((15+5+15+15) * 2 + 15 + 5 + 5) * 3/4 = 94
((15+5+15+15) * 2 + (15+5+15+25) + 15) * 3/4 = 120
```
- Je Body-Format eine Klammer: Charakterpunkte (Reihen + Body), ohne Nullen; `* N` nur bei N ≠ 1; Klammern in Schema-Reihenfolge (Portrait … Chibi) mit „ + “ verbunden.
- Danach `+ Bild-Boni` (Background, Thema, Story), ohne Nullen.
- `* 3/4` nur bei Friendly Fire (Faktor als Bruch angezeigt, Nutzer 13.12.2026; auch im Schalter „×3/4“); äußere Klammer nur, wenn Bild-Boni oder mehrere Body-Klammern vorhanden.
- Ursprüngliches Nutzerformat `(… ) * 2 * 0,75` mit allem in einer Klammer gilt nicht mehr (E12).
- Unvollständig → Zusatz „ (unvalide Eingabe)“.

## Oberfläche
Layout, Formen, Farben nach `docs/referenz-handy.webp`.

### U1 Optik
- Schrift: Überschriften (Titel, Kartenüberschriften, Tabs) und Punkte (Punktefelder, Gesamtpunkte) Times New Roman; übrige Beschriftungen (Knopftexte, Zähler, Formel) seriflose Systemschrift (E2).
- Hintergrund dunkles Warmgrau; Karten etwas heller, große Rundung.
- Titel „Artfight Rechner“ oben links, Orange.
- Überschriften (Tabs, „Body“, „Bild“) in Orange, alle gleich groß.
- Optionen: blaugrau mit schwarzer Schrift; gewählt = orange gefüllt.
- **Einheitlicher Knopf-Stil (E13)**, Vorlage `docs/referenz-knoepfe.webp`: weißes Punktefeld links mit Pfeilspitze, blaugrauer Teil mit Kerbe (Spitze ins Graue), gewählt = orange. Blauer Teil ohne hellgrauen Rand (Nutzer: Rand wieder weg; CSS `--rahmen` 0). Einheitlich für alle Knöpfe und den Charakterzähler: Höhe 44px (`--hoehe`; 13.12. 58 → 49 → 44px), Spitze 18px (`--spitze`), Kerbe 17px (`--kerbe`) mitskaliert = gleicher Winkel, weißes Feld in der Mitte 44px breit (`--grau`; 13.12. 54 → 49 → 44px; `--punkte-breite` = grau + kerbe = 61px). Körperknöpfe (Portrait–Fullbody, Chibi darunter) alle gleich breit: 37 % von (Body-Inhalt − 16px), rechts spitz. Body-Karte < 380px breit (Handy, 800px-Layout, Querformat knapp über 1100px): Schrift der Körperknöpfe 12px, darf umbrechen, Innenabstand so, dass Text nicht in Kerbe/Spitze ragt (Container-Query). Senkrechter Abstand zwischen Knöpfen überall 31px (`--abstand`; erste Karte 26px + 20 %): Style-Reihen, Körperknöpfe, Bild-Karte (Zähler → Background → Schalter). Body-Karte: Block aus Knopfspalte + Figur rechtsbündig, bleibt beim Hinzufügen/Entfernen von Charakteren stehen (Zusatzfelder wachsen nach links in den freien Platz); Menschfigur 330px hoch, unten bündig; Chibi-Figur (Breite 31 % der Menschhöhe) vor dem Menschen, Mitte auf rechtem Fuß (vom Betrachter, 73,5 % der Bildbreite), Füße einen Knopfabstand unter Knöchelhöhe (10,2 % über Boden − `--abstand` + 3px); Platz für überstehenden Chibi rechts reserviert.
- **Zusatzfelder (F10):** je weiterem Charakter mit gleichem Format links vor dem Knopf ein weißer Streifen (`--zusatz` = 40 % Punktefeld ≈ 17,6px; halbes Punktefeld − 20 %) + Trenner (`--trenner`, wie Bild-Schalter; Trenner = Lücke, zeigt die Farbe dahinter, nie schwarz übermalt); fehlt Platz, wird der Schritt enger (min 2px), Trenner höchstens halber Schritt. Im Zähler ebenso je weiterem Charakter ein Streifen, abwechselnd links/rechts (zuerst links), innen direkt vor den Spitzen der blauen Mitte, nur innerhalb des 5px-Rahmens (Rahmen bleibt sichtbar); die blaue Mitte reicht unter die Felder → Trenner-Lücken blaugrau; Felder dürfen bis 16px in die −/+-Fläche ragen (`--frei`); Mitte behält Platz für den Text (147px, ab 10 Charakteren 160px). Bild-Karte und Charakter-Karte umgekehrt: Inhalt ½ Knopfabstand tiefer (Abstand Überschrift/Tabs → erster Knopf). Alle Karten unten ½ Knopfabstand mehr Innenabstand. Charakterzähler: blaugraue Mitte in Standarddicke (`--hoehe`), 5px Rahmen zusätzlich außen (gesamt 54px), Außenspitze `--spitze` + 4px = gleicher Winkel. Schalter-Reihe: Kerbe rechts für den nächsten Knopf, letzter (Friendly Fire) endet spitz wie Style-Leisten; Trennstreifen zwischen den Schaltern 0,35 × Knopfabstand ≈ 11px breit (waagerecht gemessen; ½ Knopfabstand minus 30 %); Schalter-Reihe < 400px breit: Schrift 13px, Innenabstand knapper, jedes Wort eigene Zeile (z. B. „mit / Story“) (Container-Query). Knöpfe in Charakter- und Bild-Karte links/rechts je ¼ Knopfabstand eingerückt, Chibi-Knopf links ebenso. Ziel ohne Textüberlauf: 360–1600px; bei 320px laufen „Friendly Fire“, „Im Thema“, „Fullbody“ knapp über.
- Punktefeld zeigt: Charakter-Reihen den Wert der Auswahl (Style ohne „+“), Body-Schilder und Schalter ihren Wert, Background den gewählten Wert; nichts gewählt = leer.
- Farbwerte (aus Zeichnung abgelesen, ungefähr): Hintergrund `#2f2c2a`, Karte `#3a3734`, Akzent `#f9ad55`, Option `#8ca4ae`, Badge `#ffffff` (13.12. von Hellgrau `#d9d9d9` auf Weiß, Nutzer: „alles weiß statt hellgrau“).
- Keine Winter-Deko (E3).

### U2 Karte „Charakter“ (Handy, von oben)
- Tabs Drawing · Painting · 3D oben in der Karte: ein durchgehender Streifen in Inaktiv-Farbe, aktiver Tab ragt als einziger Hubbel heraus und verschmilzt mit Karte.
- Pro Reihe eine Pfeil-Leiste (U1): Punktefeld links, 2–3 Optionen mit schwarzen Trennstrichen, rechts Spitze; gilt auch für Background-Leiste.
- Kein „+“ zwischen den Reihen (mit den Punktboxen entfernt).
- **Pfad-Linie:** geschwungene orange S-Kurve (Ausholweite 36 px + 0,4 × Querabstand, max. 72 px) (holt zur Gegenseite aus, schießt übers Ziel) von gewählter Option zur gewählten Option der nächsten Reihe, von der letzten Reihe zum gewählten Body-Schild: macht an der Verbindungsstelle (Mitte der Lücke Charakter|Body + 26px, damit der Kringel nicht in die Charakter-Karte ragt) einen Kringel (Schleife), endet in Schildmitte. Nur bei gültiger Auswahl vom gewählten Body-Schild weiter: Chibi → Zähler gleiche S-Kurve wie zwischen den Reihen; Menschen-Schilder in Wellen (zwei S-Kurven) durch die Mitte der Lücke Body|Bild, von oben in die Mitte des Zählers.
- **Variation:** Kringel (Größe, Rundung, Lage) und Wellen (Ausholrichtung, Ausschlag, Mittelpunkt) je Verbindung verschieden; fester Pseudo-Zufall aus dem Verbindungsschlüssel → gleiche Auswahl = gleiche Form, kein Springen beim Größe-Ändern.
- **Kringel-Drehrichtung:** nur von letzter Reihe abhängig, nicht vom Body: linke Option (Black & White / No Texture) → nach rechts, rechte Option (Color / Textured) → nach links, mittlere (Greyscale) → 50/50, einmal beim Auswählen gewürfelt.
- **Weben:** 1./3./5. Schild (Portrait, 3/4 Body, Chibi) unter, 2./4. (Half Body, Fullbody) über der Linie; Figuren über der Linie.
- **Mehrere Formate (F10):** nur eine Linie, zum zuletzt hinzugefügten/geänderten Format (Klasse `letzte`), und von dort zum Zähler.
- Linie Body → Zähler (alle Formate) nur bei gültiger Auswahl; wird die Auswahl unvollständig, blendet sie aus.
- **Pfad im Querformat:** zwischen Karten rechtwinklig mit weichen Squircle-Ecken (r 18px), nie über/unter den Karten. Letzte Reihe → kurz runter → waagerecht in Lücke Charakter|Body → senkrecht runter auf Höhe unter letztem Body-Schild → waagerecht zur Spalte des gewählten Schilds → von unten senkrecht (durch Schilder webend) zum Schild. Weiter: senkrecht hoch auf Höhe der Überschrift „Body“ (über Head und Figur; liegt die Überschrift im Weg, vorher waagerecht rechts daran vorbei) → waagerecht in Lücke Body|Bild → senkrecht auf Zählerhöhe → waagerecht in die linke Zählerspitze.
- **Animation:** jede Verbindung einzeln (Schlüssel Option>Option). Unveränderte bleiben stehen; weggefallene blenden in 1,4 s aus; neue zeichnen sich nacheinander von oben nach unten (je 0,55 s). Größe ändern: ohne Animation. Aus bei `prefers-reduced-motion`.

### U3 Karte „Body“
- Nur Überschrift „Body“, keine Punktbox.
- Links: Schilder im Knopf-Stil (Spitze links und rechts) untereinander: Portrait, Half Body, 3/4 Body, Fullbody, Chibi, je mit Punktefeld; versteckte Checkboxen (mehrere leuchten bei F10). Kein Pfosten; die Pfad-Linie führt zum zuletzt gewählten Schild.
- Rechts: Menschen-Figur (Nutzergrafik): gewählter Bereich orange (Head, Half Body, 3/4 Body, Fullbody je eigenes Bild), sonst dunkel.
- Chibi-Figur (Nutzergrafik) steht vor dem rechten Fuß des Menschen (U1). Chibi gewählt → Chibi orange mit Gesicht.
- (verschoben) Stepper „− N Charaktere +“ steht in der Bild-Karte (U4); Form wie Referenz: weiße Außenform mit Pfeilspitzen links/rechts, blaugraue Mitte als Sechseck, deren Spitzen ins Weiße ragen (innere Kante schräg).

### U4 Karte „Pro Bild“
Referenz: `docs/referenz-bild-karte.webp` (Nutzerskizze 13.12.2026; Handschrift-Begriffe nicht übernehmen, E1).
- Eine Überschrift „Bild“; keine Einzelüberschriften.
- Zähler (Charakteranzahl) oben unter „Bild“, in allen Formaten. Hellgrauer Rahmen läuft auch oben/unten um die blaugraue Mitte (5px).
- Gültige Auswahl (alle Charakter-Reihen + Body gewählt): weiße Außenform samt Rahmen wird orange; sonst weiß.
- Darunter Background als Pfeil-Leiste wie in der Charakter-Karte (Simple Background | Detailed Background).
- Darunter Schalter wie Skizze `docs/referenz-knoepfe.webp`: alle drei in einer Reihe, gleich breit, greifen ineinander (rechts Kerbe, in die die Spitze des nächsten greift): Im Thema (+5) · mit Story (+5) · Friendly Fire (×3/4). Text endet vor der Kerbe, bricht sonst um.
- Keine Punkte-Reihe mehr (E13).

### U5 Ergebnisleiste
- Breite weiße Leiste am Ende, geformt wie eine Karte: Ecken 28px, 16px Abstand zur Karte darüber, am Handy bis an den Bildschirmrand, sonst gleicher Seitenabstand wie die Karten: Gesamtpunkte groß, Formel klein, rechts Kopier-Symbol. Klick auf die ganze Leiste kopiert (nicht nur das Symbol).
- Klebt am unteren Rand (sticky), damit Gesamt immer sichtbar.

### U6 Layout nach Bildschirm
| Breite | Layout |
|---|---|
| < 700px (Handy) | Karten untereinander, links und rechts bis an den Bildschirmrand: Charakter → Body → Bild → Ergebnisleiste |
| 700–1099px | Charakter + Body nebeneinander, Pro Bild darunter volle Breite (Empfehlung) |
| ≥ 1100px (PC, Ziel 16:9) | Charakter · Body · Bild nebeneinander, alle gleich breit und gleich hoch; Ergebnisleiste darunter volle Breite |
- Pfad-Linie zwischen Karten nur, wenn Body-Karte darunter liegt; nebeneinander keine Querlinie.

### U7 Allgemein
- Oberfläche Deutsch; Schema-Begriffe wie Vorlage 2025.
- Optionen als Radio-Gruppen, Bild-Optionen als (versteckte) Checkboxen → per Tastatur bedienbar; Tap-Ziele ≥ 44px.
- Text in der ganzen App nicht markierbar (`user-select: none`, kein Lange-Drücken-Menü), damit Klicks nicht als Markieren enden.
- Kopf nur Titel (kein Zurücksetzen, E15); keine Event-/Team-Zeile (App neutral, wiederverwendbar; E10).
- Body-Schilder: graue Form und blauer Teil getrennt von Punkten und Schrift (eigene Ebenen); Schrift immer über der Linie, auch wo die Linie über dem Schild liegt.

## Technik
- **T1** `index.html` + Ordner `grafiken/` (Body-Bilder), Vanilla HTML/CSS/JS, kein Build, kein Framework, kein Backend, kein Login.
- **T2** Am Dateianfang Datenblöcke, getrennt von UI-Code: `SCHEMA`, `DISCORD`, `GRAFIKEN`. Werte ändern = nur diese Blöcke editieren. Keine Team-Konfig (E10).
- **T3** `SCHEMA`: Stufen mit Optionen; `next` pro Option bildet den Pfad-Graphen; Style-Optionen tragen `tab`; Body-Stufe hat `darstellung: "wegweiser"`, Body-Optionen tragen `figur` + `fuellung`. UI und Rechnung lesen nur `SCHEMA`.
- **T4** Reine Rechenfunktion `berechne(zustand, schema)`; Badges, Ergebnisleiste und Kopiertext nutzen dieselbe Ausgabe. Für Tests als `window.Rechner` erreichbar.
- **T5** Body-Grafiken in `grafiken/` als WebP (Ränder beschnitten; Mensch 223×640, Chibi 245×320), Pfade im Konfig-Block `GRAFIKEN` (Mensch: je Body-Option-id + `aus`; Chibi: `an`/`aus`). Austausch = Datei ersetzen. Werden beim Start vorgeladen.
- **T6** Keine Dateien von fremden Servern (Schrift ist Systemschrift, Grafiken liegen im Repo) → offline und als Discord-Activity nutzbar.
- **T7** Hosting: GitHub Pages aus `main`, Repo öffentlich: https://sirjakolben.github.io/artfight-punkterechner/
- **T8** Discord-Activity: Konfig `DISCORD.clientId` (Application ID). Nur wenn gesetzt und URL-Parameter `frame_id` vorhanden: SDK `@discord/embedded-app-sdk@2.5.0` per dynamischem Import über URL-Mapping (`/.proxy/npm/…`, Fallback `/npm/…`), dann `new DiscordSDK(clientId).ready()`. Developer-Portal-Mappings: `/` → `sirjakolben.github.io/artfight-punkterechner`, `/npm` → `cdn.jsdelivr.net/npm`. Kopieren in Discord ungeprüft (Zwischenablage evtl. gesperrt → Fallback `prompt`).

## Testfälle (Rechnung)
| # | Eingabe | erwartet |
|---|---|---|
| 1 | Drawing: Lineart + Flat + Color + Fullbody; ×1; Simple BG; Im Thema; kein FF | 70 + 5 + 5 = 80 |
| 2 | wie 1, Friendly Fire | 80 × 0,75 = 60 |
| 3 | Drawing: Rough Sketch + No Shading + Black & White + Head; ×1; kein BG; nicht im Thema | 10 |
| 4 | 3D: 3D Clean + Textured + Fullbody | 75 (keine Shading-/Color-Reihe) |
| 5 | Painting: Painting/Render + Color + Fullbody | 75 (keine Shading-Reihe) |
| 6 | Drawing: Clean Sketch + Flat + Color + Half Body (50); ×2; Detailed BG; Im Thema; Friendly Fire | ((15+5+15+15) * 2 + 15 + 5) * 0,75 = 90 |
| 7 | Clean Sketch + Detailed + Greyscale + Half Body (45); ×1; Detailed BG; Friendly Fire | 60 × 0,75 = 45 |
| 8 | Rough Sketch + No Shading + Greyscale + Half Body; ×3; Simple BG; Friendly Fire | ((5+5+15) * 3 + 5) * 0,75 = 60 |
| 9 | Drawing mit Shading gewählt → Tab 3D | Shading/Color weg, Texture-Reihe offen, Summe nur Style + Body |
| 10 | Simple BG an, dann Detailed BG an | Simple aus, BG +15; Detailed abhaken → +0 |
| 11 | wie 1 + mit Story | (25+5+15+25+5+5+5) = 85 |
| 12 | wie 6 + mit Story | ((15+5+15+15) * 2 + 15 + 5 + 5) * 0,75 = 93,75 → 94 |
| 13 | wie 1, ×5, Detailed BG, Im Thema, mit Story | (25+5+15+25) * 5 + 15 + 5 + 5 = 375 |
| 14 | Clean Sketch + Flat + Color; Body Half Body, Half Body, Chibi; Detailed BG; Friendly Fire | ((15+5+15+15) * 2 + (15+5+15+15) + 15) * 3/4 = 123,75 → 124 (Klammern: Half Body ×2, dann Chibi) |
| 15 | 3× Half Body, Klick Fullbody | Half Body ×2 + Fullbody ×1, beide leuchten; − → Half Body-Zusatz fällt weg → Half Body ×1 + Fullbody ×1 |
| 17 | 4× Fullbody → Chibi → Half Body → Portrait → Chibi; dann − ×3 | FB×3 C×1 → HB×1 FB×2 C×1 → P HB FB C je ×1 → Chibi nimmt ältesten (FB) → P HB C×2 → − nimmt erst Chibi-Zusatz, dann ältesten (HB), dann P → C×1 |
| 16 | 4× Fullbody, Klick Chibi ×3 | Fullbody ×3/Chibi ×1 → ×2/×2 → Fullbody ×1/Chibi ×3; weiterer Klick Chibi → Chibi ×4; nochmal → unverändert |

## Nicht-Ziele (erste Version)
- Speichern von Angriffen, Ranglisten, Team-Gesamtstände
- Server-/Bot-Anbindung (Posten in Kanal), Bild-Upload
- Mehrsprachigkeit

## Entscheidungen (Nutzer, 12.12.2026)
| ID | Entscheidung | ersetzt |
|---|---|---|
| E1 | Alle Begriffe wie Vorlage 2025, nicht wie Handy-Zeichnung | Q12 |
| E2 | Keine Handschrift; Überschriften und Punkte Times New Roman, Beschriftungen seriflos (Nutzer 13.12.2026) | Q11 |
| E3 | Keine Winter-Deko; Akzent Orange wie Zeichnung | Q10 |
| E4 | Mehrere Charaktere werden gleich behandelt: der detaillierteste zählt × Anzahl | Q4 |
| E5 | Pro-Bild-Optionen sind Checkboxen | — |
| E6 | Body-Figuren = Grafiken des Nutzers (12.12.2026 geliefert), ersetzen Platzhalter Pille/Kreis | — |
| E7 | Friendly Fire aufs ganze Ergebnis; runden auf ganze Punkte (Teil „Anzahl × ganzes Bild“ ersetzt durch E12) | Q1, Q2 |
| E8 | Kopiertext = eine Formelzeile (F8) | Q5 |
| E9 | Repo öffentlich, GitHub Pages aktiv; Einbindung in Discord als Activity | Q9 |
| E12 | Anzahl nur × Charakterpunkte; Bild-Boni (Background, Thema, Story) einmal pro Bild (Nutzer 13.12.2026) | E7 (teilw.) |
| E13 | Einheitlicher Knopf-Stil (Pfeilfeld mit Punkten links), alle Punktboxen und die Punkte-Reihe der Bild-Karte entfernt (Nutzer 13.12.2026) | — |
| E14 | UI-Labels Color: „Monochrome“ statt „Black & White“, „Greyscale“ statt „Greyscale mit/ohne Akzentfarbe“ (Ausnahme von E1; Nutzer 13.12.2026). „Monochrome“ mit weicher Trennstelle (Mono-chrome) | E1 (teilw.) |
| E15 | Kein Zurücksetzen-Knopf (Nutzer 13.12.2026); neu laden setzt zurück | F9 |
| E16 | Body je Charakter wählbar (F10); Formel gruppiert nach Body-Format; eine Pfad-Linie; Zähler erst bei gültiger Eingabe (Nutzer 13.12.2026) | E4 (teilw.) |
| E10 | Teams final: Winterwald vs. Eiswüste. App bleibt neutral: keine Team-/Event-Anzeige, Team-Konfig entfernt | Q7 |
| E11 | Bild-Karte nach Nutzerskizze: Background-Leiste, Knöpfe statt Checkbox-Kästchen, Story-Bonus | E5 |

## Offene Fragen
| ID | Frage | Vorschlag (vorerst umgesetzt) |
|---|---|---|
| Q3 | Was heißt „Im Thema“ 2026/27 (Winterwald vs. Eiswüste): Winter allgemein oder Thema des eigenen Teams? | Label bleibt „Im Thema“ |
| Q6 | Namensfelder (F10) gewünscht? Nicht in Referenz | weglassen |
| Q11 | Story-Bonus genau +5? | +5 |
| Q8 | Schema 2026/27 = Schema 2025 oder Wertänderungen? | Werte aus Vorlage 2025 |
