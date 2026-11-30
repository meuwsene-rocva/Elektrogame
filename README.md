# ElektroSchakel Simulator — ROC van Amsterdam (NEN 1010)

Interactief en educatief HTML5-spel in één enkel zelfstandig `index.html`-bestand waarmee MBO-studenten Elektrotechniek (niveau 2 t/m 4) in **8 oplopende praktijklevels** lichtschakelingen, aarding, centraaldozen, impulsrelais en storingzoeken leren volgens **NEN 1010**.

## Overzicht van de 8 levels

1. **Enkelvoudige schakeling** *(Basis)* — 1 lamp (`E1`) met 1 enkelpolige schakelaar (`S1`)
2. **Wisselschakeling / Hotelschakeling** *(Basis+)* — 1 lamp met 2 wisselschakelaars (`S1`, `S2`)
3. **Serieschakeling (dubbele schakelaar)** *(Gemiddeld)* — 2 lampen (`E1`, `E2`) onafhankelijk geschakeld
4. **Schakelaar + WCD met randaarde** *(Gemiddeld)* — Permanente fase + introductie geel/groene beschermingsleiding (`PE`)
5. **Kruisschakeling (3 bedieningspunten)** *(Gevorderd)* — 2 wisselschakelaars + 1 kruisschakelaar (`S2`), keuring over alle 8 standen
6. **Centraaldoos met Wago-lasklemmen** *(Gevorderd)* — Praktijkgetrouw verdelen via Wago-lasklemmen (`L`, `N`, `PE`)
7. **Pulsdrukkers met impulsrelais (K1)** *(Niveau 3/4)* — 2 pulsdrukkers parallel, scheiding stuurstroom & hoofdstroom
8. **Storingzoeken (Foutopsporing)** *(Expert)* — 5 realistische NEN 1010-fouten opsporen en herstellen

## NEN 1010 Draadkleuren & Beveiliging

- **Bruin (`#8B4513`)** — Fasedraad (`L`)
- **Blauw (`#2563eb`)** — Nuldraad (`N`)
- **Zwart (`#1B1918`)** — Schakeldraad (`T`)
- **Geel/Groen (`PE`)** — Beschermingsleiding / randaarde (vanaf Level 4)
- Realtime **BFS-graafsimulatie** met directe detectie van **kortsluiting (`L ↔ N`)** en **aardsluiting (`L ↔ PE`)**, inclusief shake-animatie, uitschakelende B16-automaat en waarschuwingsbanner.

## ELO Embed-ondersteuning (Canvas, itslearning, Moodle)

Het bestand werkt zonder build-step direct op **GitHub Pages**. Gebruik de `</>` **Embed**-knop rechtsboven of URL-parameters:

- `?embed=true` — Compacte ELO-weergave op het keuzemenu (verbergt footer en Embed-knop; wordt ook automatisch gedetecteerd via `window.self !== window.top`)
- `?embed=true&level=1` t/m `?embed=true&level=8` — Start direct op het gekozen level
