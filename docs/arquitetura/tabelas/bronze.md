# Bronze

Dado **como veio** da fonte, mais as colunas de controle. Uma tabela por fonte e entidade, com o nome `<fonte>_<entidade>`.

| Tabela | Fonte | Conteúdo | Sensível |
|---|---|---|---|
| `cobranca_acordos` | Sistema de cobrança | Acordos | Sim |
| `cobranca_parcelas` | Sistema de cobrança | Parcelas dos acordos | Não |
| `cobranca_devedores` | Sistema de cobrança | Cadastro dos devedores | Sim |
| `cobranca_contatos` | Sistema de cobrança | Tentativas de contato | Sim |
| `juridico_processos` | Sistema jurídico | Processos | Sim |
| `juridico_andamentos` | Sistema jurídico | Andamentos dos processos | Não |
| `juridico_honorarios` | Sistema jurídico | Honorários | Não |
| `planilhas_<area>_<assunto>` | Planilhas | Controles manuais | Depende |
| `mysql_<tabela>` | Banco MySQL atual | Rotinas existentes | A confirmar |
| `documentos_arquivos` | PDFs e DOCX | Texto extraído e metadados do arquivo | Sim |
| `billing_export` | Google Cloud | Faturamento | Não |
| `rh_colaboradores` | RH | Colaboradores por área | Sim |
| `inventario_acessos`, `powerbi_usuarios` | Google Cloud, Power BI | Permissões e usuários | Sim |

## Colunas de controle (em todas as tabelas)

| Coluna | Tipo | Descrição |
|---|---|---|
| `carregado_em` | TIMESTAMP | Data e hora da carga (UTC) |
| `arquivo_origem` | STRING | Caminho do arquivo cru no Cloud Storage |

## `cobranca_acordos`

| Coluna | Tipo | Descrição | Sensível |
|---|---|---|---|
| `id_acordo` | STRING | Identificador do acordo no sistema de cobrança | Não |
| `id_devedor` | STRING | Identificador do devedor (CPF ou código) | **Sim** |
| `valor` | STRING | Valor total do acordo, como veio | Não |
| `parcelas` | STRING | Número de parcelas | Não |
| `data` | STRING | Data do acordo | Não |

Verificação de atualização: alerta se a tabela não receber dados há **24 horas**, erro com **36 horas**.
