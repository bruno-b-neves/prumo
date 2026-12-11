# Prumo Base - Design System

Versão 1.0.0 | Produto PRU | Bruno Neves | 10/12/2026

## Identidade e princípios

Prumo Base 1.0.0 é o Design System do produto PRU. Personalidade: precisa, calma e direta. Conceito: uma bancada de conferência com campos claros e diferenças localizáveis. Marca tipográfica Prumo em Arial bold; símbolo opcional são três barras locais de alturas diferentes, sem marcas de terceiros. Palavra Prumo permanece texto legível. Área livre da marca: 16 px; não distorcer, inclinar ou trocar cores por gradientes.

Tom: verbos concretos, português do Brasil, frases curtas e sem culpa. Dizer Contagem ainda não salva, não Você errou. A ação primária explica o resultado. Referências são parâmetros de organização: Material 3 para estados, Atlassian para tokens e composição, Fluent 2 para cores semânticas. Não instalar seus frameworks nem copiar suas identidades.

Cobertura completa é a necessária para este MVP. Não há dark mode, densidade compacta, gráficos, avatares, date picker, sidebar, carrossel ou componentes de autenticação. Adicionar qualquer um exige uma necessidade de produto e atualização do manual.

## Cores e contraste

O primário verde distingue ações; navy sustenta navegação. Estados usam cores semânticas com texto. Tertiary não é necessário. Background é canvas, superfície é white; superfície elevada também é white com sombra. Texto inverse é white, secundário é muted, desabilitado é disabledText. Border delimita controles; subtle serve a divisores decorativos e não basta sozinho para identificar um input. Focus é focus com offset branco, nunca uma cor exclusiva do estado selecionado.

| Token primitivo    | HEX     | RGB           |
| ------------------ | ------- | ------------- |
| color.navy         | #17324D | 23, 50, 77    |
| color.brand        | #0B6256 | 11, 98, 86    |
| color.brandHover   | #084C42 | 8, 76, 66     |
| color.brandPressed | #063C34 | 6, 60, 52     |
| color.white        | #FFFFFF | 255, 255, 255 |
| color.canvas       | #F3F6F5 | 243, 246, 245 |
| color.ink          | #182C2A | 24, 44, 42    |
| color.muted        | #4B615D | 75, 97, 93    |
| color.border       | #718780 | 113, 135, 128 |
| color.subtle       | #DDE7E3 | 221, 231, 227 |
| color.brandSoft    | #E0F0EB | 224, 240, 235 |
| color.danger       | #A52A25 | 165, 42, 37   |
| color.dangerSoft   | #FDECEA | 253, 236, 234 |
| color.warning      | #775400 | 119, 84, 0    |
| color.warningSoft  | #FFF3CC | 255, 243, 204 |
| color.success      | #17633D | 23, 99, 61    |
| color.successSoft  | #E4F3E9 | 228, 243, 233 |
| color.info         | #244F85 | 36, 79, 133   |
| color.infoSoft     | #EAF1FC | 234, 241, 252 |
| color.disabled     | #E3E9E6 | 227, 233, 230 |
| color.disabledText | #52635C | 82, 99, 92    |
| color.focus        | #1A5AC6 | 26, 90, 198   |

Overlay é #15292599 (RGB 21,41,37, alfa 0,60), aplicado apenas sobre o fundo; o texto está em superfície opaca. Não calcular contraste de texto diretamente sobre esse alfa. Marca e estados usam escala curta necessária, com base/hover/pressed documentados. Não há obrigação de gerar 10 tons não utilizados.

| Combinação verificada       | Razão calculada | Aplicação mínima   |
| --------------------------- | --------------- | ------------------ |
| ink sobre white             | 14.66:1         | texto 4,5:1        |
| muted sobre white           | 6.63:1          | texto 4,5:1        |
| white sobre brand           | 7.25:1          | texto 4,5:1        |
| white sobre brandHover      | 9.89:1          | texto 4,5:1        |
| white sobre brandPressed    | 12.33:1         | texto 4,5:1        |
| danger sobre dangerSoft     | 6.21:1          | texto 4,5:1        |
| warning sobre warningSoft   | 6.21:1          | texto 4,5:1        |
| success sobre successSoft   | 6.33:1          | texto 4,5:1        |
| info sobre infoSoft         | 7.30:1          | texto 4,5:1        |
| border sobre white          | 3.83:1          | interface/foco 3:1 |
| focus sobre white           | 6.32:1          | interface/foco 3:1 |
| focus sobre canvas          | 5.81:1          | interface/foco 3:1 |
| disabledText sobre disabled | 5.17:1          | texto 4,5:1        |

