---
name: storingsrapport
description: >
  This skill should be used when the user says "maak het storingsrapport",
  "storingen van vorige week", "welke machine stond stil", "hoe draaiden de
  machines", "machineoverzicht", "beschikbaarheid per machine", or when the
  scheduled Monday task asks for the machine report. It turns machine export
  files into downtime per machine, main causes, rising alarms and exceeded
  limits.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Storingsrapport

## Stap 1: instellingen en periode
Lees `machine-instellingen.md` in de map `Unitcode`. Ontbreekt het, stel `machinedata-instellen` voor en stop. Periode zonder opgave: de vorige volledige ISO-week (maandag 00:00 tot en met zondag 24:00).

## Stap 2: gegevens lezen en controleren
Lees de meldingen, de metingen en de codelijst uit de bronnen in de instellingen. Controleer voordat je rekent:
- Staan er alleen identificatienummers en hexadecimale waarden in, stop dan en meld dat de vertaling ontbreekt (zie `dataformaat.md` bij `machinedata-instellen`).
- Zet op de lijst Te controleren: een code die niet in de codelijst staat, een melding zonder einde, een machine die niet in de instellingen staat, en een dag zonder metingen.

## Stap 3: rekenen
Volg `references/berekeningen.md`. Reken per machine: aantal meldingen, stilstand in uren en minuten, beschikbaarheid, en per code het aantal in deze week en in de weken ervoor.

## Stap 4: signaleren
Zet een machine op de lijst Aandacht als een van de regels uit `references/berekeningen.md` geldt. Sorteer op stilstand, daarna op aantal meldingen.

## Stap 5: opleveren
1. **Samenvatting** in maximaal vijf zinnen, in gewone taal: hoeveel machines, totale stilstand, welke machine aandacht vraagt en waarom.
2. **Aandacht**: per machine één of twee regels met de cijfers. Noem bij een code de omschrijving en de eerste actie uit de codelijst, met de woorden "volgens de codelijst".
3. **Per machine**: tabel met meldingen, stilstand, beschikbaarheid en draaiuren.
4. **Te controleren**: ontbrekende of onduidelijke gegevens.
5. **Bestand** `storingsrapport-[jaar]-wk[week].xlsx` met tabbladen Samenvatting, Machines, Meldingen, Te controleren, in de map uit de instellingen.
6. Zet de samenvatting klaar als concept-mail aan de ontvangers als de instellingen dat vragen. Verstuur niet.

## Regels
- Stel geen diagnose. Je mag zeggen wat de cijfers laten zien en wat de codelijst als eerste actie noemt. De oorzaak vaststellen doet de monteur.
- Raad niemand aan een beveiliging te overbruggen, een melding te negeren of een grenswaarde te verruimen.
- Gaat het om koudemiddel, gas, hoge druk, elektra of een andere installatie waar een bevoegd persoon voor nodig is, zeg dan dat het werk door een bevoegd monteur gedaan moet worden.
- Dit rapport kijkt terug. Staat er een melding open die volgens de codelijst de machine stillegt, zet die dan bovenaan en zeg dat de gebruiker dit nu bij de machine of de besturing moet nakijken.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
