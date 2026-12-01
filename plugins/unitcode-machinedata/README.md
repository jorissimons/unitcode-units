# Unitcode-unit: Machinedata en storingen (UNIT.13)

Maakt van de exportbestanden van machines een leesbaar rapport: welke machine stond stil, hoe lang en waardoor, welke melding steeds vaker terugkomt, en welk onderhoud eraan komt. Bij een foutcode geeft de unit de uitleg uit de codelijst en wat er eerder mee gebeurd is.

De unit werkt op exportbestanden. Hij is niet verbonden met de machine en stuurt nooit iets aan. Hij is bedoeld voor terugkijken per dag of week, niet voor alarmen die binnen seconden moeten aankomen. Die horen in de besturing.

| Skill | Wat het doet |
| --- | --- |
| `machinedata-instellen` | Eenmalig per klant: machines, waar de exportbestanden staan, kolommen, codelijst, grenswaarden, onderhoudsschema en wie het rapport krijgt. |
| `storingsrapport` | Maakt het rapport over een dag of week: stilstand en beschikbaarheid per machine, grootste oorzaken, meldingen die toenemen en overschreden grenswaarden. |
| `onderhoud-vooruit` | Zet draaiuren naast het onderhoudsschema en laat zien welk onderhoud er de komende weken aankomt. |
| `storing-uitleg` | Legt een foutcode uit met de codelijst van de klant en laat zien wanneer die eerder voorkwam. |

Werkt samen met UNIT.06 Kennisbank (handleidingen bij een foutcode), UNIT.04 Planning en uren (onderhoud inplannen) en UNIT.00 Basis (werkwijze en logboek).

## Status
Eerste versie van de rapportkant, gebouwd en getest op een verzonnen testset. Nog niet getest met een echte export van een machine. Het inlezen per merk en type wordt per klant afgestemd.

## Testen
De map `examples/` bevat een verzonnen testset van vier koelunits in een koelhuis (week 46 tot en met 48 van 2026). Vraag: "Maak het storingsrapport voor week 48 met de testbestanden". De verwachte uitkomst staat in `examples/README.md`.
