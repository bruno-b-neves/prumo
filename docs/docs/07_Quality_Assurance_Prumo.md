# Prumo - Quality Assurance

Versão 1.0.0 | Produto PRU | Bruno Neves | 10/12/2026

## Estratégia e status

Os 24 cenários são um plano. Status inicial: Não executado. Resultado obtido fica vazio até uma execução real. Não existe aplicação implementada nem suíte aprovada ou métrica de performance do Prumo. Verificar documentos, tokens e contrastes é distinto de testar a aplicação.

Unidade: parse, delta, transições e revisão. Componentes: labels, erros, eventos e foco. Integração: actions e adapter com falha de storage. E2E: jornada principal e variações críticas. Evitar testes que espelham internals ou verificam cada classe CSS. Comportamento de negócio e recuperação têm prioridade.

![Diagrama: qualidade](../assets/qualidade.svg)

## Matriz de cenários

Pré-condição comum: ambiente isolado com dados fictícios e commit identificado. Cada linha especifica entradas/ações. Não alterar dados reais do navegador pessoal para simular corrupção.

| ID    | Requisito       | Método               | Entrada / ação                                                  | Resultado esperado                                          |
| ----- | --------------- | -------------------- | --------------------------------------------------------------- | ----------------------------------------------------------- |
| T-001 | RN-002          | Unidade              | Vazio, 0, 10, -1, 1.2, 2abc, NaN                                | Só inteiro na faixa; vazio permanece null                   |
| T-002 | RN-001          | Unidade              | Criar com SKU duplicado ou expected negativo                    | Rejeitar conjunto inteiro, sem gravação parcial             |
| T-003 | RF-002 / RN-003 | Componente           | Nome com 2, 3, 60 e 61 caracteres após trim                     | Somente 3..60; erro associado ao campo                      |
| T-004 | RF-003 / RN-002 | Integração           | Salvar 0 para esperado 0                                        | Item contado e progresso incrementado                       |
| T-005 | RF-004          | Componente           | Buscar SKU/nome com caixa diferente; zero resultados            | Recorte correto e progresso geral preservado                |
| T-006 | RF-005 / RN-004 | Unidade / E2E        | Avançar ou abrir revisão por URL com um null                    | Retornar à contagem com aviso, sem perda de dados           |
| T-007 | RN-005          | Unidade              | Esperado 10, inicial 8, recontagem 9                            | Final 9 e falta de 1; sem compensar outros SKUs             |
| T-008 | RN-006          | Unidade / componente | Esperado 10, inicial 8, recontagem 10                           | Revisão válida sem justificativa obrigatória                |
| T-009 | RN-006          | Unidade / componente | Final divergente; motivo com 9/10/240/241 caracteres            | Aceitar só 10..240 após trim                                |
| T-010 | RN-007          | Integração           | Revisar e alterar a contagem inicial de um item                 | Limpar recontagem e motivo só desse item                    |
| T-011 | RN-008          | Integração / E2E     | Confirmar encerramento válido                                   | Persistir closedAt; edição rejeitada na action e URL        |
| T-012 | RN-011          | Integração           | Adapter setItem lança ou quota excedida                         | Count em memória com aviso; create/close/remove sem sucesso |
| T-013 | RF-009          | Integração / E2E     | Recarregar JSON válido, truncado e versão desconhecida          | Válido restaura; inválido preservado e bloqueado            |
| T-014 | RN-012          | Integração           | Evento storage de revisão diferente                             | Bloquear edição; exportar/recarregar sem merge automático   |
| T-015 | RF-008          | Integração / manual  | Exportar encerrado e rascunho de contingência                   | Tipo/schema corretos; download local sem rede externa       |
| T-016 | RF-010          | Componente / E2E     | Nome errado, cancelar, nome certo ao remover                    | Só remover encerrado confirmado e persistido                |
| T-017 | RNF-002         | Manual               | Tab, Shift+Tab, Enter, Espaço, Esc em diálogo                   | Ordem lógica, foco visível, limitado e devolvido            |
| T-018 | RNF-002         | Manual               | VoiceOver/Safari ou NVDA/Firefox no fluxo                       | Labels, erros, status e tabela compreensíveis               |
| T-019 | RNF-001/002     | Manual / E2E         | 320/390/768/1024/1440 px e zoom 200/400%                        | Mesmas ações e informações, sem perda de foco/conteúdo      |
| T-020 | RNF-003         | Manual               | Network do build durante o fluxo                                | Zero requisições de aplicação para domínios externos        |
| T-021 | RNF-004/005     | Medição              | 200 itens, cinco medições e build gzip                          | Mediana até 100 ms; JS até 180 KiB, CSS até 30 KiB          |
| T-022 | RF-008          | Manual               | Prévia com justificativa de 240 caracteres                      | Conteúdo final legível, sem controles ou recorte filtrado   |
| T-023 | RN-010          | Unidade / componente | 10 inventários; fixture com 200 e 201 itens                     | Orientar no limite; bloquear excedente sem apagar histórico |
| T-024 | RF-001..010     | E2E                  | Criar 12 itens, contar, revisar, justificar, fechar, recarregar | Relatório persistido, imutável e coerente                   |

