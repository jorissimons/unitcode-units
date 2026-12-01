---
name: onderhoud-vooruit
description: >
  This skill should be used when the user says "welk onderhoud komt eraan",
  "onderhoudsoverzicht machines", "wanneer moet machine X in onderhoud",
  "draaiuren en onderhoud", "onderhoud plannen op draaiuren" or wants to see
  upcoming maintenance based on running hours and the maintenance schedule.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Onderhoud vooruit

1. Lees `machine-instellingen.md` in de map `Unitcode`. Ontbreekt het onderhoudsschema, stel `machinedata-instellen` voor en stop.
2. Bepaal per machine de huidige stand: de laatste bekende draaiuren uit de metingen. Noem de datum van die stand.
3. Reken per machine:
   - Draaiuren sinds het laatste onderhoud = huidige stand min stand bij laatste onderhoud.
   - Resterend = interval min draaiuren sinds het laatste onderhoud.
   - Gemiddeld per week = draaiuren van de laatste drie volledige weken gedeeld door drie. Ontbreken er dagen, reken met de dagen die er wel zijn en zeg dat erbij.
   - Verwacht moment = resterend gedeeld door gemiddeld per week, in weken. Noem dit een verwachting.
   - Bij een interval in maanden: reken vanaf de datum van het laatste onderhoud.
4. Deel in: **Verlopen** (resterend onder nul), **Binnenkort** (binnen het aantal weken uit de instellingen, standaard 4), **Later**.
5. Lever een tabel in de chat, gesorteerd op verwacht moment, en vraag of het onderhoud ingepland moet worden. Is UNIT.04 Planning en uren in gebruik, bied dan aan het daar als voorstel klaar te zetten. Plan zelf niets in.

## Regels
- Gebruik alleen het schema uit de instellingen. Stel zelf geen intervallen voor.
- Wettelijke keuringen en termijnen horen in UNIT.12 Contracten en termijnen. Noem dat als de gebruiker ernaar vraagt.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
