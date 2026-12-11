# Prumo

Projeto autoral de desenvolvimento frontend para demonstrar a conferência de inventários: registrar contagens, revisar divergências e emitir relatórios locais.

O produto foi planejado para funcionar no navegador com dados fictícios e persistência local, sem backend ou integração com serviços remotos. Seu foco é praticar regras de negócio, componentes acessíveis, gerenciamento de estado e testes com Vue e JavaScript.

## Estado atual

Em desenvolvimento, na etapa PRU-002: preparação do ambiente.

A base Vue está criada, com Vite, Vue Router, Pinia e ferramentas de análise, formatação e testes. Os tokens do Design System estão presentes no código, mas ainda não foram aplicados à interface.

A aplicação ainda exibe a tela inicial do Vue. As rotas do produto, os fluxos de inventário, a persistência, os componentes e os relatórios serão implementados nas próximas etapas. Os testes existentes verificam somente a tela inicial.

## Problema e proposta

Durante uma conferência, é importante distinguir um produto ainda não contado de um produto cuja contagem foi zero. Também é necessário revisar diferenças e confirmar a gravação dos dados antes de encerrar um relatório.

O Prumo organiza esse processo em três etapas: contagem, revisão e encerramento. As regras previstas incluem:

- Diferenciar `null`, que representa uma contagem pendente, de `0`, que representa uma contagem válida.
- Exigir recontagem quando a contagem inicial divergir da quantidade esperada.
- Solicitar justificativa quando a diferença persistir após a recontagem.
- Invalidar a recontagem e a justificativa de um item quando sua contagem inicial for corrigida.
- Encerrar somente depois de validar e salvar os dados com sucesso.

## Escopo planejado do MVP

- Criar e retomar inventários a partir de um catálogo fictício local.
- Registrar contagens, pesquisar produtos e filtrar pendências ou divergências.
- Recontar itens e justificar diferenças.
- Persistir dados no navegador e tratar falhas de gravação ou recuperação.
- Encerrar inventários e consultar relatórios sem edição.
- Exportar relatórios em JSON, imprimir e remover inventários encerrados mediante confirmação.

Essas funcionalidades fazem parte do planejamento e ainda não estão disponíveis na aplicação.

## Tecnologias

| Tecnologia              | Responsabilidade                           |
| ----------------------- | ------------------------------------------ |
| Vue 3 e JavaScript      | Interface, componentes e lógica no cliente |
| Vite                    | Servidor de desenvolvimento e build        |
| Vue Router              | Navegação da aplicação                     |
| Pinia                   | Gerenciamento de estado                    |
| CSS e Custom Properties | Implementação do Design System Prumo Base  |
| Oxlint e ESLint         | Análise estática do código                 |
| Prettier                | Formatação dos arquivos                    |
| Vitest e Vue Test Utils | Testes unitários e de componentes          |
| Playwright              | Testes no navegador                        |

Node.js e npm são utilizados nas ferramentas de desenvolvimento, instalação, testes e build.

## Requisitos

- Git para obter e versionar o código.
- Node.js **24.24.0**, versão registrada no arquivo [`.nvmrc`](.nvmrc).
- npm; a versão utilizada na preparação do ambiente é 11.21.3.
- NVM, caso queira selecionar o Node pelos comandos abaixo.

## Instalação e desenvolvimento

Com o código disponível na máquina, abra um terminal na raiz do projeto.

```sh
nvm install
nvm use
npm ci
npm run dev
```

nvm install instala a versão registrada no .nvmrc, e nvm use a seleciona para o terminal atual. npm ci instala as dependências a partir do package-lock.json versionado.

Abra o endereço informado pelo Vite no terminal. Ao retomar o projeto em outro terminal, execute nvm use antes dos comandos npm. Se utilizar outro gerenciador de versões, selecione a mesma versão de Node registrada no .nvmrc.

## Comandos disponíveis

