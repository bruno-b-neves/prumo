# Auditoria inicial frontend - Bruno Neves

Versão 1.0.0 | Diagnóstico para o Prumo | 10/12/2026

## Parecer e alcance

Seu posicionamento profissional continua coerente com frontend Vue, Nuxt e JavaScript. A experiência no CPV é relevante e não deve ser reduzida a material de curso. A melhor complementação pública é um fluxo autoral completo, com regras, recuperação, testes e documentação verificáveis. A amostra do Pauta Aberta já demonstra avanço em reatividade, componentes, URL e persistência.

O recorte público permite planejar desafios de Júnior avançado e Pleno inicial; não determina sozinho sua senioridade profissional. Autonomia, decisões no CPV e manutenção em produção não foram avaliadas diretamente. Código produzido com orientação também não comprova autonomia sem explicação do desenvolvedor.

Inspeção atual: perfil GitHub e lista de repositórios autenticada; README do perfil; página principal do Pauta Aberta; PR #10; package.json; src/components/SeloSituacao.vue e EventoAgendaCard.vue; src/composables/useEventosSalvos.js; src/views/AgendaView.vue; estrutura de src; homepage do portfólio e aparência desktop. A referência de main observada era o merge 3cea2cb. A interface indicava pushes posteriores em bruno-dev; esse head mais recente não recebeu uma revisão integral nesta auditoria.

Não executei build, lint, testes automatizados, leitor de tela nem bateria de responsividade das aplicações nessa coleta. Estrutura de pastas e dependências não comprovam funcionalidade. Nenhum arquivo de aplicação, perfil, repositório ou publicação foi modificado.

## Fontes e continuidade

LinkedIn: a sessão autenticada apontada por Bruno pertence ao pin Auditoria do LinkedIn e não apareceu entre as abas acessíveis desta conversa. O conteúdo foi contextualizado pelo relatório salvo, validado em 01/12/2026; não foi apresentado como nova inspeção autenticada de 10/12. A indexação pública encontrada continha projetos antigos que o relatório registra como removidos, portanto não substituiu o registro de implementação.

Relatório salvo: foco Vue/Nuxt/JS, consumo de APIs da equipe de backend, frontend no CPV desde julho/2022, Arbyte somente como formação, dois acessos gerais em Destaques e 18 competências após a revisão. Essa evidência é histórica. Não foi necessário pedir credenciais nem alterar a sessão do outro pin.

Registro de projetos de 01/12/2026 foi lido. Inclui 22 repositórios públicos daquela data, cursos, acervo acadêmico, CPV e propostas Mesa Livre, Casa Nativa, Fila Clara, Pauta Aberta, Território e Recorte. Na sessão GitHub atual foram exibidos 26 repositórios acessíveis, incluindo privados; o total não equivale a 26 produtos autorais. Conteúdo privado não foi usado como prova técnica. Pauta Aberta passou de planejado a implementação observada; não foi aprovado como concluído.

## Achados concretos e implicação

| Achado                                      | Evidência                                                           | Implicação / encaminhamento                                                                     |
| ------------------------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Estado derivado e cancelamento de consulta  | AgendaView usa computed, watch de query, contador e AbortController | Bom sinal de tratamento de concorrência; execução e cobertura ainda precisam de testes          |
| Componentes com responsabilidade delimitada | EventoAgendaCard recebe props; SeloSituacao deriva texto/cor        | Favorece reuso; contrastes e teclado devem ser avaliados na UI real                             |
| Persistência com fallback explícito         | useEventosSalvos expõe readonly, limite, aviso e desfazer           | Demonstra cuidado com estado; testar corrupção, quota, recarga e invariantes                    |
| README ainda inicial                        | Texto de template Vue/Vite no Pauta Aberta                          | Documentar problema, fluxo, decisões, comandos e limites antes de apresentar como produto final |
| PR pouco informativo                        | PR #10 sem descrição; 43 commits; zero checks exibidos              | Adotar escopo menor, corpo revisável e validações; zero checks não significa aprovação          |
| Histórico com mensagens genéricas           | Vários Fix/fix e Bruno dev como título do PR                        | Descrever comportamento e motivo nas próximas unidades; não reescrever histórico por rotina     |
| Vitrine coerente                            | Perfil e portfólio enfatizam Vue/JS e distinguem CPV de cursos      | Preservar foco; acrescentar produto autoral completo após aceite                                |

## Competências - nível demonstrado na amostra

Ausência de evidência é registrada como limite da avaliação, não como ausência de habilidade. Os níveis abaixo descrevem o recorte observado, sem substituir entrevista ou avaliação profissional.

