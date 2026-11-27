# Score de recuperação

**Objetivo:** entender quais devedores têm mais chance de pagar, para priorizar a cobrança.

!!! warning "Pré-requisito"
    Autorização prévia e por escrito da diretoria para treinar modelos com os dados do escritório, e relatório de impacto (LGPD) antes do modelo preditivo. Veja a decisão [005](../decisoes/005-score-em-niveis.md).

| Nível | O que é | Quando |
|---|---|---|
| **1. Descritivo** | Taxa de recuperação por segmento: faixa de valor, atraso, idade da dívida, carteira, região, canal | Mês 6–7 |
| **2. Score por regras** | Pontuação baseada nos padrões do nível 1 | Mês 8–9 |
| **3. Preditivo** | Modelo explicável (regressão logística ou árvore), rodando na infraestrutura do escritório, reavaliado mensalmente | Mês 10–12 |

## Variáveis candidatas

| Grupo | Exemplos |
|---|---|
| Dívida | Valor, idade da dívida, tempo de atraso, credor ou carteira |
| Histórico | Acordos anteriores, quebras, parcelas pagas |
| Contato | Tentativas, canal, resposta, telefone válido |
| Processo | Fase judicial, citação, bloqueio de bens |
| **Proibidas** | Raça, religião, saúde, orientação, gênero ou qualquer variável discriminatória |