| Comando                      | Finalidade                                               |
| ---------------------------- | -------------------------------------------------------- |
| `npm run dev`                | Iniciar o ambiente de desenvolvimento                    |
| `npm run build`              | Gerar os arquivos de produção em dist/                   |
| `npm run preview`            | Conferir localmente o build já gerado                    |
| `npm run lint`               | Executar a mesma verificação de lint:check               |
| `npm run lint:check`         | Executar Oxlint e ESLint sem correção automática         |
| `npm run lint:oxlint`        | Executar somente o Oxlint                                |
| `npm run lint:eslint`        | Executar somente o ESLint                                |
| `npm run lint:fix`           | Aplicar as correções automáticas disponíveis nos linters |
| `npm run format:check`       | Verificar a formatação sem modificar os arquivos         |
| `npm run format`             | Aplicar a formatação do Prettier                         |
| `npm run test:unit`          | Iniciar os testes unitários no modo interativo           |
| `npm run test:unit -- --run` | Executar os testes unitários uma vez e finalizar         |
| `npm run test:e2e`           | Executar os testes do Playwright                         |

Os comandos de verificação ficam separados dos comandos que alteram arquivos. O .prettierignore exclui docs/ e package-lock.json da formatação automática; esses arquivos continuam versionados pelo Git.

## Verificações de desenvolvimento

```sh
nvm use
npm run lint:check
npm run format:check
npm run test:unit -- --run
npm run build
```

Para conferir o resultado do build:

```sh
npm run preview
```

### Testes no navegador

O Playwright está configurado para Chromium, Firefox e WebKit. Antes da primeira execução, instale os navegadores exigidos pela ferramenta:

```sh
npx playwright install
npm run test:e2e
```

Para executar apenas o projeto Chromium:

```sh
npm run test:e2e -- --project=chromium
```

Na configuração local, o Playwright inicia o servidor de desenvolvimento quando necessário. Em CI, a configuração utiliza o servidor de preview e requer um build prévio.

O cenário E2E atual verifica a página inicial do Vue. Os cenários de contagem, revisão, persistência e encerramento serão acrescentados durante a implementação; a configuração da ferramenta não comprova que esses fluxos já funcionam.

## Organização atual

| Local                | Conteúdo                                             |
| -------------------- | ---------------------------------------------------- |
| `src/main.js`        | Inicialização do Vue, Router e Pinia                 |
| `src/App.vue`        | Componente raiz, ainda com a tela inicial do Vue     |
| `src/router/`        | Configuração do roteador, ainda sem rotas do produto |
| `src/stores/`        | Store de exemplo do projeto inicial                  |
| `src/assets/styles/` | Tokens de design ainda sem aplicação na interface    |
| `src/__tests__/`     | Teste inicial de montagem do componente raiz         |
| `e2e/`               | Cenário inicial do Playwright                        |
| `public/`            | Arquivos estáticos públicos                          |
| `docs/`              | Especificações, referências visuais e planejamento   |

A estrutura prevista para as próximas etapas está descrita na [arquitetura frontend](docs/04_Frontend_Architecture_Prumo.md).

## Documentação do projeto

Comece pelo [índice da documentação](docs/README.md).

| Documento                                                       | Conteúdo                                               |
| --------------------------------------------------------------- | ------------------------------------------------------ |
| [Product Briefing](docs/01_Product_Briefing_Prumo.md)           | Problema, escopo, requisitos, regras e modelo de dados |
| [UX/UI Design](docs/02_UX_UI_Design_Prumo.md)                   | Fluxos, telas, estados e responsividade                |
| [Design System](docs/03_Design_System_Prumo.md)                 | Identidade, tokens e contratos de componentes          |
| [Frontend Architecture](docs/04_Frontend_Architecture_Prumo.md) | Organização, responsabilidades e decisões técnicas     |
| [Development Roadmap](docs/05_Development_Roadmap_Prumo.md)     | Tarefas, dependências e critérios de aceite            |
| [Git e GitHub](docs/06_Git_GitHub_Workflow_Prumo.md)            | Branches, commits e revisão                            |
| [Quality Assurance](docs/07_Quality_Assurance_Prumo.md)         | Cenários planejados e critérios de qualidade           |

## Natureza da demonstração

O Prumo é um projeto fictício de portfólio. O MVP foi definido para uma pessoa em uma aba operacional, com dados demonstrativos. Seu escopo não inclui atualização de estoques reais, sincronização, autenticação ou permissões de servidor.

A persistência em LocalStorage faz parte do planejamento. Quando implementada, ficará vinculada ao navegador e poderá ser perdida ao limpar seus dados; a exportação local será um recurso de apoio.

Autoria: **Bruno Neves**.
