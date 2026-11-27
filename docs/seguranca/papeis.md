# Papéis administrativos

| Papel | Quem | Permissões |
|---|---|---|
| Dono (Owner) e faturamento | Os 2 diretores | Controle total, pagamento, remoção de qualquer acesso |
| Admin de dados | Equipe de Dados | Administra BigQuery, Storage, VM, Power BI e permissões dos grupos |
| Conta de emergência | Guardada com a diretoria | Usada apenas se todos perderem acesso |
| Contas de serviço | Pipelines: `sa-ingestao`, `sa-dbt`, `sa-ci` | Somente o mínimo necessário |

!!! note "Boas práticas"
    Todas as contas pessoais com MFA. O acesso administrativo não é usado no dia a dia.
