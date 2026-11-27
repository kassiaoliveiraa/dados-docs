# Horários de carga

A rotina roda **todos os dias** e os painéis ficam prontos **até as 7h**. Horários no fuso de **Recife** (no banco, tudo é guardado em UTC).

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '13px', 'taskBkgColor': '#00aa69', 'taskBorderColor': '#00744a', 'taskTextColor': '#ffffff', 'taskTextOutsideColor': '#5a6b6e', 'taskTextDarkColor': '#1a2629', 'critBkgColor': '#d9e2e1', 'critBorderColor': '#9fb0ae', 'sectionBkgColor': 'rgba(0,170,105,0.06)', 'altSectionBkgColor': 'rgba(0,0,0,0)', 'sectionBkgColor2': 'rgba(0,170,105,0.06)', 'gridColor': '#e3e7e7', 'titleColor': '#1a2629'}}}%%
gantt
    dateFormat HH:mm
    axisFormat %H:%M
    section Extração
    Sistema de cobrança     :a1, 04:00, 15m
    Sistema jurídico        :a2, after a1, 15m
    Planilhas               :a3, after a2, 5m
    Banco MySQL atual       :a4, after a3, 10m
    Documentos novos (OCR)  :a5, after a4, 30m
    section Transformação
    dbt build (silver, gold, snapshots, testes) :b1, 05:15, 25m
    Log de cargas e Elementary :b2, after b1, 5m
    section Painéis
    Folga para retentativas :crit, c0, 05:45, 45m
    Atualização do Power BI :c1, 06:30, 30m
```

## Rotina diária

| Horário | Etapa | Fonte ou destino | Duração esperada | Depende de |
|---|---|---|---|---|
| 04:00 | Extração | [Sistema de cobrança](fontes.md#sistema-de-cobranca) → `bronze.cobranca_*` | ~15 min | — |
| 04:15 | Extração | [Sistema jurídico](fontes.md#sistema-juridico) → `bronze.juridico_*` | ~15 min | — |
| 04:30 | Extração | [Planilhas](fontes.md#planilhas) → `bronze.planilhas_*` | ~5 min | — |
| 04:35 | Extração | [Banco MySQL atual](fontes.md#banco-mysql-atual) → `bronze.mysql_*` | ~10 min | — |
| 04:45 | Extração + OCR | [Documentos](fontes.md#documentos-pdf-e-docx) → `bronze.documentos_arquivos` | ~30 min | — |
| 05:15 | Transformação | `dbt build`: silver, gold, snapshots e testes | ~25 min | Todas as extrações |
| 05:40 | Monitoramento | Grava `gold_gestao.log_cargas` e resultados do Elementary | ~5 min | dbt |
| 05:45 | Folga | Tempo reservado para retentativas (até 3 por etapa) | até 45 min | — |
| 06:30 | Painéis | Atualização agendada dos painéis no Power BI | ~30 min | dbt |
| **07:00** | **Pronto** | Painéis atualizados com os dados do dia anterior | — | — |

## Cargas com outra frequência

| Quando | O que | Tabela |
|---|---|---|
| Diária (05:15, junto com o dbt) | Custos do Google Cloud | [`gold_gestao.custos_diarios`](tabelas/gold-gestao.md#custos_diarios) |
| Segunda-feira, 06:00 | Acessos e usuários | [`gold_gestao.acessos`](tabelas/gold-gestao.md#acessos) |
| Mensal (1º dia útil) | Score de recuperação | [`gold_recuperacao.score_devedores`](tabelas/gold-recuperacao.md#score_devedores) |

!!! note "Se algo atrasar"
    Cada etapa tenta de novo até 3 vezes. Se mesmo assim falhar, a Equipe de Dados recebe um **e-mail** e o painel [Saúde dos dados](../paineis/saude-dos-dados.md) mostra a etapa com problema. Veja também a [Rotina diária](../fluxos/rotina-diaria.md).
