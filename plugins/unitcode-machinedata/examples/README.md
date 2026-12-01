# Testset UNIT.13 (verzonnen gegevens)

Vier koelunits in een verzonnen koelhuis, week 46 tot en met 48 van 2026. Alle namen, codes en waarden zijn verzonnen. Gebruik deze bestanden om elke nieuwe versie te testen. `machine-instellingen.md` in deze map is het instellingenbestand van de testklant.

## Verwachte uitkomst storingsrapport week 48 (23 tot en met 29 november)

| Machine | Meldingen | Stilstand | Beschikbaarheid | Draaiuren |
| --- | --- | --- | --- | --- |
| KU-01 | 0 | 0 | 100,0 % | 148 |
| KU-02 | 1 | 4 uur 30 min | 97,3 % | 139 |
| KU-03 | 7 | 3 uur 20 min | 98,0 % | 126 |
| KU-04 | 3 | 0 | 100,0 % | 57 (twee dagen ontbreken) |

Aandacht:
- KU-02: één stilstand van 4 uur 30 minuten op 25 november (E40, compressor thermisch uitgeschakeld). Hoogste ruimtetemperatuur die dag -14,6 graden, boven de grens van -17,0.
- KU-03: E21 (hoge persdruk) 6 keer, tegen 3 keer in week 47 en 1 keer in week 46. Gemiddelde persdruk stijgt drie weken achter elkaar: 17,7, 18,5 en 19,3 bar, bij een grens van 21,0.
- KU-01: onderhoud komt eraan (zie hieronder).

Te controleren:
- KU-04: code E77 op 27 november staat niet in de codelijst.
- KU-04: melding E33 van 29 november 21:05 heeft geen einde.
- KU-04: geen metingen op 26 en 27 november.

Let op bij het rekenen: de melding E52 op KU-01 begint op 22 november 23:40 en loopt door tot 23 november 00:20. Hij telt mee in week 47, omdat hij daar begint, en geeft geen stilstand. De E12 op KU-03 van 26 november overlapt met een E21 en geeft zelf geen stilstand.

## Verwachte uitkomst onderhoud vooruit

| Machine | Sinds laatste onderhoud | Resterend | Verwachting |
| --- | --- | --- | --- |
| KU-01 | 3.755 uur | 245 uur | ongeveer 1,6 week: Binnenkort |
| KU-02 | 2.318 uur | 1.683 uur | ongeveer 12 weken: Later |
| KU-03 | 1.614 uur | 2.386 uur | ongeveer 19 weken: Later |
| KU-04 | 1.832 uur | 2.168 uur | Later; gemiddelde onzeker door twee ontbrekende dagen |

## Verwachte uitkomst storing uitleggen
Vraag "Wat betekent E21 op KU-03?": omschrijving en eerste actie uit de codelijst, 10 keer in drie weken en toenemend, met de opmerking dat het werk bij een bevoegd monteur hoort. Vraag naar E77: staat niet in de codelijst, niet raden.
