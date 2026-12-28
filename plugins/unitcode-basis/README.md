# Unitcode-unit: Basis (UNIT.00)

Hoort bij elke klant die de stap Basis afneemt. Zorgt dat alle andere units op dezelfde manier werken en dat het team weet wat wel en niet mag.

| Skill | Wat het doet |
| --- | --- |
| `unitcode-starten` | Startsessie: legt het bedrijfsprofiel één keer vast en stelt daarna alle afgenomen units na elkaar in. |
| `unitcode-werkwijze` | Vaste regels voor alle Unitcode-units: mens keurt goed, twijfel melden, gegevens blijven bij de klant, waar de instellingen staan. |
| `ai-afspraken` | Stelt samen met de klant de AI-afspraken op één A4 op en houdt ze bij. |
| `unitcode-logboek` | Zet na elke taak één regel in `Unitcode/logboek.xlsx` (aantallen en tijdwinst, geen inhoud) en maakt het maandoverzicht. Houdt `Unitcode/unitcode-status.md` bij: welke units geïnstalleerd en ingesteld zijn en wanneer ze voor het laatst zijn gebruikt. |
| `mijn-unitcode` | Maakt het overzicht voor de klant (`Unitcode/mijn-unitcode.html`): bespaarde tijd, units in gebruik, aandachtspunten, tips en contact. |
| `unitcode-hulp` | Beantwoordt "welke units heb ik", "hoe werkt dit" en zet een hulpvraag aan Unitcode klaar. |
| `unitcode-bijwerken` | Noemt de versies van de Unitcode-units en loodst de gebruiker door het bijwerken ("update mijn units"); raadt aan eenmalig Sync automatically aan te zetten. Nieuw in 0.5.0. |
| `unitcode-klantanalyse` | Kijkt alleen mee: hoe wordt Claude nu gebruikt, welk werk komt terug, hoeveel tijd kost het, en welke projecten, units en agents passen daarbij. Eén rapport, pas na akkoord naar Unitcode. Nieuw in 0.6.0. |

## Installatie
Zet deze plugin als verplicht aan in de organisatie van de klant. Maak in de opslag van de klant een map `Unitcode` aan; daarin komen de instellingen van alle units en de AI-afspraken.
