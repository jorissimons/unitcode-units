---
name: weekrapport
description: >
  This skill should be used when the user says "maak het weekrapport",
  "weekrapport van vorige week", "hoe staan de projecten ervoor", "welke
  projecten lopen uit", "projectoverzicht", or when the scheduled Monday task
  asks for the weekly report. It compares hours and costs per project to the
  budget and lists deviations first.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Weekrapport

## Stap 1: instellingen en periode
Lees `rapport-instellingen.md` in de map `Unitcode`. Ontbreekt het, stel `rapport-instellen` voor en stop. Periode zonder opgave: de vorige volledige ISO-week.

## Stap 2: gegevens verzamelen
- Uren per project: in de afgelopen week en totaal sinds de start, uit de bron in de instellingen.
- Kosten per project: in de afgelopen week en totaal.
- Voortgang per project uit de bron in de instellingen. Ontbreekt de voortgang, gebruik die niet als 0 maar meld het.

## Stap 3: rekenen
Volg `references/berekeningen.md`. Reken per project: verbruikt uren %, verbruikt kosten %, voortgang %, afwijking en een verwachting voor het eindtotaal.

## Stap 4: signaleren
Zet een project op de lijst "Aandacht" als een van de regels uit `references/berekeningen.md` geldt. Sorteer op grootte van de afwijking.

## Stap 5: opleveren
1. **Samenvatting** in maximaal vijf zinnen: hoeveel projecten lopen, welke vragen aandacht en waarom.
2. **Aandacht**: per project één regel met de afwijking en een mogelijke oorzaak als die uit de gegevens blijkt (bijvoorbeeld veel overuren, onverwachte kosten). Speculeer niet.
3. **Te controleren**: ontbrekende of tegenstrijdige gegevens.
4. **Bestand** `weekrapport-[jaar]-wk[week].xlsx` met tabbladen Samenvatting, Projecten, Te controleren, opgeslagen in de map uit de instellingen.
5. Zet de samenvatting klaar als concept-mail aan de ontvangers als de instellingen dat vragen. Verstuur niet.

Leg de taak vast met `unitcode-logboek` en volg `unitcode-werkwijze`.
