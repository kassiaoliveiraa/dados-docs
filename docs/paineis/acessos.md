# Acessos e usuários

| Campo | Descrição |
|---|---|
| **Nome no Power BI** | `Gestão · Acessos e usuários` (workspace Gestão) |
| **Para que serve** | Saber quem tem acesso a quê e revisar permissões periodicamente |
| **Área** | Gestão |
| **Grupos com acesso** | `grp-diretoria`, `grp-dados-admin` |
| **Tabelas consultadas** | [`acessos`](../arquitetura/tabelas/gold-gestao.md#acessos) (dataset `gold_gestao`) |
| **Atualização** | Semanal ([horários de carga](../arquitetura/horarios.md)) |
| **Responsável técnico** | Equipe de Dados |
| **Responsável de negócio** | Diretoria e RH |

## O que mostra

- Usuários por área e grupo
- Acessos a datasets e workspaces
- Contas sem uso há mais de 30 dias (candidatas a remoção)
- Acessos concedidos fora dos grupos padrão

## De onde vêm os dados

```mermaid
flowchart LR
    F1[Lista de colaboradores do RH] --> G
    F2[Inventário de ativos do Google Cloud] --> G
    F3[Usuários do Power BI] --> G
    G[(gold_gestao.acessos)] --> P[Painel Acessos e usuários]
```

!!! note "Auditoria"
    Serve também como evidência para auditorias de segurança e para a revisão periódica da diretoria.
