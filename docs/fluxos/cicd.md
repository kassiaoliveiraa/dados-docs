---
hide:
  - toc
---

# Fluxo de desenvolvimento

Como uma mudança sai da ideia e chega à produção. Vale para os dois repositórios: `dados-plataforma` (código) e `dados-docs` (este portal).

## Etapas

<div class="fluxo" markdown>
<div class="fluxo-passo" markdown="span">:material-source-branch:{ .i-jade } **1. Branch** <small>Sai da `main`, uma por mudança</small></div>
<div class="fluxo-passo" markdown="span">:material-source-commit:{ .i-jade } **2. Commits** <small>`tipo: descrição`, em português</small></div>
<div class="fluxo-passo" markdown="span">:material-source-pull:{ .i-jade } **3. Pull Request** <small>Com o checklist preenchido</small></div>
<div class="fluxo-passo" markdown="span">:simple-githubactions:{ .i-actions } **4. CI** <small>Lint, testes e dbt em `dev_`</small></div>
<div class="fluxo-passo" markdown="span">:material-account-check-outline:{ .i-jade } **5. Revisão** <small>Leitura do diff antes do merge</small></div>
<div class="fluxo-passo" markdown="span">:material-source-merge:{ .i-jade } **6. Merge** <small>Squash na `main`</small></div>
<div class="fluxo-passo" markdown="span">:material-rocket-launch-outline:{ .i-jade } **7. CD** <small>`dbt build` em `prod_` e VM atualizada</small></div>
</div>

## Branches no tempo

```mermaid
%%{init: {'theme': 'base', 'gitGraph': {'mainBranchName': 'main', 'showCommitLabel': false}, 'themeVariables': {'git0': '#00aa69', 'git1': '#5a9ff2', 'git2': '#f96b97', 'git3': '#f9a730', 'gitBranchLabel0': '#081b1e', 'gitBranchLabel1': '#081b1e', 'gitBranchLabel2': '#081b1e', 'gitBranchLabel3': '#081b1e', 'commitLabelFontSize': '11px', 'tagLabelBackground': '#00aa69', 'tagLabelColor': '#ffffff', 'tagLabelBorder': '#00744a'}}}%%
gitGraph
    commit
    branch feat/ingestao-cobranca
    checkout feat/ingestao-cobranca
    commit
    commit
    checkout main
    merge feat/ingestao-cobranca tag: "PR #1"
    branch docs/painel-carteira
    checkout docs/painel-carteira
    commit
    checkout main
    branch fix/teste-parcelas
    checkout fix/teste-parcelas
    commit
    checkout main
    merge fix/teste-parcelas tag: "PR #2"
    merge docs/painel-carteira tag: "PR #3"
```

Cada branch nasce da `main`, vive pouco (de horas a poucos dias) e volta por Pull Request. Ninguém faz commit direto na `main`.

## Nomes de branch

| Prefixo | Quando usar | Exemplo |
|---|---|---|
| `feat/` | Algo novo: fonte, tabela, painel, etapa da rotina | `feat/ingestao-cobranca` |
| `fix/` | Correção de erro | `fix/teste-parcelas` |
| `docs/` | Só documentação | `docs/painel-carteira` |
| `refactor/` | Melhoria interna, sem mudar o resultado | `refactor/log-cargas` |
| `chore/` | Manutenção: dependências, configuração | `chore/atualiza-dbt` |

## Commits

Formato `tipo: descrição`, em português, com os mesmos tipos das branches (mais `test:` para testes). Exemplos:

| Commit | O que diz |
|---|---|
| `feat: adiciona extração de parcelas do sistema de cobrança` | Nova funcionalidade |
| `fix: corrige atraso negativo em fato_parcelas` | Correção |
| `docs: documenta o painel Saúde dos dados` | Documentação |

## Checklist do Pull Request

- [x] Sem dados reais, senhas ou arquivos `.env` no código
- [x] Testes passando (`ruff`, `pytest`, testes do dbt)
- [x] Tabela ou painel novo? Página atualizada no `dados-docs`
- [x] Decisão importante? Registrada em [Decisões](../decisoes/index.md)

## O que o CI e o CD fazem

| Repositório | CI (em todo Pull Request) | CD (depois do merge na `main`) |
|---|---|---|
| `dados-plataforma` | `ruff` (estilo) · `pytest` (testes Python) · `dbt compile` e `dbt test` nos datasets `dev_*` | `dbt build` nos datasets `prod_*` · atualiza o código e o agendamento na VM |
| `dados-docs` | `mkdocs build --strict` (página quebrada ou link errado bloqueiam o merge) | Publica o portal |

## Regras e ambientes

| Peça | Como |
|---|---|
| Branch `main` | Protegida: só entra por Pull Request com o CI verde |
| Ambientes | Datasets `dev_*` para testar e `prod_*` para os painéis; nunca se testa em produção |
| Execução | Runner self-hosted na VM em São Paulo, para nenhum dado sair do Brasil |
| Autenticação no GCP | Workload Identity Federation, sem chaves guardadas |
| Power BI | Arquivos `.pbip` versionados no Git (sem o cache de dados); publicação manual |
| Repositórios oficiais | Na organização do escritório no GitHub |
