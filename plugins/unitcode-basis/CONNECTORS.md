# Connectors

## Hoe verwijzingen naar tools werken

De bestanden in deze plugin gebruiken `~~categorie` als plaatshouder voor de tool die de klant gebruikt. Unitcode ondersteunt twee omgevingen: **Microsoft 365** (standaard, de meeste klanten) en **Google Workspace**. Unitcode koppelt bij de installatie de juiste connector in Claude.

## Connectors voor deze plugin

| Categorie | Plaatshouder | Microsoft 365 (standaard) | Google Workspace |
| --- | --- | --- | --- |
| Bestandsopslag | `~~bestandsopslag` | OneDrive of SharePoint | Google Drive |
| E-mail | `~~e-mail` | Outlook | Gmail |
| Agenda | `~~agenda` | Outlook-agenda | Google Agenda |
| Spreadsheet | `~~spreadsheet` | Excel | Google Sheets (Excel-bestanden blijven ook mogelijk) |
| Boekhouding | `~~boekhouding` | Moneybird, Exact Online, Snelstart of AFAS (standaard: import via Excel of CSV) | idem |

Is onduidelijk welke omgeving de klant gebruikt, kijk dan in de map `Unitcode` of vraag het. Werk bij twijfel met Microsoft 365 en Excel.
