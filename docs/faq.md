# Dúvidas frequentes

??? question "O painel está com dados de ontem. É normal?"
    Sim. Os dados são atualizados **uma vez por dia, até as 7h**. Se às 9h o painel ainda mostrar a data de dois dias atrás, avise a Equipe de Dados. Veja o [Runbook](runbook.md).

??? question "Como sei se os dados do painel estão atualizados?"
    Todo painel mostra um **"Atualizado em"**. A diretoria também vê o semáforo do painel [Saúde dos dados](paineis/saude-dos-dados.md).

??? question "Não consigo ver um painel que meu colega vê."
    Cada área vê apenas os painéis e os dados da sua função. Confira a [Matriz de acesso](seguranca/matriz-de-acesso.md) e, se precisar, [peça acesso](seguranca/como-pedir-acesso.md).

??? question "Por que alguns CPFs aparecem mascarados (***.123.***-**)?"
    Por segurança e por exigência da LGPD. Só perfis autorizados veem o dado completo.

??? question "Um número do painel não bate com o sistema. O que faço?"
    Anote o painel, o filtro usado e o número esperado, e envie para a Equipe de Dados. Todo número tem origem rastreável (cada painel lista as tabelas que consulta, e cada tabela mostra de onde vem; veja [Tabelas](arquitetura/tabelas/index.md)).

??? question "Posso exportar os dados do painel para Excel?"
    Somente se o seu perfil permitir. A exportação respeita as mesmas regras de acesso do painel.

??? question "Como entro neste portal?"
    Com a sua conta do escritório. O acesso é liberado por grupo; se não conseguir entrar, [peça acesso](seguranca/como-pedir-acesso.md).

??? question "Onde ficam os dados? Saem do Brasil?"
    Não. Todo o armazenamento e processamento acontece na região **São Paulo** do Google Cloud. Veja a decisão [001](decisoes/001-bigquery-sao-paulo.md) e [Continuidade](arquitetura/continuidade.md).

??? question "Quero um painel novo. Como peço?"
    Envie para a Equipe de Dados: qual decisão o painel vai apoiar, quem vai usar e com que frequência. O pedido entra no backlog e é priorizado com a diretoria.

??? question "Os dados do escritório são usados em ferramentas de IA?"
    Não. Nenhum dado ou documento do escritório é enviado a ferramentas de IA de terceiros sem autorização prévia e expressa da diretoria. Veja [LGPD e boas práticas](seguranca/lgpd.md).

??? question "Saí da área ou da empresa. O que acontece com meus acessos?"
    O RH avisa a Equipe de Dados e os acessos são revisados no mesmo dia.
