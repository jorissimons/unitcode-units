# Unitcode-unit: Weekrapport en nacalculatie (UNIT.05)

Elke maandag per project: uren en kosten tot nu toe naast de begroting, hoe ver het werk is, en de projecten die afwijken bovenaan met een korte uitleg. Na afloop van een project een nacalculatie.

| Skill | Wat het doet |
| --- | --- |
| `rapport-instellen` | Eenmalig per klant: projecten en begrotingen, waar uren en kosten vandaan komen, afwijkgrens (standaard 10 procent), wie het rapport krijgt. |
| `weekrapport` | Maakt het weekrapport. Kan elke maandag automatisch draaien via een geplande taak. |
| `nacalculatie` | Zet een afgerond project naast de begroting: uren, kosten, omzet, marge en lessen voor de volgende calculatie. |

Werkt samen met UNIT.01 Werkbon naar factuur (uren uit de factuurregels) en UNIT.00 Basis (werkwijze en logboek).

## Testen
De map `examples/` bevat een verzonnen testset (begroting, uren en kosten van drie projecten). Vraag: "Maak het weekrapport voor week 48 met de testbestanden". Verwacht: project P-2603 bovenaan met ongeveer 19 procent afwijking op uren; P-2601 binnen de grens; P-2602 zonder voortgang ingevuld als twijfelgeval.
