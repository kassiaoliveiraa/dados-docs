# 003 · Repositórios separados para código e documentação

**Status:** Aceita · **Data:** 12/2026

## Decisão
| Repositório | Conteúdo | Quem acessa |
|---|---|---|
| `dados-plataforma` | Código (Python, dbt, infra, CI/CD) e documentação técnica ligada ao código | Equipe de Dados |
| `dados-docs` | Este portal: arquitetura, fluxos, painéis, segurança, decisões, reuniões | Todos os interessados |

**Regra:** explica *como o código funciona* → `dados-plataforma`. Explica *o que o sistema faz, para quem e por quê* → `dados-docs`.
