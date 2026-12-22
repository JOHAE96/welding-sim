---
tags:
  - laser
  - schweißen
  - code
  - simulator
Datum: 2026-12-22
---

# Laserschweißen Simulator

Interaktive Web-App, die zeigt, wie Breite, Frequenz, Vorschub und Fokusgröße die Schweißnaht eines pendelnden Laserstrahls (Wobble) beeinflussen.

## Starten

`index.html` im Browser öffnen. Es gibt keinen Build-Schritt und keine Installation.

Die Schrift Barlow wird von Google Fonts geladen. Ohne Internet nutzt die App eine Ersatzschrift und funktioniert sonst gleich.

## Funktionen

- Vier Einstellungen per Regler oder Zahleneingabe
- Animierte Draufsicht mit Zeitlupe
- Verschiebbare Lupe, ein- und ausschaltbar
- Vergleich von zwei Einstellungen nebeneinander
- Anzeige von Spurabstand, Überlappung und weiteren Werten
- Einstellungen bleiben im Browser gespeichert (`localStorage`)

| Einstellung | Bereich |
|---|---|
| Breite | 0–6 mm |
| Frequenz | 5–300 Hz |
| Vorschub | 1–60 mm/s |
| Fokusgröße | 40–200 µm |

## Modell

- Spurabstand = Vorschub ÷ Frequenz
- Überlappung am Nahtrand = 1 − Spurabstand ÷ Fokusgröße, mindestens 0
- Die Naht ist geschlossen, wenn der Spurabstand höchstens so groß ist wie der Fokus.

### Grenzen

Das Modell ist rein geometrisch. Jede Spur ist genau so breit wie der Fokus, das echte Schmelzbad ist meist deutlich breiter. Laserleistung, Material, Blechdicke und Draht sind nicht berücksichtigt. Die App sagt deshalb nichts über Einbrand oder Festigkeit. Echte Einstellungen immer mit einer Probenaht prüfen.

## Aufbau des Codes

HTML, CSS und JavaScript stehen in `index.html`. Das Script ist in sieben Abschnitte gegliedert:

1. Modell: reine Berechnung, ohne DOM
2. Zustand: Einstellungen, Beispiele und Speichern
3. Zeichnen: Canvas mit Übersicht und Lupe
4. Anzeige: Ergebnisse und Knöpfe
5. Lupe: Maus, Touch und Tastatur
6. Animation
7. Bedienung und Start

## Mit GitHub Pages veröffentlichen

Im Repository unter **Settings → Pages** als Quelle **Deploy from a branch** wählen, dann den Branch `main` und den Ordner `/ (root)`.
