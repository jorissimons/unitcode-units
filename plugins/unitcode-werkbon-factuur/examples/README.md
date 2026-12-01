# Testset UNIT.01 (verzonnen)

Gebruik `werkbon-instellingen.md` en `werkbonnen-wk48.txt`. Verwachte factuurregels (excl. btw, btw verlegd):

- VDB, PO-55120: Sanne 23-11 9,0 uur (07:00-16:30 min 30 pauze) = 8,0 normaal x € 62,50 = € 500,00 en 1,0 overuur x € 78,13 = € 78,13
- VDB, PO-55120: Tim 23-11 7,5 uur x € 62,50 = € 468,75
- HOF: Bram 24-11 4,0 uur x € 62,50 = € 250,00 en 1,5 reisuur x € 45,00 = € 67,50
- VDB: Sanne 24-11 7,5 uur: Te controleren (referentie verplicht maar ontbreekt, werkbon niet afgetekend)
- Kees, ABC: Te controleren (onbekende medewerker en opdrachtgever)

Totaal zonder twijfelgevallen: VDB € 1.046,88, HOF € 317,50.

Getest op 1 december 2026. De unit is strenger dan de minimale verwachting hierboven en meldt ook, terecht:
- Werkbon 3: "reis 1,5 uur" staat alleen in de omschrijving; onduidelijk of de reistijd binnen of buiten 08:00-12:00 valt.
- Werkbon 4: niet afgetekend, terwijl de instellingen niet zeggen of aftekenen verplicht is.
