# 006 · Portal de documentação com login

**Status:** Proposta

## Contexto
O portal descreve painéis, grupos de acesso e a segurança do escritório. É conteúdo interno: deve ser fácil de acessar para quem trabalha no escritório e fechado para quem não trabalha.

## Decisão
Publicar o portal (site estático do MkDocs) em **Cloud Run, região São Paulo**, protegido pelo **Identity-Aware Proxy (IAP)**: só entra quem faz login com a conta do escritório e está em um grupo autorizado.

## Alternativas consideradas
| Alternativa | Por que não |
|---|---|
| GitHub Pages público | Expõe informação interna |
| GitHub Pages privado | Exige GitHub Enterprise e conta GitHub para cada leitor |
| Wiki ou Google Sites | Fica fora do Git: sem revisão, histórico nem publicação automática |

## Consequências
- Login com a mesma conta do dia a dia; acesso liberado por grupo
- Custo próximo de zero (Cloud Run cobra por uso)
- Depende de saber se o escritório usa Google Workspace ou Microsoft 365, o que define como o login é configurado
