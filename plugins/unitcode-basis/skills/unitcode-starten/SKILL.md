---
name: unitcode-starten
description: >
  This skill should be used when Unitcode units are set up for the first time
  or when several units are added at once, for example "start Unitcode",
  "richt de units in", "startsessie", "alle units instellen", "nieuwe klant
  instellen" or "bedrijfsprofiel maken". It collects the shared company
  details once in bedrijfsprofiel.md and then runs the setup of every
  purchased unit in one session.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Startsessie: alle units in één keer instellen

## Stap 1: welke units
Kijk welke Unitcode-plugins zijn geïnstalleerd (namen beginnen met `unitcode-`) en bevestig met de gebruiker welke units ingesteld moeten worden. Noem de volgorde uit stap 3. Is nog niet duidelijk welke units passen, of gebruikt de klant Claude al langer, stel dan eerst `unitcode-klantanalyse` voor.

## Stap 0: koppelingen controleren
Controleer voordat het instellen begint, en leg de antwoorden vast in het bedrijfsprofiel onder "Omgeving en pakketten":
1. Welk Claude-abonnement: Pro (één gebruiker) of Team (meerdere gebruikers, centraal beheer).
2. Microsoft 365 of Google Workspace, en bij Microsoft: zakelijk account of persoonlijk account (Outlook.com, Hotmail).
3. Bij een zakelijk Microsoft-account: wie de beheerder van de Microsoft-omgeving is. Die moet één keer toestemming geven voor de koppeling met Claude. Is dat nog niet gebeurd, help dan dat te regelen en stel alleen de units in die zonder mail en agenda werken.
4. Of de mail bij Microsoft of Google staat. Staat de mail bij een andere partij, dan werken de units voor mail en agenda niet via de koppeling; meld dat.
5. Of bij elke marketplace van Unitcode (Customize > Plugins > ⋮) **Sync automatically** aan staat. Zo niet, laat het de gebruiker aanzetten (zie `unitcode-bijwerken`), zodat nieuwe versies vanzelf binnenkomen.
6. Bij Pro: of in de privacy-instellingen het gebruik van gesprekken voor modeltraining uit staat.
Zie `references/koppelingen.md`.

## Stap 2: bedrijfsprofiel
Leg de gegevens die meerdere units gebruiken één keer vast in `bedrijfsprofiel.md` in de map `Unitcode` (`~~bestandsopslag`), volgens `references/bedrijfsprofiel-sjabloon.md`. Vraag alleen naar de onderdelen die de gekozen units nodig hebben (zie de tabel in het sjabloon). Bestaat het profiel al, toon het en vraag alleen naar wijzigingen.

## Stap 3: units na elkaar instellen
Doorloop de instel-skill van elke gekozen unit in deze volgorde, omdat latere units gegevens van eerdere gebruiken:
1. `ai-afspraken` (Basis)
2. `planning-instellen` (Planning en uren)
3. `werkbon-instellen` (Werkbon naar factuur)
4. `rapport-instellen` (Weekrapport)
5. `offerte-instellen` (Offerte op maat)
6. `mailbox-instellen` (Slimme mailbox)
7. `kennisbank-instellen` (Kennisbank)
8. `inkoop-instellen` (Inkoopfacturen en bonnetjes)
9. `debiteuren-instellen` (Debiteuren en herinneringen)
10. `leads-instellen` (Leads en opvolging)
11. `verslag-instellen` (Gespreksverslag en acties)
12. `contracten-instellen` (Contracten en termijnen)
13. `inwerken-instellen` (Nieuwe medewerker)
14. `machinedata-instellen` (Machinedata en storingen)

Elke instel-skill leest eerst `bedrijfsprofiel.md` en vraagt alleen wat specifiek is voor die unit. Sla tussendoor op, zodat de sessie onderbroken en later hervat kan worden. Houd in `bedrijfsprofiel.md` onder "Startsessie" bij welke units klaar zijn.

## Stap 4: afronden
Geef een overzicht: welke units zijn ingesteld, wat nog `NOG INVULLEN` is, en per unit één voorbeeldvraag om te beginnen. Stel voor om per unit een eerste test te doen met gegevens van een afgelopen week. Maak tot slot het overzicht met `mijn-unitcode` en laat zien waar de pagina staat. Leg de startsessie vast met `unitcode-logboek`; die maakt ook `unitcode-status.md` aan. Vraag de gebruiker de map `Unitcode` te delen met Unitcode (alleen lezen is genoeg), zodat status en logboek op afstand te volgen zijn.
