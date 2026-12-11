# PRU-001 - Entender as regras do Prumo

Status: pronta para estudo. Estimativa: 2 horas. O código da aplicação começa depois da conclusão do Pauta Aberta. Esta tarefa não exige criar repositório nem instalar dependências.

## Contexto e objetivo

Prumo é uma conferência fictícia de inventário, executada inteiramente no navegador. Seu primeiro desafio é demonstrar que compreendeu as regras antes de escrever componentes.

Leia primeiro o documento 01, especialmente RN-002, RN-005, RN-006 e RN-008. Depois escreva três situações próprias:

1. Um item cuja contagem inicial é igual à quantidade esperada.
2. Um item com diferença inicial que desaparece na recontagem.
3. Um item com diferença que continua após a recontagem e precisa de justificativa.

Para cada situação, informe esperado, contagem inicial, recontagem quando necessária, valor final, delta, mensagem ao usuário e se o inventário poderia ser encerrado considerando esse item. Não compense a falta de um SKU com a sobra de outro.

Responda também:

- Por que 0 é diferente de null neste produto?
- O que acontece com recontagem e justificativa quando a contagem inicial muda?
- O que deve acontecer se o navegador falhar ao gravar o encerramento?

## O que entregar

Um texto na conversa ou, se já houver o contexto de repositório do Prumo, docs/entendimento.md. Não entregar código completo. Antes de comandos Git em um futuro repositório, verificar status e branch e seguir o documento 06.

Branch futura: docs/product-understanding. Mensagem candidata, somente após alterações reais revisadas: docs(scope): clarify inventory rules. Não foi criado commit nesta entrega.

## Critérios de aceite

Os três exemplos respeitam as regras, distinguem vazio/zero e mantêm a contagem inicial. Diferença persistente tem justificativa adequada. Falha de gravação não produz encerramento bem-sucedido. O texto deixa claro que não há atualização de estoque real.

A revisão avaliará seu raciocínio e os exemplos; não há testes da aplicação nesta tarefa. Se houver dúvida, a orientação começará com conceitos e pistas. Depois do aceite, a próxima tarefa será PRU-002: preparar o ambiente de desenvolvimento.
