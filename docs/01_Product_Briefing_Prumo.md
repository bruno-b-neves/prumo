# Prumo - Product Briefing

Versão 1.0.0 | Produto PRU | Bruno Neves | 10/12/2026

## Produto, contexto e problema

Prumo é uma ferramenta demonstrativa para conduzir a conferência de um inventário em um único navegador. Uma pessoa registra quantidades, revisa diferenças e emite um relatório local. O nome comercial é fictício. Identificador do produto: PRU; categoria: produtividade operacional; dificuldade: Júnior avançado com desafios de Pleno inicial.

Em uma conferência feita em planilhas, quantidade ainda não informada pode ser confundida com zero, correções podem apagar a contagem anterior e diferenças podem ser encerradas sem revisão. O produto torna esses estados explícitos. A solução é uma sequência de contagem, revisão e encerramento com invariantes verificáveis. Não é um ERP, não sincroniza estoque e não comprova uma conferência realizada por duas pessoas.

Objetivo profissional: demonstrar modelagem de estados, regras testáveis, formulários acessíveis, contratos de componentes, persistência recuperável e entrega documentada. A escolha responde às lacunas de testes, documentação e rastreabilidade observadas na auditoria inicial. Estimativa: 64 horas, incluindo aprendizagem, revisão e reserva; 16 semanas relativas com 4 horas semanais.

## Público e hipóteses

Persona fictícia: Ana, responsável pela conferência de materiais em uma pequena operação. Usa notebook para revisar e celular para registrar quantidades, tem familiaridade com planilhas e precisa retomar uma sessão sem perder o que já conferiu. Uma segunda persona fictícia, Marcos, usa teclado e ampliação de texto e precisa de rótulos claros e foco previsível.

Hipóteses de produto: uma única pessoa trabalha por vez; o catálogo é pequeno; a quantidade esperada é um retrato demonstrativo; diferenças exigem recontagem e, se persistirem, justificativa. Não houve entrevistas, pesquisa com usuários ou validação comercial. Referências documentais e as personas são insumos de projeto, não resultados de pesquisa de campo.

## Escopo e limites

MVP: listar inventários; criar inventário a partir de uma fixture local com 12 produtos; registrar e corrigir contagens; pesquisar SKU/nome; filtrar pendentes/divergentes; recontar; justificar; encerrar; consultar relatório; exportar JSON; imprimir pelo navegador; remover inventário já encerrado após confirmação. Máximo de 10 inventários armazenados e 200 itens por inventário, para manter a solução local pequena e previsível.

Não fazem parte do MVP: catálogo editável, leitura de código de barras, importação, CSV, preços, movimentação de estoque, pagamentos, login, permissões, sincronização, ERP ou serviços remotos. Nenhum recurso opcional é necessário para o aceite. Possíveis evoluções são importação validada e catálogos locais maiores, com nova estimativa e decisão de armazenamento.

Dados são fictícios e esse aviso permanece visível em todas as telas. Não incluir dados pessoais, mercadorias ou quantidades de uma operação real. Sem Google Fonts, CDN de ícones, analytics ou imagens remotas. Links de documentação não são dependências de funcionamento.

## Requisitos funcionais

Cada linha define prioridade, pré-condição, ação, pós-condição, dependência e aceite. P0 é necessário ao fluxo; P1 é necessário à entrega final.

| ID / prioridade | Requisito e objetivo             | Pré-condição / dependência                | Comportamento e critério de aceite                                                                                                                                        |
| --------------- | -------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RF-001 / P0     | Listar e retomar inventários     | Repositório local hidratado               | Mostrar nome, estado, data e progresso; vazio oferece Novo inventário. Selecionar um registro abre a etapa compatível com seu estado.                                     |
| RF-002 / P0     | Criar uma conferência            | Menos de 10 registros; fixture válida     | Nome aparado de 3 a 60 caracteres; criar snapshot dos 12 itens com contagem nula e estado em_contagem. Um erro mantém nome e formulário.                                  |
| RF-003 / P0     | Registrar e corrigir quantidade  | Inventário em_contagem; item existente    | Aceitar inteiro 0..99999; Salvar contagem confirma ação; campo vazio continua pendente. Alterar valor invalida recontagem e justificativa do item.                        |
| RF-004 / P0     | Encontrar itens                  | Inventário carregado                      | Pesquisa local sem distinção de caixa em nome/SKU; filtros Todos, Pendentes e Divergentes; contadores gerais independem do filtro. Sem resultados oferece Limpar filtros. |
| RF-005 / P0     | Ir para revisão                  | Todas as contagens preenchidas            | Avançar só quando não houver pendências. Mensagem indica quantidade faltante; nenhuma regra é contornada por URL direta.                                                  |
| RF-006 / P0     | Recontar e justificar diferenças | Estado em_revisao; RF-003 e RF-005        | Contagem inicial diferente da esperada exige recontagem. Se o valor final continuar diferente, justificativa aparada com 10..240 caracteres.                              |
| RF-007 / P0     | Encerrar relatório imutável      | RF-006 válido; armazenamento disponível   | Confirmar no diálogo, persistir primeiro e só depois marcar encerrado. Relatório usa valores finais; falha de gravação mantém em_revisao.                                 |
| RF-008 / P1     | Exportar e imprimir              | Inventário encerrado                      | Exportar JSON versionado e acionar impressão do navegador; exportação não envia arquivo. Relatório distingue faltas e sobras sem compensá-las.                            |
| RF-009 / P1     | Recuperar estado e falhas        | Chave local disponível ou falha detectada | Ao recarregar, retomar dados válidos. Corrupção não é sobrescrita automaticamente; usuário pode baixar os bytes legíveis ou reiniciar com confirmação.                    |
| RF-010 / P1     | Remover relatório encerrado      | Exportação oferecida; nome digitado igual | Diálogo mostra nome e consequência; remover apenas após confirmar nome. Cancelar preserva dados. Em andamento não possui remoção no MVP.                                  |