Cálculo WCAG com luminância sRGB, arredondado a duas casas; valores completos permanecem no arquivo de verificação. Usar texto ink ou muted sobre white/canvas; branco somente nas superfícies escuras especificadas. Não usar white sobre warningSoft, branco sobre brandSoft, verde para toda informação nem subtle como borda única de controles. Disabled tem par próprio; não reduzir opacity de um bloco inteiro. Seleção combina fundo brandSoft, marcador e texto, nunca só cor. Contrastes são verificação dos pares, não certificação do produto.

## Tipografia e conteúdo

Família: Arial, Helvetica, sans-serif; sem download de fontes ou nova distribuição. Usar fontes instaladas pelo sistema; os desenhos no PDF usam equivalente do sistema e a implementação tem o fallback indicado. Pesos: 400 e 700; não simular pesos intermediários. Números usam font-variant-numeric: tabular-nums quando disponível.

| Estilo           | Tamanho / entrelinha | Peso / tracking | Uso                          |
| ---------------- | -------------------- | --------------- | ---------------------------- |
| Título de página | 2rem / 2.5rem        | 700 / -0.02em   | h1 visual, um título de rota |
| Título de seção  | 1.5rem / 2rem        | 700 / -0.01em   | blocos principais            |
| Título de item   | 1.25rem / 1.75rem    | 700 / 0         | cartão e subseção            |
| Corpo            | 1rem / 1.5rem        | 400 / 0         | informação e justificativas  |
| Rótulo / botão   | .875rem / 1.25rem    | 700 / 0         | labels e ações               |
| Apoio            | .875rem / 1.25rem    | 400 / 0         | instruções e metadados       |
| Caption          | .75rem / 1rem        | 400 / 0         | apoio curto não essencial    |

Não criar h4..h6 apenas para obter tamanho. Hierarquia HTML segue a estrutura da tela e classes visuais podem ser aplicadas a outros níveis coerentes. Não há display/overline necessários. Corpo não deve ficar abaixo de 16 px de referência. Em 320 px, h1 pode usar 1.75rem/2.25rem; o resto mantém escala e permite quebra.

## Espaços, grid, bordas e elevação

Escala baseada em 4 px: 0,4,8,12,16,20,24,32,40,48,64. Usos: label/campo8; elementos relacionados12; campos16; cartão20; seções24/32; respiro de página40. Classes locais consomem tokens; não multiplicar números sem necessidade. rem preserva preferências de texto; px apenas bordas e relações finas.

Container min0/max1200 px; padding 16/24/32 conforme UX. Grid de referência:4 colunas mobile,8 tablet,12 desktop; gutter16/24. O grid é guia de alinhamento: formulários têm max640, não 12 colunas obrigatórias em todo componente. Cartões 280 px mínimo quando em múltiplas colunas. Desktop de contagem tem tabela de largura completa; mobile usa cartões. Breakpoints640 e1024 respondem à largura de campos e dados; 480 empilha ações e768 habilita2 cartões,1200 habilita3. Testar larguras intermediárias.

Radius:4 badges,8 controles,12 cartões/diálogo. Borda fina1 px. Focus ring3 px sólido focus com offset2 px branco para separar de fundos escuros; não remover outline sem equivalente. Elevação:0 superfície,1 cartão em hover com shadow.card,2 diálogo com shadow.dialog. Z-index: base0,header sticky10 se adotado,backdrop40,dialog50,status60. Preferir dialog no top layer nativo; z-index não é garantia de superar top layer.

## Ícones, imagens e motion

MVP não precisa de fotografias, avatares ou ilustrações. Ícones simples são SVGs autorais locais: lupa, seta, check, alerta e download; viewBox24, stroke2, tamanhos16/20/24. Decorativos usam aria-hidden; botão de ícone exigiria aria-label e área 44 px, mas as ações principais têm texto. Não acrescentar dependência externa apenas para ícones. Se futuramente usar biblioteca, verificar licença antes de incluir e registrar origem.

Transições de cor120ms,feedback180ms,easing cubic-bezier(0.2,0,0,1). Não animar quantidade ou reordenar linhas durante digitação. prefers-reduced-motion elimina transições não essenciais. Uma única densidade confortável: controles 44 px,linhas56 px mínimo,padding do formulário16. Não há skeleton de rede fictício; hidratação local curta pode mostrar texto Carregando inventários.

