# 007 · Painel de saúde das cargas

**Status:** Proposta

## Contexto
Um painel desatualizado sem ninguém perceber é o pior cenário: a diretoria decide com número velho. Alertas avisam a Equipe de Dados, mas não mostram o histórico nem dão visibilidade à diretoria.

## Decisão
Cada execução da rotina grava uma linha em `gold_gestao.log_cargas` (fonte, início, fim, status, linhas, erro). Os testes do dbt são coletados com o **Elementary** (gratuito). Tudo vira o painel [Saúde dos dados](../paineis/saude-dos-dados.md), com visão detalhada para a Equipe de Dados e um semáforo para a diretoria. Alertas de falha vão **por e-mail**.

## Consequências
- Falhas ficam visíveis e com histórico
- Todos os painéis passam a mostrar "Atualizado em"
- Custo zero: o log é uma tabela pequena no BigQuery
