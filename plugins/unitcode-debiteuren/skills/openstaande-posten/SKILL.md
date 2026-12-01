---
name: openstaande-posten
description: >
  This skill should be used when the user says "wat staat er open", "openstaande facturen", "debiteurenoverzicht", "wie moet nog betalen", "ouderdomsanalyse" or shares an export of unpaid invoices for the Unitcode Debiteuren unit.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Openstaande posten

1. Lees `debiteuren-instellingen.md`. Ontbreekt het, stel `debiteuren-instellen` voor en stop.
2. Lees de export met openstaande posten. Reken per factuur het aantal dagen over de vervaldatum, met de peildatum van vandaag tenzij de gebruiker een andere noemt.
3. Deel in volgens `references/rekenregels.md`: nog niet vervallen, 1 tot 30 dagen, 31 tot 60 dagen, meer dan 60 dagen.
4. Lever op: totaal openstaand en totaal te laat, de vijf grootste posten, per klant het saldo en de oudste factuur, en welke herinneringsstap nu aan de beurt is.
5. Zet bij Te controleren: facturen zonder vervaldatum, creditnota's die niet zijn verrekend, dubbele factuurnummers, klanten uit de uitzonderingenlijst.
6. Sla op als `debiteuren-[jaar]-wk[week].xlsx`.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
