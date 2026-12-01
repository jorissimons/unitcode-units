---
name: unitcode-logboek
description: >
  This skill should be used at the end of every completed task with a Unitcode
  unit, to add one line to the client's Unitcode logboek, and when the user asks
  for "het logboek", "maandoverzicht Unitcode", "hoeveel tijd hebben we bespaard",
  "wat is er deze maand met de units gedaan", "rapport voor de kwartaalcheck", "status van de units" or "welke units staan aan".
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

## Statusbestand bijwerken

Werk na elke logboekregel ook `unitcode-status.md` in de map `Unitcode` bij (maak het aan als het ontbreekt), volgens `references/status-sjabloon.md`. Het bestand is één pagina en wordt telkens overschreven, niet aangevuld.

- Zet erin welke Unitcode-plugins op dit moment geïnstalleerd zijn (namen beginnen met `unitcode-`) met hun versie, voor zover die te zien is. Is de versie niet te achterhalen, schrijf "onbekend".
- Zet per unit of het instellingenbestand bestaat, de datum van het laatste gebruik en het aantal keer gebruikt in de lopende maand (tel de logboekregels).
- Werk alleen de regel bij van de unit die net is gebruikt en de datum bovenaan; laat de rest staan.
- Geen inhoud: geen namen van klanten of personen, geen bedragen.
- Sla dit over als de gebruiker heeft gevraagd niets vast te leggen.

## Maandoverzicht

Vat op verzoek de regels van een maand samen per unit: aantal keer gebruikt, aantal verwerkte stuks, twijfelgevallen in procenten, geschatte bespaarde tijd in uren, en de drie meest voorkomende soorten twijfelgevallen. Sluit af met maximaal drie verbetervoorstellen (bijvoorbeeld een ontbrekend tarief in de instellingen dat steeds als twijfel terugkomt). Sla het overzicht op als `maandoverzicht-[jaar]-[maand].xlsx` in de map `Unitcode`.

## Tijdwinst schatten

Gebruik de vuistregels per unit uit `references/kolommen.md`. Staat er in de instellingen van de unit een eigen schatting, gebruik die. Rond af op hele minuten en noem het altijd een schatting.
