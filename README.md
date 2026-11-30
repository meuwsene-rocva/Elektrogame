# ElektroSchakel Simulator — ROC van Amsterdam (NEN 1010)

Interactief en educatief HTML5-spel waarmee MBO-studenten Elektrotechniek (niveau 2 t/m 4) in **8 oplopende praktijklevels** lichtschakelingen, aarding, centraaldozen, impulsrelais en storingzoeken leren volgens **NEN 1010**.

## Bestanden (Volledige simulator + losse Canvas-oefeningen)

| Bestand | Inhoud |
| :--- | :--- |
| `index.html` | Volledige simulator met keuzemenu, voortgangsbalk en alle 8 levels |
| `level-1-enkelvoudige-schakeling.html` | **Oefening 1 (Basis):** Enkelvoudige schakeling |
| `level-2-wisselschakeling.html` | **Oefening 2 (Basis+):** Wisselschakeling (hotelschakeling) |
| `level-3-serieschakeling.html` | **Oefening 3 (Gemiddeld):** Serieschakeling (dubbele schakelaar, 2 lampen) |
| `level-4-schakelaar-wcd-aarde.html` | **Oefening 4 (Gemiddeld):** Schakelaar + WCD met randaarde (`PE`) |
| `level-5-kruisschakeling.html` | **Oefening 5 (Gevorderd):** Kruisschakeling (3 bedieningspunten) |
| `level-6-centraaldoos-wago.html` | **Oefening 6 (Gevorderd):** Centraaldoos met Wago-lasklemmen (`L`, `N`, `PE`) |
| `level-7-impulsrelais.html` | **Oefening 7 (Niveau 3/4):** Pulsdrukkers (`P1`/`P2`) met impulsrelais (`K1`) |
| `level-8-storingzoeken.html` | **Oefening 8 (Expert):** Storingzoeken (5 NEN 1010-fouten herstellen) |

Elke losse `level-*.html` is volledig zelfstandig en vergrendeld op die ene oefening (zonder keuzemenu of level-switcher), zodat studenten in Canvas gefocust blijven op de toegewezen opdracht.

## ELO Embed-ondersteuning (Canvas, itslearning, Moodle)

Alle bestanden werken zonder build-step direct op **GitHub Pages**. In een `<iframe>` of met `?embed=true` worden de footer en de Embed-knop automatisch verborgen.
