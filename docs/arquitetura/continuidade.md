# Continuidade (se algo cair)

| Componente | Resiliência |
|---|---|
| BigQuery e Cloud Storage | Replicados automaticamente entre as zonas de São Paulo |
| Power BI (modo importação) | Painéis continuam com o último dado se o Google Cloud cair |
| Sistemas jurídico e de cobrança | Independentes: o escritório segue trabalhando normalmente |
| VM | Ponto frágil (zona única): snapshot diário e recriação rápida |

## Plano por cenário

| Cenário | Plano | Tempo para voltar |
|---|---|---|
| Falha da VM ou de uma zona | Recriar a partir do snapshot em outra zona de São Paulo | 30 a 60 min |
| Erro humano ou dado corrompido | Reprocessar a partir do bronze + time travel do BigQuery (até 7 dias) | Horas |
| Queda da região inteira | Painéis seguem com o último dado; reprocessar depois | Depende do provedor |

!!! note "Por que não replicar para outra região?"
    O Google Cloud tem uma única região no Brasil. Replicar para outra região levaria os dados para fora do país, o que não é permitido sem autorização. Metas sugeridas: **RPO 24h** (perda máxima de um dia de dados) e **RTO 1 dia útil**.

Passo a passo de recuperação no [Runbook](../runbook.md).
