<img src="logo.svg" width="72" alt="Logo KI-Verbrauch">

# KI-Verbrauch

Rechner, der schätzt, wie viel Strom, Wasser und CO₂ in einem Claude-Abo stecken und was das samt Chips und Rechenzentrum zu Industriepreisen kostet.

**Zur Seite:** https://hiaselabs.github.io/ki-verbrauch/

## Was man einstellen kann

- Auslastung vom Wochenlimit in Prozent (Standard 80 %)
- Laufzeit in Monaten und Abo (Pro, Max, Ultra)
- Strompreis: Industrie Deutschland (Standard), Industrie USA, Haushalt Deutschland
- Lebensdauer der Chips: 3, 5 (Standard) oder 7 Jahre
- Strom pro Token: niedrig, mittel, hoch
- den bezahlten Preis pro Monat

## So wird gerechnet

| Schritt | Annahme |
|---|---|
| Tokens | 2,6 Mrd. im Monat bei vollem Pro-Limit |
| Strom | 170 kWh für 3,2 Mrd. Tokens |
| Kühlwasser | rund 1,1 Liter je kWh |
| Wasser im Kraftwerk | 4,52 Liter je kWh |
| CO₂ | 545 g je kWh, 84 € je Tonne |
| Chips und Rechenzentrum | rund 1 € je kWh, Modell von Epoch AI für 1 GW |
| Strompreis | 17,2 ct je kWh (Industrie Deutschland) |
| Wasserpreis | 2,06 € je m³ |

Anthropic veröffentlicht keine Verbrauchswerte, alle Ergebnisse sind Schätzungen. Die Quellen sind auf der Seite verlinkt. Alle Annahmen stehen in `index.html` im Block `const A`.

## Technik

Eine einzelne HTML-Datei ohne Build und ohne Tracking. Schriften liegen im Ordner `fonts` (Barlow, SIL Open Font License, siehe `fonts/OFL.txt`).

Privates Projekt, nicht von Anthropic.
