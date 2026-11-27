# Runbook

O que fazer quando algo dá errado.

## Painel desatualizado

1. Verifique o alerta recebido por e-mail e o painel [Saúde dos dados](paineis/saude-dos-dados.md) para saber em que etapa falhou.
2. Confira os logs da ingestão na VM: `docker logs ingestao`.
3. Se a falha foi na fonte (sistema fora do ar), aguarde e rode de novo: `make ingestao`.
4. Se a falha foi em um teste do dbt, veja qual teste falhou: `dbt test --select <modelo>`.
5. Depois de corrigir, rode `dbt build` e force a atualização do painel no Power BI.
6. Avise os usuários afetados.

## VM fora do ar

1. Crie uma nova VM a partir do último snapshot, em outra zona de São Paulo.
2. Suba os containers: `docker compose up -d`.
3. Rode a rotina manualmente para recuperar o dia.

## Dado errado no painel

1. Identifique a tabela gold de origem (veja o catálogo do painel).
2. Use a linhagem do dbt docs para descobrir a etapa que causou o erro.
3. Corrija, rode `dbt build` e reprocesse a partir do bronze se necessário.

## Suspeita de incidente de segurança

1. Revogue imediatamente o acesso suspeito.
2. Comunique a diretoria imediatamente.
3. Preserve os logs para investigação.
