# Desenho da arquitetura

A plataforma segue a **arquitetura medalhão** (bronze → silver → gold), com tudo hospedado no **Google Cloud, região São Paulo**.

## Princípios

| Princípio | Por quê |
|---|---|
| **Dados só no Brasil** | Tudo na região São Paulo do Google Cloud (`southamerica-east1`) |
| **Sem IA de terceiros com dados do escritório** | OCR e modelos rodam localmente; o modelo preditivo só com autorização por escrito |
| **Econômico** | Uma VM e serviços gerenciados baratos, com ferramentas open source |
| **Simples de manter** | Cada peça precisa ser fácil de operar por uma equipe pequena |
| **Segurança na camada de dados** | A regra de acesso vale no BigQuery e no Power BI: exportar um relatório não vaza nada |
| **Tudo versionado e documentado** | Git, CI/CD, decisões registradas e este portal |

## Visão geral

```mermaid
flowchart LR
    subgraph Fontes
        A[Sistema jurídico]
        B[Sistema de cobrança]
        C[Planilhas]
        M[Banco MySQL atual]
        D[PDFs e DOCX]
    end
    subgraph Ingestão["Ingestão (Python + Docker, VM)"]
        R[run_pipeline · ordem e retentativas]
        P[Extração por fonte]
        O[OCR de documentos]
    end
    subgraph GCP["Google Cloud - São Paulo"]
        GCS[(Cloud Storage<br/>arquivos crus)]
        BR[(Bronze)]
        SV[(Silver)]
        GD[(Gold por área)]
        SC[Score de pagamento]
        LOG[(Log de cargas)]
    end
    subgraph Consumo
        PBI[Power BI<br/>workspaces por área]
        SAU[Painel Saúde dos dados]
    end
    A & B & C & M --> P
    D --> O
    R --> P
    R --> O
    P --> GCS
    O --> GCS
    GCS --> BR
    BR -->|dbt| SV
    SV -->|dbt + snapshots| GD
    GD --> SC
    GD --> PBI
    SC --> PBI
    R --> LOG
    LOG --> SAU
    R -.falha.-> AL[Alerta por e-mail]
```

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
