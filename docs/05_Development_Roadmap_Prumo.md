# Prumo - Development Roadmap

Versão 1.0.0 | Produto PRU | Bruno Neves | 10/12/2026

## Capacidade e sequência

São 54 horas de trabalho e 10 horas de reserva para aprendizagem, revisão e correção: 64 horas, equivalentes a 16 semanas relativas de 4 horas. O relógio começa depois da conclusão do Pauta Aberta e do início efetivo do Prumo. Não há data final prometida. Duas sessões de 2 h por semana são uma organização possível, sem criar eventos de calendário.

Semanas 1..3: planejamento, ambiente e foundations; 4..6: domínio/persistência; 7..10: criação/contagem; 11..13: revisão/relatório; 14..16: qualidade, documentação e reserva. É distribuição aproximada das mesmas 64 h, não esforço adicional. Bloqueios deslocam os marcos.

Domínio precede store, persistência precede criação, contagem precede revisão e relatório precede publicação. Uma tarefa principal por vez. Componentes entram por necessidade, sem construir uma biblioteca genérica inteira antecipadamente.

![Diagrama: roadmap](../assets/roadmap.svg)

## Épicos e histórias

| Épico             | User Story                                                                                    | Aceite central                             |
| ----------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------ |
| EP-01 Base        | Como desenvolvedor, quero compreender regras e ferramentas para implementar com autonomia     | PRU-001..003 aceitos                       |
| EP-02 Conferência | Como operador, quero confirmar quantidades para retomar sem confundir zero e pendência        | RF-001..004 com erros de gravação tratados |
| EP-03 Revisão     | Como operador, quero recontar e justificar diferenças para encerrar um registro compreensível | RF-005..008 e invariantes                  |
| EP-04 Entrega     | Como operador, quero recuperar e exportar dados para compreender os limites locais            | RF-009/010, QA e documentação              |

Quadro: Backlog, Ready, In Progress, Code Review, Testing e Done; limite de uma tarefa principal em andamento. Feature agrupa comportamento; task é unidade trabalhável; subtask pode ser um caso de validação; bug é desvio reproduzível. Labels: feature, bug, documentation, accessibility, performance, refactor, test e design-system. Milestones: MVP e Publicação. Nenhum quadro ou item foi criado no GitHub nesta entrega.

## Backlog e estimativas

| Tarefa  | Entrega                             | Horas | Dependência        |
| ------- | ----------------------------------- | ----- | ------------------ |
| PRU-001 | Interpretar as invariantes          | 2     | briefing e seleção |
| PRU-002 | Preparar ambiente reproduzível      | 4     | PRU-001            |
| PRU-003 | Materializar foundations            | 5     | PRU-002            |
| PRU-004 | Modelar domínio e fixture           | 5     | PRU-003            |
| PRU-005 | Persistir e recuperar               | 6     | PRU-004            |
| PRU-006 | Criar e retomar inventário          | 4     | PRU-005            |
| PRU-007 | Construir a contagem                | 6     | PRU-006            |
| PRU-008 | Resolver divergências               | 6     | PRU-007            |
| PRU-009 | Encerrar e exportar                 | 5     | PRU-008            |
| PRU-010 | Validar a jornada e qualidade       | 7     | PRU-009            |
| PRU-011 | Preparar publicação                 | 4     | PRU-010            |
| Reserva | Aprendizagem e correções observadas | 10    | Conforme revisão   |

## PRU-001 - Interpretar as invariantes

Contexto e problema: Um saldo diferente pode ser encerrado sem confirmação se a regra não estiver compreendida. Desafio: Traduzir regras em exemplos e explicar suas consequências.

O que e onde criar: docs/entendimento.md ou texto na conversa; nenhuma aplicação nesta tarefa. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Escrever três casos: sem diferença, diferença resolvida e diferença persistente. Mostrar esperado, inicial, recontagem, final, delta e possibilidade de encerrar. Explicar zero/null e falha ao salvar o encerramento.

Regras, Design System e referências: RN-002/005/006/008; documento 01; sem UI ou tokens. Critérios de aceite: Números coerentes, diferença persistente justificada e falha de gravação sem falso sucesso.

Testes e conhecimentos: Revisão dos três exemplos; não há teste de aplicação. Dependência: briefing e seleção. Estimativa: 2 h. Branch: docs/product-understanding. Mensagem candidata após revisar as alterações reais: docs(scope): clarify inventory rules.

## PRU-002 - Preparar ambiente reproduzível

Contexto e problema: Abrir um servidor local não demonstra que outra pessoa consegue verificar o projeto. Desafio: Separar análise, formatação, testes e build.

O que e onde criar: package.json, lockfile, configs, arquivo da versão Node, src/main.js, App.vue e README. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Configurar Vue 3 + JS, Vite, Router, Pinia, ESLint e Prettier. Scripts dev, preview, build, lint:check, format:check, test:unit e test:e2e; correção automática em comandos separados.

