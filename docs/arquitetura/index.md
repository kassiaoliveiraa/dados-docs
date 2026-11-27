---
hide:
  - toc
---

# Desenho da arquitetura

A plataforma segue a **arquitetura medalhão** (bronze → silver → gold), com tudo hospedado no **Google Cloud, região São Paulo**.

## Visão geral

<div class="arq" markdown>

<div class="arq-nuvem">Google Cloud · São Paulo (<code>southamerica-east1</code>)</div>

<div class="arq-col" markdown>
<div class="arq-titulo">Fontes</div>
<div class="arq-item" markdown="span">:material-scale-balance:{ .i-jade } **Sistema jurídico** <small>Processos, prazos, honorários</small></div>
<div class="arq-item" markdown="span">:material-cash-multiple:{ .i-jade } **Sistema de cobrança** <small>Devedores, acordos, parcelas</small></div>
<div class="arq-item" markdown="span">:brands-microsoftexcel:{ .i-excel } **Planilhas** <small>Controles das áreas</small></div>
<div class="arq-item" markdown="span">:simple-mysql:{ .i-mysql } **MySQL atual** <small>Rotinas existentes</small></div>
<div class="arq-item" markdown="span">:material-file-pdf-box:{ .i-pdf } **PDF e DOCX** <small>Acordos, cessões</small></div>
</div>

<div class="arq-col arq-gcp" markdown>
<div class="arq-titulo">Ingestão</div>
<div class="arq-item" markdown="span">:simple-python:{ .i-python } **Python** <small>Um módulo por fonte</small></div>
<div class="arq-item" markdown="span">:simple-docker:{ .i-docker } **Docker na VM** <small>Compute Engine e2-medium</small></div>
<div class="arq-item" markdown="span">:material-clock-outline:{ .i-jade } **cron + run_pipeline** <small>Ordem, retentativas, log</small></div>
<div class="arq-item" markdown="span">:material-text-recognition:{ .i-jade } **Tesseract OCR** <small>Documentos, dentro da VM</small></div>
</div>

<div class="arq-col arq-gcp" markdown>
<div class="arq-titulo">Arquivo cru</div>
<div class="arq-item arq-destaque" markdown="span">:simple-googlecloudstorage:{ .i-gcp } **Cloud Storage** <small>Arquivo cru por fonte, entidade e data. Nunca sobrescreve</small></div>
</div>

<div class="arq-col arq-gcp arq-centro" markdown>
<div class="arq-titulo">Warehouse</div>
<div class="arq-item arq-grande" markdown="span">:simple-googlebigquery:{ .i-bq } **BigQuery** <small>Bronze → Silver → Gold por área</small></div>
<div class="arq-camadas"><span class="c-bronze">Bronze</span><span class="c-silver">Silver</span><span class="c-gold">Gold</span></div>
<div class="arq-item" markdown="span">:brands-dbt:{ .i-dbt } **dbt Core** <small>Transformação, testes, snapshots, linhagem</small></div>
</div>

<div class="arq-col arq-centro" markdown>
<div class="arq-titulo">Consumo</div>
<div class="arq-item arq-grande" markdown="span">:brands-powerbi:{ .i-pbi } **Power BI** <small>Workspace por área, RLS e OLS</small></div>
<div class="arq-item" markdown="span">:simple-materialformkdocs:{ .i-mkdocs } **Portal de dados** <small>Cloud Run + login (IAP)</small></div>
</div>

</div>

<div class="arq-faixas" markdown>
<div class="arq-faixa" markdown="span">:simple-scikitlearn:{ .i-sklearn } **Score e Machine Learning** <span>pandas e scikit-learn, local e explicável · modelo preditivo só com autorização</span></div>
<div class="arq-faixa" markdown="span">:material-heart-pulse:{ .i-jade } **Monitoramento e alertas** <span>log de cargas · :simple-elementary:{ .i-mini } Elementary · alerta por e-mail · painel Saúde dos dados</span></div>
<div class="arq-faixa" markdown="span">:material-shield-lock-outline:{ .i-jade } **Segurança e governança** <span>contas do escritório com MFA · grupos por área · policy tags · Secret Manager · audit logs</span></div>
<div class="arq-faixa" markdown="span">:simple-github:{ .i-gh } **Código e CI/CD** <span>GitHub · :simple-githubactions:{ .i-mini } Actions com runner na VM · Pull Request obrigatório · gestão no :simple-clickup:{ .i-mini } ClickUp</span></div>
</div>

