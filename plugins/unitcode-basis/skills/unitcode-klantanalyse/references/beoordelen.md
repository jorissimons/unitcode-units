# Beoordelen en voorstellen

## Project, unit of agent

| Vorm | Wanneer | Wie start het |
| --- | --- | --- |
| Project | Doorlopend werk met eigen context, zoals een klant of bedrijfsonderdeel | De gebruiker werkt erin |
| Unit | Vaste taak met steeds dezelfde invoer en uitvoer | De gebruiker vraagt erom |
| Agent | Een unit die zich heeft bewezen en op een vast moment vanzelf start | De klok |
| Gewoon gesprek | Uitzoekwerk of eenmalig werk | De gebruiker |

- Houd projecten die echt gebruikt worden. Stel geen nieuwe indeling voor als instructies toevoegen genoeg is.
- Voeg projecten samen als ze hetzelfde doel hebben of nauwelijks gebruikt worden.
- Stel een agent pas voor nadat de unit ongeveer vier weken dezelfde uitkomst gaf als het handwerk. Een agent leest en zet klaar; versturen, boeken en verwijderen blijft bij een mens.
- Wat de klant altijd zelf wil doen, wordt geen unit.

## Volgorde van de units

1. Reken per taak de tijd per maand uit: aantal keer in de periode, gedeeld door het aantal maanden, maal minuten per keer. Voor werk buiten Claude om gebruik je het aantal keer per maand dat de gebruiker noemt.
2. Zet de taak met de meeste tijd bovenaan.
3. Schuif een taak naar achteren als de invoer per keer sterk verschilt of als vaste regels nog ontbreken. Schrijf erbij wat eerst nodig is.
4. Is de tijd onbekend, sorteer dan op aantal keer en noem de volgorde een inschatting.

Geef per unit aan: invoer, uitvoer, wat de klant zelf blijft doen, en welk voorbeeld uit een afgelopen week als test kan dienen.

## Past er een bestaande Unitcode-unit bij

| Terugkerend werk | Unit |
| --- | --- |
| Werkbonnen of urenbriefjes naar factuurregels | UNIT.01 Werkbon naar factuur |
| Mail indelen, samenvatten, conceptantwoorden | UNIT.02 Slimme mailbox |
| Offertes op basis van een prijslijst | UNIT.03 Offerte op maat |
| Weekplanning, uren verzamelen | UNIT.04 Planning en uren |
| Uren en kosten naast de begroting, nacalculatie | UNIT.05 Weekrapport en nacalculatie |
| Procedures opzoeken of vastleggen | UNIT.06 Kennisbank |
| Openstaande facturen, herinneringen | UNIT.07 Debiteuren en herinneringen |
| Inkoopfacturen en bonnetjes controleren | UNIT.08 Inkoopfacturen en bonnetjes |
| Aanvragen opvolgen | UNIT.09 Leads en opvolging |
| Verslagen en actiepunten | UNIT.10 Gespreksverslag en acties |
| Inwerken | UNIT.11 Nieuwe medewerker |
| Contracten, keuringen, verlengdata | UNIT.12 Contracten en termijnen |
| Storingen en machinegegevens | UNIT.13 Machinedata en storingen |

Past er niets, schrijf dan "maatwerk". Past een unit gedeeltelijk, zeg wat er ontbreekt. Noem geen prijzen en geen bouwtijd.
