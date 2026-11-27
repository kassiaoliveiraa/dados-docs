# Power BI no Git

Os painéis ficam versionados na pasta `powerbi/` do repositório `dados-plataforma`, no formato **PBIP** (projeto do Power BI em arquivos de texto). Veja a [decisão 008](../decisoes/008-powerbi-no-repositorio-da-plataforma.md).

## Estrutura

```text
dados-plataforma/
└── powerbi/
    ├── README.md
    ├── recuperacao/
    │   └── carteira-recuperacao/
    │       ├── carteira-recuperacao.pbip
    │       ├── carteira-recuperacao.Report/          # páginas e visuais
    │       └── carteira-recuperacao.SemanticModel/   # tabelas, medidas, relações e RLS
    └── gestao/
        ├── custos-plataforma/
        ├── acessos/
        └── saude-dos-dados/
```

Uma pasta por área e uma subpasta por painel, com o mesmo nome da página do painel no portal.

## O que vai e o que não vai para o Git

| Vai para o Git | Não vai (`.gitignore`) |
|---|---|
| Páginas e visuais (`.Report/`) | `.pbi/cache.abf`: **contém os dados** do relatório |
| Modelo semântico em TMDL (`.SemanticModel/`) | `.pbi/localSettings.json`: configurações da sua máquina |
| Medidas DAX, relações e papéis de RLS | Arquivos `.pbix` (formato binário antigo) |

!!! warning "Atenção ao cache"
    O arquivo `cache.abf` guarda uma cópia dos dados importados. Se for para o Git, dados do escritório vão junto. O `.gitignore` já bloqueia esse arquivo.

## Como trabalhar

| Passo | Como |
|---|---|
| 1. Formato | No Power BI Desktop, ative **Salvar como projeto (.pbip)** e o formato **TMDL** do modelo semântico |
| 2. Branch | Crie uma branch `feat/painel-...` ou `fix/painel-...`, como no [fluxo de desenvolvimento](cicd.md) |
| 3. Edição | Abra o `.pbip`, edite e salve. O Git mostra o que mudou em cada página, medida ou regra |
| 4. Pull Request | Mesmo PR da mudança no dbt, se a tabela gold mudou junto |
| 5. Publicação | Depois do merge, publique manualmente no workspace da área (licença Pro) |
| 6. Portal | Atualize a página do painel em [Painéis e relatórios](../paineis/index.md) |

## Ambientes

| Parâmetro do modelo | Desenvolvimento | Produção |
|---|---|---|
| `Ambiente` | Lê os datasets `dev_*` | Lê os datasets `prod_*` |

Os painéis publicados sempre apontam para `prod_*`.

## Por que versionar

| Benefício | Exemplo |
|---|---|
| Histórico | Saber quando e por que uma medida mudou |
| Auditoria de acesso | Os papéis de RLS ficam no Git: dá para provar quem via o quê em cada época |
| Revisão | Mudança no painel passa pelo mesmo Pull Request da tabela que ele usa |
| Recuperação | Voltar uma versão que funcionava |
