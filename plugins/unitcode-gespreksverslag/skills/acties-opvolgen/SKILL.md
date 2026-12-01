---
name: acties-opvolgen
description: >
  This skill should be used when the user says "welke acties staan open", "actielijst", "bereid het overleg voor", "wat was er afgesproken met", "agenda voor het volgende overleg" for the Unitcode Gespreksverslag unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Acties opvolgen

1. Lees `actielijst.xlsx` en `verslag-instellingen.md`.
2. Werk statussen bij die de gebruiker noemt (klaar, loopt, vervalt) met datum.
3. Toon open acties per persoon, te late bovenaan.
4. Maak op verzoek een agenda voor het volgende overleg: open acties uit het vorige verslag, daarna nieuwe punten die de gebruiker noemt.
5. Zoek op verzoek in eerdere verslagen wat er over een onderwerp of met een klant is afgesproken, met het verslag en de datum als bron.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