## Requisitos não funcionais

| ID      | Meta mensurável e método                                                                                                                                                                          |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RNF-001 | Layout utilizável a 320, 390, 768, 1024 e 1440 CSS px, sem rolagem horizontal da página; tabela pode ter região própria no desktop. Verificar manualmente e por E2E.                              |
| RNF-002 | Buscar WCAG 2.2 AA: texto normal 4,5:1, componentes/foco 3:1 quando aplicável; teclado, reflow, labels, erros e diálogo avaliados em QA. Não declarar conformidade só pela paleta.                |
| RNF-003 | Zero requisições de aplicação para domínios externos em uso normal. Verificar Network no build; fontes e SVGs locais ou tipografia do sistema.                                                    |
| RNF-004 | Com 200 itens, atualização da pesquisa em até 100 ms no ambiente de referência registrado, mediana de 5 execuções; medir em build. É orçamento do projeto, não métrica de usuários reais.         |
| RNF-005 | JavaScript inicial próprio <=180 KiB gzip; CSS <=30 KiB gzip. Medir build; dependências e desvios exigem justificativa antes de publicar.                                                         |
| RNF-006 | Rodar fluxo principal em Chrome, Firefox e Safari estáveis disponíveis; anotar versão e sistema. Não presumir compatibilidade por uso de Vue.                                                     |
| RNF-007 | As regras RN-001..RN-012 têm testes de unidade; pelo menos um fluxo E2E cobre contagem, revisão, encerramento e recarga. Não usar percentual arbitrário de cobertura como substituto de cenários. |
| RNF-008 | README, ADRs, tokens e critérios correspondem ao commit entregue; não existem segredos nem HTML injetado a partir de entrada do usuário.                                                          |

## Regras de negócio

| ID     | Invariante e exceções                                                                                                                                                                                                    |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| RN-001 | SKU e itemId são únicos dentro do snapshot; fixture inválida impede criação inteira, sem inserir parte dos itens. Quantidade esperada é inteiro 0..99999.                                                                |
| RN-002 | null significa não contado; 0 significa contagem válida. Strings vazias não são convertidas implicitamente para zero. Negativo, fração, infinito e NaN são inválidos.                                                    |
| RN-003 | Nome do inventário tem 3..60 caracteres após trim; nomes iguais são permitidos porque o ID é o identificador.                                                                                                            |
| RN-004 | Estados: em_contagem, em_revisao e encerrado. Revisão exige todas as contagens; encerrado não volta a edição. URL não substitui validação da action.                                                                     |
| RN-005 | Valor final = recontagem quando existe; caso contrário, contagem. Delta = final - esperado. Mostrar +2 como sobra e -2 como falta, com texto além da cor.                                                                |
| RN-006 | Se contagem inicial != esperado, é obrigatório recontar. Se final != esperado, justificativa de 10..240 caracteres. Não há alegação de auditoria por operador independente.                                              |
| RN-007 | Alterar contagem inicial limpa recontagem e justificativa desse item. Revisão pode voltar a contagem sem apagar outros itens; regras são reavaliadas ao retornar.                                                        |
| RN-008 | Encerrar exige validação integral, confirmação e gravação bem-sucedida. Guardar closedAt e snapshot final; depois, todas as actions de edição rejeitam o registro.                                                       |
| RN-009 | Resumo separa itens com falta, itens com sobra e itens sem diferença. Não somar diferenças de SKUs distintos como se resolvessem umas às outras.                                                                         |
| RN-010 | Limites: 10 inventários e 200 itens por inventário. Ao atingir limite, orientar exportar/remover um encerrado. Não apagar o mais antigo automaticamente.                                                                 |
| RN-011 | Falha de gravação de contagens mantém alteração em memória com aviso persistente; não exibir Salvo no navegador. Encerramento e remoção exigem gravação e não têm sucesso apenas em memória.                             |
| RN-012 | Remoção só de encerrado, mediante nome exato após trim. Evento de alteração do armazenamento por outra aba bloqueia edição até recarregar ou exportar rascunho; não promete resolver concorrência de forma transacional. |

