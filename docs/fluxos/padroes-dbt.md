# Padrões dbt

Regras para criar e manter os modelos de transformação. Valem para todo modelo novo no `dados-plataforma`.

## Pastas e camadas

| Pasta | Camada | Dataset | Materialização | Exemplo |
|---|---|---|---|---|
| `models/bronze/` | Fontes (só declaração) | `bronze` | — (`sources.yml`) | `cobranca_acordos` |
| `models/silver/` | Limpeza | `silver` | `view` (ou `table` se for pesada) | `silver_acordos` |
| `models/gold/<area>/` | Fatos e dimensões | `gold_<area>` | `table` (ou `incremental` se crescer muito) | `gold/recuperacao/fato_acordos` |
| `snapshots/` | Histórico (SCD2) | `snapshots` | `snapshot` | `snap_acordos` |
| `macros/` | Funções reutilizáveis | — | — | `pseudonimizar()` |
| `tests/` | Testes específicos | — | — | `parcela_sem_valor_negativo.sql` |

Cada pasta de `gold/` define no `dbt_project.yml` o seu dataset (`+schema`) e quem pode ler (`+grants`, com o grupo da área). Quem cria uma tabela em `gold/recuperacao/` já cai no dataset e no grupo certos.

## Nomes de modelos

| Prefixo | Camada | Regra | Exemplo |
|---|---|---|---|
| `stg_<fonte>__<entidade>` | Silver (opcional) | Só renomeia e tipa, quando a limpeza for grande | `stg_cobranca__acordos` |
| `silver_<entidade>` | Silver | Uma linha por registro, no plural | `silver_acordos` |
| `fato_<processo>` | Gold | Eventos e medidas | `fato_parcelas` |
| `dim_<entidade>` | Gold | Descrições, no singular | `dim_devedor` |
| `snap_<entidade>` | Snapshots | Histórico de uma silver | `snap_acordos` |

## Nomes de colunas

Tudo em português, minúsculas, com `_` (snake_case). O prefixo diz o tipo do dado:

| Prefixo | Significa | Tipo no BigQuery | Exemplo |
|---|---|---|---|
| `id_` | Identificador ou chave | `INT64` ou `STRING` | `id_acordo` |
| `id_<x>_hash` | Identificador pseudonimizado | `STRING` | `id_devedor_hash` |
| `data_` | Data (sem hora) | `DATE` | `data_acordo` |
| `<evento>_em` | Data e hora, sempre em UTC | `TIMESTAMP` | `carregado_em` |
| `valor_` | Dinheiro, em reais | `NUMERIC` (nunca `FLOAT`) | `valor_acordo` |
| `qtd_` | Contagem | `INT64` | `qtd_parcelas` |
| `taxa_` | Proporção entre 0 e 1 | `NUMERIC` | `taxa_recuperacao` |
| `eh_` / `tem_` | Verdadeiro ou falso | `BOOL` | `eh_quitado`, `tem_atraso` |
| `dias_` | Duração em dias | `INT64` | `dias_atraso` |

## Testes obrigatórios

| O quê | Teste | Onde |
|---|---|---|
| Chave primária | `unique` + `not_null` | Todo modelo silver e gold |
| Chave estrangeira | `relationships` | Toda coluna `id_` que aponta para outra tabela |
| Lista fechada de valores | `accepted_values` | Colunas como `status` |
| Fonte atualizada | `freshness` (aviso em 24h, erro em 36h) | Toda tabela do bronze no `sources.yml` |
| Regra de negócio | Teste próprio em `tests/` | Ex.: parcela sem valor negativo |

Se um teste falha, o `dbt build` para, a rotina avisa por e-mail e o painel [Saúde dos dados](../paineis/saude-dos-dados.md) mostra o teste.

## Documentação no `schema.yml`

| Item | Regra |
|---|---|
| Descrição do modelo | Obrigatória: o que é uma linha da tabela |
| Descrição das colunas | Obrigatória em silver e gold |
| Coluna sensível | `meta: {sensivel: true}`: vira *policy tag* e fica mascarada no BigQuery |
| Dono | `meta: {dono: "Gestão de Recuperação"}` em modelos gold |
| Portal | Toda tabela gold nova ganha uma linha em [Tabelas](../arquitetura/tabelas/index.md) |

## Estilo do SQL

| Regra | Por quê |
|---|---|
| Sempre `ref()` e `source()`, nunca o nome da tabela escrito à mão | Garante a ordem de execução e a linhagem |
| Estrutura em CTEs: **importação → lógica → seleção final** | Fica fácil de ler de cima para baixo |
| Sem `select *` nos modelos gold | Coluna nova na fonte não aparece no painel sem querer |
| Palavras do SQL em minúsculas, uma coluna por linha | Diffs menores e mais legíveis no Pull Request |
| Um comentário no topo explicando o modelo | Quem abre o arquivo entende em uma linha |
| Pseudonimização sempre pela macro, nunca repetida | Mesma regra (hash + salt) em todo lugar |

## Ambientes e execução

| Situação | Comando | Onde grava |
|---|---|---|
| Desenvolvimento | `dbt build --target dev` | Datasets `dev_*` |
| CI (Pull Request) | `dbt build --select state:modified+` | Datasets `dev_*`, só o que mudou e o que depende dele |
| Produção (rotina diária) | `dbt build --target prod` | Datasets `prod_*` |

## Pacotes

| Pacote | Para quê |
|---|---|
| `dbt_utils` | Testes e funções comuns |
| `elementary` | Guarda resultados dos testes para o painel Saúde dos dados |
