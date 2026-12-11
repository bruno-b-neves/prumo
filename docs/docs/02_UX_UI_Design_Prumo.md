# Prumo - UX/UI Design

Versão 1.0.0 | Produto PRU | Bruno Neves | 10/12/2026

## Princípios e pesquisa de referência

A experiência prioriza clareza de estado, recuperação e revisão antes do encerramento. Material 3 orienta estados e organização de foundations; Atlassian orienta tokens e composição consistente; Fluent 2 orienta significado de cores e contraste. O Prumo usa identidade própria, sem copiar suas telas ou bibliotecas. A pesquisa foi documental, sem entrevistas ou teste com participantes.

Uma contagem não confirmada precisa parecer diferente de zero. A quantidade esperada é identificada como snapshot fictício, a contagem inicial permanece disponível na revisão e diferenças são expressas com sinal e rótulo. Mensagens descrevem o que fazer em seguida.

## Jornada e arquitetura da informação

| Momento / necessidade     | Tela / ação                      | Resposta e prevenção de erro                                            |
| ------------------------- | -------------------------------- | ----------------------------------------------------------------------- |
| Começar uma conferência   | Lista -> Novo inventário         | Limite de registros visível; catálogo fictício identificado             |
| Dar contexto              | Nome e conjunto local            | Nome válido preservado em erro; criar snapshot integral                 |
| Contar sem esquecer itens | Contagem com pesquisa e filtros  | Pendente separado de zero; salvar explícito e progresso geral           |
| Resolver diferenças       | Revisão por item                 | Recontagem obrigatória; justificativa apenas quando permanece diferença |
| Finalizar com segurança   | Confirmação de encerramento      | Resumo de faltas/sobras, imutabilidade e gravação antes do sucesso      |
| Guardar resultado         | Relatório -> Exportar / Imprimir | Arquivo local; impressão omite controles; permanência local explicada   |

Sitemap: raiz redireciona para /inventarios; /inventarios/novo; /inventarios/:id/contagem; /inventarios/:id/revisao; /inventarios/:id/relatorio; rota não encontrada. A navegação principal tem marca Prumo (lista), link Inventários e identificação Demonstração. Não há sidebar, conta ou menu de usuário.

![Diagrama: fluxo](../assets/fluxo.svg)

As pranchas de contagem e relatório mostram um recorte do catálogo fictício; a implementação deve manter os 12 itens acessíveis por rolagem. São referências estáticas, não um protótipo navegável.

## Tela 01 - Inventários

Rota: /inventarios. Objetivo: escolher uma sessão ou iniciar outra. Público: operador retornando ou primeiro acesso. Conteúdo: h1 Inventários, explicação curta, CTA Novo inventário e cartões com nome, estado, data e progresso. Ação primária abre criação; secundária retoma sessão. Em encerrados, ação Ver relatório. Remover é ação textual no relatório, não no cartão.

Estados: hidratando, vazio, com registros, erro de armazenamento, dados corrompidos e limite atingido. Não mostrar vazio enquanto hidrata. Nome de cartão tem link sem tornar o cartão inteiro um botão; progresso tem texto N de 12 itens. Ordenar updatedAt decrescente e desempatar por id. No limite, Novo inventário continua acionável e explica a resolução; não some.

Aceite: Tab alcança marca, navegação, ação e links na ordem visual; ao voltar da sessão, foco retorna ao título da lista e nome atualizado está presente. Lista mobile usa uma coluna; a partir de 768 px, duas; a partir de 1200 px, três se cada cartão mantiver 280 px.

![lista / desktop - referência estática](../assets/lista_desktop.svg)
![lista / mobile - referência estática](../assets/lista_mobile.svg)

## Tela 02 - Novo inventário

Rota: /inventarios/novo. Objetivo: criar snapshot. Conteúdo: h1 Novo inventário, campo Nome da conferência, seletor não editável do conjunto Papelaria demonstrativa, resumo 12 produtos e aviso Dados fictícios. Ação primária Criar e começar; secundária Cancelar volta à lista. O formulário ocupa no máximo 640 px; em mobile ocupa a largura disponível.

Estados: intocado, editado, nome inválido, fixture inválida, limite e falha de gravação. Nome inválido: Use de 3 a 60 caracteres. Erro aparece após envio ou blur do campo previamente editado; não anuncia a cada tecla. Após envio inválido, foco no primeiro campo com erro. Em falha de criação persistente, manter formulário sem criar registro fantasma.

Navegar após editar nome usa confirmação de descarte por diálogo de saída; Cancelar mantém texto e foco. Não adicionar salvamento automático invisível de um inventário ainda não criado.

![novo / desktop - referência estática](../assets/novo_desktop.svg)
![novo / mobile - referência estática](../assets/novo_mobile.svg)

## Tela 03 - Contagem

Rota: /inventarios/:id/contagem. Conteúdo: breadcrumb Inventários, título do inventário, estado Em contagem, progresso geral, pesquisa, filtro de estado e lista de itens. Cada linha contém SKU, nome, esperado, campo Contado e ação Salvar contagem. No mobile as mesmas informações aparecem como cartões com rótulos; a ordem de leitura continua SKU/nome, esperado, quantidade e ação.

CTA Ir para revisão mostra a quantidade pendente no texto de apoio. Se acionado com pendências, informa o número e move foco ao primeiro item pendente, sem descartar filtros silenciosamente: oferecer Ver pendentes como ação explícita. Editar campo não altera contagem confirmada até salvar. Filtros não escondem o progresso total nem encerram o inventário. Edição inválida mantém rascunho e mostra Use um número inteiro de 0 a 99999.

