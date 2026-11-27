# Infraestrutura e custos

!!! info "Valores aproximados"
    Valores de referência (nov/2026) para um escritório de pequeno porte. Serão confirmados com o volume real de dados.

| Item | Uso | Custo mensal estimado |
|---|---|---|
| VM Compute Engine (e2-medium, São Paulo) | Ingestão, dbt, OCR (possível reaproveitar a VM atual) | ~US$ 39 |
| Disco + snapshots diários | Backup da VM | ~US$ 3 a 8 |
| BigQuery (São Paulo) | Data warehouse | US$ 0 a 5 (faixa gratuita: 1 TiB de consulta e 10 GiB/mês) |
| Cloud Storage (São Paulo) | Arquivos crus e documentos | ~US$ 1 a 5 |
| Scheduler, Monitoring, Secret Manager | Agendamento, alertas, senhas | ~US$ 0 a 1 |
| dbt Core, Python, Tesseract, scikit-learn, GitHub | Software | Grátis |
| Power BI Pro | Painéis (quem vê também precisa de licença) | Por usuário (plano anual) |

**Total de infraestrutura:** ~US$ 45 a 60 por mês, mais as licenças do Power BI.

## Por que Python e não Apache NiFi

Poucas fontes e cargas diárias. O NiFi exigiria uma VM maior e mais manutenção. Veja a [decisão 002](../decisoes/002-python-em-vez-de-nifi.md).

Para o que acontece se algo cair, veja [Continuidade](continuidade.md).