## Arquitetura e tabela de tokens

Primitive guarda valor, semantic expressa finalidade e component restringe o uso. A notação {color.brand} referencia o token primitivo; os namespaces são resolvidos explicitamente no JSON. Chaves são únicas entre os níveis. Para CSS: prefixo --prumo- + caminho com pontos convertidos em hífens. Exemplo: semantic color.text.primary -> --prumo-color-text-primary. O exportador resolve referências e recusa ciclos ou referências inexistentes; JSON não é um padrão DTCG declarado.

| Nível     | Nome                        | Valor ou referência               |
| --------- | --------------------------- | --------------------------------- |
| primitive | color.navy                  | #17324D                           |
| primitive | color.brand                 | #0B6256                           |
| primitive | color.brandHover            | #084C42                           |
| primitive | color.brandPressed          | #063C34                           |
| primitive | color.white                 | #FFFFFF                           |
| primitive | color.canvas                | #F3F6F5                           |
| primitive | color.ink                   | #182C2A                           |
| primitive | color.muted                 | #4B615D                           |
| primitive | color.border                | #718780                           |
| primitive | color.subtle                | #DDE7E3                           |
| primitive | color.brandSoft             | #E0F0EB                           |
| primitive | color.danger                | #A52A25                           |
| primitive | color.dangerSoft            | #FDECEA                           |
| primitive | color.warning               | #775400                           |
| primitive | color.warningSoft           | #FFF3CC                           |
| primitive | color.success               | #17633D                           |
| primitive | color.successSoft           | #E4F3E9                           |
| primitive | color.info                  | #244F85                           |
| primitive | color.infoSoft              | #EAF1FC                           |
| primitive | color.disabled              | #E3E9E6                           |
| primitive | color.disabledText          | #52635C                           |
| primitive | color.focus                 | #1A5AC6                           |
| primitive | color.overlay               | #15292599                         |
| primitive | space.0                     | 0rem                              |
| primitive | space.4                     | 0.25rem                           |
| primitive | space.8                     | 0.5rem                            |
| primitive | space.12                    | 0.75rem                           |
| primitive | space.16                    | 1rem                              |
| primitive | space.20                    | 1.25rem                           |
| primitive | space.24                    | 1.5rem                            |
| primitive | space.32                    | 2rem                              |
| primitive | space.40                    | 2.5rem                            |
| primitive | space.48                    | 3rem                              |
| primitive | space.64                    | 4rem                              |
| primitive | radius.sm                   | 0.25rem                           |
| primitive | radius.md                   | 0.5rem                            |
| primitive | radius.lg                   | 0.75rem                           |
| primitive | border.thin                 | 1 px                              |
| primitive | border.focus                | 3 px                              |
| primitive | font.family                 | Arial, Helvetica, sans-serif      |
| primitive | font.size.caption           | 0.75rem                           |
| primitive | font.size.label             | 0.875rem                          |
| primitive | font.size.body              | 1rem                              |
| primitive | font.size.h3                | 1.25rem                           |
| primitive | font.size.h2                | 1.5rem                            |
| primitive | font.size.h1                | 2rem                              |
| primitive | font.weight.regular         | 400                               |
| primitive | font.weight.strong          | 700                               |
| primitive | motion.fast                 | 120ms                             |
| primitive | motion.standard             | 180ms                             |
| primitive | motion.easing               | cubic-bezier(0.2, 0, 0, 1)        |
| primitive | z.base                      | 0                                 |
| primitive | z.sticky                    | 10                                |
| primitive | z.backdrop                  | 40                                |
| primitive | z.dialog                    | 50                                |
| primitive | z.toast                     | 60                                |
| primitive | shadow.card                 | 0 2 px 8 px rgb(24 44 42 / 0.08)  |
| primitive | shadow.dialog               | 0 12 px 40 px rgb(24 44 42 / 0.2) |
| semantic  | color.brand.primary         | {color.brand}                     |
| semantic  | color.text.primary          | {color.ink}                       |
| semantic  | color.text.secondary        | {color.muted}                     |
| semantic  | color.text.inverse          | {color.white}                     |
| semantic  | color.background            | {color.canvas}                    |
| semantic  | color.surface               | {color.white}                     |
| semantic  | color.surface.selected      | {color.brandSoft}                 |
| semantic  | color.border.default        | {color.border}                    |
| semantic  | color.divider               | {color.subtle}                    |
| semantic  | color.focus.ring            | {color.focus}                     |
| semantic  | color.feedback.success      | {color.success}                   |
| semantic  | color.feedback.warning      | {color.warning}                   |
| semantic  | color.feedback.error        | {color.danger}                    |
| semantic  | color.feedback.info         | {color.info}                      |
| semantic  | color.overlay.scrim         | {color.overlay}                   |
| semantic  | color.disabled.background   | {color.disabled}                  |
| semantic  | color.disabled.text         | {color.disabledText}              |
| component | button.primary.background   | {color.brand}                     |
| component | button.primary.hover        | {color.brandHover}                |
| component | button.primary.pressed      | {color.brandPressed}              |
| component | button.primary.text         | {color.white}                     |
| component | button.secondary.background | {color.white}                     |
| component | button.secondary.text       | {color.brand}                     |
| component | button.secondary.hover      | {color.brandSoft}                 |
| component | button.danger.background    | {color.danger}                    |
| component | button.danger.hover         | #86201D                           |
| component | button.minHeight            | 2.75rem                           |
| component | button.paddingX             | {space.16}                        |
| component | button.gap                  | {space.8}                         |
| component | button.radius               | {radius.md}                       |
| component | input.background            | {color.white}                     |
| component | input.border                | {color.border}                    |
| component | input.border.error          | {color.danger}                    |
| component | input.text                  | {color.ink}                       |
| component | input.height                | 2.75rem                           |
| component | input.radius                | {radius.md}                       |
| component | input.paddingX              | {space.12}                        |
| component | card.padding                | {space.20}                        |
| component | card.border                 | {color.subtle}                    |
| component | card.radius                 | {radius.lg}                       |
| component | badge.paddingX              | {space.8}                         |
| component | badge.paddingY              | {space.4}                         |
| component | badge.radius                | {radius.sm}                       |
| component | dialog.padding              | {space.24}                        |
| component | dialog.radius               | {radius.lg}                       |
| component | dialog.width                | 30rem                             |
| component | toast.background            | {color.navy}                      |
| component | toast.text                  | {color.white}                     |
| component | table.row.minHeight         | 3.5rem                            |

