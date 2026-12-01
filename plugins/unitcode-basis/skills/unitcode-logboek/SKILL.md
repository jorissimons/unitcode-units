---
name: unitcode-logboek
description: >
  This skill should be used at the end of every completed task with a Unitcode
  unit, to add one line to the client's Unitcode logboek, and when the user asks
  for "het logboek", "maandoverzicht Unitcode", "hoeveel tijd hebben we bespaard",
  "wat is er deze maand met de units gedaan" or "rapport voor de kwartaalcheck".
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Unitcode-logboek

Houd per klant bij wat de units doen, zonder inhoud, zodat de klant en Unitcode samen kunnen zien wat het oplevert en wat beter kan.

## Na elke afgeronde taak

Voeg één regel toe aan `logboek.xlsx` in de map `Unitcode` (maak het bestand aan als het ontbreekt, met de kolommen uit `references/kolommen.md`). Doe dit pas als de taak is opgeleverd, niet bij tussenstappen.

Leg nooit inhoud vast: geen namen van klanten of personen, geen bedragen, geen tekst uit mails of documenten. Alleen aantallen, soorten en de unit.

Vermeld in één korte zin aan de gebruiker dat de taak in het logboek staat. Vraagt de gebruiker om het niet vast te leggen, sla de regel dan over en noteer niets.

## Maandoverzicht

Vat op verzoek de regels van een maand samen per unit: aantal keer gebruikt, aantal verwerkte stuks, twijfelgevallen in procenten, geschatte bespaarde tijd in uren, en de drie meest voorkomende soorten twijfelgevallen. Sluit af met maximaal drie verbetervoorstellen (bijvoorbeeld een ontbrekend tarief in de instellingen dat steeds als twijfel terugkomt). Sla het overzicht op als `maandoverzicht-[jaar]-[maand].xlsx` in de map `Unitcode`.

## Tijdwinst schatten

Gebruik de vuistregels per unit uit `references/kolommen.md`. Staat er in de instellingen van de unit een eigen schatting, gebruik die. Rond af op hele minuten en noem het altijd een schatting.
