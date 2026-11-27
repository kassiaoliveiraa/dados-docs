# Camadas de segurança

A regra de acesso fica **nos dados**, não só no painel: mesmo exportando um relatório, cada pessoa recebe apenas o que tem permissão de ver.

| Camada | Como |
|---|---|
| 1. Identidade | Contas individuais no domínio do escritório, MFA obrigatório, sem login compartilhado |
| 2. Dados (BigQuery) | Dataset gold por área, colunas sensíveis mascaradas (policy tags), filtro de linhas, contas de serviço com permissão mínima |
| 3. Painéis (Power BI) | Workspace e app por área, RLS (linhas) e OLS (colunas) |
| 4. Documentos | Pasta por área no Cloud Storage, sem links públicos, regra de retenção |
| 5. Portal de documentação | Login com a conta do escritório (Cloud Run + IAP), liberado por grupo |
| 6. Auditoria | Logs do Google Cloud, log de atividades do Power BI e inventário de ativos |
| 7. Saída de pessoas | O RH avisa e o acesso é removido na hora |
| 8. Revisão | A diretoria revisa periodicamente pelo painel [Acessos e usuários](../paineis/acessos.md) |

## Grupos de acesso

| Grupo | Quem | O que acessa |
|---|---|---|
| `grp-diretoria` | Os 2 diretores (e quem eles indicarem) | Tudo, inclusive custos e acessos |
| `grp-recuperacao-gestor` | Gestão de Recuperação | Toda a carteira de recuperação e o score |
| `grp-recuperacao` | Operadores de cobrança | **Só a própria carteira** e os próprios devedores |
| `grp-civel` | Área Cível | Painéis do Cível; dado pessoal só dos próprios processos |
| `grp-controladoria` | Controladoria | Painéis de Controladoria e visão agregada das outras áreas |
| `grp-financeiro` | Financeiro | Painéis financeiros, recebimentos e honorários |
| `grp-dados-admin` | Equipe de Dados | Administração técnica, com dado pessoal pseudonimizado |

!!! note "Nota"
    Os grupos são montados com a lista do RH e **aprovados pela diretoria**.

Veja também: [Matriz de acesso](matriz-de-acesso.md) · [Papéis administrativos](papeis.md) · [Como pedir acesso](como-pedir-acesso.md) · [LGPD](lgpd.md).
