# Rotina diária

A rotina roda **todos os dias às 5h** e termina antes das 7h.

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Agendador (5h)
    participant Py as Ingestão Python
    participant GCS as Cloud Storage
    participant DBT as dbt
    participant BQ as BigQuery
    participant PBI as Power BI
    participant Alerta as Alerta
    Cron->>Py: Inicia extração
    Py->>GCS: Grava arquivos crus (com data)
    Py->>BQ: Carrega na camada bronze
    Cron->>DBT: dbt build
    DBT->>BQ: Gera silver e gold + roda testes
    alt Algum teste falhou
        DBT->>Alerta: Envia alerta para a Equipe de Dados
    else Tudo certo
        PBI->>BQ: Atualização agendada (6h30)
    end
```

## O que é verificado em toda carga

| Verificação | Exemplo |
|---|---|
| Dado chegou? | A tabela de acordos tem registros de hoje |
| Sem duplicatas | Cada acordo aparece uma vez |
| Campos obrigatórios | Todo acordo tem valor e data |
| Relações válidas | Toda parcela pertence a um acordo existente |
