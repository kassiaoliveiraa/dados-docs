# Gold · Recuperação

Dataset `gold_recuperacao`: fatos e dimensões da Recuperação de Crédito, prontos para o Power BI.

**Quem acessa:** `grp-diretoria`, `grp-recuperacao-gestor`, `grp-recuperacao` (só a própria carteira).

```mermaid
erDiagram
    FATO_ACORDOS }o--|| DIM_DEVEDOR : devedor
    FATO_ACORDOS }o--|| DIM_CARTEIRA : carteira
    FATO_ACORDOS }o--|| DIM_TEMPO : data
    FATO_PARCELAS }o--|| FATO_ACORDOS : acordo
    FATO_PROCESSOS }o--|| DIM_AREA : area
    FATO_PROCESSOS }o--|| DIM_ADVOGADO : responsavel
    FATO_CARTEIRA_SNAPSHOT }o--|| DIM_CARTEIRA : carteira
    SCORE_DEVEDORES }o--|| DIM_DEVEDOR : devedor
```

| Tabela | Tipo | Conteúdo | Usada em |
|---|---|---|---|
| [`fato_acordos`](#fato_acordos) | Fato | Um registro por acordo | [Carteira de Recuperação](../../paineis/carteira-recuperacao.md) |
| [`fato_parcelas`](#fato_parcelas) | Fato | Parcelas previstas e pagas | Carteira de Recuperação |
| [`fato_processos`](#fato_processos) | Fato | Processos e andamentos | Painéis de Cível |
| [`fato_carteira_snapshot`](#fato_carteira_snapshot) | Snapshot periódico | Foto da carteira em cada data | Carteira de Recuperação (Evolução) |
| [`dim_devedor`](#dim_devedor) | Dimensão | Devedor pseudonimizado | Carteira de Recuperação |
| [`dim_carteira`](#dim_carteira) | Dimensão | Carteira cedida e responsável | Carteira de Recuperação (regra de acesso) |
| [`score_devedores`](#score_devedores) | Resultado do score | Pontuação por devedor | [Score](../../paineis/score.md) |
| [Outras dimensões](#outras-dimensoes) | Dimensão | Cliente, advogado, área, calendário | Vários |

## `fato_acordos`

| Coluna | Tipo | Descrição | Sensível |
|---|---|---|---|
| `id_acordo` | INT64 | Identificador único do acordo | Não |
| `id_devedor_hash` | STRING | Devedor pseudonimizado | Pseudonimizado |
| `id_carteira` | INT64 | Carteira do acordo | Não |
| `data_acordo` | DATE | Data em que o acordo foi fechado | Não |
| `valor_acordo` | NUMERIC | Valor total, em reais | Não |
| `qtd_parcelas` | INT64 | Número de parcelas | Não |
| `valor_parcela_medio` | NUMERIC | Valor do acordo ÷ número de parcelas | Não |
| `status` | STRING | Ativo, quitado ou quebrado | Não |

## `fato_parcelas`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id_parcela` | INT64 | Identificador da parcela |
| `id_acordo` | INT64 | Acordo da parcela |
| `numero_parcela` | INT64 | Número da parcela (1, 2, 3…) |
| `data_vencimento` | DATE | Vencimento |
| `data_pagamento` | DATE | Pagamento (vazio se não pago) |
| `valor_previsto` | NUMERIC | Valor previsto |
| `valor_pago` | NUMERIC | Valor pago |
| `dias_atraso` | INT64 | Dias de atraso na data da carga |

## `fato_processos`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id_processo` | INT64 | Identificador interno |
| `numero_processo` | STRING | Número no padrão CNJ |
| `id_area`, `id_advogado` | INT64 | Área e advogado responsável |
| `fase` | STRING | Fase processual |
| `status` | STRING | Situação atual |
| `data_ultimo_andamento` | DATE | Data do último andamento |

## `fato_carteira_snapshot`

| Coluna | Tipo | Descrição |
|---|---|---|
| `data_referencia` | DATE | Data da foto |
| `id_carteira` | INT64 | Carteira |
| `qtd_devedores` | INT64 | Devedores na carteira |
| `valor_em_carteira` | NUMERIC | Valor total em cobrança |
| `valor_recuperado` | NUMERIC | Valor recebido até a data |
| `qtd_acordos_ativos` | INT64 | Acordos ativos |

## `dim_devedor`

| Coluna | Tipo | Descrição | Sensível |
|---|---|---|---|
| `id_devedor_hash` | STRING | Chave pseudonimizada | Pseudonimizado |
| `cpf` | STRING | CPF, mascarado por *policy tag* | **Sim** |
| `uf`, `cidade` | STRING | Localização | Não |
| `faixa_valor_divida` | STRING | Faixa do valor total devido | Não |

## `dim_carteira`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id_carteira` | INT64 | Identificador |
| `nome_carteira` | STRING | Nome da carteira |
| `id_cliente` | INT64 | Credor (cliente do escritório) |
| `data_cessao` | DATE | Data da cessão |
| `responsavel` | STRING | E-mail do operador responsável; usado na regra de acesso por linha |

## `score_devedores`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id_devedor_hash` | STRING | Devedor pseudonimizado |
| `data_referencia` | DATE | Mês de cálculo |
| `nivel` | STRING | Descritivo, regras ou preditivo |
| `pontuacao` | NUMERIC | Pontuação de 0 a 100 |
| `principais_fatores` | STRING | Fatores que mais pesaram (explicabilidade) |

## Outras dimensões

| Tabela | Conteúdo |
|---|---|
| `dim_cliente` | Clientes do escritório (credores) |
| `dim_advogado` | Advogados e responsáveis |
| `dim_area` | Áreas do escritório |
| `dim_tempo` | Calendário (dia, mês, ano, dia útil) |