Regras, Design System e referências: RNF-003/007/008; arquitetura; guias oficiais Vite/Vitest. Critérios de aceite: npm ci em checkout limpo e verificações pertinentes funcionando; sem dependências experimentais.

Testes e conhecimentos: Lint, formatação, um teste pertinente de tooling e build, com comandos/resultados registrados. Dependência: PRU-001. Estimativa: 4 h. Branch: chore/project-setup. Mensagem candidata após revisar as alterações reais: chore(setup): configure frontend tools.

## PRU-003 - Materializar foundations

Contexto e problema: Cada tela não deve inventar cores e medidas. Desafio: Resolver referências de tokens e implementar foco/estados.

O que e onde criar: src/styles/tokens.css, base.css, layout.css e catálogo de desenvolvimento. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Implementar tokens e primeiro BaseButton/BaseField. Demais componentes entram na tarefa que os exige.

Regras, Design System e referências: Documento 03, C-01/02/15; RNF-001/002. Critérios de aceite: Referências resolvidas, fontes/tamanhos/contrastes mantidos e catálogo sem dados do usuário.

Testes e conhecimentos: Comparação visual em 320 e 1440 px; teclado nos controles base. Dependência: PRU-002. Estimativa: 5 h. Branch: feat/design-tokens. Mensagem candidata após revisar as alterações reais: feat(tokens): add Prumo design foundations.

## PRU-004 - Modelar domínio e fixture

Contexto e problema: Coerções de entrada podem transformar vazio em zero ou aceitar uma quantidade inválida. Desafio: Funções puras, invariantes e limites testáveis.

O que e onde criar: domain/quantities.js, inventoryRules.js, report.js, schema.js; data/demoCatalog.js; testes unitários. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Modelar parse, delta, estados, revisão e resumo com 12 SKUs fictícios únicos.

Regras, Design System e referências: RN-001..009; documento 01; sem UI. Critérios de aceite: Vazio e zero distintos; fração/negativo inválidos; delta e elegibilidade corretos.

Testes e conhecimentos: T-001/002/007/008/009/010; estudar funções puras, arrays e testes por comportamento. Dependência: PRU-003. Estimativa: 5 h. Branch: feat/inventory-rules. Mensagem candidata após revisar as alterações reais: feat(inventory): define counting invariants.

## PRU-005 - Persistir e recuperar

Contexto e problema: Memória e gravação local não são o mesmo resultado para o usuário. Desafio: Hidratação, schema e recuperação sem sobrescrita silenciosa.

O que e onde criar: src/services/inventoryRepository.js, store inventory.js e testes de integração. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Implementar adapter, actions, revision e status de persistência; guardar corrupção e bloquear edição após mudança externa.

Regras, Design System e referências: RF-009 e RN-010..012; arquitetura; InlineAlert C-07. Critérios de aceite: Recarga restaura dados; quota mantém memória com aviso; fechar falha honestamente; corrupção preservada.

Testes e conhecimentos: T-012/013/014/023 por adapter isolado; não alterar storage pessoal. Dependência: PRU-004. Estimativa: 6 h. Branch: feat/local-persistence. Mensagem candidata após revisar as alterações reais: feat(storage): persist inventory state safely.

## PRU-006 - Criar e retomar inventário

Contexto e problema: Uma criação parcial ou registro fantasma dificulta retomar uma conferência. Desafio: Formulário acessível e criação atômica.

O que e onde criar: InventoryListView, NewInventoryView, InventoryCard e estados vazios. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Nome válido, fixture integral, estados de vazio/limite e retomada por etapa; manter o formulário quando houver erro.

Regras, Design System e referências: RF-001/002; RN-001/003/010; telas 01/02; C-01/02/07/08/12/15. Critérios de aceite: Criação válida e retomada por teclado; erro não cria parte dos itens.

Testes e conhecimentos: T-002/003/023 e verificação de labels/foco. Dependência: PRU-005. Estimativa: 4 h. Branch: feat/inventory-creation. Mensagem candidata após revisar as alterações reais: feat(inventory): create local count sessions.

## PRU-007 - Construir a contagem

Contexto e problema: O rascunho digitado não pode aparecer como contagem confirmada. Desafio: Contratos props/emits e estado local separado.

O que e onde criar: CountView, CountItem, QuantityInput, SearchField, FilterSelect e ProgressSummary. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Salvar explícito, pesquisa/filtro local, progresso geral e mesma informação em cards mobile.

Regras, Design System e referências: RF-003/004; RN-002/005/007/011; tela 03; fichas C-03..05/09/13. Critérios de aceite: Salvar 0 conta o item; erro explica a entrada; filtros preservam total; falha de gravação tem banner.

Testes e conhecimentos: T-001/004/005/012/019; estudar computed, eventos e rascunhos. Dependência: PRU-006. Estimativa: 6 h. Branch: feat/counting-flow. Mensagem candidata após revisar as alterações reais: feat(count): record accessible item counts.

## PRU-008 - Resolver divergências

Contexto e problema: Uma diferença precisa de recontagem e, se permanecer, justificativa. Desafio: Transições válidas e invalidação da revisão após correção.

