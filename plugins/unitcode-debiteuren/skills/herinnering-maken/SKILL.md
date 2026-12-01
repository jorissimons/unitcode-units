---
name: herinnering-maken
description: >
  This skill should be used when the user says "maak de herinneringen", "stuur een betalingsherinnering", "herinnering voor factuur", "aanmaning klaarzetten" or wants payment reminders drafted for the Unitcode Debiteuren unit. It only creates drafts and never sends.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Herinnering maken

1. Lees `debiteuren-instellingen.md` en het laatste debiteurenoverzicht.
2. Bepaal per te late factuur de stap volgens de instellingen. Sla klanten en facturen uit de uitzonderingenlijst over en meld ze.
3. Bundel meerdere facturen van één klant in één bericht.
4. Schrijf het bericht in de toon van die stap, met factuurnummer, datum, bedrag, vervaldatum en het rekeningnummer uit het bedrijfsprofiel. Dreig niet met stappen die niet in de instellingen staan.
5. Zet de berichten klaar als concept in `~~e-mail` of toon ze in de chat. Verstuur nooit.
6. Lever een lijst: klant, facturen, stap, bedrag, en wat nog gecontroleerd moet worden (bijvoorbeeld een betaling die onderweg kan zijn).

Bijlagen: via de mailkoppeling kan geen bijlage worden meegestuurd. Noem in het concept welke bijlage erbij hoort, zeg waar het bestand staat en meld dat de gebruiker het zelf toevoegt voor het versturen.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
