---
name: weekplanning
description: >
  This skill should be used when the user says "maak de planning", "planning volgende week", "wie staat waar", "controleer de planning", "past dit project nog in de planning" or "wie is beschikbaar" for the Unitcode Planning en uren unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Weekplanning

1. Lees `planning-instellingen.md` in de map `Unitcode`. Ontbreekt het, stel `planning-instellen` voor en stop.
2. Lees de bestaande planning en beschikbaarheid voor de gevraagde week (standaard: volgende week) uit de bron in de instellingen.
3. Maak of controleer de planning volgens `references/planningsregels.md`: per dag per medewerker het project en de uren.
4. Lever op: een overzicht per medewerker en per project, de lijst conflicten (dubbel gepland, te veel uren, vaardigheid ontbreekt, project onderbezet) met een voorstel per conflict, en het bestand `planning-[jaar]-wk[week].xlsx`.
5. Wijzig de agenda of het planningsbestand van de klant alleen na akkoord. Stuur zelf geen berichten aan medewerkers; bied aan een bericht klaar te zetten.


Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
