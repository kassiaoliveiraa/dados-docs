# Gold · Gestão

Dataset `gold_gestao`: tabelas da própria plataforma, usadas pelos painéis de gestão.

**Quem acessa:** `grp-diretoria`, `grp-dados-admin`.

| Tabela | Conteúdo | Fonte | Usada em |
|---|---|---|---|
| [`custos_diarios`](#custos_diarios) | Custo por dia e serviço | Faturamento do Google Cloud | [Custos da plataforma](../../paineis/custos-plataforma.md) |
| [`acessos`](#acessos) | Quem tem acesso a quê | RH + inventário do Google Cloud + Power BI | [Acessos e usuários](../../paineis/acessos.md) |
| [`log_cargas`](#log_cargas) | Uma linha por etapa de cada execução | A própria rotina e o dbt | [Saúde dos dados](../../paineis/saude-dos-dados.md) |

## `custos_diarios`

| Coluna | Tipo | Descrição |
|---|---|---|
| `data` | DATE | Dia do custo |
| `servico` | STRING | Serviço do Google Cloud (VM, BigQuery, Storage…) |
| `custo` | NUMERIC | Custo do dia, na moeda da conta |
| `custo_acumulado_mes` | NUMERIC | Acumulado do mês até a data |
| `orcamento_mes` | NUMERIC | Orçamento do mês |

## `acessos`

| Coluna | Tipo | Descrição | Sensível |
|---|---|---|---|
| `email` | STRING | Conta do usuário | **Sim** |
| `area` | STRING | Área segundo o RH | Não |
| `grupo` | STRING | Grupo de acesso (`grp-...`) | Não |
| `recurso` | STRING | Dataset, bucket ou workspace | Não |
| `papel` | STRING | Permissão concedida | Não |
| `ultimo_uso` | DATE | Último acesso registrado | Não |
| `fora_do_padrao` | BOOL | Acesso concedido fora dos grupos padrão | Não |

## `log_cargas`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id_execucao` | STRING | Identificador da execução da rotina |
| `etapa` | STRING | Nome da etapa (ex.: `extrair_cobranca`, `dbt_build`) |
| `fonte` | STRING | Fonte ou ferramenta da etapa |
| `inicio`, `fim` | TIMESTAMP | Início e fim (UTC) |
| `duracao_segundos` | FLOAT64 | Duração da etapa |
| `status` | STRING | `sucesso`, `falha` ou `em_andamento` |
| `linhas` | INT64 | Linhas carregadas |
| `tentativas` | INT64 | Quantas tentativas foram feitas |
| `erro` | STRING | Tipo do erro (nunca dados pessoais) |
| `extras` | STRING | Informações adicionais em JSON |
