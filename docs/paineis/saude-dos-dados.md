# Saúde dos dados

| Campo | Descrição |
|---|---|
| **Nome no Power BI** | `Gestão · Saúde dos dados` (workspace Gestão) |
| **Para que serve** | Saber se as cargas rodaram, se os testes passaram e se os painéis estão atualizados |
| **Área** | Gestão |
| **Grupos com acesso** | `grp-dados-admin` (visão detalhada), `grp-diretoria` (semáforo) |
| **Tabelas consultadas** | [`log_cargas`](../arquitetura/tabelas/gold-gestao.md#log_cargas) (dataset `gold_gestao`) e resultados dos testes do dbt (dataset `elementary`) |
| **Atualização** | A cada execução da rotina ([horários de carga](../arquitetura/horarios.md)) |
| **Responsável técnico** | Equipe de Dados |
| **Responsável de negócio** | Diretoria |

## Páginas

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
