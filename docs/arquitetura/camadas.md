# Camadas de dados

| Camada | O que contém | Regras |
|---|---|---|
| **Bronze** | O dado **exatamente como veio** da fonte, com data e hora da carga | Nunca é alterado. Permite reprocessar tudo |
| **Silver** | Dado limpo: tipos corretos, sem duplicatas, nomes padronizados, CPF pseudonimizado | Testes de qualidade em toda carga |
| **Gold** | Tabelas prontas para os painéis (fatos e dimensões) e o histórico | Um dataset por área: `gold_recuperacao`, `gold_civel`, `gold_controladoria`, `gold_financeiro`, `gold_gestao` |

Os ambientes de desenvolvimento e produção são separados pelos prefixos `dev_` e `prod_` nos datasets.

## Modelo da camada gold (Recuperação de Crédito)

```mermaid
erDiagram
    FATO_ACORDOS }o--|| DIM_DEVEDOR : "devedor"
    FATO_ACORDOS }o--|| DIM_CARTEIRA : "carteira"
    FATO_ACORDOS }o--|| DIM_TEMPO : "data"
    FATO_PARCELAS }o--|| FATO_ACORDOS : "acordo"
    FATO_PROCESSOS }o--|| DIM_AREA : "area"
    FATO_PROCESSOS }o--|| DIM_ADVOGADO : "responsavel"
    FATO_CARTEIRA_SNAPSHOT }o--|| DIM_CARTEIRA : "carteira"
    FATO_CARTEIRA_SNAPSHOT }o--|| DIM_TEMPO : "data de referência"
```

| Tabela | Tipo | Conteúdo |
|---|---|---|
| `fato_acordos` | Fato | Acordos fechados: valor, data, devedor, carteira |
| `fato_parcelas` | Fato | Parcelas previstas e pagas, atraso |
| `fato_processos` | Fato | Andamentos, status, área, responsável |
| `fato_carteira_snapshot` | Snapshot periódico | Foto da carteira em cada data, para comparar a evolução |
| `dim_devedor` | Dimensão | Devedor com identificação pseudonimizada |
| `dim_cliente`, `dim_carteira` | Dimensão | Cliente do escritório e carteira cedida |
| `dim_advogado`, `dim_area`, `dim_tempo` | Dimensão | Responsável, área e calendário |
| `snap_acordos`, `snap_processos` | Snapshot (SCD2) | Histórico de mudanças de status |

## Gold de gestão

| Tabela | Fonte | Usada em |
|---|---|---|
| `custos_diarios` | Exportação de faturamento do Google Cloud | [Custos da plataforma](../paineis/custos-plataforma.md) |
| `acessos` | Lista do RH + inventário de ativos do GCP + usuários do Power BI | [Acessos e usuários](../paineis/acessos.md) |
| `log_cargas` | Escrita pela rotina de ingestão e pelo dbt | [Saúde dos dados](../paineis/saude-dos-dados.md) |

## Histórico

- **Snapshots (SCD tipo 2)**: registram cada mudança de status de acordos e processos, com data de início e fim.
- **Foto periódica da carteira**: `fato_carteira_snapshot` guarda a situação da carteira em cada data, para comparar a evolução.

## Rastreabilidade

Cada tabela e coluna é documentada no **dbt docs**, que mostra a linhagem completa: de qual fonte veio cada número do painel.
