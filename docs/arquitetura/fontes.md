# Fontes de dados

De onde vêm os dados da plataforma. A forma de extração de cada sistema é confirmada no diagnóstico.

| Fonte | O que traz | Horário | Tabelas no bronze | Dados pessoais |
|---|---|---|---|---|
| [Sistema de cobrança](#sistema-de-cobranca) | Devedores, acordos, parcelas, contatos | 04:00 | `cobranca_*` | Sim |
| [Sistema jurídico](#sistema-juridico) | Processos, andamentos, honorários | 04:15 | `juridico_*` | Sim |
| [Planilhas](#planilhas) | Controles manuais das áreas | 04:30 | `planilhas_*` | Depende |
| [Banco MySQL atual](#banco-mysql-atual) | Rotinas que já existem hoje | 04:35 | `mysql_*` | A confirmar |
| [Documentos](#documentos-pdf-e-docx) | Termos de acordo, contratos de cessão | 04:45 | `documentos_arquivos` | Sim |
| [Fontes de gestão](#fontes-de-gestao) | Custos, colaboradores, acessos | Diária / semanal | `billing_export`, `rh_*`, `inventario_*` | Sim (e-mail) |

A lista completa de tabelas e colunas está em [Bronze](tabelas/bronze.md). Toda fonte grava no bronze com duas colunas de controle: `carregado_em` (data e hora da carga) e `arquivo_origem` (arquivo cru no Cloud Storage).

## Sistema de cobrança

| Campo | Descrição |
|---|---|
| **O que é** | Sistema de gestão de cobrança: devedores, acordos, parcelas e contatos |
| **Extração** | Módulo `sistema_cobranca` da ingestão, por API ou exportação (a confirmar no diagnóstico) |
| **Tabelas no bronze** | `cobranca_acordos`, `cobranca_parcelas`, `cobranca_devedores`, `cobranca_contatos` |
| **Carga** | Incremental por data de atualização; arquivo cru guardado por dia |
| **Usada em** | [Carteira de Recuperação](../paineis/carteira-recuperacao.md), [Score](../paineis/score.md) |
| **Responsável no escritório** | Gestão de Recuperação |

## Sistema jurídico

| Campo | Descrição |
|---|---|
| **O que é** | Sistema de gestão jurídica: processos, andamentos, prazos e honorários |
| **Extração** | Módulo `sistema_juridico` da ingestão, por API ou exportação (a confirmar no diagnóstico) |
| **Tabelas no bronze** | `juridico_processos`, `juridico_andamentos`, `juridico_honorarios` |
| **Carga** | Incremental por data de atualização |
| **Usada em** | `fato_processos`, painéis de Cível e Financeiro |
| **Responsável no escritório** | Controladoria |

## Planilhas

| Campo | Descrição |
|---|---|
| **O que é** | Controles manuais das áreas que ainda não estão em sistema |
| **Extração** | Arquivos de uma pasta combinada com cada área; cada planilha precisa ter um formato fixo |
| **Carga** | Completa a cada execução |
| **Responsável no escritório** | A área dona de cada planilha |

## Banco MySQL atual

| Campo | Descrição |
|---|---|
| **O que é** | Banco usado hoje em rotinas existentes |
| **Extração** | Consulta direta com usuário só de leitura |
| **Carga** | Roda em paralelo até o fluxo novo ser validado; depois é desligado |

## Documentos (PDF e DOCX)

| Campo | Descrição |
|---|---|
| **O que é** | Termos de acordo e contratos de cessão (piloto) |
| **Extração** | Texto direto ou OCR local (Tesseract), sem sair da VM. Veja [Documentos](../fluxos/documentos.md) |
| **Carga** | Só arquivos novos |
| **Destino** | `bronze.documentos_arquivos` → `silver.silver_documentos` |

## Fontes de gestão

| Fonte | Como é extraída | Tabela no bronze | Usada em |
|---|---|---|---|
| Faturamento do Google Cloud | Exportação automática do Google | `billing_export` | [Custos da plataforma](../paineis/custos-plataforma.md) |
| Lista do RH | Planilha enviada pelo RH, semanal | `rh_colaboradores` | [Acessos e usuários](../paineis/acessos.md) |
| Inventário do Google Cloud | Cloud Asset Inventory, semanal | `inventario_acessos` | Acessos e usuários |
| Usuários do Power BI | API do Power BI, semanal | `powerbi_usuarios` | Acessos e usuários |
| Log da própria rotina | Gravado pelo `run_pipeline` | — (direto em `gold_gestao.log_cargas`) | [Saúde dos dados](../paineis/saude-dos-dados.md) |