![Diagrama: estados](../assets/estados.svg)

## Modelo de dados frontend

Chave: prumo:state:v1. Envelope obrigatório: schemaVersion (inteiro 1), revision (inteiro >=0), inventories (array). Inventário: id UUID, name string, status enum, createdAt/updatedAt ISO UTC, closedAt ISO UTC ou null, items array. Cada item pertence a um inventário; não há tabela relacional remota.

| Campo de item | Tipo / valor inicial   | Restrições                                    |
| ------------- | ---------------------- | --------------------------------------------- |
| itemId        | string UUID            | obrigatório e único no inventário             |
| sku           | string                 | 3..20 caracteres, letras/números/hífen; único |
| name          | string                 | 2..80 caracteres                              |
| expected      | number                 | inteiro 0..99999; snapshot imutável           |
| count         | number ou null / null  | inteiro 0..99999 quando informado             |
| recount       | number ou null / null  | inteiro 0..99999; obrigatório conforme RN-006 |
| justification | string / vazia         | até 240; mínimo 10 quando final diverge       |
| countedAt     | string ISO UTC ou null | atualizado ao salvar contagem                 |

Fixture fictícia: PRU-001 Caderno A5 esperado 10; PRU-002 Caneta azul esperado 20; PRU-003 Pasta verde esperado 8; PRU-004 Bloco adesivo esperado 12; PRU-005 Envelope pardo esperado 15; PRU-006 Marcador preto esperado 6; PRU-007 Régua 30 cm esperado 9; PRU-008 Lápis HB esperado 24; PRU-009 Borracha branca esperado 18; PRU-010 Clipe caixa esperado 4; PRU-011 Etiqueta pacote esperado 7; PRU-012 Apontador esperado 0. Nome do conjunto: Papelaria demonstrativa.

Exemplos de aceite: esperado 10, contagem 10 -> sem diferença; esperado 10, contagem 8, recontagem 10 -> diferença resolvida; esperado 10, contagem 8, recontagem 9, justificativa Material demonstrativo ausente -> falta de 1 justificada. Esperado 0 e contagem 0 é linha concluída. Nenhuma quantidade acima representa uma operação real.

## Persistência, erros e recuperação

Validar envelope e cada item na hidratação. Não aplicar migrações implícitas de versões desconhecidas. Se JSON/estrutura estiver inválido, preservar o valor bruto, bloquear mutações e oferecer Baixar dados para recuperação e Reiniciar dados. Reiniciar exige diálogo explícito e só libera gravação depois da confirmação. Se getItem/setItem lançar, funcionar como sessão em memória com aviso; encerrar permanece bloqueado até uma gravação válida ou resolução do problema.

Exportação usa Blob local, schemaVersion 1, exportType prumo-inventory-report, exportedAt e inventário completo; depois de disparar download, liberar object URL. Não reimportar esse arquivo no MVP. JSON não assina nem torna o relatório inviolável. Apagar dados do navegador perde o histórico; essa limitação aparece na interface e no README.

## Aceite do produto e riscos

O produto está pronto quando RF-001..RF-010 e RNF aplicáveis forem verificados, o fluxo funcionar sem serviços remotos, todos os estados documentados forem implementados e o pacote de evidências registrar commit, ambiente e testes. A revisão técnica precede a publicação. Um print isolado não aprova fluxo de negócio.

Riscos: indisponibilidade/quota de LocalStorage, fechamento de aba antes de gravar, uso simultâneo de abas e expansão excessiva de escopo. Mitigações: exportação, aviso honesto de persistência, validação na fronteira, bloqueio após evento externo e limites explícitos. Datas do cronograma são relativas ao começo após o Pauta Aberta.

## Referências

Material Design 3: https://m3.material.io/foundations/
Atlassian: https://atlassian.design/foundations/tokens/design-tokens
Fluent 2: https://fluent2.microsoft.design/color
WCAG 2.2: https://www.w3.org/TR/WCAG22/
As regras do Prumo são decisões autorais deste produto, não normas universais dessas referências.
