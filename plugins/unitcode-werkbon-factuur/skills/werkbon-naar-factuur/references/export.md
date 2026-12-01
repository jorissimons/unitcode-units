# Exportformaat factuurregels

## Standaard (Excel of CSV)
Kolommen, in deze volgorde, tenzij de instellingen iets anders zeggen:

| Kolom | Inhoud |
| --- | --- |
| Opdrachtgever | Volledige naam uit de instellingen |
| Debiteurnummer | Uit de instellingen |
| Project | Projectnaam of -nummer |
| Week | ISO-weeknummer, bijvoorbeeld 2026-W48 |
| Omschrijving | Volgens het sjabloon uit de instellingen |
| Aantal | Uren, kilometers of stuks, twee decimalen |
| Eenheid | uur, km, stuk, dag |
| Tarief | Excl. btw |
| Bedrag | Aantal maal tarief, excl. btw |
| Btw | Percentage of "verlegd" |
| Bron | Bestandsnaam van de werkbon(nen) |
| Status | "akkoord" of "controleren" |

CSV: puntkomma als scheidingsteken, komma als decimaalteken, UTF-8.

## Per boekhoudpakket
Gebruik het importformaat van het pakket van de klant (`~~boekhouding`) als dat in de instellingen staat; zie `boekhoudpakketten.md`. Weet je het formaat niet zeker, lever dan de standaard Excel en meld dat de import nog moet worden afgestemd.

## Excel-opmaak
- Eén tabblad "Factuurregels", één tabblad "Te controleren", één tabblad "Samenvatting".
- Regels met status "controleren" geel markeren.
- Totalen met formules, niet als vaste getallen.