## Registro de execução

Cada resultado inclui ID, data, commit, versões e ambiente, pré-condições, dados, ações, esperado, obtido, status e evidência. Estados: Não executado, Aprovado, Falhou ou Bloqueado. Falha de ferramenta não é aprovação. Distinguir inspeção de código, teste e avaliação visual.

| ID    | Commit / ambiente       | Resultado obtido | Status        | Evidência               |
| ----- | ----------------------- | ---------------- | ------------- | ----------------------- |
| T-024 | Preencher após execução | Não executado    | Não executado | Preencher após execução |

Após correção, repetir o cenário e os afetados; evitar repetir toda bateria quando já não há preocupação pendente. Percentual arbitrário de cobertura não substitui casos críticos.

## Acessibilidade e revisão visual

Referência WCAG 2.2 AA. Conferir contraste, informação sem dependência só de cor, reflow, teclado, foco visível e não encoberto, labels, erros, nomes/estados e mensagens de status. Alvos de 44 px são decisão do Prumo; o critério 2.5.8 tem mínimo e exceções próprios. Não tratar 44 px como exigência universal AA.

Verificar skip link, main/headings, label e erro associados, foco ao navegar e retorno após diálogo, readonly e banner de falha persistente. Executar reader em um ambiente disponível e registrá-lo. ARIA no código não comprova esse teste. Axe/Lighthouse ajudam, sem substituir teclado e reader.

Comparar UI real com pranchas nas larguras indicadas e intermediárias. Testar nome longo, 99999, justificativa longa, vazio, múltiplos erros e primeiro/último item. No mobile, manter ações, valores, rótulos e motivos sem truncamento. Verificar contrastes após aplicar estados e overlays.

## Performance, SEO e segurança

Budgets: pesquisa com 200 itens em até 100 ms de mediana de cinco execuções no ambiente identificado; JS inicial até 180 KiB gzip e CSS até 30 KiB gzip. Medir no build e justificar desvios antes de publicar. São metas de laboratório, não INP ou Core Web Vitals reais sem dados de usuários. Não virtualizar antes de medir.

SEO proporcional: title/description para apresentação; noindex nas rotas operacionais e relatórios locais; sem sitemap de inventários nem dados estruturados inventados. Robots não controla acesso. OG pode apresentar um projeto autoral, sem cliente ou métrica fictícia.

Segurança: texto escapado, sem v-html para entrada, validação de números/JSON na fronteira, dependências revistas, nenhum segredo. Sem importação no MVP. Exportação é alterável e sem assinatura. Validação frontend não deve ser anunciada como segurança de servidor.

## Critérios de publicação e regressão

RF/RNs aceitos; nenhum bloqueador; cenários críticos aprovados; lint sem fix, formatação, unitários, build e E2E pertinentes. Verificar refresh em rotas profundas, 404, HTTPS, download, impressão, aviso de demonstração, ausência de rede externa e noindex proporcional. Hospedagem usa somente estáticos.

Evidências: commit, versões, comandos/resultados, matriz, screenshots reais desktop/mobile e budgets medidos. Após deploy, repetir jornada demo em contexto limpo, abrir relatório diretamente e exportar. Não publicar no LinkedIn nem editar perfil como parte de teste.

Regressão direcionada: quantidades -> T-001/004/007..010; persistência -> T-011..016/024; foco/DS -> T-017..019/022; rotas -> T-006/011/024. Não avançar com o cenário crítico da tarefa falhando.

## Referências

https://www.w3.org/TR/WCAG22/
https://vitest.dev/guide/
https://test-utils.vuejs.org/guide/
https://playwright.dev/docs/intro
https://developer.chrome.com/docs/lighthouse/overview
