---
name: werkbon-naar-factuur
description: >
  This skill should be used when the user says "verwerk de werkbonnen",
  "werkbonnen van deze week", "maak de factuurregels", "facturatie klaarzetten",
  "urenbriefjes verwerken", "wat moet ik deze week factureren" or uploads
  werkbonnen, urenbriefjes, timesheets or photos of paper work orders and wants
  invoice lines per client. It reads the work orders, checks them against
  werkbon-instellingen.md and prepares invoice lines plus a list of exceptions
  for human approval.
metadata:
  version: "0.1.0"
  author: Unitcode
---

# Werkbon naar factuur

Zet werkbonnen om naar controleerbare factuurregels. De gebruiker is de controleur: lever een voorstel en een lijst met twijfelgevallen, verstuur of boek nooit zelf.

## Stap 1: instellingen laden

Zoek `werkbon-instellingen.md` in de map `Unitcode` van de klant (`~~bestandsopslag`), of anders in de werkmap. Ontbreekt het bestand, stop dan en stel voor om eerst `werkbon-instellen` te doorlopen. Werk nooit met gegokte tarieven.

## Stap 2: werkbonnen verzamelen

- Bepaal de periode. Zonder opgave: de vorige volledige week (maandag tot en met zondag).
- Lees alle werkbonnen in de opgegeven map of bijlagen: pdf, foto, Excel of CSV. Lees handgeschreven bonnen zorgvuldig; noteer per veld hoe zeker de lezing is.
- Houd per werkbon bij uit welk bestand hij komt, zodat de gebruiker hem kan terugvinden.

## Stap 3: per regel uitlezen

Haal per gewerkte dag of regel op: datum, medewerker, opdrachtgever, project, begin- en eindtijd of aantal uren, pauze, soort uren, omschrijving, materialen, kilometers en of de bon is afgetekend. Volg de veldnamen uit "Werkbonformaat" in de instellingen. Zie `references/controles.md` voor hoe uren worden berekend.

## Stap 4: controleren

Voer alle controles uit `references/controles.md` uit. Elke afwijking komt op de lijst "Te controleren" met: werkbon, wat er afwijkt en een voorstel. Neem een regel met twijfel wel op in het voorstel, maar markeer hem duidelijk.

## Stap 5: factuurregels maken

- Groepeer zoals de instellingen voorschrijven (standaard: opdrachtgever, dan project, dan week).
- Pas het tarief per soort uren en opdrachtgever toe. Reken bedragen exclusief btw en rond pas af op het totaal per regel, op twee decimalen.
- Gebruik de omschrijving uit "Factuurregel" in de instellingen.

## Stap 6: opleveren

Lever in deze volgorde:

1. **Samenvatting**: per opdrachtgever het aantal uren en het bedrag excl. btw, plus het aantal werkbonnen en het aantal twijfelgevallen.
2. **Te controleren**: de afwijkingen, belangrijkste eerst.
3. **Factuurregels**: als tabel en als bestand in het exportformaat uit de instellingen (zie `references/export.md`), opgeslagen in de opgegeven map met de naam `factuurregels-[jaar]-wk[week].xlsx` of `.csv`.

Sluit af met de vraag of de gebruiker de twijfelgevallen wil doorlopen. Pas na expliciet akkoord kan een definitieve versie worden gemaakt. Maak of verstuur nooit zelf een factuur in `~~boekhouding` of per `~~e-mail` zonder dat de gebruiker daar in dit gesprek uitdrukkelijk om vraagt.

## Regels

- Verzin geen uren, tarieven of projecten. Wat niet te lezen is, wordt een twijfelgeval.
- Tel een werkbon nooit dubbel: herken dezelfde bon in meerdere bestanden aan datum, medewerker en project.
- Foto's van werkbonnen zijn niet altijd leesbaar via de koppeling met de bestandsopslag. Lukt dat niet, vraag de gebruiker de foto's in de chat te uploaden of in de werkmap te zetten.
- Noem bedragen in euro met komma als decimaalteken, bijvoorbeeld € 1.234,50.
- Schrijf kort en zakelijk Nederlands, zonder gedachtestreepjes.
