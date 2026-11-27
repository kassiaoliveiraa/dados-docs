# Camadas de segurança

A regra de acesso fica **nos dados**, não só no painel: mesmo exportando um relatório, cada pessoa recebe apenas o que tem permissão de ver.

| Camada | Como |
|---|---|
| 1. Identidade | Contas individuais no domínio do escritório, grupos por área, MFA obrigatório |
| 2. Dados (BigQuery) | Dataset gold por área, colunas sensíveis mascaradas (policy tags), filtro de linhas, contas de serviço com permissão mínima |
| 3. Painéis (Power BI) | Workspace e app por área, RLS (linhas) e OLS (colunas) |
| 4. Documentos | Pasta por área no Cloud Storage, sem links públicos, regra de retenção |
| 5. Auditoria | Logs do Google Cloud e log de atividades do Power BI |

## Grupos de acesso

`grp-diretoria` · `grp-recuperacao-gestor` · `grp-recuperacao` · `grp-civel` · `grp-controladoria` · `grp-financeiro` · `grp-dados-admin`

!!! note "Nota"
    Os grupos serão criados a partir do levantamento com o RH e validados pela diretoria.

Veja também: [Matriz de acesso](matriz-de-acesso.md) · [Papéis administrativos](papeis.md) · [Como pedir acesso](como-pedir-acesso.md) · [LGPD](lgpd.md).
