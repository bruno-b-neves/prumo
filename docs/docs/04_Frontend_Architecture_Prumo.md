# Prumo - Frontend Architecture

Versão 1.0.0 | Produto PRU | Bruno Neves | 10/12/2026

## Stack e decisões

Vue 3, Composition API e script setup em JavaScript; Vite para ferramentas e build; Vue Router para SPA; Pinia para compartilhar inventários entre cinco rotas; CSS próprio e LocalStorage. Node 24 LTS funciona somente no ambiente de desenvolvimento, testes e build. Não há APIs remotas, backend, rotas de servidor ou autenticação.

NPM com package-lock.json versionado. PRU-002 registra a versão de correção disponível da linha Node 24 LTS e confirma os requisitos das versões estáveis instaladas. Não adotar versões experimentais nem prometer compatibilidade antes da instalação e do build. ESLint analisa; Prettier formata. Comandos de verificação não devem modificar arquivos.

Vitest valida domínio/store; Vue Test Utils valida contratos; Playwright valida jornada. Nuxt não agrega uma necessidade de SSR neste produto. CSS próprio permite praticar a tradução do Design System, sem Bootstrap ou Tailwind neste projeto.

## Estrutura prevista e responsabilidades

| Local                                      | Responsabilidade                                                       | Limite                                                     |
| ------------------------------------------ | ---------------------------------------------------------------------- | ---------------------------------------------------------- |
| src/main.js e App.vue                      | Inicializar Vue, Router, Pinia e estilos; compor AppShell              | Sem regra de contagem ou acesso direto a storage           |
| src/router/index.js                        | Rotas nomeadas e guards de etapa                                       | Não substitui validação nas actions                        |
| src/components/base/                       | Componentes C-01..C-07, C-11..C-13 e C-16 do manual                    | Sem import de store ou repositório                         |
| src/components/layout/AppShell.vue         | Landmarks, navegação e aviso de demonstração                           | Sem dados de item                                          |
| src/features/inventory/components/         | InventoryCard, CountItem, ReviewItem, ReportTable                      | Props/emits; sem persistência                              |
| src/features/inventory/views/              | InventoryListView, NewInventoryView, CountView, ReviewView, ReportView | Orquestração e rascunhos locais; sem regra duplicada       |
| src/features/inventory/stores/inventory.js | Estado, getters e actions validadas                                    | Sem DOM ou CSS                                             |
| src/features/inventory/domain/             | quantities.js, inventoryRules.js, report.js, schema.js                 | Funções puras; sem Vue, Pinia, router ou window            |
| src/features/inventory/data/demoCatalog.js | Fixture de 12 produtos fictícios                                       | Sem HTTP ou dados reais                                    |
| src/services/inventoryRepository.js        | Hidratação, serialização e resultados de gravação                      | Sem UI e sem regras de conferência                         |
| src/styles/                                | tokens.css, base.css, layout.css, print.css                            | Não acumular estilos específicos sem escopo                |
| src/views/NotFoundView.vue                 | Rota desconhecida e retorno                                            | Não esconder erro de dados com redirecionamento silencioso |
| public/                                    | Favicon e configuração de hospedagem estática                          | Sem segredos ou CDN necessária                             |
| tests/unit/, components/, e2e/             | Cenários do documento 07                                               | Não tocar no histórico pessoal do navegador                |
| docs/                                      | Briefing, manual, ADRs, backlog e evidências                           | Sem aprovações fictícias                                   |

Esses arquivos são previstos, não uma aplicação já criada. Criar pastas com finalidade e arquivo necessário. Novos composables exigem lógica stateful reutilizável; funções puras ficam no domínio. Não usar índice de array como identidade.

## Fluxo e contratos

![Diagrama: arquitetura](../assets/arquitetura.svg)

Views chamam actions; actions validam no domínio e usam o adapter. Componentes recebem props readonly e emitem intenções. Rascunho permanece string local até confirmar; o modelo validado usa number/null. O repositório conhece o formato persistido, não o componente.

Store useInventoryStore: inventories[], hydrated=false, persistenceStatus='unknown', rawRecovery=null, externalChange=false. Getters: byId(id), pendingCount(id), reviewIssues(id), report(id). Actions: hydrate(), createInventory(name), saveCount(id,itemId,raw), openReview(id), saveReview(id,itemId,rawRecount,reason), returnToCount(id), closeInventory(id), removeClosed(id,typedName), exportInventory(id,kind).

Actions retornam {ok, code, issues, persisted}. Exemplos de code: INVALID_QUANTITY, INCOMPLETE_COUNT, REVIEW_REQUIRED, STORAGE_UNAVAILABLE, DATA_CORRUPT, EXTERNAL_CHANGE, NOT_FOUND e READ_ONLY. Views escolhem os microtextos. Nunca capturar erro e retornar sucesso silencioso. Clock e gerador de UUID são dependências testáveis nas ações que precisam deles. Contratos de props/emits/slots estão nas fichas C-01..C-16.

## Persistência e recuperação

