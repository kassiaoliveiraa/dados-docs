# Saúde dos dados

| Campo | Descrição |
|---|---|
| **Objetivo** | Saber se as cargas rodaram, se os testes passaram e se os painéis estão atualizados |
| **Área** | Gestão |
| **Quem vê** | `grp-dados-admin` (visão detalhada), `grp-diretoria` (semáforo) |
| **Fontes** | `gold_gestao.log_cargas` e resultados dos testes do dbt (Elementary) |
| **Atualização** | A cada execução da rotina |

## Páginas do painel

| Página | O que mostra | Quem vê |
|---|---|---|
| Semáforo | Uma luz por fonte: verde (ok), amarelo (atrasada), vermelho (falhou) | Diretoria e Dados |
| Últimas cargas | Última carga de cada fonte, status, duração e linhas | Dados |
| Falhas | Histórico de erros por fonte e etapa | Dados |
| Testes de qualidade | Testes do dbt que passaram ou falharam | Dados |
| Volume | Linhas carregadas por dia, para notar quedas ou picos | Dados |

## Medidas principais

| Medida | Fórmula |
|---|---|
| Taxa de sucesso | Execuções com sucesso ÷ execuções |
| Atraso | Agora − horário da última carga com sucesso |
| Duração média | Média de (fim − início) por fonte |

!!! note "Atualizado em"
    Todos os painéis do portal mostram um **"Atualizado em"**. Se a data estiver velha, este painel mostra em que etapa a carga parou.
