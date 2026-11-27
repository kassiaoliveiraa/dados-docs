---
hide:
  - toc
---

# Portal de Dados

Tudo sobre a plataforma de dados do **Escritório Exemplo**: o que cada painel mostra, de onde vêm os números, quem vê o quê e como pedir ajuda.

!!! info "Status do projeto: <span class="tag warn">Planejamento</span>"
    Início das atividades em **07/12/2026**. As informações abaixo refletem o desenho proposto e serão atualizadas após o diagnóstico.

!!! warning "Conteúdo fictício"
    Este portal é um **modelo de teste**. Nomes, números e áreas são exemplos e não representam nenhum escritório real.

<div class="grid cards" markdown>

-   :material-help-circle: **[Tenho uma dúvida](faq.md)**

    Veja as respostas mais comuns

-   :material-chart-box: **[O que esse painel mostra?](paineis/index.md)**

    Catálogo de painéis

-   :material-lock: **[Preciso de acesso](seguranca/como-pedir-acesso.md)**

    Passo a passo

-   :material-compass: **[Como tudo funciona?](arquitetura/index.md)**

    Arquitetura e fluxos

-   :material-calendar-month: **[O que vem por aí?](roadmap.md)**

    Roadmap de 12 meses

-   :material-alarm-light: **[Algo deu errado](runbook.md)**

    Runbook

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
