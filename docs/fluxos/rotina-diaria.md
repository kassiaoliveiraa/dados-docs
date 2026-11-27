# Rotina diária

A rotina roda **todos os dias a partir das 4h** e termina antes das 7h (veja os [horários de cada etapa](../arquitetura/horarios.md)). Quem coordena tudo é o `run_pipeline.py`, disparado pelo agendador da VM: ele roda cada etapa na ordem, tenta de novo se algo falhar, registra o resultado e avisa por e-mail.

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Agendador (madrugada)
    participant RP as run_pipeline
    participant Py as Extração por fonte
    participant GCS as Cloud Storage
    participant DBT as dbt
    participant BQ as BigQuery
    participant Log as Log de cargas
    participant Mail as E-mail
    Cron->>RP: Inicia a rotina
    loop Cada fonte
        RP->>Py: Extrai (com retentativas)
        Py->>GCS: Grava arquivos crus (com data)
        Py->>BQ: Carrega na camada bronze
        RP->>Log: Registra início, fim, status e linhas
    end
    RP->>DBT: dbt build
    DBT->>BQ: Gera silver e gold + roda testes
    RP->>Log: Registra resultado do dbt
    alt Alguma etapa falhou
        RP->>Mail: Alerta para a Equipe de Dados
    else Tudo certo
        Note over BQ: Power BI atualiza antes das 7h
    end
```

## O que é verificado em toda carga

| Verificação | Exemplo |
|---|---|
| Dado chegou? | A tabela de acordos tem registros de hoje |
| Sem duplicatas | Cada acordo aparece uma vez |
| Campos obrigatórios | Todo acordo tem valor e data |
| Relações válidas | Toda parcela pertence a um acordo existente |

## O que fica registrado

Cada execução grava uma linha no **log de cargas** (`gold_gestao.log_cargas`): fonte, início, fim, status, linhas carregadas e mensagem de erro. Esse log alimenta o painel [Saúde dos dados](../paineis/saude-dos-dados.md).

!!! note "Acompanhamento"
    O acompanhamento matinal é feito por **alertas automáticos por e-mail**: se algo falhar, a correção começa antes de a diretoria abrir os painéis. Os alertas dizem só a etapa e o tipo de erro, nunca dados pessoais.
