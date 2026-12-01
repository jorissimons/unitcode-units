---
name: debiteuren-instellen
description: >
  This skill should be used when the user says "debiteuren instellen", "herinneringen inrichten", "betaaltermijn vastleggen", "aanmaningsstappen" or wants to change terms, reminder steps, tone or exceptions for the Unitcode Debiteuren unit. It creates or updates debiteuren-instellingen.md in the client's Unitcode folder.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Debiteuren instellen

Lees eerst `bedrijfsprofiel.md` in de map `Unitcode` als dat bestaat. Neem bedrijfsgegevens, medewerkers, opdrachtgevers, projecten en tarieven daaruit over en vraag alleen wat ontbreekt of specifiek is voor deze unit. Wordt iets gewijzigd dat ook in het bedrijfsprofiel staat, werk het profiel dan ook bij.

Resultaat: `debiteuren-instellingen.md` in de map `Unitcode`, volgens `references/instellingen-sjabloon.md`.

1. Lees het bestand als het bestaat en vraag alleen naar wijzigingen.
2. Vraag waar de openstaande posten vandaan komen: een export uit `~~boekhouding` (Moneybird, Exact Online, Snelstart, AFAS) of een Excel-lijst, en welke kolommen die heeft.
3. Leg de betaaltermijn en de stappen vast (bijvoorbeeld vriendelijke herinnering, tweede herinnering, laatste herinnering) met het aantal dagen per stap.
4. Leg de toon per stap vast met een voorbeeldtekst die de gebruiker goedkeurt.
5. Leg uitzonderingen vast: klanten met een betalingsregeling, facturen in geschil, klanten die altijd eerst gebeld worden.
6. Laat nalezen, sla op en bevestig in één zin.

Neem geen rente, incassokosten of juridische stappen op die de gebruiker niet zelf heeft aangegeven.
