---
name: storing-uitleg
description: >
  This skill should be used when the user says "wat betekent foutcode",
  "machine geeft melding", "wat moet ik doen bij storing", "is deze storing
  eerder voorgekomen", "storing opzoeken" or mentions an error code of a
  machine and wants to know what it means and what happened before.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Storing uitleggen

1. Lees `machine-instellingen.md` en de codelijst. Vraag om machine en code als die niet genoemd zijn.
2. Zoek de code op. Staat hij niet in de codelijst, zeg dat en raad niet. Verwijs naar de handleiding of de leverancier en bied aan de code toe te voegen via `machinedata-instellen` zodra de betekenis bekend is.
3. Geef, in deze volgorde:
   - **Wat het betekent**: de omschrijving uit de codelijst, in gewone taal.
   - **Eerste actie volgens de codelijst**: letterlijk wat daar staat.
   - **Eerder voorgekomen**: hoe vaak deze code op deze machine in de beschikbare gegevens staat, de laatste drie keren met datum en duur, en of het toeneemt.
   - **Meer lezen**: is UNIT.06 Kennisbank in gebruik, zoek dan de passage in de handleiding en noem bestand en pagina.
4. Sluit af met wie volgens de instellingen verantwoordelijk is voor de machine.

## Regels
- Stel geen diagnose en verzin geen oplossing. Alleen wat in de codelijst, de handleiding of de eerdere gegevens staat.
- Raad nooit aan een beveiliging te overbruggen of te resetten zonder de oorzaak te kennen.
- Bij koudemiddel, gas, hoge druk of elektra: het werk hoort bij een bevoegd monteur. Zeg dat erbij.
- Is er gevaar voor mensen, zeg dan als eerste: machine veilig stellen en de verantwoordelijke bellen.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