O que e onde criar: ReviewView, ReviewItem e guards de etapa. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Bloquear revisão incompleta; preservar inicial; validar recontagem e justificativa; voltar à contagem sem apagar outros itens.

Regras, Design System e referências: RF-005/006; RN-004..007; tela 04 e C-10/11. Critérios de aceite: Diferença resolvida não exige justificativa; persistente exige 10..240 caracteres; alterar inicial limpa revisão só do item.

Testes e conhecimentos: T-006..010; validação de foco e resumo de erros. Dependência: PRU-007. Estimativa: 6 h. Branch: feat/discrepancy-review. Mensagem candidata após revisar as alterações reais: feat(review): resolve count discrepancies.

## PRU-009 - Encerrar e exportar

Contexto e problema: Finalização precisa preservar snapshot e distinguir faltas/sobras. Desafio: Gravação antes do sucesso e relatório readonly.

O que e onde criar: ReportView, ReportTable, exportação Blob, print.css e ConfirmDialog. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Confirmar, persistir, encerrar; exportar JSON/rascunho; imprimir; remover somente encerrado com nome confirmado.

Regras, Design System e referências: RF-007..010; RN-008..012; tela 05, C-11/14. Critérios de aceite: Falha de escrita não encerra; JSON com tipo/versão certos; impressão legível; edição rejeitada.

Testes e conhecimentos: T-011/012/015/016/022; estudar downloads locais e estilos de impressão. Dependência: PRU-008. Estimativa: 5 h. Branch: feat/inventory-report. Mensagem candidata após revisar as alterações reais: feat(report): close and export count reports.

## PRU-010 - Validar a jornada e qualidade

Contexto e problema: Componentes isolados não comprovam uma jornada completa. Desafio: Reunir evidência de negócio, recuperação, teclado e desempenho.

O que e onde criar: tests/e2e, matriz de resultados, evidências e correções pertinentes. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Executar T-024 e cenários aplicáveis; verificar reader, reflow, browsers, rede externa e budgets.

Regras, Design System e referências: Todos os RF/RN/RNF; documento 07 e telas finais. Critérios de aceite: Nenhum bloqueador nem cenário crítico falhando; resultados com ambiente e commit.

Testes e conhecimentos: Plano do documento 07; distinguir inspeção, teste e avaliação visual. Dependência: PRU-009. Estimativa: 7 h. Branch: test/inventory-journey. Mensagem candidata após revisar as alterações reais: test(inventory): verify the complete count journey.

## PRU-011 - Preparar publicação

Contexto e problema: Uma entrega precisa ser reproduzida e compreendida por outra pessoa. Desafio: Documentar decisões e limites sem prometer evidências inexistentes.

O que e onde criar: README, ADRs, CHANGELOG, CONTRIBUTING, CI e configuração estática. A responsabilidade de cada diretório está no documento 04. Resultado esperado: Preparar descrição/topics, screenshots reais, comandos, release e verificação pós-deploy. Texto de LinkedIn só após conclusão.

Regras, Design System e referências: RNF-008; documento 06/07; arquitetura de deploy. Critérios de aceite: Links reais e comandos reproduzidos; apresentação autoral sem cliente/equipe/métricas inventados.

Testes e conhecimentos: Checklist de publicação; publicar somente após os critérios e autorização aplicável. Dependência: PRU-010. Estimativa: 4 h. Branch: docs/project-release. Mensagem candidata após revisar as alterações reais: docs(project): document the inventory workflow.

## Ready, Done e método de orientação

Ready: contexto, problema, escopo, dependências, regras, contratos, design, aceite e testes acessíveis. Done: requisitos e DS atendidos, responsividade e acessibilidade pertinentes verificadas, checagens aprovadas, documentação/Git coerentes e revisão sem bloqueador. Aprovação é do contexto simulado, não de uma equipe humana inexistente.

Orientação progressiva: problema, conceitos, documentação, pistas, pseudocódigo e pequenos exemplos se necessários. Código completo somente por solicitação explícita. Na revisão, indicar severidade, arquivo/linha quando possível, motivo, impacto, correção e conceito. Diferenciar leitura, teste executado e avaliação visual. Reconhecer explicitamente erro causado por orientação anterior do mentor.

## Primeira tarefa e evolução

PRU-001 é uma revisão de entendimento, sem aplicação pronta e sem obrigar novo repositório agora. Apresentar três casos e explicar zero/null e persistência. Depois da revisão, entregar apenas a tarefa principal seguinte. Não avançar sobre bloqueadores.

Ao final do projeto, avaliar cada competência de 0 a 10 com evidências de decisões e autonomia. Conclusão não garante Pleno ou Sênior. Mosaico e Prisma permanecem propostas, sem início confirmado. Reestimar com trabalho observado.

## Referências

Documentos 01, 03, 04, 06 e 07 deste pacote.
https://docs.github.com/en/get-started/using-github/github-flow
https://vuejs.org/guide/
https://vitest.dev/guide/
