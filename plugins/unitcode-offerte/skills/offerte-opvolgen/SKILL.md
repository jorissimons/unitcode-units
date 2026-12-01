---
name: offerte-opvolgen
description: >
  This skill should be used when the user says "welke offertes staan open", "offertes opvolgen", "herinnering offerte", "offerte is akkoord", "offerteregister" or wants to track and follow up quotes for the Unitcode Offerte op maat unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Offertes opvolgen

1. Lees `offerte-instellingen.md` en het register `offerteregister.xlsx` (kolommen: nummer, datum, klant, omschrijving, bedrag excl. btw, status, verstuurd op, opvolgen op, opmerking).
2. Werk statussen bij die de gebruiker noemt (verstuurd, akkoord, afgewezen, verlopen). Verlopen: geldigheid voorbij zonder akkoord.
3. Toon de offertes die opgevolgd moeten worden volgens de termijnen uit de instellingen, met het bedrag en hoe lang ze openstaan.
4. Zet op verzoek per offerte een korte herinnering klaar als concept-mail in de toon van het bedrijf. Verstuur niet.
5. Geef op verzoek een overzicht: aantal offertes, totaal bedrag, scoringspercentage (akkoord gedeeld door verstuurd) over de gekozen periode.


Bijlagen: via de mailkoppeling kan geen bijlage worden meegestuurd. Noem in het concept welke bijlage erbij hoort, zeg waar het bestand staat en meld dat de gebruiker het zelf toevoegt voor het versturen.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
