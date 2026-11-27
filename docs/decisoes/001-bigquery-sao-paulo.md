# 001 · BigQuery na região São Paulo

**Status:** Aceita · **Data:** 12/2026

## Contexto
Os dados precisam permanecer no Brasil, e os painéis do Power BI Online precisam ser atualizados automaticamente com baixo custo e pouca manutenção.

## Decisão
Usar **BigQuery** com datasets na região `southamerica-east1` (São Paulo) como data warehouse.

## Alternativas consideradas
| Alternativa | Por que não |
|---|---|
| MySQL na VM | Exige gateway para o Power BI Online e mais manutenção (backup, logs) |
| PostgreSQL na VM | Mesmo problema do gateway; boa opção de reserva |

## Consequências
- Sem gateway do Power BI
- Logs de auditoria automáticos
- Custo baixo para o volume esperado
