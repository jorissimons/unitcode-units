---
name: leads-opvolgen
description: >
  This skill should be used when the user says "wie moet ik opvolgen", "leadoverzicht", "opvolgen van vandaag", "status van de leads", "hoeveel leads hebben we gewonnen" for the Unitcode Leads unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Leads opvolgen

1. Lees `leads-instellingen.md` en `leadlijst.xlsx`.
2. Werk statussen bij die de gebruiker noemt, met datum en een korte notitie.
3. Toon de leads waarvan de opvolgdatum vandaag of eerder is, oudste eerst, met de laatste notitie.
4. Zet per lead op verzoek een kort opvolgbericht klaar als concept, in de toon van het bedrijf. Na twee opvolgingen zonder reactie: stel voor te bellen of de lead op "verloren" te zetten, de gebruiker beslist.
5. Geef op verzoek cijfers over een periode: aantal nieuwe leads per bron, aantal per fase, percentage gewonnen.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
