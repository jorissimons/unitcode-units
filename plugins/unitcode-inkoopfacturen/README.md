# Unitcode-unit: Inkoopfacturen en bonnetjes (UNIT.08)

Inkoopfacturen en bonnetjes worden uitgelezen, gecontroleerd op btw, dubbelingen en afwijkingen van de bestelling, en klaargezet als boekingsvoorstel. Er wordt niets geboekt of betaald.

| Skill | Wat het doet |
| --- | --- |
| `inkoop-instellen` | Eenmalig: waar facturen binnenkomen, vaste leveranciers, kostensoorten en wie goedkeurt. |
| `inkoop-verwerken` | Leest facturen en bonnen uit, controleert ze en maakt een boekingsvoorstel. |
| `betaaloverzicht` | Maakt een overzicht van wat wanneer betaald moet worden. |

Werkt met Microsoft 365 (standaard) of Google Workspace. Volgt de werkwijze en het logboek van UNIT.00 Basis.

## Testen
`examples/` bevat verzonnen testbestanden met de verwachte uitkomst.
