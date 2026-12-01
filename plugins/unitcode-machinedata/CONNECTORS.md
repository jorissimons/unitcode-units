# Connectors

## Hoe verwijzingen naar tools werken

De bestanden in deze plugin gebruiken `~~categorie` als plaatshouder voor de tool die de klant gebruikt. Unitcode ondersteunt twee omgevingen: **Microsoft 365** (standaard, de meeste klanten) en **Google Workspace**. Unitcode koppelt bij de installatie de juiste connector in Claude.

## Connectors voor deze plugin

| Categorie | Plaatshouder | Microsoft 365 (standaard) | Google Workspace |
| --- | --- | --- | --- |
| Bestandsopslag | `~~bestandsopslag` | OneDrive of SharePoint | Google Drive |
| E-mail | `~~e-mail` | Outlook | Gmail |
| Spreadsheet | `~~spreadsheet` | Excel | Google Sheets (Excel-bestanden blijven ook mogelijk) |
| Machinedata | `~~machinedata` | Exportbestand (CSV of Excel) in een vaste map | idem |

## Machinedata: alleen bestanden, geen directe verbinding

Deze unit leest exportbestanden. Hij maakt geen verbinding met een machine, een PLC, een CAN-bus of een besturing, en stuurt nooit iets naar een machine.

De gegevens komen uit de machine via een gateway, datalogger, PLC of dienst voor beheer op afstand, die ze als bestand in een vaste map in `~~bestandsopslag` zet. Het inrichten daarvan (CAN-bus, CANopen, J1939, Modbus, OPC UA, een vertaaltabel zoals een DBC-bestand) is maatwerk per machine en hoort niet bij deze unit. Zie `skills/machinedata-instellen/references/dataformaat.md` voor wat de export moet bevatten.

Is onduidelijk welke omgeving de klant gebruikt, kijk dan in de map `Unitcode` of vraag het. Werk bij twijfel met Microsoft 365 en Excel.
