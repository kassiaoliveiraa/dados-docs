---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>

# Portal de *Dados*

Tudo sobre a plataforma de dados do **Escritório Exemplo**: o que cada painel mostra, de onde vêm os números, quem vê o quê e como pedir ajuda.

</div>

<div class="grid cards" markdown>

-   :material-help-circle-outline:{ .card-icon } **[Tenho uma dúvida](faq.md)**

    Respostas para as perguntas mais comuns

-   :material-chart-box-outline:{ .card-icon } **[O que esse painel mostra?](paineis/index.md)**

    Catálogo de painéis por área

-   :material-shield-lock-outline:{ .card-icon } **[Preciso de acesso](seguranca/como-pedir-acesso.md)**

    Passo a passo para pedir

-   :material-sitemap-outline:{ .card-icon } **[Como tudo funciona?](arquitetura/index.md)**

    Arquitetura e fluxos de dados

-   :material-alert-circle-outline:{ .card-icon } **[Algo deu errado](runbook.md)**

    O que fazer em cada situação

-   :material-table-large:{ .card-icon } **[Quais dados existem?](arquitetura/tabelas/index.md)**

    Fontes, tabelas e horários de carga

</div>

## Visão geral em uma imagem

```mermaid
flowchart LR
    F[Sistema jurídico · Sistema de cobrança · Planilhas · Documentos] --> I[Ingestão diária]
    I --> B[(Bronze · dado cru)]
    B --> S[(Silver · dado limpo)]
    S --> G[(Gold · pronto p/ painel)]
    G --> P[Power BI por área]
```

## Objetivos do projeto

| Objetivo | Como |
|---|---|
| Estruturar a área de dados | Arquitetura medalhão (bronze, silver, gold) com dados confiáveis e documentados |
| Rastreabilidade | Cada número do painel tem origem conhecida (linhagem no dbt) |
| Preservar histórico | Fotos periódicas da carteira e registro de cada mudança de status |
| Foco em Recuperação de Crédito | Entender quais devedores têm mais chance de pagar |
| Dados para todas as áreas | Recuperação, Cível, Controladoria e Financeiro, cada uma com seus painéis |
| Segurança | Cada pessoa vê apenas o que sua função exige |

## Contato

| Assunto | Com quem falar |
|---|---|
| Dados, painéis e dúvidas técnicas | Equipe de Dados (`dados@exemplo.com.br`) |
| Aprovação de acessos e prioridades | Diretoria |
| Entrada e saída de colaboradores | RH |
| Problema urgente (painel desatualizado) | Equipe de Dados, com o assunto **URGENTE** |

!!! note "Sobre este portal"
    As informações refletem o desenho proposto e serão atualizadas conforme o projeto evolui. **Conteúdo fictício**, usado como modelo de teste.