<details class="note" markdown>
<summary>Fluxo detalhado (diagrama técnico)</summary>

```mermaid
flowchart LR
    A[Sistema jurídico] & B[Sistema de cobrança] & C[Planilhas] & M[MySQL atual] --> P[Extração por fonte]
    D[PDFs e DOCX] --> O[OCR local]
    R[run_pipeline] --> P & O
    P & O --> GCS[(Cloud Storage)]
    GCS --> BR[(Bronze)] -->|dbt| SV[(Silver)] -->|dbt + snapshots| GD[(Gold por área)]
    GD --> SC[Score] --> PBI[Power BI]
    GD --> PBI
    R --> LOG[(log_cargas)] --> SAU[Saúde dos dados]
    R -.falha.-> AL[E-mail]
```

</details>

## Princípios

| Princípio | Por quê |
|---|---|
| **Dados só no Brasil** | Tudo na região São Paulo do Google Cloud (`southamerica-east1`) |
| **Sem IA de terceiros com dados do escritório** | OCR e modelos rodam localmente; o modelo preditivo só com autorização por escrito |
| **Econômico** | Uma VM e serviços gerenciados baratos, com ferramentas open source |
| **Simples de manter** | Cada peça precisa ser fácil de operar por uma equipe pequena |
| **Segurança na camada de dados** | A regra de acesso vale no BigQuery e no Power BI: exportar um relatório não vaza nada |
| **Tudo versionado e documentado** | Git, CI/CD, decisões registradas e este portal |

## Componentes

| Componente | Ferramenta | Função |
|---|---|---|
| Fontes | Sistema jurídico, sistema de cobrança, planilhas, MySQL atual, documentos | Origem dos dados do escritório |
| Ingestão | Python em Docker (VM no GCP) | Um módulo por fonte, cada um como tarefa independente |
| Orquestração | cron + `run_pipeline.py` | Ordem das etapas, retentativas, registro e alerta. Sem Airflow por enquanto ([decisão 008](../decisoes/008-sem-airflow.md)) |
| Documentos | pdfplumber, python-docx, Tesseract OCR | Texto e campos de PDFs e DOCX, processados dentro da VM |
| Armazenamento cru | Cloud Storage (São Paulo) | Por fonte, entidade e data, sem sobrescrever |
| Data warehouse | BigQuery (São Paulo) | Camadas bronze, silver e gold |
| Transformação | dbt Core | Limpeza, regras, testes, histórico e linhagem |
| Score | pandas + scikit-learn | Local e explicável |
| Monitoramento | Log de cargas + Elementary (gratuito) | Alimenta o painel [Saúde dos dados](../paineis/saude-dos-dados.md) |
| Alertas | E-mail | Aviso imediato de falha de carga ou de teste |
| Painéis | Power BI Pro (modo importação) | Workspaces por área, com segurança por linha e coluna |
| Portal de docs | MkDocs Material em Cloud Run + IAP | Login com a conta do escritório ([decisão 006](../decisoes/006-portal-com-login.md)) |
| Código e CI/CD | GitHub + GitHub Actions | Runner na VM em São Paulo, sem chaves guardadas |
| Segredos | Secret Manager | Senhas fora do código; `.env` só local |
| Gestão | ClickUp | Tarefas e acompanhamento com a diretoria |

Veja também: [Horários de carga](horarios.md) · [Fontes](fontes.md) · [Tabelas](tabelas/index.md) · [Infraestrutura e custos](infraestrutura.md) · [Continuidade](continuidade.md).