Quantidade salva persistente: Contagem salva no navegador, em região status. Falha: Alteração mantida só nesta aba. Exporte o rascunho antes de sair. Nesse estado, oferecer exportação de rascunho com exportType prumo-inventory-draft, sem permitir encerramento. Retomar após refresh mostra apenas último estado persistido e o aviso de limitação é explicado antes da saída.

![contagem / desktop - referência estática](../assets/contagem_desktop.svg)
![contagem / mobile - referência estática](../assets/contagem_mobile.svg)

## Tela 04 - Revisão

Rota: /inventarios/:id/revisao. Conteúdo: resumo das linhas sem diferença e das linhas que exigem revisão; cada item mostra esperado, contagem inicial, recontagem e delta final. Se final divergente, campo Justificativa com contador. Ações: Voltar à contagem e Encerrar inventário. Cards de revisão mantêm todas as informações também no desktop para concentrar a atenção em uma diferença por bloco.

Tentar abrir revisão com pendências redireciona para contagem com mensagem Complete as contagens para revisar. Encerrar inválido lista problemas no topo com links aos campos e mantém todos os dados. Confirmar encerramento abre diálogo: Encerrar inventário? Depois de encerrar, as contagens não poderão ser alteradas. Ações Continuar revisando e Encerrar inventário. Foco inicial na ação de continuar; Esc cancela; foco retorna ao acionador.

![revisao / desktop - referência estática](../assets/revisao_desktop.svg)
![revisao / mobile - referência estática](../assets/revisao_mobile.svg)

## Tela 05 - Relatório

Rota: /inventarios/:id/relatorio. Conteúdo: nome, selo Encerrado, datas, aviso fictício, contagens consolidadas, itens sem diferença, itens com falta e itens com sobra. Cada linha preserva esperado, inicial, recontagem, final e justificativa aplicável. Ações primárias Exportar JSON e Imprimir; secundária Voltar aos inventários; Remover relatório em área separada no final.

Não exibir formulário de edição. Quantidade total contada pode aparecer como informação, mas nunca saldo líquido de SKUs para ocultar diferenças. Exportar não confirma que o arquivo foi guardado no disco: mensagem Download solicitado. Remoção oferece exportar antes, pede nome exato e informa que limpar navegador também remove dados. Imprimir usa a folha de estilo prevista no Design System.

![relatorio / desktop - referência estática](../assets/relatorio_desktop.svg)
![relatorio / mobile - referência estática](../assets/relatorio_mobile.svg)

## Wireframes de baixa e média fidelidade

As pranchas seguintes representam a hierarquia e a distribuição das telas críticas. As versões finais acima definem as cinco rotas; não se espera que Bruno invente estrutura para telas essenciais. Wireframe é representação estática, sem alegação de protótipo interativo.

![contagem / wire - referência estática](../assets/contagem_wire.svg)
![revisao / wire - referência estática](../assets/revisao_wire.svg)
![contagem / mid - referência estática](../assets/contagem_mid.svg)
![revisao / mid - referência estática](../assets/revisao_mid.svg)

## Estados e microtextos

| Estado                     | Texto / comportamento                                                              |
| -------------------------- | ---------------------------------------------------------------------------------- |
| Lista vazia                | Nenhum inventário criado. Comece com os dados demonstrativos. / Novo inventário    |
| Pesquisa vazia             | Nenhum item corresponde à busca. / Limpar filtros                                  |
| Item pendente              | Ainda não contado. O valor zero também deve ser confirmado.                        |
| Contagem inválida          | Use um número inteiro de 0 a 99999.                                                |
| Recontagem faltante        | Confirme a quantidade contando este item novamente.                                |
| Justificativa insuficiente | Explique a diferença usando de 10 a 240 caracteres.                                |
| Persistência falhou        | Alteração mantida só nesta aba. Exporte o rascunho antes de sair.                  |
| Outra aba alterou dados    | Os dados mudaram em outra aba. Exporte este rascunho ou recarregue para continuar. |
| JSON corrompido            | Não foi possível abrir os dados locais. Eles foram preservados para recuperação.   |
| ID inexistente             | Inventário não encontrado neste navegador. / Voltar aos inventários                |
| Finalização bem-sucedida   | Inventário encerrado. O relatório está disponível neste navegador.                 |

![erro / desktop - referência estática](../assets/erro_desktop.svg)
![vazio / mobile - referência estática](../assets/vazio_mobile.svg)
![dialogo / mobile - referência estática](../assets/dialogo_mobile.svg)

## Responsividade, foco e motion

Container máximo 1200 px. Padding lateral 16 px até 639 px, 24 px em 640..1023, 32 px a partir de 1024; mínimo suportado 320 px. Se conteúdo quebrar antes, adicionar ajuste local justificado, sem redefinir a escala inteira. Header usa duas linhas abaixo de 640; ações principais empilham abaixo de 480; campos ocupam 100%. Textos não são truncados em justificativas e nomes de produtos.

Após navegação por rota, foco programático no h1 com tabindex=-1; atualização de pesquisa mantém foco no campo. Diálogo retém foco, fecha com Esc e devolve ao acionador. Ação indisponível por regra tem explicação próxima e continua compreensível por teclado. Não depender apenas de tooltip. Transições de cor 120 ms; não animar reordenação de itens; prefers-reduced-motion reduz transições a zero. Erros persistem até corrigir ou cancelar.

## Referências e validação

https://m3.material.io/foundations/
https://atlassian.design/design-system
https://fluent2.microsoft.design/color
https://www.w3.org/TR/WCAG22/
Critérios de validação completos no documento 07. As pranchas usam conteúdo fictício e os valores da documentação; testes de usabilidade com pessoas não foram executados.