| Competência / nível                                | Evidência positiva                                         | Limite ou lacuna                                                  | Desenvolvimento / projeto                                 |
| -------------------------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------- |
| HTML e semântica / intermediário                   | section, headings, labels, form, time e nav na Agenda/Card | Reader e semântica de todo o fluxo não executados                 | Formulários e relatório acessíveis do Prumo               |
| CSS e arquitetura / intermediário                  | Custom Properties, scoped, grid, minmax e media queries    | Valores avulsos e consistência global precisam de revisão         | Foundations e tokens do Prumo                             |
| JavaScript / intermediário                         | Arrays, validação, early return, async e AbortController   | Profundidade e resolução sem ajuda não medidas                    | Funções puras e limites de quantidade                     |
| Vue / intermediário                                | script setup, props, computed, ref e ciclo de vida         | Contratos e testes de componentes não demonstrados na amostra     | Props/emits, rascunhos e teste no Prumo                   |
| Nuxt / experiência declarada e evidência histórica | Perfil/CPV e repositórios do inventário anterior           | Código profissional privado e arquitetura atual não inspecionados | Explicar decisões CPV; não impor Nuxt ao Prumo            |
| Componentização / intermediário                    | Card e selo separados e reutilizados                       | Reuso global e variantes ainda precisam de catálogo               | C-01..C-16 conforme necessidade                           |
| Estado / intermediário no recorte                  | Composable compartilhado e valores readonly                | Pinia instalada não comprova uso; fluxo integral não testado      | Actions e invariantes na store do Prumo                   |
| Arquitetura / em consolidação                      | Separação views/components/services/utils                  | ADRs e limites de dependência não verificados                     | Arquitetura local com domínio puro                        |
| UI/UX / evidência visual favorável                 | Portfólio desktop tem hierarquia, CTAs e contexto          | Usabilidade com pessoas não foi estudada                          | Jornada de contagem/revisão e recuperação                 |
| Responsividade / declarada no código               | Grids fluidos e breakpoints na Agenda                      | Bateria móvel não executada nesta coleta                          | Mesma informação em 320..1440 px                          |
| Acessibilidade / base observada                    | Labels, aria-describedby, status e erros em código         | Não há certificação nem teste reader/teclado nesta coleta         | Testes T-017..019                                         |
| SEO / evidência histórica e apresentação           | Portfólio e README descrevem pré-renderização e metadados  | Sem nova medição completa nem garantia de indexação               | SEO proporcional, sem indexar inventários locais          |
| Performance / mecanismos observados                | Cancelamento evita resposta antiga aplicada                | Sem métricas atuais de campo ou laboratório                       | Budgets mensuráveis de build e filtros                    |
| Git/GitHub / fluxo usado, rastreio a melhorar      | Branches, PRs e merges reais                               | PR sem corpo/checks e mensagens genéricas                         | GitHub Flow e commits lógicos do Prumo                    |
| Testes / insuficientemente demonstrado             | Há lint configurado                                        | package amostrado não mostra scripts de teste; CI não demonstrada | Regras unitárias e uma jornada E2E crítica                |
| Documentação / desigual                            | Perfil README bem contextualizado                          | README da aplicação ainda template                                | Briefing, ADRs, README e plano de testes                  |
| Qualidade de código / intermediário no recorte     | Separação e tratamento explícito de estados                | Sem execução completa e sem revisão do head posterior             | Contratos, funções pequenas e review por critério         |
| Resolução de problemas / evolução observada        | Histórico trata URL, falhas, cache e estados               | Commits não demonstram grau de autonomia                          | Explicar alternativas e resolver exemplos antes do código |

## Três propostas novas e comparação

| Ordem / produto | Problema e regras distintivas                                                                         | Nível / esforço inicial                                          | Direção visual                                                                    |
| --------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 1 / Prumo       | Conferir inventário: zero/null, recontagem, justificativa, encerramento imutável e persistência local | Júnior avançado; 64 h / 16 semanas; selecionado por Bruno        | Verde profundo, superfícies claras, tabelas/cartões e precisão operacional        |
| 2 / Mosaico     | Distribuir mesas em espaço: dimensões, limites, colisões, capacidade e exportação de layout           | Pleno inicial; estimativa preliminar 80 h / 20 semanas; proposta | Tons quentes, área espacial e propriedades; identidade a especificar após seleção |
| 3 / Prisma      | Construir formulário condicional: tipos de campo, dependências, prevenção de ciclos e preview local   | Pleno; estimativa preliminar 96 h / 24 semanas; proposta         | Azul/violeta, editor e preview; identidade a especificar após seleção             |

Todas usam JavaScript e execução no navegador com dados fictícios. Mosaico trata geometria e colisão, sem reservar salas como Mesa Livre. Prisma trata regras de perguntas e dependências, sem repetir curadoria editorial do Recorte. Prumo trata conferência e divergência física, sem compra/venda de ações do curso, finanças ou empréstimo de biblioteca.

As estimativas das duas propostas posteriores são de triagem, não cronogramas aprovados. Serão revistas conforme a evolução demonstrada no Prumo. Não preparar uma aplicação pronta nem abrir três repositórios vazios.

## Decisão e próximo passo

Bruno selecionou Prumo. O novo ciclo é exclusivamente frontend sem integrações remotas. O Pauta Aberta existente não foi alterado ou convertido para dados locais; sua conclusão precede o início do código do Prumo. O pacote detalha o produto selecionado e mantém os outros como propostas.

Primeira tarefa PRU-001: explicar três cenários de conferência, zero/null e falha ao gravar encerramento. A mentoria revisa o raciocínio antes da implementação. Depois, PRU-002 prepara o ambiente com arquivos e checagens reais.

## Referências verificadas

GitHub: https://github.com/bruno-b-neves
Pauta Aberta: https://github.com/bruno-b-neves/pauta-aberta
PR amostrado: https://github.com/bruno-b-neves/pauta-aberta/pull/10
Portfólio: https://bruno-neves-frontend.netlify.app/
LinkedIn: https://www.linkedin.com/in/bruno-barbosa-neves-1b15621ab/
Relatório salvo do LinkedIn: https://chatgpt.com/library?file_id=libfile_e4aabdf8231c8191a66d7e23e44aa689&account_id=personal
Registro anterior: https://chatgpt.com/library?file_id=libfile_198c53642adc8191bbc3f8eb34b2970b&account_id=personal
Guias oficiais: https://vuejs.org/guide/reusability/composables.html ; https://docs.github.com/en/get-started/using-github/github-flow
