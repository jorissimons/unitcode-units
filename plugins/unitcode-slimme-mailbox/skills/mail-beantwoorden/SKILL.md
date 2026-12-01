---
name: mail-beantwoorden
description: >
  This skill should be used when the user says "beantwoord deze mail", "maak een concept", "schrijf een antwoord", "concepten klaarzetten", "reageer op de offerteaanvragen" or wants draft replies in the company tone for the Unitcode Slimme mailbox. It only creates drafts and never sends.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Mail beantwoorden

1. Lees `mailbox-instellingen.md` voor toon, vaste antwoorden en de lijst "nooit een concept".
2. Bepaal welke mails een concept krijgen: wat de gebruiker aanwijst, of de mails uit het laatste overzicht die geen persoonlijke behandeling vereisen.
3. Schrijf per mail een concept volgens `references/antwoordregels.md`, in de toon uit de instellingen. Gebruik een vast antwoord als dat past en pas het aan op de vraag.
4. Gebruik alleen feiten uit de mail, de instellingen of bronnen die de gebruiker aanwijst. Ontbreekt informatie (prijs, datum, beschikbaarheid), zet dan `[INVULLEN: ...]` in het concept en meld het.
5. Zet de concepten klaar in `~~e-mail` als concept, of toon ze in de chat als de gebruiker dat liever heeft. Verstuur nooit.
6. Geef een lijst: per concept de mail, wat er nog ingevuld of gecontroleerd moet worden.


Bijlagen: via de mailkoppeling kan geen bijlage worden meegestuurd. Noem in het concept welke bijlage erbij hoort, zeg waar het bestand staat en meld dat de gebruiker het zelf toevoegt voor het versturen.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
