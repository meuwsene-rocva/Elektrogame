# ElektroSchakel Simulator — ROC van Amsterdam (NEN 1010)

Interactief en educatief HTML5-spel in één enkel zelfstandig `index.html`-bestand waarmee MBO-studenten Elektrotechniek de **enkelvoudige schakeling** en de **wisselschakeling (hotelschakeling)** leren aansluiten volgens **NEN 1010**.

## Functies

- **Huisstijl ROC van Amsterdam:** ROC-rood (`#ED1A3B`), antraciet (`#1B1918`), Andreaskruisen (`✕✕✕`) en blauwdruk-tekenbord (`viewBox="0 0 900 460"`).
- **Draadkleuren volgens NEN 1010:**
  - **Bruin (`#8B4513`)** — Fasedraad (`L`)
  - **Blauw (`#2563eb`)** — Nuldraad (`N`)
  - **Zwart (`#1B1918`)** — Schakeldraad (`T`)
- **Realtime elektrische simulatie (BFS):**
  - Interactieve schakelaars met bewegende rode schakelhendel
  - Gloeiende lamp (`E1`) bij gesloten stroomkring
  - Directe kortsluitingsdetectie met shake-animatie en waarschuwingsbanner
- **NEN 1010 Keuring:** Controleert draadkleuren, klemmen en werking over alle schakelstanden met gerichte didactische hints.
- **Twee levels:**
  - **Level 1:** Enkelvoudige schakeling
  - **Level 2:** Wisselschakeling (hotelschakeling)

## ELO Embed-ondersteuning (Canvas, itslearning, Moodle)

Het spel werkt zonder build-step direct op **GitHub Pages**. Gebruik de `</>` **Embed**-knop rechtsboven of de volgende URL-parameters:

- `?embed=true` — Compacte weergave (verbergt footer en Embed-knop; wordt ook automatisch gedetecteerd in een `<iframe>`)
- `?embed=true&level=1` — Start direct op Level 1 (Enkelvoudige schakeling)
- `?embed=true&level=2` — Start direct op Level 2 (Wisselschakeling)