Todas as cores e medidas neste manual pertencem ao tema claro. Componentes não têm valor alternativo invisível: variantes e estados abaixo referenciam estes tokens. Overrides só em componente específico com motivo e revisão. Valores de border radius, tamanhos e motion são decisões do projeto, não exigências universais.

## Regras comuns dos componentes

Um componente só conhece props, emits, slots e seus rascunhos locais. Store e repositório ficam fora dos componentes base. A aparência de foco se soma a hover/erro; não os substitui. Disabled usa atributo nativo quando a ação não faz sentido; quando o usuário precisa descobrir por que não pode avançar, manter ação alcançável e explicar a validação ao ativar. Readonly mantém valor selecionável. Busy preserva nome acessível e impede submissão repetida. Loading só existe quando há operação real.

![componentes / desktop - referência estática](../assets/componentes_desktop.svg)
![estados_componentes / desktop - referência estática](../assets/estados_componentes_desktop.svg)

## C-01 - BaseButton

Objetivo: Ação primária, secundária ou de risco. Anatomia e semântica: button nativo; texto e ícone opcional. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: variant: primary/secondary/danger/tertiary = primary; type=button; disabled=false; busy=false; emits click; slot default; sem estado global. Dimensões e espaçamento: 44 px mínimo, padding 12/16, gap 8, radius md; texto 14/20 bold. Estados aplicáveis: default/hover/pressed/focus-visible/disabled/busy.

Tokens e variações: primary usa tokens button.primary; secondary borda brand e fundo branco; danger só em confirmação; tertiary texto brand e fundo transparente. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Enter/Espaço ativam. busy usa aria-busy e preserva rótulo. Não usar button para navegar: usar RouterLink estilizado com mesmo contrato visual. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Usar rótulo Salvar contagem. Não usar apenas OK nem impedir teclado com div clicável.

## C-02 - BaseField

Objetivo: Agrupar rótulo, ajuda, controle e erro. Anatomia e semântica: div/label/input ou textarea; ids únicos. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: id e label obrigatórios; help e error string; invalid boolean; slot control; sem persistência. Dimensões e espaçamento: label 14/20 bold; gap 8; controle 44 px; textarea min 96 px. Estados aplicáveis: default/focus/readonly/invalid/disabled.

