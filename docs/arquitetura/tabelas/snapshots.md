# Snapshots

Dataset `snapshots`: histórico de mudanças de status (**SCD tipo 2**). Cada mudança cria uma nova versão da linha, com as datas de início e fim da validade. Assim dá para saber **o que mudou e quando**.

| Tabela | Origem | Histórico de |
|---|---|---|
| `snap_acordos` | `silver_acordos` | Status e valores dos acordos |
| `snap_processos` | `silver_processos` | Fase e status dos processos |

## Colunas adicionadas pelo histórico

| Coluna | Descrição |
|---|---|
| `dbt_valid_from` | Início da validade daquela versão |
| `dbt_valid_to` | Fim da validade (vazio = versão atual) |
| `dbt_scd_id` | Identificador da versão |
