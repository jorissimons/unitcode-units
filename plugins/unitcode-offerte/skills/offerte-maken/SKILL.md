---
name: offerte-maken
description: >
  This skill should be used when the user says "maak een offerte", "offerte voor", "prijsopgave maken", "zet deze aanvraag om in een offerte", "offerte op basis van deze mail" or shares a request for a quote for the Unitcode Offerte op maat unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Offerte maken

1. Lees `offerte-instellingen.md` in de map `Unitcode`. Ontbreekt het, stel `offerte-instellen` voor en stop.
2. Haal uit de aanvraag (mail, notitie of gesprek): klant, contactpersoon, wat er gevraagd wordt, aantallen, locatie, gewenste datum. Wat ontbreekt gaat op de lijst open vragen.
3. Zoek de artikelen en arbeid op in de prijslijst. Gebruik uitsluitend prijzen uit de prijslijst; staat iets er niet in, zet `[PRIJS INVULLEN]` en meld het.
4. Reken volgens `references/controles.md`: regels, subtotaal, btw, totaal en marge per regel en totaal.
5. Stel de offerte op volgens de opbouw en standaardteksten uit de instellingen, in het huisstijlsjabloon. Geef een nieuw offertenummer en vul de geldigheid in.
6. Lever op: korte samenvatting (klant, totaal excl. btw, marge), de lijst open vragen en waarschuwingen, en het bestand `offerte-[nummer].docx` (en pdf als gevraagd) in de map uit de instellingen.
7. Voeg de offerte toe aan het register (status: concept). Verstuur niet; bied aan een concept-mail klaar te zetten.


Bijlagen: via de mailkoppeling kan geen bijlage worden meegestuurd. Noem in het concept welke bijlage erbij hoort, zeg waar het bestand staat en meld dat de gebruiker het zelf toevoegt voor het versturen.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
