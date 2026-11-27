# Custos da plataforma

| Campo | Descrição |
|---|---|
| **Nome no Power BI** | `Gestão · Custos da plataforma` (workspace Gestão) |
| **Para que serve** | Acompanhar o gasto com a infraestrutura de dados e evitar surpresas |
| **Área** | Gestão |
| **Grupos com acesso** | `grp-diretoria`, `grp-dados-admin` |
| **Tabelas consultadas** | [`custos_diarios`](../arquitetura/tabelas/gold-gestao.md#custos_diarios) (dataset `gold_gestao`) |
| **Atualização** | Diária ([horários de carga](../arquitetura/horarios.md)) |
| **Responsável técnico** | Equipe de Dados |
| **Responsável de negócio** | Diretoria |

## O que mostra

- Custo por serviço (VM, BigQuery, Storage)
- Custo diário e acumulado do mês
- Previsão de fechamento do mês
- Comparação com o orçamento (alertas em 50%, 80% e 100%)

## De onde vêm os dados

```mermaid
flowchart LR
    F[Faturamento do Google Cloud] --> B[(billing_export)]
    B --> G[(gold_gestao.custos_diarios)]
    G --> P[Painel Custos da plataforma]
```
