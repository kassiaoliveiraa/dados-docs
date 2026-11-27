# Carteira de Recuperação

| Campo | Descrição |
|---|---|
| **Nome no Power BI** | `Recuperação · Carteira` (workspace Recuperação de Crédito) |
| **Para que serve** | Acompanhar acordos, parcelas e a taxa de recuperação da carteira |
| **Área** | Recuperação de Crédito |
| **Grupos com acesso** | `grp-diretoria` (tudo) · `grp-recuperacao-gestor` (toda a carteira) · `grp-recuperacao` (só a própria carteira) |
| **Tabelas consultadas** | [`fato_acordos`](../arquitetura/tabelas/gold-recuperacao.md#fato_acordos), [`fato_parcelas`](../arquitetura/tabelas/gold-recuperacao.md#fato_parcelas), [`fato_carteira_snapshot`](../arquitetura/tabelas/gold-recuperacao.md#fato_carteira_snapshot), [`dim_devedor`](../arquitetura/tabelas/gold-recuperacao.md#dim_devedor), [`dim_carteira`](../arquitetura/tabelas/gold-recuperacao.md#dim_carteira), [`dim_tempo`](../arquitetura/tabelas/gold-recuperacao.md#outras-dimensoes) (dataset `gold_recuperacao`) |
| **Atualização** | Diária, até 7h ([horários de carga](../arquitetura/horarios.md)) |
| **Responsável técnico** | Equipe de Dados |
| **Responsável de negócio** | Gestão de Recuperação |

## Páginas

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

## Regras de acesso

| Grupo | O que vê |
|---|---|
| `grp-diretoria` | Todas as carteiras |
| `grp-recuperacao-gestor` | Todas as carteiras de Recuperação |
| `grp-recuperacao` | Só as carteiras em que é o responsável (filtro por linha usando `dim_carteira.responsavel`) |

CPF aparece mascarado para todos; o dado completo só é liberado quando necessário, com aprovação da diretoria.

## De onde vêm os dados

```mermaid
flowchart LR
    F1[Sistema de cobrança] --> B[(bronze.cobranca_*)]
    B --> S[(silver_acordos<br/>silver_parcelas<br/>silver_devedores)]
    S --> G[(gold_recuperacao<br/>fatos e dimensões)]
    G --> P[Painel Carteira de Recuperação]
```
