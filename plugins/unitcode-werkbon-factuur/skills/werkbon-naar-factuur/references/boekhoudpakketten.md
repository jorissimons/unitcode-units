# Boekhoudpakketten

Unitcode ondersteunt de vier pakketten die bij MKB-klanten het meest voorkomen: **Moneybird**, **Exact Online**, **Snelstart** en **AFAS**.

## Werkwijze
1. Lever factuurregels standaard als Excel volgens `export.md`. Dat werkt bij alle vier.
2. Wil de klant rechtstreeks importeren, vraag dan bij het instellen om een voorbeeld: een export of importsjabloon uit het eigen pakket. Leg de kolomnamen en volgorde daarvan vast in `werkbon-instellingen.md` onder "Export".
3. Gebruik daarna exact die kolommen. Verzin geen importformaat: elk pakket en elke administratie kan andere velden verwachten (debiteurnummers, artikelcodes, grootboekrekeningen, btw-codes).
4. Boek of verstuur nooit zelf in het pakket. Het importbestand is een voorstel dat de gebruiker zelf inleest.

## Per pakket vastleggen in de instellingen
- Debiteurnummers van de opdrachtgevers zoals ze in het pakket staan.
- Artikel- of productcodes voor uren, overuren, kilometers en materialen, als het pakket die gebruikt.
- Btw-codes zoals het pakket ze noemt (bijvoorbeeld voor 21 procent en verlegd).
- Of facturen als concept worden ingelezen (aanbevolen) of direct definitief.
