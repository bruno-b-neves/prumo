# Prumo - Git & GitHub Workflow

Versão 1.0.0 | Produto PRU | Bruno Neves | 10/12/2026

## Convenção e autorização

GitHub Flow adaptado a projeto individual: main representa estado aceito, uma branch por tarefa e PR revisável antes do merge. Este é o acordo do Prumo, não regra universal. Não reescrever histórico do Pauta Aberta para adequá-lo. Nenhum repositório, commit, Issue, PR ou deploy foi criado nesta entrega de documentação.

Nome planejado: prumo-frontend, sujeito à disponibilidade. Descrição: Conferência demonstrativa de inventário com Vue 3 e JavaScript; recontagem, divergências e persistência local, sem backend. Topics: vue, javascript, frontend, vite, pinia, design-system, accessibility e localstorage. Não anunciar como ERP ou segurança real de estoque.

Na inspeção do Pauta Aberta em 10/12, PR #10 exibia 43 commits, nenhuma descrição e zero checks. Mensagens como Fix dificultam rastrear intenção. A melhoria deve orientar as próximas unidades, sem rebase/force push do histórico existente.

![Diagrama: git](../assets/git.svg)

## Configuração inicial

Conferir pasta, identidade Git, origin e main. Usar nome/e-mail preferidos por Bruno sem expor credenciais. Criar gitignore, README, EditorConfig e lockfile. Ignorar node_modules, dist, relatórios temporários e segredos; versionar fixtures fictícias, documentação e configurações necessárias.

Licença proposta para código autoral: MIT, a definir no setup conforme preferência de Bruno. Não aplicar essa licença a materiais de terceiros; manter créditos e licenças. Configurar proteção/checks quando disponíveis e autorizados, sem mudar permissões automaticamente por causa deste manual.

## Rotina de início

Na pasta do futuro repositório, ler os resultados antes de prosseguir. Alterações pendentes exigem entender origem e tarefa; não fazer stash, restore ou commit genérico automaticamente.

```text
git status --short --branch
git branch --show-current
git remote -v
git fetch origin
git log --oneline --left-right main...origin/main
```

fetch baixa objetos e atualiza referências remotas, sem integrar automaticamente à branch atual. Se a árvore estiver limpa e main puder avançar sem divergência:

```text
git switch main
git pull --ff-only origin main
git switch -c feat/counting-flow
```

--ff-only interrompe quando não há avanço simples; analisar antes de continuar. O exemplo da branch corresponde a PRU-007. Usar a branch da tarefa atual, não executar todos os exemplos de uma vez.

## Branches e Conventional Commits

Branches e mensagens candidatas estão nas fichas PRU-001..011. Criar apenas a atual. Cada commit deve representar uma unidade lógica; dividir PR quando deixar de ser compreensível, sem criar uma branch para cada linha.

Padrão tipo(escopo): descrição curta em inglês, com explicação em português na mentoria. Tipos: feat, fix, docs, style, refactor, perf, test, build, ci, chore e revert. Escopos: tokens, inventory, count, review, report, storage, a11y, setup e ci. Título preferencialmente próximo de 50 caracteres, sem sacrificar clareza nem tratar como limite universal.

| Alteração real                        | Mensagem candidata                               | Motivo                                    |
| ------------------------------------- | ------------------------------------------------ | ----------------------------------------- |
| Confirmar quantidade                  | feat(count): record confirmed item quantities    | Novo comportamento                        |
| Corrigir vazio convertido em zero     | fix(count): preserve uncounted quantities        | Correção de regra                         |
| Extrair validação sem mudar resultado | refactor(inventory): isolate quantity validation | Reorganização                             |
| Formatar código somente               | style(inventory): format count rules             | Não significa qualquer mudança visual CSS |
| Documentar limites locais             | docs(storage): explain local recovery limits     | Documentação                              |
| Cobrir diferença persistente          | test(review): cover unresolved discrepancies     | Cenário de teste                          |

Corpo, quando necessário, explica o que mudou e por quê, separado do título por linha vazia. Não inventar testes, resultados ou impacto. Evitar update, final e Fix sem contexto. Mensagem final depende do diff real, não da tarefa planejada.

## Conclusão, staging e envio

Revisar arquivos e executar as verificações pertinentes. PRU-002 deve fornecer scripts que não alterem arquivos:

```text
npm run lint:check
npm run format:check
npm run test:unit -- --run
npm run build
git status --short
git diff
```

