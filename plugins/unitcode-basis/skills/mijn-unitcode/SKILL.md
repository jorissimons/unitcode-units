---
name: mijn-unitcode
description: >
  This skill should be used when the user asks for "mijn Unitcode", "het
  overzicht", "dashboard", "wat heeft Unitcode opgeleverd", "hoeveel tijd
  hebben we bespaard", "laat zien welke units ik heb" or wants the client
  overview page refreshed. It builds the page Unitcode/mijn-unitcode.html from
  the logbook and status file, with meters for time saved, the installed units,
  attention points, tips and contact details.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Mijn Unitcode: het overzicht voor de klant

Maak of ververs de pagina `mijn-unitcode.html` in de map `Unitcode` (`~~bestandsopslag`). De pagina laat de klant zien wat de units opleveren.

## Werkwijze

1. Lees in de map `Unitcode`: `logboek.xlsx` (of `logboek.csv`), `unitcode-status.md`, `bedrijfsprofiel.md` en welke instellingenbestanden bestaan. Ontbreekt het logboek, maak dan een pagina met nullen en zeg dat de cijfers volgen na de eerste taken.
2. Reken volgens `references/rekenregels.md`: minuten, stuks en taken voor de lopende maand en in totaal, en de minuten per maand voor maximaal de laatste zes maanden.
3. Stel de lijsten samen:
   - **units**: alle geïnstalleerde Unitcode-units behalve Basis, met of het instellingenbestand bestaat, laatst gebruikt, aantal keer deze maand en één voorbeeldvraag om te starten.
   - **aandacht**: units die geïnstalleerd maar niet ingesteld zijn, en velden met `NOG INVULLEN` in instellingen (alleen de naam van het veld).
   - **tips**: maximaal drie, alleen als het logboek ze onderbouwt, bijvoorbeeld een soort twijfel die vaak terugkomt en met een instelling te voorkomen is. Noem het aantal.
   - **aanbevolen**: maximaal twee units die de klant nog niet heeft en die aansluiten op wat hij al gebruikt, met één zin waarom. Geen prijzen.
   - **contact**: de gegevens van Unitcode en, als die in het bedrijfsprofiel staat, de datum van het volgende spreekuur of de kwartaalcheck.
4. Kopieer `assets/mijn-unitcode-sjabloon.html` ongewijzigd en vervang alleen het JSON-object tussen de regels `UNITCODE-DATA-BEGIN` en `UNITCODE-DATA-EIND` door de nieuwe gegevens, met exact dezelfde veldnamen. Verander niets aan de opmaak of het script. Schrijf elk teken `<` in tekstwaarden als `<`.
5. Sla op als `mijn-unitcode.html` in de map `Unitcode` en zeg in één zin waar de pagina staat en wat de belangrijkste meter laat zien.

## Regels

- Geen inhoud uit het werk van de klant: geen namen van zijn klanten of medewerkers, geen bedragen uit facturen of offertes. Alleen aantallen, units en tijd.
- `uurwaarde` komt uit het bedrijfsprofiel ("Waarde per bespaard uur"). Staat die er niet, laat het veld weg (waarde `null`); de pagina toont dan geen bedrag. Vraag er bij de eerste keer één keer naar.
- Noem de bespaarde tijd altijd een schatting.
- Volg `unitcode-werkwijze` en leg het verversen vast met `unitcode-logboek`.
