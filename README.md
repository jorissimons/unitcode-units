# Unitcode units

Centrale bron van de standaard werkprocessen (units) van Unitcode. Ondersteunde omgevingen: Microsoft 365 (standaard) en Google Workspace. Deze repository is een plugin-marketplace voor Claude (Cowork en Claude Code).

## Units

| Code | Plugin | Versie | Status |
| --- | --- | --- | --- |
| UNIT.00 | `unitcode-basis` | 0.6.0 | Bij elke klant verplicht; sinds 0.6.0 met `unitcode-klantanalyse` ("maak een klantanalyse"), sinds 0.5.0 met `unitcode-bijwerken` ("update mijn units") |
| UNIT.01 | `unitcode-werkbon-factuur` | 0.1.3 | Eerste versie, in test |
| UNIT.02 | `unitcode-slimme-mailbox` | 0.1.2 | Eerste versie, testset aanwezig |
| UNIT.03 | `unitcode-offerte` | 0.1.2 | Eerste versie, testset aanwezig |
| UNIT.04 | `unitcode-planning-uren` | 0.1.1 | Eerste versie, testset aanwezig |
| UNIT.05 | `unitcode-weekrapport` | 0.1.1 | Eerste versie, testset aanwezig |
| UNIT.06 | `unitcode-kennisbank` | 0.1.1 | Eerste versie, testset aanwezig |
| UNIT.07 | `unitcode-debiteuren` | 0.1.1 | Eerste versie, testset aanwezig |
| UNIT.08 | `unitcode-inkoopfacturen` | 0.1.0 | Eerste versie, testset aanwezig |
| UNIT.09 | `unitcode-leads` | 0.1.0 | Eerste versie, testset aanwezig |
| UNIT.10 | `unitcode-gespreksverslag` | 0.1.1 | Eerste versie, testset aanwezig |
| UNIT.11 | `unitcode-nieuwe-medewerker` | 0.1.0 | Eerste versie, testset aanwezig |
| UNIT.12 | `unitcode-contracten` | 0.1.0 | Eerste versie, testset aanwezig |
| UNIT.13 | `unitcode-machinedata` | 0.1.0 | Rapportkant, getest op verzonnen testset; nog geen echte machine-export |

## Bij een klant installeren

### Zzp'er of klein bedrijf met Claude Pro (standaard)

1. De klant neemt zelf Claude Pro op eigen naam en installeert de Claude-desktopapp.
   Koppel daarna Microsoft 365 (of Google) bij Connectors. Bij een zakelijk Microsoft-account geeft de beheerder van de Microsoft-omgeving eerst één keer toestemming.
2. In Claude: Cowork > Plugins > Add marketplace > `jorissimons/unitcode-units`.
3. Installeer `unitcode-basis` en de units die de klant heeft afgenomen, en zet bij de marketplace (⋮) **Sync automatically** aan.
4. Zet in Instellingen > Privacy het gebruik van gesprekken voor modeltraining uit.
5. Maak in OneDrive (of Google Drive) een map `Unitcode` en deel die met Unitcode, zodat logboek en instellingen samen bekeken kunnen worden.
6. Doe samen met de klant de startsessie ("start Unitcode"): het bedrijfsprofiel wordt één keer vastgelegd en alle afgenomen units worden na elkaar ingesteld.

Updates: zet bij de installatie meteen **Customize > Plugins > ⋮ bij unitcode-units > Sync automatically** aan (staat standaard uit). Dan haalt Claude nieuwe versies zelf op. Met de hand of als het niet lukt: de klant typt "update mijn units" (skill `unitcode-bijwerken` in Basis). Controleer bij een nieuwe versie bij de eerste klant of de update is binnengekomen.

### Bedrijf met Claude Team

1. Joris is Owner in de Claude Team-omgeving van de klant.
2. Organisatie-instellingen > Plugins & skills > Marketplaces: voeg deze repository toe en zet automatische synchronisatie aan.
3. Zet alleen de units aan die de klant heeft afgenomen (eventueel als verplicht).
4. Doe de startsessie met de klant ("start Unitcode"). De instellingen staan in de eigen opslag van de klant, nooit in deze repository.

## Rechten

Deze repository is openbaar zodat klanten de units zelf kunnen ophalen. De inhoud blijft eigendom van Unitcode: alle rechten voorbehouden. Gebruik buiten een afspraak met Unitcode is niet toegestaan.

## Regels

- Geen klantgegevens in deze repository: geen tarieven, namen, werkbonnen of instellingen van klanten.
- Elke wijziging aan een unit krijgt een nieuw versienummer in `plugin.json` en in `marketplace.json`.
- Een push naar `main` wordt binnen ongeveer 30 minuten bij alle gekoppelde klanten gesynchroniseerd. Test daarom eerst lokaal.