Tokens e variações: input.border normal; focus ring 3 px / offset 2; erro danger + texto; readonly canvas com texto ink. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: label for; aria-describedby aponta ajuda e erro existentes; aria-invalid só após validação; nunca trocar label por placeholder. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Usar texto de erro específico. Não mostrar erro em campo intocado antes de tentativa de envio.

## C-03 - QuantityInput

Objetivo: Editar quantidade sem confundir vazio com zero. Anatomia e semântica: input type=text inputmode=numeric; label único por SKU. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: modelValue string; itemLabel string; error string; emits update:modelValue; o parse é função de domínio; sem Number(vazio). Dimensões e espaçamento: 44 px altura; 112 px largura desktop, 100% mobile; texto body. Estados aplicáveis: empty/filled/invalid/focus/readonly.

Tokens e variações: input tokens; valores alinhados à direita; evitar spinbuttons que alterem por rolagem. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Aceitar digitação; validar string de dígitos e intervalo ao confirmar. Colar fração/negativo gera erro. Não bloquear teclas de navegação. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: 0 válido e vazio pendente. Não usar parseInt para aceitar 2abc.

## C-04 - SearchField

Objetivo: Encontrar SKU ou nome. Anatomia e semântica: label/input type=search; botão Limpar busca. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: modelValue string; emits update:modelValue e clear; label padrão Buscar por SKU ou nome. Dimensões e espaçamento: 44 px; largura flex; limpar área 44. Estados aplicáveis: default/filled/focus/empty-result.

Tokens e variações: input tokens; ícone opcional decorativo aria-hidden. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Enter não submete contagens. Limpar preserva foco no campo; debounce não necessário para 200 itens. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Explicar filtro no resultado. Não disparar rede nem apagar a pesquisa ao salvar uma linha.

## C-05 - FilterSelect

Objetivo: Escolher recorte de itens. Anatomia e semântica: label/select/option nativos. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: modelValue: all/pending/divergent = all; emits update:modelValue. Dimensões e espaçamento: 44 px; label 14; mínimo 160 px no desktop. Estados aplicáveis: default/focus/disabled.

Tokens e variações: input tokens; sem dropdown customizado. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Setas e seleção nativas; texto das opções inclui estado, contagem geral fica separada. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Usar Todos, Pendentes, Divergentes. Não ocultar sem explicação contagens gerais.

## C-06 - StatusBadge

Objetivo: Informar estado de inventário/item. Anatomia e semântica: span com texto explícito. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: status enum; label derivado; sem emits. Dimensões e espaçamento: 12/16 bold; padding 4/8; radius 4. Estados aplicáveis: em_contagem/em_revisao/encerrado/pendente/divergente/conferido.

Tokens e variações: em_contagem info; revisão warning; encerrado success; pendente muted/canvas; divergente danger; conferido success. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Não recebe foco. Rótulo contém o sentido; aria-live fica no contexto da ação, não em todos os badges. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Não depender só da cor. Não usar badge como botão.

## C-07 - InlineAlert

Objetivo: Expor erro persistente ou orientação. Anatomia e semântica: section/p; ícone decorativo; ação opcional. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: tone info/success/warning/error; title; slot default e actions. Dimensões e espaçamento: padding 16; radius 8; borda 1; texto 14/20. Estados aplicáveis: info/success/warning/error.

Tokens e variações: par foreground/soft por tom; botão textual explícito. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Erro após ação pode role=alert; mensagens de confirmação role=status; orientação inicial sem live. Não reanunciar toda renderização. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Erros de armazenamento permanecem até resolver. Não usar toast que desaparece para perda potencial de dados.

## C-08 - InventoryCard

Objetivo: Retomar inventário. Anatomia e semântica: article/h2/link/p/status/progress. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: inventory resumo imutável; emits nenhum; link rota por estado. Dimensões e espaçamento: padding 20; border subtle; radius 12; gap 12; mínimo 280 px. Estados aplicáveis: default/focus-within/closed.

Tokens e variações: surface branca; sombra card só em hover leve; borda sempre visível. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Link no título e ação Retomar/Ver relatório, evitando links aninhados. Não tornar article clicável por handler. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Mostrar nome e progresso reais. Não inferir conclusão a partir de todos contados.

