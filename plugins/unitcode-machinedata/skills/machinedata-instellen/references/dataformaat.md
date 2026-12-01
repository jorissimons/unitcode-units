# Wat de export moet bevatten

De unit heeft drie soorten gegevens nodig. De namen van kolommen mogen anders zijn; leg in de instellingen vast welke kolom wat is.

## 1. Meldingen (verplicht)
Eén regel per melding of storing.

| Gegeven | Voorbeeld | Opmerking |
| --- | --- | --- |
| Begin | 2026-11-25 02:10 | Datum en tijd |
| Einde | 2026-11-25 06:40 | Leeg als de melding nog actief is |
| Machine | KU-02 | Zelfde naam als in de instellingen |
| Code | E40 | Moet in de codelijst staan |

## 2. Metingen (aanbevolen)
Eén regel per machine per dag (of per uur). Minimaal de draaiuren; daarnaast de meetwaarden waar grenswaarden voor gelden.

## 3. Codelijst (verplicht)
Per code: omschrijving, of de machine erdoor stilstaat (ja of nee), en de eerste actie volgens de handleiding of de monteur.

## Als de gegevens rechtstreeks van een bus komen
Ruwe gegevens van een CAN-bus zijn zonder vertaaltabel niet te lezen. De gateway of datalogger moet ze eerst omzetten naar namen en eenheden (bijvoorbeeld met het DBC-bestand of de documentatie van de machinebouwer). Krijgt de unit een bestand met alleen identificatienummers en hexadecimale waarden, dan verwerkt hij het niet en meldt hij dat de vertaling ontbreekt.

## Tijd
Leg vast in welke tijdzone de export staat. Zonder opgave gaat de unit uit van Nederlandse tijd.
