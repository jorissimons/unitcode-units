---
name: ai-afspraken
description: >
  This skill should be used when the user asks to "AI-afspraken opstellen",
  "AI-beleid maken", "wat mag wel en niet met Claude", "afspraken over AI voor
  het team", "AI-afspraken bijwerken", or when a new employee asks what the
  rules are for using AI at the company. It drafts or updates the one-page AI
  agreement (ai-afspraken.md) in the client's Unitcode folder.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# AI-afspraken op één A4

Lees eerst `bedrijfsprofiel.md` in de map `Unitcode` als dat bestaat. Neem bedrijfsgegevens, medewerkers, opdrachtgevers, projecten en tarieven daaruit over en vraag alleen wat ontbreekt of specifiek is voor deze unit. Wordt iets gewijzigd dat ook in het bedrijfsprofiel staat, werk het profiel dan ook bij.

Stel samen met de gebruiker de AI-afspraken van het bedrijf op, of beantwoord vragen erover.

## Nieuw opstellen

1. Vraag in korte blokken naar de punten uit `references/sjabloon.md`: welke gegevens wel en niet in Claude mogen, wie de beheerder is, wat altijd door een mens wordt gecontroleerd, en wie aanspreekpunt is.
2. Stel voor wat gebruikelijk is in het MKB, maar laat de gebruiker kiezen. Neem niets op dat de gebruiker niet heeft bevestigd.
3. Houd het op één A4: maximaal tien afspraken, in gewone taal, in de je-vorm gericht aan de medewerker.
4. Sla op als `ai-afspraken.md` in de map `Unitcode` en bied aan er een Word-document of pdf van te maken om uit te delen.

## Vraag van een medewerker

Lees `ai-afspraken.md` en antwoord kort met de afspraak die erover gaat. Staat het er niet in, zeg dat en verwijs naar de beheerder uit de afspraken.

## Bijwerken

Laat zien wat er verandert, pas aan na akkoord en zet de datum van de laatste wijziging bovenaan.