## C-09 - CountItem

Objetivo: Exibir e salvar contagem de um SKU. Anatomia e semântica: linha em tabela desktop; article mobile, sem duplicar UI acessível. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: item obrigatório; draft string; disabled; error; emits changeDraft({id,value}) e save(id). Dimensões e espaçamento: table row min56; card padding 20; gap 12; números legíveis. Estados aplicáveis: pending/dirty/saved/invalid/readonly.

Tokens e variações: item usa tokens input,card,button e StatusBadge. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Campo rótulo Contado - SKU; ação Salvar contagem - SKU; no mobile mesma informação, só uma versão focável. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Não mutar prop nem persistir no componente. Não sumir erro ao trocar filtro sem tratar rascunho.

## C-10 - ReviewItem

Objetivo: Resolver discrepância. Anatomia e semântica: article/h2 ou h3/dl/fields. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: item; recountDraft string; reasonDraft string; errors; emits saveReview({id,recount,reason}). Dimensões e espaçamento: padding24 desktop/16mobile; grid de métricas; gap16. Estados aplicáveis: awaiting-recount/reason-required/resolved/readonly.

Tokens e variações: card e input; delta com rótulo falta/sobra além da cor. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Resumo de valores em dl, labels descritivos; erro vinculado ao campo; título do SKU localizável. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Preservar contagem inicial. Não substituir silenciosamente expected pelo valor contado.

## C-11 - ConfirmDialog

Objetivo: Confirmar encerramento, reinício, saída ou remoção. Anatomia e semântica: dialog nativo showModal; heading/p/ações. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: open boolean; kind close/reset/leave/remove; title; inventoryName quando remove; emits confirm e cancel; slot conteúdo. Dimensões e espaçamento: largura min(480 px,viewport-32 px); padding24; radius 12; mobile botões empilhados. Estados aplicáveis: closed/open/invalid/busy.

Tokens e variações: backdrop overlay, sombra dialog, z50; botão final por semântica. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Foco inicial Cancelar/Continuar; Esc cancela; foco limitado ao diálogo e devolvido; nome exigido na remoção; impedir dupla confirmação enquanto busy. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Encerrar usa primary, remover/reset danger; nunca abrir sozinho na entrada normal da página.

## C-12 - EmptyState

Objetivo: Explicar ausência de conteúdo. Anatomia e semântica: section/h2/p/link ou button. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: kind inventory/search/missing; emits ação quando local. Dimensões e espaçamento: padding32; largura texto60ch; gap16. Estados aplicáveis: inventory-empty/search-empty/not-found.

Tokens e variações: surface/canvas e texto; ícone local opcional. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Heading coerente com a página. Ação com verbo; sem ilustração obrigatória. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Distinguir sem inventários de sem resultado de filtro. Não substituir erro de dados por vazio.

## C-13 - ProgressSummary

Objetivo: Mostrar avanço global. Anatomia e semântica: p/progress; números por extenso no apoio. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: completed,total numbers; computed percent seguro; sem emits. Dimensões e espaçamento: progress8 px; texto 14/20; gap8. Estados aplicáveis: zero/partial/complete.

Tokens e variações: brand para preenchimento e subtle para trilho. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: progress com label; texto N de M itens contados; 100% não significa encerrado. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Não redefinir total quando filtro muda nem dividir por zero.

## C-14 - ReportTable

Objetivo: Apresentar snapshot final. Anatomia e semântica: table caption thead tbody th scope; mobile blocos dl equivalentes. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: items readonly; sem emits; modo print. Dimensões e espaçamento: célula12/16; cabeçalho14bold; espaçamento12; números tabulares. Estados aplicáveis: with-differences/all-matching/print.

Tokens e variações: surface/border/divider; sem zebra obrigatória; falta/sobra em texto. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Cabeçalhos explícitos; eventual região de rolagem tem nome e foco; justificar está visível, não só tooltip. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Não oferecer edição de encerrado. Não esconder justificativas no celular ou impressão.

## C-15 - AppShell

Objetivo: Estruturar todas as rotas. Anatomia e semântica: skip link/header/nav/main/footer. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: slot default; avisoDemonstração sempre presente. Dimensões e espaçamento: header64 px desktop, automático mobile; main1200 px; padding 16/24/32. Estados aplicáveis: normal/storage-warning/external-change.

