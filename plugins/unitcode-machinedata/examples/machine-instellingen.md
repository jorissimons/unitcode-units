# Machine-instellingen Voorbeeld Koelhuis BV

Laatst bijgewerkt: 30 november 2026, door Unitcode (testset, alle gegevens verzonnen)

## Machines
| Machine | Naam | Type | Locatie | Verantwoordelijke | Status |
| --- | --- | --- | --- | --- | --- |
| KU-01 | Koelunit vriescel 1 | Koelunit | Vriescel 1 | Tim Voorbeeld | in bedrijf |
| KU-02 | Koelunit vriescel 2 | Koelunit | Vriescel 2 | Tim Voorbeeld | in bedrijf |
| KU-03 | Koelunit koelcel A | Koelunit | Koelcel A | Tim Voorbeeld | in bedrijf |
| KU-04 | Koelunit laadruimte | Koelunit | Laadruimte | Tim Voorbeeld | in bedrijf |

## Bronnen
- Meldingen: meldingen-wk46-48.csv, kolommen: begin, einde, machine, code
- Metingen: metingen-wk46-48.csv, één regel per machine per dag
- Codelijst: codelijst.csv
- Nieuw bestand: wekelijks, via de gateway in de technische ruimte
- Tijd: Nederlandse tijd

## Grenswaarden
| Machine of type | Meetwaarde | Ondergrens | Bovengrens | Eenheid |
| --- | --- | --- | --- | --- |
| Alle koelunits | persdruk_gem_bar | | 21,0 | bar |
| KU-01 | ruimtetemp_max_c | | -17,0 | graden C |
| KU-02 | ruimtetemp_max_c | | -17,0 | graden C |
| KU-03 | ruimtetemp_max_c | | 6,0 | graden C |
| KU-04 | ruimtetemp_max_c | | 12,0 | graden C |

## Onderhoud
| Machine | Interval | Stand bij laatste onderhoud | Datum laatste onderhoud | Uitgevoerd door |
| --- | --- | --- | --- | --- |
| KU-01 | 4000 draaiuren | 37890 | 2026-05-18 | Voorbeeld Koeltechniek |
| KU-02 | 4000 draaiuren | 36710 | 2026-08-03 | Voorbeeld Koeltechniek |
| KU-03 | 4000 draaiuren | 21660 | 2026-09-14 | Voorbeeld Koeltechniek |
| KU-04 | 4000 draaiuren | 13480 | 2026-07-06 | Voorbeeld Koeltechniek |

Vooruit melden vanaf: 4 weken voor het verwachte moment.

## Signaleren
- Melding neemt toe: 3 keer of meer in de week en meer dan in de week ervoor
- Lange stilstand: 60 minuten of langer aaneen
- Ook melden: onbekende code, melding zonder einde, dag zonder metingen

## Rapport
- Ontvangers: alleen als bestand
