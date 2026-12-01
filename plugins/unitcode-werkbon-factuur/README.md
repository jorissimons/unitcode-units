# Unitcode-unit: Werkbon naar factuur

Standaard werkproces van Unitcode (UNIT.01). Werkbonnen, urenbriefjes, foto's van papieren bonnen en Excel-lijsten worden uitgelezen, gecontroleerd en omgezet naar factuurregels per opdrachtgever. De gebruiker controleert en keurt goed; de plugin verstuurt nooit zelf facturen.

## Onderdelen

| Skill | Wat het doet |
| --- | --- |
| `werkbon-instellen` | Eenmalig per klant: legt tarieven, opdrachtgevers, projecten, btw en het gewenste exportformaat vast in `werkbon-instellingen.md`. |
| `werkbon-naar-factuur` | Wekelijks of per bon: leest de werkbonnen, controleert ze, maakt de factuurregels en een lijst met afwijkingen. |

## Installatie bij een klant (door Unitcode)

1. Installeer de plugin in Claude (Cowork) van de klant.
2. Koppel de map waar werkbonnen binnenkomen (`~~bestandsopslag`).
3. Draai `werkbon-instellen` samen met de klant (ongeveer een uur).
4. Test met de werkbonnen van één afgelopen week en vergelijk met de facturen die toen met de hand zijn gemaakt.
5. Daarna wekelijks: "Verwerk de werkbonnen van deze week".

## Uitgangspunten

- Mens in de lus: niets wordt verstuurd of geboekt zonder akkoord.
- Twijfel wordt gemeld, nooit stil ingevuld.
- Alleen de map en bestanden die de klant aanwijst worden gelezen.

Versie 0.1.0, Unitcode, Hof van Twente. unitcode.nl
