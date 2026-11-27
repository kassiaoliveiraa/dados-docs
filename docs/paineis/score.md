# Score de recuperação

| Campo | Descrição |
|---|---|
| **Nome no Power BI** | Página `Priorização` do painel [Carteira de Recuperação](carteira-recuperacao.md) |
| **Para que serve** | Entender quais devedores têm mais chance de pagar, para priorizar a cobrança |
| **Área** | Recuperação de Crédito |
| **Grupos com acesso** | `grp-diretoria` · `grp-recuperacao-gestor` · `grp-recuperacao` (só a própria carteira) · `grp-controladoria` (só agregado) |
| **Tabelas consultadas** | [`score_devedores`](../arquitetura/tabelas/gold-recuperacao.md#score_devedores), [`fato_acordos`](../arquitetura/tabelas/gold-recuperacao.md#fato_acordos), [`dim_carteira`](../arquitetura/tabelas/gold-recuperacao.md#dim_carteira) (dataset `gold_recuperacao`) |
| **Atualização** | Mensal (o modelo é reavaliado todo mês) |
| **Responsável técnico** | Equipe de Dados |
| **Responsável de negócio** | Gestão de Recuperação |

!!! warning "Pré-requisito"
    Autorização prévia e por escrito da diretoria para treinar modelos com os dados do escritório, e relatório de impacto (LGPD) antes do modelo preditivo. Veja a decisão [005](../decisoes/005-score-em-niveis.md).

## Níveis

| Nível | O que é |
|---|---|
| **1. Descritivo** | Taxa de recuperação por segmento: faixa de valor, atraso, idade da dívida, carteira, região, canal |
| **2. Score por regras** | Pontuação baseada nos padrões do nível 1 |
| **3. Preditivo** | Modelo explicável (regressão logística ou árvore), rodando na infraestrutura do escritório, reavaliado mensalmente |

## Variáveis candidatas

| Grupo | Exemplos |
|---|---|
| Dívida | Valor, idade da dívida, tempo de atraso, credor ou carteira |
| Histórico | Acordos anteriores, quebras, parcelas pagas |
| Contato | Tentativas, canal, resposta, telefone válido |
| Processo | Fase judicial, citação, bloqueio de bens |
| **Proibidas** | Raça, religião, saúde, orientação, gênero ou qualquer variável discriminatória |
