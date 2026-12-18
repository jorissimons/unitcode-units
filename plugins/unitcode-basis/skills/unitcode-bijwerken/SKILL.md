---
name: unitcode-bijwerken
description: >
  This skill should be used when the user asks "update mijn units", "update
  Unitcode", "werk de units bij", "zijn mijn units actueel", "is er een nieuwe
  versie", "welke versie heb ik", or when Unitcode announces a new version.
  Shows the installed versions of the Unitcode units and walks the user through
  updating them, and through turning on automatic updates once.
---

# Units bijwerken (Unitcode)

De units van Unitcode komen uit een plugin-marketplace: `jorissimons/unitcode-units` voor de standaardunits, en voor maatwerk een eigen marketplace per klant (bijvoorbeeld `jorissimons/jobassist-units`). Een nieuwe versie zet Unitcode daar neer. Claude kan een plugin niet zelf vervangen: dat doet de Claude-app, met de knop bij de marketplace of vanzelf als automatisch synchroniseren aan staat. Deze skill legt dat in gewone taal uit, zodat de gebruiker niets hoeft te onthouden.

## Werkwijze

1. Noem per geïnstalleerde Unitcode-plugin (naam begint met `unitcode-`, of het maatwerk van deze klant) de versie. Lees die uit `.claude-plugin/plugin.json` van de plugin (veld `version`; voor deze plugin `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`). Lukt dat voor een plugin niet, zeg dat dan en ga door.
2. Leg de stappen uit, één voor één, en wacht na elke stap op een "ok" of een vraag:
   1. Klik links in Claude op **Customize** (Aanpassen) en dan op **Plugins**.
   2. Zoek de marketplace van Unitcode (**unitcode-units**, en bij maatwerk ook die van het eigen bedrijf) en klik op de drie puntjes (**⋮**) ernaast.
   3. Kies **Check for updates** (of **Update**). Krijg je "plugin sync failed", wacht dan een halve minuut en probeer het één keer opnieuw.
   4. Staat in hetzelfde menu **Sync automatically** (automatisch synchroniseren) nog uit, zet het aan. Dan haalt Claude nieuwe versies voortaan zelf op. Doe dit voor elke marketplace van Unitcode.
   5. Begin daarna een nieuw gesprek. Een nieuwe versie werkt pas in een nieuw gesprek.
3. Vraag de gebruiker in het nieuwe gesprek "welke versie heb ik" te typen om te zien of het gelukt is.
4. Is de versie niet veranderd terwijl Unitcode een nieuwe versie heeft aangekondigd: laat de gebruiker de marketplace verlaten (**⋮** > Remove) en opnieuw toevoegen, en de plugins opnieuw installeren. Instellingen en het bedrijfsprofiel staan in de map `Unitcode` van de klant, niet in de plugin, en blijven dus staan. Lukt ook dat niet, zet dan een conceptmail (niet versturen) aan info@unitcode.nl klaar met alleen de versies, de foutmelding en de genomen stappen, en leg het vast met `unitcode-logboek`.

Bij Claude Team regelt de beheerder dit centraal (Organisatie-instellingen > Plugins & skills > Marketplaces, automatische synchronisatie aan). Zeg dat dan en verwijs naar de beheerder of naar Unitcode.

## Wekelijkse herinnering (optioneel)

Is automatisch synchroniseren niet beschikbaar en wil de gebruiker er niet aan denken, bied dan een geplande taak aan (**Scheduled** in de zijbalk, of in het gesprek "elke maandag om 8:00 ..."): naam `Unitcode units bijwerken`, wekelijks maandag 08:00, opdracht "Gebruik unitcode-bijwerken: noem mijn versies en herinner me in één zin aan Customize > Plugins > Check for updates." Maak die alleen als de gebruiker ja zegt.

## Vaste regels

- Verstuur geen mail; alleen het concept uit stap 4, dat de gebruiker zelf verstuurt.
- Wijzig geen bestanden van de plugins en geen instellingen van de klant.
- Gewone taal: "de units van Unitcode" is genoeg, de gebruiker hoeft niet te weten wat een marketplace is.
