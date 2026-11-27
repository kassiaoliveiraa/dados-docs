# Papéis administrativos

| Papel | Quem | Permissões |
|---|---|---|
| Dono (Owner) do Google Cloud e faturamento | Os 2 diretores | Controle total, pagamento, remoção de qualquer acesso |
| Admin de dados | Equipe de Dados | Administra Google Cloud, Power BI e permissões dos grupos |
| Conta de emergência | Guardada com a diretoria | Usada apenas se todos perderem acesso |
| Contas de serviço | Pipelines: `sa-ingestao`, `sa-dbt`, `sa-ci` | Somente o mínimo necessário |

**Usuários master:** a Equipe de Dados e os 2 diretores.

!!! note "Boas práticas"
    Todas as contas pessoais com MFA. O acesso administrativo não é usado no dia a dia.
