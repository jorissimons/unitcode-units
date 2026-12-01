---
name: contract-vastleggen
description: >
  This skill should be used when the user says "leg dit contract vast", "zet deze keuring in het register", "nieuw onderhoudscontract", "wanneer loopt dit contract af", "lees dit contract" or shares a contract, policy or inspection report for the Unitcode Contracten unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Contract vastleggen

1. Lees `contracten-instellingen.md` en `contractregister.xlsx`.
2. Lees het document. Haal op: partij, onderwerp, soort, ingangsdatum, einddatum, opzegtermijn, automatische verlenging ja of nee, bedrag en periode, volgende keuring of onderhoudsbeurt, en waar het document staat.
3. Reken de uiterste opzegdatum volgens `references/rekenregels.md`.
4. Staat een datum of de opzegtermijn niet duidelijk in het document, zet dat bij Te controleren. Leg niet uit wat een clausule juridisch betekent; verwijs bij twijfel naar de eigenaar of een adviseur.
5. Voeg de regel toe aan het register en bevestig wat is vastgelegd. Bestaat het contract al, werk de regel bij en meld het verschil.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
