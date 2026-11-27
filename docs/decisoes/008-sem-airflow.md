# 008 · Sem Airflow por enquanto

**Status:** Proposta

## Contexto
São poucas fontes e uma carga por dia, mantidas por uma equipe pequena. Ainda assim, a rotina precisa de ordem entre as etapas, retentativas, registro e alerta.

## Decisão
Usar o **cron da VM** chamando um script `run_pipeline.py`, que roda as etapas na ordem, tenta de novo em caso de falha, grava o log de cargas e envia o alerta por e-mail. Cada etapa é uma tarefa independente.

## Alternativas consideradas
| Alternativa | Por que não |
|---|---|
| Cloud Composer (Airflow gerenciado) | Custa cerca de US$ 300 ou mais por mês, muito acima do resto da plataforma |
| Airflow na própria VM | Pesado para uma e2-medium e exige manutenção constante |

## Consequências
- Sem custo extra e com pouca manutenção
- Como cada etapa já é independente, migrar para um orquestrador depois é simples
- **Reavaliar** se passar de 8 a 10 fontes ou se surgirem cargas várias vezes ao dia
