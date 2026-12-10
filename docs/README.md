# Prumo - pacote de especificação frontend

Versão da documentação: 1.0.0. Preparado em 10/12/2026 para Bruno Neves. Projeto fictício selecionado por Bruno. Status: planejado; aplicação não implementada e testes de aplicação não executados.

O Prumo orienta a conferência de um inventário demonstrativo: contar produtos, recontar divergências, justificar diferenças e encerrar um relatório local. Não atualiza estoques reais e não utiliza APIs, backend, autenticação ou serviços remotos.

Stack planejada: Vue 3, JavaScript, Vite, Vue Router, Pinia e CSS próprio. Node 24 LTS apenas para ferramentas. Dados fictícios importados como módulos locais. Persistência em LocalStorage. Testes proporcionais com Vitest, Vue Test Utils e Playwright.

## Ordem de leitura

1. 00_Auditoria_Inicial_Frontend_Bruno_2026-12-10.pdf: evidências e lacunas que motivam o ciclo.
2. 01_Product_Briefing_Prumo.pdf: problema, escopo, requisitos, regras e dados.
3. 02_UX_UI_Design_Prumo.pdf: jornadas, fluxos, telas e responsividade.
4. 03_Design_System_Prumo.pdf: manual do sistema Prumo Base.
5. 04_Frontend_Architecture_Prumo.pdf: organização e contratos.
6. 05_Development_Roadmap_Prumo.pdf: sequência, estimativas e tarefas.
7. 06_Git_GitHub_Workflow_Prumo.pdf: rotina de versionamento.
8. 07_Quality_Assurance_Prumo.pdf: cenários e critérios de publicação.

Os arquivos Markdown são as fontes editáveis. DESIGN_TOKENS.json contém valores e referências; assets/ contém telas e diagramas vetoriais. Todos descrevem a mesma versão. Não existe arquivo Figma nem protótipo navegável nesta entrega.

## Início da mentoria

A primeira tarefa é PRU-001: interpretar o briefing e escrever três exemplos de divergências, sem implementar a aplicação. O começo do código depende da conclusão do Pauta Aberta e do aceite do planejamento. A disponibilidade adotada é 4 h/semana; 64 h representam 16 semanas de estudo, implementação, revisão e reserva a partir do início efetivo.

Não é necessário criar ou publicar um repositório para ler o pacote. Quando a implementação começar, cada tarefa terá uma branch e critérios próprios; a orientação evoluirá com as evidências de Bruno.

## Limitações verificáveis

Os testes da aplicação estão planejados, não aprovados. Os contrastes da paleta foram calculados durante a preparação. A documentação não certifica conformidade WCAG. Estimativas não são promessa de prazo. A nova restrição sem APIs se aplica ao Prumo e às propostas deste ciclo; o Pauta Aberta existente não foi alterado.

O registro anterior de projetos foi consultado. Sua atualização no arquivo original não foi concluída por indisponibilidade na obtenção do arquivo de trabalho; Registro_Novo_Ciclo_Frontend.md registra as decisões novas sem substituir silenciosamente o original.