Tokens e variações: navy no header com branco; surface canvas; brand para CTA. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Skip link visível ao focar; um main e um h1 por rota; aria-current no link ativo. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Sem conta fictícia, login ou menu desnecessário. Aviso explica limites locais.

## C-16 - ToastStatus

Objetivo: Confirmar ação sem exigir decisão. Anatomia e semântica: região role=status fora do fluxo principal. Conteúdo permitido é o texto/estrutura da responsabilidade; não inserir ações não previstas, links aninhados ou campos sem rótulo.

Contrato Vue: message string; visible boolean; sem ação exclusiva. Dimensões e espaçamento: padding12/16; width min(400 px,viewport-32 px); z60. Estados aplicáveis: visible/hidden.

Tokens e variações: toast navy/branco e radius 8; transição180ms, zero com reduced motion. Tipografia segue a escala. Em foco, aplicar o ring comum; em disabled, par disabledText/disabled e sem hover/pressed; estado selecionado usa texto/marcador além do fundo; nos componentes de leitura, hover/pressed/disabled não se aplicam.

Interação e acessibilidade: Anúncio educado, não rouba foco; pode sumir após5s porque informação também fica no estado da tela; sem Desfazer com prazo obrigatório. Responsividade segue a tela e permite quebra de texto sem truncamento. Aceite: renderizar variantes e estados listados, operar por teclado quando interativo, respeitar o contrato sem mutação de props e conferir a aplicação no contexto das telas.

Uso correto e incorreto: Só para sucesso redundante. Não usar para erro de persistência ou confirmação de remoção.

## Patterns, escrita e exemplos

Pesquisa/filtro: estado em query local ou rota, dados derivados por computed, contadores gerais fora do recorte. Formulário: label permanente, erro específico após tentativa, resumo com links quando há múltiplos erros. Operação de risco: diálogo com consequência, cancelamento seguro e foco devolvido. Falha de storage: banner persistente, exportação e ausência de falso sucesso. Encerramento: validação integral -> confirmação -> persistência -> relatório readonly. Nesses padrões, componentes aplicáveis são AppShell, BaseField, InlineAlert, ConfirmDialog e o componente de domínio.

Não há paginação para12 itens. Em fixture de teste de200, manter busca/filtros e lista completa; virtualização só entra se orçamento de performance falhar, com novo desenho acessível. Não introduzir tabelas densas ou ações em lote no MVP.

## Acessibilidade e impressão

Verificar por teclado Tab/Shift+Tab/Enter/Espaço/Esc e leitor de tela, sem depender de automação apenas. Nunca remover nomes de campos no mobile. Alerts não reaparecem em cada tecla. O nome e estado da ação devem ser compreensíveis fora da cor. Testar zoom 200%,reflow320 px,equivalente a400% em viewport1280 px. Alvos 44 px são escolha deste produto; WCAG 2.2 AA tem critério próprio com mínimo e exceções, não regra universal44.

Print: papel A4,margens 15 mm,fonte 10 pt,header com título e demonstração; ocultar nav/botões/toasts; repetir thead quando suportado; evitar quebra dentro de linhas curtas e permitir quebra de justificativa longa. Não imprimir somente o recorte filtrado. Conferir prévia, pois navegador pode variar cabeçalho/rodapé.

## Governança, handoff e evolução

Versão deste manual 1.0.0. Criar componente só após buscar reuso e definir responsabilidade, anatomia, contrato, estados, teclado e critérios. Mudança editorial sem efeito usa patch; token/variante compatível usa minor; remoção/alteração de contrato ou semântica exige major do DS. Isso não muda automaticamente a versão da aplicação.

Antes de alterar, registrar proposta,alternativas,telas impactadas e motivo; depois atualizar JSON,CSS,manual,exemplos e testes pertinentes no mesmo PR. Depreciação exige aviso e alternativa por pelo menos uma versão minor do DS deste projeto, salvo correção urgente documentada. Catálogo visual em /design-system no ambiente de desenvolvimento, sem dados de inventário; Storybook é alternativa futura se houver necessidade, não dependência inicial.

Design e código devem compartilhar os valores. Os artboards são estáticos e a implementação deve reproduzir medidas e estados; revisão visual usa build real e evidência em320/390/768/1024/1440. Não declarar criado no Figma. Referências: https://m3.material.io/foundations/ ; https://atlassian.design/foundations/tokens/design-tokens ; https://fluent2.microsoft.design/color ; https://www.w3.org/TR/WCAG22/
