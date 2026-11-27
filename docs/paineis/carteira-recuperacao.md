# Carteira de Recuperação

| Campo | Descrição |
|---|---|
| **Objetivo** | Acompanhar acordos, parcelas e a taxa de recuperação da carteira |
| **Área** | Recuperação de Crédito |
| **Quem vê** | `grp-diretoria` (tudo), `grp-recuperacao` (operador vê só a própria carteira) |
| **Fontes** | `gold.fato_acordos`, `gold.fato_parcelas`, `gold.fato_carteira_snapshot` |
| **Atualização** | Diária, até 7h |
| **Responsável técnico** | Equipe de Dados |
| **Responsável de negócio** | Gestão de Recuperação |

## Páginas do painel

| Página | O que mostra |
|---|---|
| Visão geral | Valor em carteira, valor recuperado, taxa de recuperação |
| Funil | Contatados → negociando → acordo → parcelas pagas |
| Priorização | Devedores ordenados por chance de pagamento × valor recuperável ([score](score.md)) |
| Evolução | Comparação mês a mês da carteira |

## Medidas principais

| Medida | Fórmula |
|---|---|
| Taxa de recuperação | Valor recebido ÷ valor em carteira |
| Taxa de conversão | Acordos fechados ÷ devedores contatados |
| Quebra de acordo | Acordos com 2+ parcelas em atraso ÷ acordos ativos |

## Histórico de mudanças

| Data | Mudança |
|---|---|
| 03/2027 | Versão inicial (exemplo) |
