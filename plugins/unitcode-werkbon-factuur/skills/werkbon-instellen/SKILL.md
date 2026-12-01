---
name: werkbon-instellen
description: >
  This skill should be used when the user says "werkbon instellen", "facturatie
  inrichten", "tarieven vastleggen", "nieuwe opdrachtgever toevoegen", "stel de
  werkbon-unit in" or wants to change rates, clients, projects, VAT or the export
  format used by the Werkbon naar factuur unit. It creates or updates the
  settings file werkbon-instellingen.md.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Werkbon-unit instellen

Lees eerst `bedrijfsprofiel.md` in de map `Unitcode` als dat bestaat. Neem bedrijfsgegevens, medewerkers, opdrachtgevers, projecten en tarieven daaruit over en vraag alleen wat ontbreekt of specifiek is voor deze unit. Wordt iets gewijzigd dat ook in het bedrijfsprofiel staat, werk het profiel dan ook bij.

Leg samen met de gebruiker vast hoe werkbonnen in dit bedrijf worden omgezet naar factuurregels. Het resultaat is één bestand `werkbon-instellingen.md` in de map `Unitcode` in de opslag van de klant (`~~bestandsopslag`). De skill `werkbon-naar-factuur` leest dat bestand elke keer.

## Werkwijze

1. Zoek eerst of `werkbon-instellingen.md` al bestaat. Bestaat het, lees het en vraag alleen naar wat de gebruiker wil wijzigen.
2. Vraag anders in korte blokken, niet alles tegelijk, naar de onderdelen uit `references/instellingen-sjabloon.md`. Begin met de opdrachtgevers en tarieven; dat bepaalt de rest.
3. Vraag om twee of drie echte voorbeeldwerkbonnen en een factuur die met de hand is gemaakt van dezelfde week. Leid daaruit af:
   - welke velden op de werkbon staan en hoe ze heten;
   - hoe uren worden geschreven (decimaal, van-tot, met pauze);
   - hoe de factuurregel eruitziet (omschrijving, eenheid, groepering).
   Leg dit vast onder "Werkbonformaat" en "Factuurregel".
4. Laat de gebruiker de ingevulde instellingen nalezen en pas aan tot ze kloppen.
5. Sla het bestand op en bevestig in één zin waar het staat.

## Regels

- Vul nooit zelf tarieven, btw-percentages of klantgegevens in. Vraag ze na of laat het veld leeg met `NOG INVULLEN`.
- Gebruik bedragen exclusief btw, in euro, met een komma als decimaalteken.
- Noteer bij elke opdrachtgever een korte naam zoals die op werkbonnen voorkomt (bijvoorbeeld "VDB" voor Van den Berg Installatietechniek), zodat de koppeling later lukt.
- Houd persoonsgegevens beperkt tot wat voor de factuur nodig is: naam van de medewerker en eventueel personeelsnummer. Geen BSN, adres of geboortedatum.
- Schrijf in gewone taal, zonder gedachtestreepjes.
