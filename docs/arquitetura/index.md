# Arquitetura

A plataforma segue a **arquitetura medalhão** (bronze → silver → gold), com tudo hospedado no **Google Cloud, região São Paulo**.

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
        P[Extração agendada]
        O[OCR de documentos]
    end
    subgraph GCP["Google Cloud - São Paulo"]
        GCS[(Cloud Storage<br/>arquivos crus)]
        BR[(Bronze)]
        SV[(Silver)]
        GD[(Gold)]
        SC[Score de pagamento]
    end
    subgraph Consumo
        PBI[Power BI<br/>workspaces por área]
    end
    A --> P
    B --> P
    C --> P
    M --> P
    D --> O
    P --> GCS
    O --> GCS
    GCS --> BR
    BR -->|dbt| SV
    SV -->|dbt + snapshots| GD
    GD --> SC
    GD --> PBI
    SC --> PBI
    P -.falha.-> AL[Alerta]
```

## Componentes

| Componente | Ferramenta | Função |
|---|---|---|
| Fontes | Sistema jurídico, sistema de cobrança, planilhas, MySQL atual, documentos | Origem dos dados do escritório |
| Ingestão | Python em Docker (VM no GCP) | Extrai dados dos sistemas e grava o arquivo cru |
| Documentos | pdfplumber, python-docx, Tesseract OCR | Texto e campos de PDFs e DOCX, processados localmente |
| Armazenamento cru | Cloud Storage (São Paulo) | Guarda cada extração, sem sobrescrever |
| Data warehouse | BigQuery (São Paulo) | Camadas bronze, silver e gold |
| Transformação | dbt Core | Limpeza, regras, testes, histórico e linhagem |
| Orquestração | cron na VM | Dispara a rotina diária |
| Alertas | Telegram ou e-mail | Aviso imediato de falha |
| Painéis | Power BI Online | Workspaces por área, com segurança por linha e coluna |
| Código e CI/CD | GitHub + GitHub Actions | Versionamento e publicação automática |
| Gestão | ClickUp | Tarefas e acompanhamento com a diretoria |

Detalhes em [Camadas de dados](camadas.md), [Infraestrutura e custos](infraestrutura.md) e [Continuidade](continuidade.md).
