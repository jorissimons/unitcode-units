---
name: rapport-instellen
description: >
  This skill should be used when the user says "weekrapport instellen",
  "nacalculatie inrichten", "projecten en begrotingen vastleggen", "afwijkgrens
  aanpassen", "weekrapport elke maandag", or wants to change projects, budgets,
  data sources or recipients for the Unitcode weekly report. It creates or
  updates rapport-instellingen.md in the client's Unitcode folder.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Weekrapport instellen

Lees eerst `bedrijfsprofiel.md` in de map `Unitcode` als dat bestaat. Neem bedrijfsgegevens, medewerkers, opdrachtgevers, projecten en tarieven daaruit over en vraag alleen wat ontbreekt of specifiek is voor deze unit. Wordt iets gewijzigd dat ook in het bedrijfsprofiel staat, werk het profiel dan ook bij.

Leg samen met de gebruiker vast waar het weekrapport zijn gegevens vandaan haalt en wat het moet signaleren. Het resultaat is `rapport-instellingen.md` in de map `Unitcode` (`~~bestandsopslag`).

## Werkwijze

1. Lees `rapport-instellingen.md` als het al bestaat en vraag alleen naar wijzigingen.
2. Vraag in korte blokken naar de onderdelen uit `references/instellingen-sjabloon.md`. Begin met de lopende projecten en hun begroting.
3. Vraag waar de uren staan. Is UNIT.01 Werkbon naar factuur in gebruik, gebruik dan de factuurregels en `werkbon-instellingen.md` als bron. Anders een urenlijst in `~~spreadsheet`.
4. Vraag waar kosten staan (inkoop, materiaal, inhuur): meestal een export uit `~~boekhouding` of een Excel-lijst.
5. Leg de afwijkgrens vast. Standaard 10 procent; leg in één voorbeeld uit wat dat betekent.
6. Vraag of het rapport elke maandag automatisch moet klaarstaan. Zo ja, help met het inplannen volgens `references/inplannen.md`.
7. Laat alles nalezen, sla op en bevestig in één zin.

## Regels
- Vul geen begrotingen of tarieven zelf in. Ontbrekend is `NOG INVULLEN`.
- Volg de regels van `unitcode-werkwijze`.
