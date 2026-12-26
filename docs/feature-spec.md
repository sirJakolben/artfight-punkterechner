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
| F1 | Charakter-Karte: Style-Art per Bildkarte wählen (Drawing/Painting/3D, U2; intern weiter „Tab“), dann je Reihe genau 1 Option; nur Reihen des Tabs sichtbar | entschieden |
| F2 | Tab- oder Style-Wechsel setzt Auswahl in nicht mehr sichtbaren Reihen zurück; sichtbare Auswahl bleibt | Empfehlung |
| F3 | Charakter-Anzahl per Stepper „− N Charaktere +“ (min 1, max 7; Nutzer 13.12.2026, vorher 20); immer bedienbar (U8, E19); Charakterpunkte je Charakter (Bild-Boni nicht); Body je Charakter wählbar (F10) | entschieden (E4, E12, E16) |
| F10 | Body je Charakter: Liste `koerper` (1 Format je Charakter, zuletzt hinzugefügt/geändert am Ende). + = neuer Charakter mit zuletzt gewähltem Format; − = ein Charakter fällt weg; Klick auf ein Format = ein Charakter mit *anderem* Format wechselt dorthin. Welcher: immer der älteste, also am längsten nicht hinzugefügte/geänderte (`abzugeben`; Nutzer 13.12.2026; vorher jüngster bzw. Zusatzfelder zuerst – verworfen); mehrmals klicken holt weitere Charaktere; haben alle schon dieses Format, keine Änderung. Alle gewählten Formate leuchten; Mensch-Figur zeigt größtes gewähltes (Fullbody ⊃ 3/4 ⊃ Half ⊃ Portrait), Chibi-Figur orange wenn Chibi dabei | entschieden (E16) |
| F4 | Background No / Simple / Detailed als Auswahlfeld in der Style-Karte (Standard No Background); Im Thema, mit Story, Friendly Fire unten in der Bild-Karte (U8) | entschieden (E5, E11, E19) |
| F5 | Live-Berechnung bei jeder Änderung, ohne Button | entschieden |
| F6 | Aufschlüsselung in den Knöpfen (U1): Achteck-Knöpfe zeigen im Punktestreifen jeden Optionswert, Auswahl fett (E18); ohne Auswahl ganzer Knopf 3px rot umrandet (`--warnung` #c70106: kräftigstes Rot mit OKLCH-Helligkeit 0,52 = Mitte zwischen damaligem Kartenhintergrund 0,34 und Blaugrau 0,70, vor E17; als größeres Achteck dahinter, Kanten parallel), weil Pflichtangabe; Body-Schilder ihr Wert im Punktefeld links; Formel in Ergebnisleiste. Keine separaten Punktboxen | entschieden (E13) |
| F7 | Unvollständiger Charakter: Teilsumme, Badge leer, Hinweis „unvalide Eingabe“, Kopieren trotzdem möglich mit Markierung | Empfehlung |
| F8 | Ergebnisleiste unten (< 1280px; sonst Punkte-Spalte U5): Gesamtpunkte + Formel + Kopier-Symbol; kopiert eine Zeile (F8 Kopiertext) per `navigator.clipboard`, Fallback `execCommand('copy')`, dann `prompt`; Bestätigung „Kopiert!“ | entschieden (E8) |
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

### U0 Kopfbereich (E17)
- Volle Breite, hellgrau `#d9d9d9`, schwarze Schrift, Maße wie Prototyp: Handy min. 625px hoch, Innenabstand 82/26/44px, max. 402px (ab 640px 560px); ab 1024px min. 460px, Innenabstand 72/40/48px, max. 1120px.
- Inhalt von oben: Titel „Artfight Rechner“ (48px, ab 1024px 56px, zentriert) · Banner-Fläche (Seitenverhältnis 8827:2691 wie Banner-Entwürfe, max. 720px; leer = gestrichelter Platzhalter „Platz für den Banner“; Bild über `GRAFIKEN.kopf.banner` = `grafiken/banner.webp`, 1440px breit aus Drive `Banner/Banner Fertig.png`) · kurzer Erklärtext unten (Handy linksbündig, ab 1024px zentriert, max. 680px; Text vorläufig, wird mit Neulings-Führung überarbeitet).

### U1 Optik
- Schrift (E17): Überschriften (Titel, Kartenüberschriften, Tabs) Luckiest Guy in Großbuchstaben (`--anzeige`; Kleinbuchstaben der Schrift sehen anders aus), Größe `--ueberschrift` clamp(22px, 6,4vw, 26px); alles übrige Inter (`--sans`), auch Punkte.
- Hintergrund `#111111`, Karten `#1c1b1f` (E17); große Rundung.
- Überschriften („Style“, „Body“, „Bild“, „Punkte“) in Orange, alle gleich groß.
- Optionen: blaugrau mit schwarzer Schrift; gewählt = orange gefüllt.
- **Achteck-Knopf (E18)** ⟨ersetzt durch E19⟩ für Charakter-Reihen, Background-Leiste und Bild-Schalter: Achteck mit 45°-Ecken (`--fase` 12px, `--achteck`); oben blauer Teil über die volle Breite (`--hoehe` 44px; Optionen mit schwarzen Trennstrichen, gewählt orange), darunter weißer Punktestreifen (`--wertstreifen` 22px, 13px) mit dem Wert jeder Option unter ihr (gewählt fett, Trennstriche `--wert-trenner`). Rote Pflicht-Umrandung: Achteck mit Schräge `--fase` + 0,586 × 3px.
- **Spitzer Knopf-Stil (E13)** ⟨ersetzt durch E19⟩ nur noch für Body-Schilder und Charakterzähler, Vorlage `docs/referenz-knoepfe.webp`: weißes Punktefeld links mit Pfeilspitze, blaugrauer Teil mit Kerbe (Spitze ins Graue), gewählt = orange. Blauer Teil ohne hellgrauen Rand (Nutzer: Rand wieder weg; CSS `--rahmen` 0). Einheitlich für alle Knöpfe und den Charakterzähler: Höhe 44px (`--hoehe`; 13.12. 58 → 49 → 44px), Spitze 18px (`--spitze`), Kerbe 17px (`--kerbe`) mitskaliert = gleicher Winkel, weißes Feld in der Mitte 44px breit (`--grau`; 13.12. 54 → 49 → 44px; `--punkte-breite` = grau + kerbe = 61px). Körperknöpfe (Portrait–Fullbody, Chibi darunter) alle gleich breit: 37 % von (Body-Inhalt − 16px), rechts spitz. Body-Karte < 380px breit (Handy, Tablet-Layout, 3-Spalten-Layout ab 1600px): Schrift der Körperknöpfe 12px, darf umbrechen, Innenabstand so, dass Text nicht in Kerbe/Spitze ragt (Container-Query). Senkrechter Abstand zwischen Knöpfen überall 31px (`--abstand`; erste Karte 26px + 20 %): Style-Reihen, Bild-Karte (Zähler → Background → Schalter); Körperknöpfe 20 % enger (0,8 × 31 ≈ 24,8px; Nutzer 13.12.2026). Body-Karte: Block aus Knopfspalte + Figur rechtsbündig, bleibt beim Hinzufügen/Entfernen von Charakteren stehen (Zusatzfelder wachsen nach links in den freien Platz); Menschfigur 330px hoch, unten bündig; Chibi-Figur (Breite 31 % der Menschhöhe) vor dem Menschen, Mitte auf rechtem Fuß (vom Betrachter, 73,5 % der Bildbreite), Füße einen Knopfabstand unter Knöchelhöhe (10,2 % über Boden − `--abstand` + 3px); Platz für überstehenden Chibi rechts reserviert.
- **Zusatzfelder (F10):** ⟨ersetzt durch E19⟩ je weiterem Charakter mit gleichem Format links vor dem Knopf ein weißer Streifen (`--zusatz` = 40 % Punktefeld ≈ 17,6px; halbes Punktefeld − 20 %) + Trenner (`--trenner`, wie Bild-Schalter; Trenner = Lücke, zeigt die Farbe dahinter, nie schwarz übermalt); fehlt Platz, wird der Schritt enger (min 2px), Trenner höchstens halber Schritt. Im Zähler ebenso je weiterem Charakter ein Streifen, abwechselnd links/rechts (zuerst links), innen direkt vor den Spitzen der blauen Mitte, nur innerhalb des 5px-Rahmens (Rahmen bleibt sichtbar); die blaue Mitte reicht unter die Felder → Trenner-Lücken blaugrau; Felder dürfen bis 16px in die −/+-Fläche ragen (`--frei`); Mitte behält Platz für den Text (147px, ab 10 Charakteren 160px). Bild-Karte und Charakter-Karte umgekehrt: Inhalt ½ Knopfabstand tiefer (Abstand Überschrift/Tabs → erster Knopf). Alle Karten unten ½ Knopfabstand mehr Innenabstand. Charakterzähler: blaugraue Mitte in Standarddicke (`--hoehe`), 5px Rahmen zusätzlich außen (gesamt 54px), Außenspitze `--spitze` + 4px = gleicher Winkel. Schalter-Reihe: Kerbe rechts für den nächsten Knopf, letzter (Friendly Fire) endet spitz wie Style-Leisten; Trennstreifen zwischen den Schaltern 0,35 × Knopfabstand ≈ 11px breit (waagerecht gemessen; ½ Knopfabstand minus 30 %); Schalter-Reihe < 400px breit: Schrift 13px, Innenabstand knapper, jedes Wort eigene Zeile (z. B. „mit / Story“) (Container-Query). Knöpfe in Charakter- und Bild-Karte links/rechts je ¼ Knopfabstand eingerückt, Chibi-Knopf links ebenso. Ziel ohne Textüberlauf: 360–1600px; bei 320px laufen „Friendly Fire“, „Im Thema“, „Fullbody“ knapp über.
- Charakter-Karte < 345px breit (Tablet-Layout, 320px-Handy): Optionsschrift 13,5px, damit „Greyscale“ nicht im Wort bricht (Container-Query auf `.reihen`).
- Farbwerte: Hintergrund/Karte siehe oben (E17); aus Zeichnung abgelesen, ungefähr: Akzent `#f9ad55`, Option `#8ca4ae`, Badge `#ffffff` (13.12. von Hellgrau `#d9d9d9` auf Weiß, Nutzer: „alles weiß statt hellgrau“).
- Keine Winter-Deko (E3).

### U2 Karte „Charakter“ (Handy, von oben) ⟨Aufteilung ersetzt durch U8, E19⟩
- Überschrift „Style“ (`SCHEMA.charakter.tabsLabel`), darunter Bildkarten Drawing · Painting · 3D nach Prototyp fehliqs (E18): 3 Spalten (Lücke 9px, ab 640px 16px), je quadratisches Bild (`GRAFIKEN.arten` = `grafiken/art-*.webp`, Ausschnitte aus Style-Übersicht 2025: Drawing = Flat Shading, Painting = Color, 3D = gerenderte Clay-Kugel aus Drive `Skripte/ball3d.py`; leer = Platzhalter `--bild-platzhalter`, gewählt schwarz), Name (Inter 600 16px), Auswahlkreis darunter (gewählt orange mit schwarzem Punkt); gewählte Karte orange hinterlegt. Radio-Gruppe (Pfeiltasten nativ).
- Pro Reihe ein Achteck-Knopf (U1) mit 2–3 Optionen.
- Kein „+“ zwischen den Reihen (mit den Punktboxen entfernt).
- **Pfad-Linie:** ⟨ersetzt durch E19⟩ geschwungene orange S-Kurve (Ausholweite 36 px + 0,4 × Querabstand, max. 72 px) (holt zur Gegenseite aus, schießt übers Ziel) von gewählter Option zur gewählten Option der nächsten Reihe, von der letzten Reihe zum gewählten Body-Schild: macht an der Verbindungsstelle (Mitte der Lücke Charakter|Body + 26px, damit der Kringel nicht in die Charakter-Karte ragt) einen Kringel (Schleife), endet in Schildmitte. Nur bei gültiger Auswahl vom gewählten Body-Schild weiter: Chibi → Zähler gleiche S-Kurve wie zwischen den Reihen; Menschen-Schilder in Wellen (zwei S-Kurven) durch die Mitte der Lücke Body|Bild, von oben in die Mitte des Zählers.
- **Variation:** ⟨ersetzt durch E19⟩ Kringel (Größe, Rundung, Lage) und Wellen (Ausholrichtung, Ausschlag, Mittelpunkt) je Verbindung verschieden; fester Pseudo-Zufall aus dem Verbindungsschlüssel → gleiche Auswahl = gleiche Form, kein Springen beim Größe-Ändern.
- **Kringel-Drehrichtung:** ⟨ersetzt durch E19⟩ nur von letzter Reihe abhängig, nicht vom Body: linke Option (Black & White / No Texture) → nach rechts, rechte Option (Color / Textured) → nach links, mittlere (Greyscale) → 50/50, einmal beim Auswählen gewürfelt.
- **Weben:** ⟨ersetzt durch E19⟩ 1./3./5. Schild (Portrait, 3/4 Body, Chibi) unter, 2./4. (Half Body, Fullbody) über der Linie; Figuren über der Linie.
- **Mehrere Formate (F10):** ⟨ersetzt durch E19⟩ nur eine Linie, zum zuletzt hinzugefügten/geänderten Format (Klasse `letzte`), und von dort zum Zähler.
- Linie Body → Zähler ⟨ersetzt durch E19⟩ (alle Formate) nur bei gültiger Auswahl; wird die Auswahl unvollständig, blendet sie aus.
- **Pfad im Querformat:** ⟨ersetzt durch E19⟩ zwischen Karten rechtwinklig mit weichen Squircle-Ecken (r 18px), nie über/unter den Karten. Letzte Reihe → kurz runter → waagerecht in Lücke Charakter|Body → senkrecht runter auf Höhe unter letztem Body-Schild → waagerecht zur Spalte des gewählten Schilds → von unten senkrecht (durch Schilder webend) zum Schild. Weiter: senkrecht hoch auf Höhe der Überschrift „Body“ (über Head und Figur; liegt die Überschrift im Weg, vorher waagerecht rechts daran vorbei) → waagerecht in Lücke Body|Bild → senkrecht auf Zählerhöhe → waagerecht in die linke Zählerspitze.
- **Animation:** ⟨ersetzt durch E19⟩ jede Verbindung einzeln (Schlüssel Option>Option). Unveränderte bleiben stehen; weggefallene blenden in 1,4 s aus; neue zeichnen sich nacheinander von oben nach unten (je 0,55 s). Größe ändern: ohne Animation. Aus bei `prefers-reduced-motion`.

### U3 Karte „Body“ ⟨Aufteilung ersetzt durch U8, E19⟩
- Nur Überschrift „Body“, keine Punktbox.
- Links: Schilder im Knopf-Stil (Spitze links und rechts) untereinander: Portrait, Half Body, 3/4 Body, Fullbody, Chibi, je mit Punktefeld; versteckte Checkboxen (mehrere leuchten bei F10). Kein Pfosten; die Pfad-Linie führt zum zuletzt gewählten Schild.
- Rechts: Menschen-Figur (Nutzergrafik): gewählter Bereich orange (Head, Half Body, 3/4 Body, Fullbody je eigenes Bild), sonst dunkel.
- Chibi-Figur (Nutzergrafik) steht vor dem rechten Fuß des Menschen (U1). Chibi gewählt → Chibi orange mit Gesicht.
- (verschoben) Stepper „− N Charaktere +“ steht in der Bild-Karte (U4); Form wie Referenz: weiße Außenform mit Pfeilspitzen links/rechts, blaugraue Mitte als Sechseck, deren Spitzen ins Weiße ragen (innere Kante schräg).

### U4 Karte „Pro Bild“ ⟨Aufteilung ersetzt durch U8, E19⟩
Referenz: `docs/referenz-bild-karte.webp` (Nutzerskizze 13.12.2026; Handschrift-Begriffe nicht übernehmen, E1).
- Eine Überschrift „Bild“; keine Einzelüberschriften.
- Zähler (Charakteranzahl) oben unter „Bild“, in allen Formaten. Hellgrauer Rahmen läuft auch oben/unten um die blaugraue Mitte (5px).
- Gültige Auswahl (alle Charakter-Reihen + Body gewählt): weiße Außenform samt Rahmen wird orange; sonst weiß.
- Darunter Background als Achteck-Knopf wie in der Charakter-Karte (Simple Background | Detailed Background).
- Darunter Schalter: alle drei in einer Reihe, gleich breit, je ein Achteck-Knopf (E18) mit Wert im Punktestreifen, Lücke `--trenner`: Im Thema (+5) · mit Story (+5) · Friendly Fire (×3/4). Reihe < 400px: 13px, jedes Wort eigene Zeile.
- Keine Punkte-Reihe mehr (E13).

### U5 Ergebnis
**Punkte-Spalte (≥ 1280px, E17, nach Prototyp):** rechts neben den Karten, 360px, klebt oben (sticky top 16px), ersetzt die Ergebnisleiste. Kopf wie Handy-Ergebnisleiste (E26): Überschrift „Punkte“ + orange Pille mit Gesamt und Kopieren-Chip (→ „Kopiert!“); Liste: Tab-Name fett, je Charakter-Reihe gewählte Option + Punkte (fehlt: Reihenname gedämpft, „–“), „Charaktere ×N“, je Body-Format „Format × n“ + Body-Punkte × n, Background (auch NO Background +0), Thema/Story nur wenn an, Friendly Fire ×3/4 nur wenn an; Werte in Akzentfarbe. Darunter Formel (wie F8, unvollständig + „· unvalide Eingabe“); Gesamt steht nur oben in der Pille (E26). Summe der Liste = Formel (Reihen × Anzahl + Σ Body).

**Ergebnisleiste (< 1280px; Aussehen E24, Rest siehe unten):** Leiste in `--karte`, 96px hoch, Ecken 28px, Innenabstand 26/18px; links Überschrift „Punkte“; rechts orange Pille (`--akzent`, Hover `--akzent-hell`, 44px hoch, rund, höchstens 320px breit) mit Gesamtpunktzahl (20px halbfett, mittig im Platz links vom Chip) und Kopieren-Chip (wie Punkte-Spalte, 29px hoch, rund, 7,5px Innenabstand zur Pille); Klick auf die Pille kopiert, Chip zeigt kurz „Kopiert!“; keine Formel mehr in der Leiste. Alle Teile auf einer Mittellinie.
- ⟨Aussehen ersetzt durch E24; Abstände/Rand gelten weiter⟩ Breite weiße Leiste am Ende, geformt wie eine Karte: Ecken 28px, 16px Abstand zur Karte darüber, am Handy bis an den Bildschirmrand, sonst gleicher Seitenabstand wie die Karten: Gesamtpunkte groß, Formel klein, rechts Kopier-Symbol. Klick auf die ganze Leiste kopiert (nicht nur das Symbol).
- Klebt am unteren Rand (sticky), damit Gesamt immer sichtbar.

### U8 Sektionen und Auswahlfelder (E19)
- **Zwei Karten:** „Style“ = Bildkarten Drawing/Painting/3D, Reihen der Style-Art, Background (No / Simple / Detailed); „Bild“ = Charakteranzahl oben, Body darunter (Felder untereinander links, Mensch-/Chibi-Figur rechts, `--fh` 320px, < 340px Karte 280px), unten Im Thema · mit Story · Friendly Fire. Keine Pfad-Linie.
- **Standardauswahl statt roter Umrandung:** jede sichtbare Style-Reihe ohne Auswahl bekommt ihre erste Option (Rough Sketch, No Shading, Monochrome; Painting: Rough Painting/Render; 3D: 3D Rough, No Texture), Background „No Background“ (+0, neue Option `none`), Body „Portrait“ (E22).
- **Zähler immer bedienbar** (− bei 1, + bei 7 gesperrt); ohne Body ändert sich nur die Anzahl, das erste gewählte Format gilt dann für alle (F10-Regeln sonst unverändert). Form wie vor E19 (Pfeilform mit 5px Rahmen, sechseckige Mitte, keine Zusatzfelder mehr (E25); Maße `--hoehe` 44, Außenspitze `--zaehler-spitze` 20, Spitzen der Mitte `--kerbe` 15, `--grau` 44px; E24), Farben E20: Rahmen und Zusatzfelder `--segment-auswahl`, Mitte `--segment-flaeche` mit `--segment-text`, −/+ `--segment-auswahl-text` (Hover weiß) als gezeichnete Striche (16 × 3px, Mitte exakt auf Zählermitte, E22; 25px vom Außenrand, E24). Text „Charaktere“ + 12px Abstand + Box „×N“ (E23: ohne Klammern), Paar mittig in der Mitte des Zählers; Box (E24) so hoch wie die Wert-Badge (`--feld-wert` 22px), min. 46px, Spitzen links/rechts `--zahl-spitze` 7px, `--segment-auswahl-wert` mit `--segment-auswahl-text`, 17px halbfett.
- **Auswahlfeld** nach Nutzerentwurf in FigCraft (Datei `Punkterechner Handy.figcraft`, Seite „App-Stand 23.12.“): Felder einer Reihe stoßen aneinander (Body untereinander); Feld = Namensbereich 35px (E29, vorher 38) (Inter 15px, Zeilenhöhe 15px, Laufweite −7 %, nur zwischen Wörtern umbrechen) + Wert-Badge 22 × 76px (17px). Ecken abgeschrägt: zwischen Feldern 4px; erstes Feld links oben 12, links unten 31; letztes rechts oben 40, rechts unten 12 (Body senkrecht: oben links 12/rechts 40, unten links 31/rechts 12); Badge 4/12/4/12. Farben: Fläche `#2f4256`, Text `#d6e4f0`, Badge `#1d2b3a`/`#9fc3e0`; gewählt `#5ab0ee`, Text `#0c1824`, Badge `#dff0fd`; Hover `#3a5169`. Gewähltes Body-Format (E25): rechts neben der Wert-Badge eine gleiche Badge „×n“ (Anzahl Charaktere mit diesem Format), halbe Breite der Wert-Badge + 20 % (≈ 46px; E26, E28), 4px Lücke.
- **Hilfe „?“** (E20, E21): oben rechts in Style- und Bild-Karte als orange Pille (48 × 31px, rund, `--akzent`, Hover/offen `--akzent-hell`, „?“ Inter fett 18px schwarz, 12px vom Rand); an jedem Auswahlfeld außer Zähler und Extras (E23; Extras erklärt das Karten-„?“ von Bild): abgerundetes Dreieck 28px (gewählt-blau, „?“ fett 18px) in der 40px-Ecke; Klick klappt Erklärung darunter auf (eine zur Zeit). Texte in `SCHEMA` (`charakter.hilfe`, `bild.hilfe` mit Anzahl + Extras, `hilfe` je Stufe/Background/Body), vorläufig.
- **Extras einzeln** (E20): Im Thema, mit Story, Friendly Fire je mit großer Schräge links unten und rechts oben (40px, sonst 4px), Badge rechtsbündig, damit man drei getrennte Knöpfe sieht.
- **Linie (Test, E29):** hellblaue S-Kurven (`--segment-auswahl`, 6px) nur in der Style-Karte: vom gewählten Auswahlkreis der Bildkarten durch das gewählte Feld jeder Reihe bis Background; hinter den Feldern, sichtbar in den Lücken. Form und Animation wie frühere Pfad-Linie (Ausholweite 36px + 0,4 × Querabstand, max. 72px; neue Verbindungen zeichnen sich nacheinander je 0,45s, weggefallene blenden in 0,6s aus; aus bei `prefers-reduced-motion`).
- **Titel-Schalter (E30, versteckt):** Linie ist beim Start aus; Klick (oder Tab + Enter) auf das „I“ in „ARTFIGHT“ schaltet sie an (I hellblau `--segment-auswahl`, Linie zeichnet sich) bzw. wieder aus; Klick auf ein großes „R“ außerhalb von Knöpfen (drei im Titel, „Rechner“ im Erklärtext, R in der Punkte-Liste und in Hilfetexten; Text dafür in Buchstaben zerlegt, für Bildschirmleser als Ganzes) setzt den Rechner auf den Startzustand zurück (offene Erklärungen schließen dabei, außer die, in der das R steht), dabei läuft eine gelbe Welle durch den Titel (`--aufleuchten` #ffd23f, nur Farbe): im Text des angeklickten R, von dort nach beiden Seiten, Buchstabe für Buchstabe je 0,75s, Versatz 87,5ms je Buchstabe Abstand; jeder Klick startet eine eigene Welle (Web Animations), laufende Wellen laufen weiter und überlagern sich; auch in Erklärungen und in der Punkte-Liste (Texte mit laufender Welle bleiben beim Neuzeichnen erhalten, wenn ihr Text gleich ist; verschwindet der Text des R beim Zurücksetzen, z. B. „3D Rough“ → „Rough Sketch“, läuft die Welle im Text, der jetzt in derselben Zeile steht, ab dem Buchstaben nächst der Klickstelle). Auf dunklem Grund (Punkte-Liste, Erklärungen) zusätzlich Punktwelle: Ring aus hellgelben Punkten (`--punktwelle`, Raster 10px, Punkt 1,3px) wandert in 1,375s vom R durch den Kasten mit diesem Grund und verblasst; aus bei `prefers-reduced-motion`. Ersetzt nicht E15 (kein sichtbarer Zurücksetzen-Knopf).
- **Ausrichtung (E27):** Style-, Bild- und Punkte-Karte mit gleicher Kopfzeile (`--kopfzeile` 44px, Überschrift senkrecht mittig) und 16px Innenabstand (Punkte-Spalte 15px + 1px Rand); „?“-Pillen 16px vom rechten Rand, senkrecht mittig in der Kopfzeile. Handy-Ergebnisleiste links/rechts 16px. Ergebnis: Überschriften und Pillen aller Karten auf einer Linie.
- Bildkarten (E21): gewählte Karte `--segment-auswahl` hinterlegt, Ecken weiter 4px rund; Auswahlkreis gewählt `--segment-auswahl` mit Punkt `--segment-auswahl-text`.

### U6 Layout nach Bildschirm
| Breite | Layout |
|---|---|
| < 700px (Handy) | Karten untereinander, links und rechts bis an den Bildschirmrand: Style → Bild → Ergebnisleiste |
| 700–1279px | Style + Bild nebeneinander gleich breit (E19); Ergebnisleiste |
| ≥ 1280px | wie 700px-Layout, rechts Punkte-Spalte (U5) |
- Pfad-Linie zwischen Karten nur ⟨ersetzt durch E19⟩, wenn Body-Karte darunter liegt; nebeneinander keine Querlinie.

### U7 Allgemein
- Oberfläche Deutsch; Schema-Begriffe wie Vorlage 2025.
- Optionen als Radio-Gruppen, Bild-Optionen als (versteckte) Checkboxen → per Tastatur bedienbar; Tap-Ziele ≥ 44px.
- Text in der ganzen App nicht markierbar (`user-select: none`, kein Lange-Drücken-Menü), damit Klicks nicht als Markieren enden.
- Kopfbereich nach U0 (kein Zurücksetzen, E15); keine Event-/Team-Zeile (App neutral, wiederverwendbar; E10).
- Body-Schilder: graue Form und blauer Teil getrennt von Punkten und Schrift (eigene Ebenen); Schrift immer über der Linie, auch wo die Linie über dem Schild liegt.

## Technik
- **T1** `index.html` + Ordner `grafiken/` (Body-Bilder), Vanilla HTML/CSS/JS, kein Build, kein Framework, kein Backend, kein Login.
- **T2** Am Dateianfang Datenblöcke, getrennt von UI-Code: `SCHEMA`, `DISCORD`, `GRAFIKEN`. Werte ändern = nur diese Blöcke editieren. Keine Team-Konfig (E10).
- **T3** `SCHEMA`: Stufen mit Optionen; `next` pro Option bildet den Pfad-Graphen; Style-Optionen tragen `tab`; Body-Stufe hat `darstellung: "wegweiser"`, Body-Optionen tragen `figur` + `fuellung`. UI und Rechnung lesen nur `SCHEMA`.
- **T4** Reine Rechenfunktion `berechne(zustand, schema)`; Badges, Ergebnisleiste, Punkte-Spalte und Kopiertext nutzen dieselbe Ausgabe. Für Tests als `window.Rechner` erreichbar.
- **T5** Body-Grafiken in `grafiken/` als WebP (Ränder beschnitten; Mensch 223×640, Chibi 245×320), Pfade im Konfig-Block `GRAFIKEN` (Mensch: je Body-Option-id + `aus`; Chibi: `an`/`aus`). Austausch = Datei ersetzen. Werden beim Start vorgeladen.
- **T6** Keine Dateien von fremden Servern (Schriften als WOFF2 in `schriften/` mit Lizenzen, Grafiken im Repo) → offline und als Discord-Activity nutzbar.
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
| 15 | 3× Half Body, Klick Fullbody | Half Body ×2 + Fullbody ×1, beide leuchten; − → ältester (Half Body) fällt weg → Half Body ×1 + Fullbody ×1 |
| 17 | 4× Fullbody → Chibi → Half Body → Portrait → Chibi; dann − ×3 | FB×3 C×1 → HB×1 FB×2 C×1 → P HB FB C je ×1 → Chibi nimmt ältesten (FB) → P HB C×2 → − nimmt ältesten: C (von FB→C), dann HB, dann P → C×1 |
| 16 | 4× Fullbody, Klick Chibi ×3 | Fullbody ×3/Chibi ×1 → ×2/×2 → Fullbody ×1/Chibi ×3; weiterer Klick Chibi → Chibi ×4; nochmal → unverändert |

## Nicht-Ziele (erste Version)
- Speichern von Angriffen, Ranglisten, Team-Gesamtstände
- Server-/Bot-Anbindung (Posten in Kanal), Bild-Upload
- Mehrsprachigkeit

## Entscheidungen (Nutzer, 12.12.2026)
| ID | Entscheidung | ersetzt |
|---|---|---|
| E1 | Alle Begriffe wie Vorlage 2025, nicht wie Handy-Zeichnung | Q12 |
| E2 | Keine Handschrift (Schriftwahl ersetzt durch E17) | Q11 |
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
| E17 | Design-Übernahme aus Prototyp von fehliqs (https://fehliqs.github.io/Artfight-calculator/; Nutzer 23.12.2026): Hintergrundfarben, heller Kopfbereich mit Banner-Platz (U0), Schriften, Punkte-Spalte rechts im Querformat (U5). Titelschrift dort Poster Cut Neue (Adobe Fonts, nicht frei) → freie Ähnliche Luckiest Guy (Apache 2.0); Text Inter (OFL). Akzent bleibt Orange | E2 (teilw.), U1 Farben |
| E18 | Nutzer 23.12.2026: Charakter-Reihen, Background und Bild-Schalter als Achteck-Knöpfe (45°-Ecken), blauer Teil volle Breite, darunter weißer Streifen mit allen Optionswerten; Body-Schilder und Zähler bleiben spitz mit Punktefeld. Tabs Drawing/Painting/3D ersetzt durch Bildkarten wie Prototyp fehliqs | E13 (teilw.), U2 Tabs |
| E19 | Nutzer 24.12.2026: Knopf-Stil aus eigenem FigCraft-Entwurf für alle Knöpfe (U8); Standardauswahl statt roter Umrandung; nur noch Karten Style (mit Background) und Bild (Anzahl, Body, Extras); Pfad-Linie entfernt | E13, E18, U2–U4 Pfad/Aufteilung, F3 „erst bei gültiger Eingabe“, F4 Abwählen |
| E20 | Nutzer 24.12.2026: Zähler wieder alte Pfeilform (hellblauer Rahmen, dunkelblaue Mitte); „?“ oben rechts in Style und Bild, keins mehr an Zähler und Extras; Extras mit großen Schrägen links unten/rechts oben als getrennte Knöpfe | E19 (Zähler, Hilfe) |
| E21 | Nutzer 24.12.2026 (FigCraft-Entwurf): gewählte Bildkarte und Auswahlkreis blau statt orange, Ecken bleiben rund; Karten-„?“ als orange Pille statt Dreieck | E20 (Karten-Hilfe) |
| E22 | Nutzer 24.12.2026: „?“ an jedem Extra-Knopf; −/+ exakt mittig; Standard-Body Portrait; Zählertext „Charaktere ([×N])“ mit Box (Kerbe mittel) | E19 (Body offen), E20 (keine Extra-Hilfe) |
| E23 | Nutzer 24.12.2026: Zählertext ohne Klammern, Box so hoch wie Wert-Badge; „?“ an den Extra-Knöpfen wieder entfernt (Erklärung im Bild-„?“) | E22 (Zählertext, Extra-Hilfe) |
| E24 | Nutzer 24.12.2026 (FigCraft-Entwurf, Seite „App-Stand 24.12. (4)“): Zähler-Winkel 20/15px, Zahl-Box mit Spitzen und hell; Ergebnisleiste dunkel mit „Punkte“ + oranger Pille statt weißer Leiste mit Formel. Übernommen mit exakter Ausrichtung (Entwurf hatte 1–2px Versatz und außermittigen Zählertext) | E22/E23 (Box), U5 Ergebnisleiste |
| E25 | Nutzer 24.12.2026: Zusatzfelder im Zähler entfernt; Body-Anzahl als zweite Badge „×n“ neben der Wert-Badge statt hinter dem Namen | E20 (Zusatzfelder), E19 („×n“ am Namen) |
| E26 | Nutzer 24.12.2026: Kopf der Punkte-Spalte wie Handy-Leiste (Pille oben, untere Gesamt-Pille entfällt); „×n“-Badge halb so breit | E17 (Spalten-Kopf), E25 (Badge-Breite) |
| E27 | Nutzer 24.12.2026: Style, Bild und Punkte ausgerichtet (gleiche Kopfzeile und Abstände) | — |
| E28 | Nutzer 24.12.2026: „×n“-Badges bei Body 20 % breiter | E26 (Breite) |
| E29 | Nutzer 24.12.2026: Linie testweise wieder, hellblau, nur Style-Karte (Auswahlkreis → Background); Auswahlfelder ≈ 5 % niedriger | E19 (keine Pfad-Linie, teilw.) |
| E30 | Nutzer 24.12.2026: versteckte Titel-Schalter – „I“ = Linie an/aus (Start aus), jedes große „R“ außerhalb von Knöpfen = Zurücksetzen mit gelber Welle durch den Titel | — |
| E11 | Bild-Karte nach Nutzerskizze: Background-Leiste, Knöpfe statt Checkbox-Kästchen, Story-Bonus | E5 |

## Offene Fragen
| ID | Frage | Vorschlag (vorerst umgesetzt) |
|---|---|---|
| Q3 | Was heißt „Im Thema“ 2026/27 (Winterwald vs. Eiswüste): Winter allgemein oder Thema des eigenen Teams? | Label bleibt „Im Thema“ |
| Q6 | Namensfelder (F10) gewünscht? Nicht in Referenz | weglassen |
| Q11 | Story-Bonus genau +5? | +5 |
| Q8 | Schema 2026/27 = Schema 2025 oder Wertänderungen? | Werte aus Vorlage 2025 |