Chave prumo:state:v1. Envelope: schemaVersion=1, revision inteiro e inventories array. Hidratar uma vez antes do fluxo funcional. Validar toda a estrutura. Datas ISO UTC; exibir com Intl em pt-BR e America/Sao_Paulo. O valor esperado é snapshot imutável.

Criar, encerrar e remover exigem gravação antes do sucesso definitivo. Contagens/revisões válidas podem permanecer em memória após falha, com persisted=false, banner e exportação de rascunho. Não mostrar Salvo no navegador. Encerrar exige persistir o inventário integral validado.

JSON inválido ou versão desconhecida: preservar bruto, bloquear mutações, oferecer baixar dados e reiniciar com confirmação. Não sobrescrever por array vazio. Atualizar a página recupera somente a última versão persistida; informar isso quando a sessão estiver apenas em memória.

Evento storage com revisão externa diferente bloqueia edição até exportar/recarregar. Não mesclar automaticamente. Isso detecta mudanças, sem garantir exclusão mútua; o MVP é para uma aba operacional.

Exportar Blob local com schemaVersion=1, exportedAt, inventário e exportType: prumo-inventory-report ou prumo-inventory-draft. Liberar object URL. Importação está fora do MVP. O JSON é alterável e não é assinado.

## Rotas e navegação

Inventories: /inventarios; NewInventory: /inventarios/novo; InventoryCount: /inventarios/:id/contagem; InventoryReview: /inventarios/:id/revisao; InventoryReport: /inventarios/:id/relatorio; NotFound para os demais caminhos. / redireciona para a lista.

Revisão com pendência retorna à contagem com aviso. Relatório de aberto retorna à etapa atual. Contagem de encerrado abre relatório. ID ausente mostra erro específico. Actions também conferem estado. Query q e filter=all|pending|divergent podem preservar busca; normalizar inválidos. Não colocar nomes/justificativas na URL. Foco no h1 após mudar rota; filtros mantêm foco no controle.

/design-system é catálogo apenas de desenvolvimento, sem dados do usuário e sem obrigação de Storybook.

## Convenções

Componentes PascalCase; funções/variáveis camelCase; constantes de configuração UPPER_SNAKE_CASE; stores useInventoryStore; futuros composables useX. CSS kebab-case e scoped no componente; tokens --prumo-. Modelo e contratos em inglês, interface em português, sem variar o nome de um mesmo campo.

HTML semântico, um main, headings coerentes, button para ação e link para rota. Label permanente, erro associado e foco visível. CSS organizado em tokens, reset pequeno, base, layout, componentes e impressão. Evitar especificidade excessiva, !important e valores fora da escala sem motivo.

JavaScript ESM com parse explícito, funções puras e early return. Não usar parseInt para aceitar 2abc. computed deriva listas e delta; watch é para efeitos necessários, não substitui cálculo nem deve persistir todo rascunho a cada tecla. Reutilizar responsabilidades reais sem aplicar DRY/SOLID mecanicamente.

## ADRs propostos

| ADR | Alternativas e contexto                            | Decisão / consequência                                                 |
| --- | -------------------------------------------------- | ---------------------------------------------------------------------- |
| 001 | Vue SPA, Nuxt ou HTML puro para operação local     | Vue SPA + Vite + JS; sem SSR desnecessário                             |
| 002 | Composable compartilhado ou Pinia para cinco rotas | Pinia centraliza ações; ferramenta é aprendizagem explícita            |
| 003 | LocalStorage ou IndexedDB para até 10 x 200 itens  | LocalStorage com limites e adapter; quota/escrita síncrona são limites |
| 004 | Encerrar em memória ou exigir persistência         | Exigir gravação; quantidade provisória fica identificada               |
| 005 | Framework visual ou CSS próprio                    | Custom Properties; mais trabalho manual, consistência verificável      |
| 006 | Regra em template ou domínio testável              | Funções puras e actions; responsabilidade e testes claros              |

Cada ADR registra contexto, alternativas, decisão, motivo, consequências, trade-offs, data e status. Não são decisões de uma aplicação já entregue.

## Segurança, performance e deploy

Interpolação Vue para entradas; sem v-html, segredos ou dados sensíveis. Validar números e JSON. Links externos com nova aba usam rel apropriado. CSP estática pode ser adotada quando compatível, sem enfraquecer proteções.

Rotas com import dinâmico quando útil; nenhuma biblioteca extensa de gráficos/ícones. Fixture é módulo local. Medir budgets RNF-004/005 no build. Lighthouse é laboratório; não alegar métricas reais de usuários.

Netlify estático: npm run build, saída dist, fallback SPA para index.html; UI trata 404. Sem serverless. Publicar após critérios do documento 07.

## Referências oficiais

https://vuejs.org/guide/reusability/composables.html
https://pinia.vuejs.org/core-concepts/state
https://pinia.vuejs.org/core-concepts/actions
https://router.vuejs.org/guide/
https://vite.dev/guide/
https://nodejs.org/en/about/previous-releases
https://vitest.dev/guide/
