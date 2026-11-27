# Silver

Dado **limpo**: tipos corretos, uma linha por registro (última versão), CPF pseudonimizado com hash SHA-256. Todo modelo tem testes de qualidade.

| Tabela | Origem (bronze) | Conteúdo | Testes |
|---|---|---|---|
| `silver_acordos` | `cobranca_acordos` | Acordos limpos e deduplicados | `id_acordo` único e não nulo; devedor e valor não nulos |
| `silver_parcelas` | `cobranca_parcelas` | Parcelas com vencimento, pagamento e atraso | Parcela única; acordo existe |
| `silver_devedores` | `cobranca_devedores` | Devedores pseudonimizados | Devedor único |
| `silver_contatos` | `cobranca_contatos` | Tentativas de contato | Devedor existe |
| `silver_processos` | `juridico_processos`, `juridico_andamentos` | Processos com último andamento | Processo único |
| `silver_documentos` | `documentos_arquivos` | Campos extraídos: nº do processo, valores, datas | Arquivo único |

## `silver_acordos`

| Coluna | Tipo | Descrição | Sensível |
|---|---|---|---|
| `id_acordo` | INT64 | Identificador único do acordo | Não |
| `id_devedor_hash` | STRING | Devedor pseudonimizado (SHA-256), sem expor o identificador original | Pseudonimizado |
| `valor_acordo` | NUMERIC | Valor total do acordo, em reais | Não |
| `qtd_parcelas` | INT64 | Número de parcelas | Não |
| `data_acordo` | DATE | Data do acordo | Não |
| `carregado_em` | TIMESTAMP | Data e hora da carga de origem | Não |
