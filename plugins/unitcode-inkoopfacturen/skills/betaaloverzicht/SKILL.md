---
name: betaaloverzicht
description: >
  This skill should be used when the user says "wat moet ik betalen", "betaaloverzicht", "welke facturen vervallen deze week", "betaallijst maken" for the Unitcode Inkoopfacturen unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Betaaloverzicht

1. Lees de verwerkte inkoopbestanden en `inkoop-instellingen.md`.
2. Toon de facturen die nog niet als betaald zijn gemarkeerd, gesorteerd op vervaldatum: deze week, volgende week, later, en al vervallen.
3. Geef per groep het totaalbedrag. Markeer facturen die nog bij Te controleren staan: die horen niet op de betaallijst voordat ze zijn goedgekeurd.
4. Waarschuw bij een IBAN dat afwijkt van eerdere facturen van dezelfde leverancier.
5. Lever het overzicht als tabel en als `betaaloverzicht-[datum].xlsx`. Zet geen betalingen klaar bij de bank.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
