# 008 · Power BI no repositório da plataforma

**Status:** Proposta

## Contexto
Os painéis dependem diretamente das tabelas gold: renomear uma coluna no dbt quebra o relatório. A licença é Power BI Pro, em que a integração nativa com o Git (que exige capacidade Premium ou Fabric) não está disponível, e a publicação é manual.

## Decisão
Versionar os painéis no formato **PBIP/TMDL** na pasta `powerbi/` do repositório `dados-plataforma`, uma subpasta por área e por painel. Detalhes em [Power BI no Git](../fluxos/powerbi.md).

## Alternativas consideradas
| Alternativa | Por que não |
|---|---|
| Repositório separado `dados-powerbi` | Mudança na tabela e no painel ficariam em PRs diferentes, sem garantia de entrarem juntas |
| Não versionar (só o arquivo publicado) | Sem histórico, sem revisão e sem registro das regras de acesso (RLS) |

## Consequências
- Tabela gold e painel mudam no mesmo Pull Request
- Regras de RLS ficam auditáveis
- O cache de dados (`cache.abf`) precisa estar sempre no `.gitignore`
- **Reavaliar** se analistas das áreas passarem a editar relatórios: aí um repositório separado, só com os painéis, dá permissões mais simples
