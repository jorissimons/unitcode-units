# Rekenregels Mijn Unitcode

- **Minuten**: som van de kolom "Tijdwinst (min)" in het logboek.
- **Stuks**: het getal aan het begin van de kolom "Aantal" (bijvoorbeeld 34 uit "34 werkbonnen"). Staat er geen getal, tel 1.
- **Taken**: aantal logboekregels. Regels van `mijn-unitcode`, `unitcode-hulp`, `unitcode-klantanalyse` en de startsessie tellen niet mee bij taken en minuten.
- **Lopende maand**: regels met een datum in de huidige kalendermaand. **Totaal**: alle regels; "sinds" is de oudste datum.
- **Per maand**: maximaal de laatste zes maanden, oudste eerst, label in drie letters (okt, nov, dec). Maanden zonder regels krijgen 0.
- **Waarde**: totaal minuten gedeeld door 60, maal de uurwaarde. De pagina rekent dit zelf uit.
- Datums in het formaat JJJJ-MM-DD.

## Velden in het gegevensblok
bedrijf, bijgewerkt, uurwaarde, maand {label, minuten, stuks, taken}, totaal {minuten, stuks, taken, sinds}, perMaand [{label, minuten}], units [{code, naam, ingesteld, laatst, dezeMaand, vraag}], aandacht [tekst], tips [tekst], aanbevolen [{naam, waarom}], contact {volgende, naam, mail, tel}