Executar E2E quando houver impacto no fluxo ou no aceite final. Adicionar somente arquivos relacionados. Exemplo condicional, se estes forem os arquivos alterados:

```text
git add src/features/inventory/domain/quantities.js
git add tests/unit/quantities.spec.js
git diff --staged
git commit
```

git commit abre o editor e permite corpo com quebras reais. Para descrição multilinha via gh, preferir arquivo e --body-file. Conferir staging e mensagem antes de salvar. Branch nova usa push com upstream; branch já acompanhada usa upstream conferido. Não usar force push como rotina.

## Modelo de Issue e Pull Request

Issue contém ID, título, contexto, problema, objetivo, User Story, escopo, RF/RN, componentes, dependências, prioridade, esforço, aceite, cenários, checklist, labels, milestone e branch. Não marcar o planejado como concluído.

Exemplo PRU-007: Como operador, quero confirmar quantidades para acompanhar pendências. Dado esperado 10, quando salvo 0, então o item está contado e tem falta de 10; não é pendente. Dependência PRU-006; 6 h; labels feature/accessibility; milestone MVP; branch feat/counting-flow.

PR tem título pelo comportamento final, problema, resultado, decisões relevantes, Issue, validação real, imagens da implementação quando a UI muda, limitações e checklist. Distinguir autoavaliação, revisão por IA e revisão humana; não inventar aprovações.

```text
## Problema
Qual ação falhava ou qual capacidade estava ausente.

## Resultado
O que passa a acontecer, decisões e limites relevantes.

## Validação
Comandos, cenários, ambiente e resultado obtido.

## Referências
Issue, commit e capturas reais, quando existentes.
```

Revisão verifica os arquivos efetivamente modificados e os critérios. Achados têm severidade, arquivo/linha quando possível, problema, motivo, impacto, correção e conceito. Bloqueadores impedem avanço. Se uma orientação do mentor causou o erro, reconhecer sua origem.

## Merge, conflitos e operações avançadas

Padrão proposto: squash and merge, com título convencional revisado. Merge commit preserva ramificações; rebase and merge reaplica commits. Exceção exige motivo. Um PR pequeno facilita revisão e reversão.

| Comando                      | Uso / consequência                                                                              |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| git diff / git diff --staged | Comparar trabalho com índice / índice com HEAD                                                  |
| git log --oneline --graph    | Entender sequência e ramificações sem alteração                                                 |
| git merge                    | Integrar histórico; inspecionar e testar conflitos                                              |
| git rebase                   | Reaplicar commits e mudar identidades; explicar e obter autorização quando reescrever histórico |
| git stash                    | Guardar trabalho temporário identificado e planejar retorno                                     |
| git restore                  | Pode descartar trabalho; confirmar antes da perda                                               |
| git revert                   | Criar commit inverso; revisar o impacto antes                                                   |
| git cherry-pick              | Aplicar commit específico por necessidade, com risco de conflito/duplicação                     |
| git tag                      | Marcar versão aceita; não mover tag publicada para ocultar mudanças                             |

Não recomendar reset --hard, clean ou force push automaticamente. Em conflito, compreender os lados e resolver pelo comportamento. Após merge: conferir estado local, fetch, switch main e pull --ff-only; excluir branch quando concluída e sem trabalho a preservar.

## Quadro, CI, releases e publicação

Kanban: Backlog, Ready, In Progress, Code Review, Testing, Done; uma tarefa principal por vez. Labels/milestones no roadmap. CI verifica npm ci, lint sem fix, formatação, unitários, build e E2E pertinente na mesma linha Node 24 LTS. Ausência de checks não significa aprovação.

SemVer: patch corrige, minor acrescenta de forma compatível, major quebra contrato. Em 0.x, documentar incompatibilidades. CHANGELOG registra Adicionado, Corrigido, Alterado e Limitações. Tag/release apontam para commit aceito com testes reais e imagens reais. Documentação 1.0.0 não declara aplicação 1.0.0.

README deve explicar produto, problema, solução, funcionalidades, stack, arquitetura, DS, instalação, comandos verificados, decisões, desafios, limites e licença. Texto de LinkedIn é preparado após conclusão como projeto autoral; sem cliente, equipe ou métrica inventada. Publicação não é consequência automática deste planejamento.

## Referências

https://git-scm.com/docs/git-fetch
https://git-scm.com/docs
https://docs.github.com/en/get-started/using-github/github-flow
https://www.conventionalcommits.org/en/v1.0.0/
https://semver.org/
