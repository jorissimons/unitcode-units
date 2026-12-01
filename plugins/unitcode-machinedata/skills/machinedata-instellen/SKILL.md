---
name: machinedata-instellen
description: >
  This skill should be used when the user says "machinedata instellen",
  "storingsrapport inrichten", "machines vastleggen", "foutcodes toevoegen",
  "grenswaarden aanpassen", "onderhoudsschema vastleggen", or wants to change
  machines, data sources, limits or recipients for the Unitcode machine data
  unit. It creates or updates machine-instellingen.md in the client's Unitcode
  folder.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Machinedata instellen

Lees eerst `bedrijfsprofiel.md` in de map `Unitcode` als dat bestaat en neem bedrijfsgegevens en medewerkers daaruit over. Vraag alleen wat ontbreekt of specifiek is voor deze unit.

Het resultaat is `machine-instellingen.md` in de map `Unitcode` (`~~bestandsopslag`).

## Werkwijze

1. Lees `machine-instellingen.md` als het al bestaat en vraag alleen naar wijzigingen.
2. Vraag in korte blokken naar de onderdelen uit `references/instellingen-sjabloon.md`. Begin met de machines.
3. Vraag waar de exportbestanden staan en vraag om één voorbeeldbestand. Lees het en leg vast welke kolom wat betekent, volgens `references/dataformaat.md`. Ontbreekt iets dat nodig is, zeg wat er mist en wie dat kan leveren (meestal de machinebouwer of de installateur van de gateway).
4. Vraag om de codelijst: per foutcode een omschrijving, of de machine erdoor stilstaat, en de eerste actie. Staat die in een handleiding, lees hem dan daaruit en laat de lijst nalezen.
5. Leg de grenswaarden vast per machine of type. Neem ze over van de klant. Stel zelf geen technische grenswaarden voor.
6. Leg het onderhoudsschema vast: interval in draaiuren of in maanden, en de stand bij het laatste onderhoud.
7. Vraag of het rapport elke maandag automatisch moet klaarstaan. Zo ja, help met het inplannen volgens `references/inplannen.md`.
8. Laat alles nalezen, sla op en bevestig in één zin.

## Regels
- Vul geen grenswaarden, intervallen of betekenissen van codes zelf in. Ontbrekend is `NOG INVULLEN`.
- Deze unit maakt geen verbinding met machines. Vraagt de gebruiker daarom, leg uit dat dit via een gateway of datalogger loopt en dat Unitcode dat apart afstemt.
- Volg de regels van `unitcode-werkwijze`.
