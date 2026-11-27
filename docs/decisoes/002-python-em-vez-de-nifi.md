# 002 · Python para ingestão, em vez de Apache NiFi

**Status:** Aceita · **Data:** 12/2026

## Contexto
Poucas fontes, cargas diárias, uma pessoa mantendo a plataforma e orçamento enxuto.

## Decisão
Ingestão em **Python**, empacotada em Docker e agendada na VM.

## Alternativas consideradas
| Alternativa | Por que não |
|---|---|
| Apache NiFi | Pesado (JVM, 4–8 GB de RAM), mais manutenção e difícil de encontrar quem mantenha. Ideal para muitas fontes ou streaming, o que não é o caso |

## Consequências
- Infraestrutura menor e mais barata
- Código versionado e testável
- Reavaliar se surgirem dezenas de fontes ou integrações em tempo real
