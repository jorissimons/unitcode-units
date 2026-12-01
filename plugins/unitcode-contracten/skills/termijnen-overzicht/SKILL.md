---
name: termijnen-overzicht
description: >
  This skill should be used when the user says "wat loopt er af", "termijnen deze maand", "welke contracten moet ik opzeggen", "welke keuringen komen eraan", "contractoverzicht" for the Unitcode Contracten unit. It can also run as a monthly scheduled task.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Termijnenoverzicht

1. Lees `contracten-instellingen.md` en `contractregister.xlsx`.
2. Toon voor de gevraagde periode (standaard de komende 90 dagen), gesorteerd op datum: uiterste opzegdata, einddata, automatische verlengingen, keuringen en onderhoudsbeurten.
3. Zet bovenaan wat binnen de waarschuwingstermijn valt en wat al verlopen is.
4. Geef per regel de eigenaar en een voorstel voor de actie (verlengen, opzeggen, afspraak plannen); de eigenaar beslist.
5. Sla op als `termijnen-[jaar]-[maand].xlsx`. Bied aan per actie een concept-bericht klaar te zetten of, bij onderhoud bij klanten, een afspraak voor te stellen. Verstuur en plan niets zonder akkoord.
6. Op verzoek: help dit overzicht elke eerste maandag van de maand in te plannen als geplande taak.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
