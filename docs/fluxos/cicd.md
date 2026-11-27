# Mudanças via CI/CD

Toda mudança no código passa por revisão e testes automáticos antes de chegar à produção.

```mermaid
flowchart LR
    A[Nova branch] --> B[Pull Request]
    B --> C[CI: ruff + pytest + dbt compile/test em DEV]
    C -->|aprovado| D[Merge na main]
    D --> E[CD: dbt build em PRODUÇÃO + atualiza a VM]
```

| Peça | Como |
|---|---|
| Repositórios | `dados-plataforma` (código, público técnico) e `dados-docs` (este portal, todo o escritório com login), na organização do escritório |
| Autenticação no GCP | Workload Identity Federation, sem chaves guardadas |
| Execução | Runner self-hosted na VM em São Paulo, para nenhum dado sair do Brasil |
| Ambientes | Datasets `dev_*` e `prod_*` separados |
| Power BI | Arquivos `.pbip` versionados no Git; publicação manual (licença Pro) |
| Branch `main` | Protegida: toda mudança entra por Pull Request, para manter o histórico |
