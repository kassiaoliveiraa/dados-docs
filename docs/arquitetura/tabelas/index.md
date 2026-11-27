# Tabelas

Todas as tabelas da plataforma, organizadas pela **arquitetura medalhão**. Tudo fica no BigQuery, região São Paulo.

| Camada | O que contém | Regra |
|---|---|---|
| **[Bronze](bronze.md)** | O dado **exatamente como veio** da fonte, com data e hora da carga | Nunca é alterado. Permite reprocessar qualquer dia |
| **[Silver](silver.md)** | Dado limpo: tipos corretos, sem duplicatas, CPF pseudonimizado | Testes de qualidade em toda carga |
| **[Gold](gold-recuperacao.md)** | Tabelas prontas para os painéis (fatos e dimensões), um dataset por área | Acesso controlado por grupo |
| **[Snapshots](snapshots.md)** | Histórico de mudanças de status | Nunca apaga versões antigas |

## Datasets

| Dataset | Camada | Quem acessa | Página |
|---|---|---|---|
| `bronze` | Bronze | Só as contas de serviço e a Equipe de Dados | [Bronze](bronze.md) |
| `silver` | Silver | Só as contas de serviço e a Equipe de Dados | [Silver](silver.md) |
| `snapshots` | Histórico | Só as contas de serviço e a Equipe de Dados | [Snapshots](snapshots.md) |
| `gold_recuperacao` | Gold | `grp-diretoria`, `grp-recuperacao-gestor`, `grp-recuperacao` | [Gold · Recuperação](gold-recuperacao.md) |
| `gold_gestao` | Gold | `grp-diretoria`, `grp-dados-admin` | [Gold · Gestão](gold-gestao.md) |
| `gold_civel`, `gold_controladoria`, `gold_financeiro` | Gold | Diretoria e a própria área | A definir com cada área |

Ambientes de desenvolvimento e produção são separados pelos prefixos `dev_` e `prod_` nos nomes dos datasets.

## Como os dados passam pelas camadas

```mermaid
flowchart LR
    F[Fontes] --> B[(bronze<br/>cobranca_acordos)]
    B --> S[(silver<br/>silver_acordos)]
    S --> G[(gold_recuperacao<br/>fato_acordos)]
    S --> SN[(snapshots<br/>snap_acordos)]
    G --> P[Painel Carteira de Recuperação]
```

!!! note "Colunas sensíveis"
    Colunas marcadas como **sensíveis** (CPF, nome, contato) ficam mascaradas no BigQuery por *policy tags*. Só perfis autorizados veem o valor completo. Veja a [Matriz de acesso](../../seguranca/matriz-de-acesso.md).

Cada tabela e coluna também é documentada no **dbt docs**, que mostra a linhagem completa: de qual fonte veio cada número do painel.
