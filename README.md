# dados-docs

Portal de documentação da plataforma de dados (**conteúdo fictício, para teste**), feito com [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) e publicado automaticamente no GitHub Pages a cada alteração na branch `main`.

## Rodar localmente

```bash
pip install -r requirements.txt
mkdocs serve
```

Acesse http://127.0.0.1:8000.

## Como editar

1. Edite ou crie arquivos `.md` em `docs/`.
2. Se criar uma página nova, adicione-a ao `nav` em `mkdocs.yml`, no grupo certo (Começo, Arquitetura, Fluxos, Painéis, Segurança ou Registro).
   Use os modelos em `docs/modelos/` (painel, ADR, ata).
3. Faça commit na `main`. O GitHub Actions publica o site em poucos minutos.

Diagramas são escritos em [Mermaid](https://mermaid.js.org/) diretamente no Markdown.

O código da plataforma fica no repositório `dados-plataforma`.

## Identidade visual

A aparência segue o protótipo aprovado do portal: menu lateral agrupado, cards de atalho na página inicial, etiquetas (`<span class="tag ok|warn">`) e FAQ em blocos expansíveis.

**Regra:** nada de prazo no portal (roadmap, datas, cronograma, status do projeto). Isso é interno. Os estilos ficam em `docs/stylesheets/extra.css`.
