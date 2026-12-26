# Frontend — visão inicial

**Estado:** direção visual e funcional acordada em alto nível; migração para React aprovada em 2026-12-03 e React + Vite como base aprovados em 2026-12-05; TypeScript, Docker, SPA modular e Domain-Based + Layered confirmados em 2026-12-05; React Router, Zustand, TanStack Query e camada de comunicação centralizada confirmados em 2026-12-05; PixiJS e composição da engine, ferramentas, sistema espacial e histórico inicial aprovados em 2026-12-05 (FE-008 a FE-012); componentização, estilização, primitivas de interface e Design System aprovados em 2026-12-05 (FE-013 a FE-016); sem especificações de componentes ou plano de refatoração.

## Experiência central

Importar uma imagem, definir largura e altura, configurar a grade e iniciar a edição ou apresentação sem etapas desnecessárias. O mapa é o elemento central. Não construir editor de tiles ou desenho de mapas do zero.

O mestre pode editar o cenário enquanto uma sessão está ativa, inclusive abrir outro cenário, preparar conteúdo e decidir quando apresentá-lo. O jogador recebe uma interface proporcional às permissões concedidas.

## Identidade visual

Referência escolhida: conceito 8 — Estúdio Dockável, inspirado em editores profissionais. Preservar a organização lateral e reduzir a poluição visual. A direção estética é escura, com superfícies contínuas, hierarquia clara e destaque discreto. Violeta, medidas e demais tokens são propostas, não decisões finais.

```text
┌───────────────────────────────────────────────────────────┐
│ Menu global / mundo / ações / estado da sessão             │
├─────┬─────────────┬─────────────────────┬─────────────────┤
│Tools│ Explorador  │ Abas de cenários    │ Inspetor        │
│     │ Cenas       │                     │ contextual      │
│     │ Assets      │      Tabuleiro      │                 │
│     │ Atores      │                     │                 │
│     │ Camadas     │                     │                 │
├─────┴─────────────┴─────────────────────┴─────────────────┤
│ Status / dimensões / coordenadas / zoom                    │
└───────────────────────────────────────────────────────────┘
```

Explorador, ferramentas, camadas, inspetor, status e abas constituem a organização de referência. Chat, turnos, dados e participantes podem ocupar painéis conforme o contexto. Posições dos elementos da interface inicialmente fixas; movimentação, reorganização e demais preferências de layout permanecem possibilidades futuras, não requisitos aprovados. A referência visual Estúdio Dockável não implica docking implementado.

## Capacidades da interface

- Configurar mapa, grade, dimensões, escala, cor, espessura e opacidade.
- Tabuleiro em perspectiva superior, com zoom e deslocamento horizontal/vertical, sem rotação livre em 360 graus. Cada jogador controla sua própria visualização, respeitando a névoa e informações ocultas; não implementar centralização forçada pelo mestre.
- Marcações compartilhadas no tabuleiro (ping), mantidas até remoção manual, sem expiração automática. Permissões de criação/remoção, aparência e persistência entre sessões ainda abertas.
- Inserir e mover tokens, objetos, marcadores e zonas; vincular objetos a outros cenários.
- Gerenciar recursos/HP, descrição de habilidades, custos, rolagens e condições simples. Mestre e jogador podem ajustar HP e energia do ator delegado; jogador pode ativar suas habilidades a qualquer momento, com custos e rolagens configurados executados automaticamente pelo backend, sem bloqueio automático por turno.
- HUD coletivo inspirado visualmente em Left 4 Dead: retrato de cada personagem do grupo, com uma barra de vida e outra de energia. Jogadores podem consultar esses recursos do grupo; recursos dos inimigos ocultos por padrão. O HUD é composto automaticamente pelos personagens atribuídos aos jogadores e atualizado conforme as atribuições mudam. O mestre escolhe as cores das barras e pode ocultar/reexibir o HUD coletivo. Ao atingir 0 de HP, o retrato fica em escala de cinza com um X vermelho sobreposto; não bloquear movimento ou habilidades por essa condição. Ao clicar no retrato, jogadores podem consultar atributos dos personagens do grupo, mas só acessar as habilidades do próprio ator delegado, inclusive ativando-as diretamente pelo HUD. O mestre pode consultar todas. Preservar o modelo genérico de recursos Homebrew; vinculação das barras a detalhar.
- Controle exclusivo de um ator por jogador e um jogador por ator, por atribuição do mestre. Habilitar movimentação pelo mouse ou toque somente quando autorizada pelo mestre, respeitando as restrições operacionais de movimento e turnos quando ativas.
- Aplicar névoa coletiva, compartilhada por todos os jogadores, revelação e efeitos visuais de cenário (chuva, fogo, gelo, vento etc.); detalhamento de efeitos durante o desenvolvimento.
- Alternar entre cenários abertos, sem confundir edição local, apresentação pública e localização dos personagens.
- Mostrar chat público, dados, participantes e autoridade delegada; histórico híbrido persistente, sem mensagens privadas entre jogadores. Rolagens secretas do mestre não aparecem na interface dos jogadores.
- Organizador opcional de turnos: barra lateral compacta com retratos dos atores, inspirada visualmente na barra de mobilidade de Black Clover Mobile, sem importar a mecânica de mobilidade. Mostrar ator atual e próximos; mestre organiza/avança a ordem, jogador pode encerrar o próprio turno. Arraste e animações são propostas, não requisitos aprovados.
- Salvar manualmente alterações de edição do cenário e alertar ao tentar sair com alterações não salvas. Ctrl+Z/Ctrl+Y para operações aplicáveis do mestre; alcance e duração do histórico ainda abertos.
- Permitir ao mestre utilizar o mundo sozinho ou disponibilizar link temporário; ingresso de convidados apenas com nome. Conta global permite criar mundos e integrar outros por convite de inscrição. Jogadores permanentes podem consultar fichas e conteúdo previamente autorizado fora de partidas; ver [SEC-001](../architecture/security-decisions.md).
- Permitir que o mestre prepare conteúdo sem revelar informações privadas. A interface não substitui autorização do backend.

## Base existente e direção técnica

O levantamento anterior do frontend (DISCOVERY-001) registrou Vue 3, TypeScript, Pinia, Vuetify, Vite e renderização híbrida DOM/CSS/SVG/Canvas 2D. O tabuleiro atual é image-first com grade configurável. O levantamento foi estático; não comprova todos os comportamentos em navegador.

A direção anterior de manter Vue, Pinia e Vuetify foi revista pela decisão FE-001 abaixo. O protótipo existente permanece referência funcional, não a stack definitiva. Separar documento, interação, viewport e workspace; unificar coordenadas e comandos. O layout deve poder mudar sem alterar posições lógicas nem perder o estado do mapa. A renderização de partículas, animações e câmera deve ser local, sincronizando somente os dados necessários.

O levantamento anterior encontrou erros de tipagem, inconsistências de zoom/arraste/medição, camadas incompletas, exportação parcial e ausência de testes identificados. Esses pontos são contexto para futura validação, não uma ordem de execução nem garantia de que permanecem inalterados.

## FE-001 — Migração para React

**Data:** 2026-12-03  
**Estado:** decisão aprovada pelo responsável para evolução do frontend; implementação ainda não autorizada.

### Decisão e motivação

Substituir Vue 3 por React como framework principal do novo frontend e retirar Vuetify da stack de destino. Preservar a identidade visual Estúdio Dockável, a experiência image-first e os acordos de produto existentes. TypeScript e Vite foram indicados como direção de continuidade nesta decisão; Vite foi confirmado posteriormente em FE-002 e TypeScript em FE-003.

A decisão não decorre de incapacidade técnica do Vue. Os motivos são a valorização profissional e empregabilidade pretendidas pelo responsável, o ecossistema de computação gráfica associado ao React/Three.js e a necessidade de reconstruir partes relevantes do protótipo para atender à arquitetura e às funcionalidades do Aether. Não há benchmark que comprove superioridade de desempenho de um framework sobre o outro neste projeto.

### Base existente e transição

O repositório [Tabletop-Frontend](https://github.com/CarlosVLemos/Tabletop-Frontend), analisado estaticamente no commit [86361ab](https://github.com/CarlosVLemos/Tabletop-Frontend/commit/86361ab2f6e3fa54124f0e71941d5f9265f1fd8c), continua sendo referência funcional. O levantamento identificou componentes de tabuleiro, grade, movimentação, régua, camadas, névoa, diálogos, atalhos e histórico inicial. Identificou também acoplamento de estado, hipóteses específicas de D&D e criação de elementos DOM por célula da grade. Não houve execução ou benchmark nesta análise.

Preferir reaproveitamento seletivo de comportamentos, algoritmos e aprendizados, em vez de tradução literal dos componentes Vue. A extensão da reutilização, a organização do repositório e a estratégia efetiva de migração serão decididas posteriormente. Não apagar, renomear ou modificar o protótipo nesta etapa.

### Stack complementar (decisões e candidatas)

| Responsabilidade | Decisão ou direção em avaliação |
|---|---|
| Linguagem e build | TypeScript aprovado em FE-003; Vite aprovado em FE-002 |
| Navegação | React Router em Data Mode, aprovado em FE-005 |
| Estado local e compartilhado | React nativo e Zustand, aprovados em FE-006 |
| Estado remoto | TanStack Query, aprovado em FE-006 |
| Componentes e estilo | Radix Primitives, shadcn/ui seletivo, Lucide, Tailwind CSS, CSS Variables e CSS próprio; aprovados em FE-013 a FE-016 |
| Renderização 3D | Three.js, React Three Fiber e Drei |
| Renderização do tabletop | PixiJS aprovado como escolha inicial em FE-008; Three.js alternativa condicionada |
| Testes | Vitest e Playwright como candidatos |

As decisões FE-005 e FE-006 aprovam as bibliotecas de navegação e estado indicadas acima. PixiJS foi escolhido em FE-008; componentização, bibliotecas de interface e estilização foram consolidadas em FE-013 a FE-016. A stack complementar foi aprovada posteriormente em [TECH-005/006/008](../architecture/tech-decisions.md): Axios, WebSocket nativo, React Hook Form, Zod, npm, Vitest, React Testing Library, Playwright, ESLint, Prettier e geração incremental de contratos. Versões e configurações continuam em avaliação. A [IDEA-001](../ideas.md#idea-001--área-de-personagens-e-entrada-imersiva-no-mundo) permanece uma ideia de produto, não requisito de MVP.

### Diretriz de arquitetura e custos aceitos

React deve atuar como camada de interface, não aprisionar o núcleo do domínio. Conforme a diretriz aprovada em FE-004, preservar em TypeScript independente do framework, quando viável, geometria, transformações espaciais, comandos, histórico reversível e contratos de domínio. Manter atualizações de alta frequência da câmera, partículas e renderização fora do estado reativo global quando possível. O servidor continua autoridade sobre estado compartilhado e permissões.

O responsável aceita a perda de reaproveitamento direto de componentes Vue, a reconstrução de partes do frontend, a curva de aprendizado, a responsabilidade adicional por renderizações/efeitos e a manutenção de componentes visuais próprios. A escolha inicial do renderizador foi consolidada em FE-008; estratégia de transição, bibliotecas complementares, métricas e testes seguem abertas.

## FE-002 — React + Vite como base do frontend

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar React + Vite como base do novo frontend do Aether, consolidando FE-001. TypeScript foi confirmado em FE-003. Não adotar Next.js como framework de base nesta etapa.

A aplicação é predominantemente interativa no navegador, com backend Go independente responsável por regras oficiais, autorização, persistência e comunicação REST, GraphQL e WebSocket. Não há necessidade identificada de SSR ou de um runtime Node.js permanente para o núcleo do produto. A escolha privilegia simplicidade de build, implantação e manutenção na VPS, sem presumir vantagem de FPS ou desempenho não medida.

A direção de implantação, confirmada em FE-003, é um frontend SPA compilado em arquivos estáticos e servido em container Docker na VPS. Node.js pode ser usado no build sem permanecer no runtime de produção. Servidor de arquivos (por exemplo, Nginx), fallback de rotas, proxy, imagens base, Dockerfile e orquestração definitiva serão detalhados posteriormente. A decisão não autoriza provisionamento.

Bibliotecas e frameworks complementares podem ser adotados conforme problemas concretos, sem impor um framework full-stack. A organização por domínio e camadas foi aprovada em FE-004; navegação, estado e camada de comunicação foram posteriormente aprovados em FE-005 a FE-007. Organização física, bibliotecas de transporte, componentes concretos e testes continuam em avaliação; renderizador inicial definido em FE-008 e estratégia de componentização em FE-013 a FE-016. A preferência por agrupamento de páginas inspirado nos Route Groups do Next.js foi preservada em FE-005, sem impor estrutura física definitiva.

A separação entre página/interface, núcleo do tabletop e renderização permanece diretriz de arquitetura: não concentrar algoritmos de movimentação, renderização e combate na página do tabuleiro. O backend mantém a autoridade sobre regras e estado compartilhado. A separação foi consolidada em FE-004 e aprofundada em FE-008 a FE-012; contratos concretos permanecem abertos.

Next.js não foi descartado por impossibilidade de uso com Docker; seu modo standalone e exportação estática são alternativas existentes. A escolha é contextual, evitando recursos de servidor e complexidade operacional que não se justificam inicialmente no Aether.

## FE-003 — TypeScript, Docker e SPA modular

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Confirmar TypeScript como linguagem do frontend e Docker como modelo de implantação na VPS. React + Vite permanece a base aprovada. Adotar uma única SPA modular, com renderização predominantemente no cliente (CSR) e navegação interna.

A alternativa MPA foi considerada e descartada para a aplicação inicial: a troca convencional de documentos pode encerrar o contexto JavaScript, exigindo reconstrução do estado, reconexão e reinicialização do runtime gráfico. Preservar, quando necessário, o contexto do tabletop durante a navegação interna, incluindo edição não salva, histórico aplicável e conexão ativa. A SPA não garante essa preservação automaticamente; o ciclo de vida dos módulos deverá ser definido.

Utilizar carregamento sob demanda e code splitting para evitar carregar todas as funcionalidades no início. Liberar recursos gráficos, assinaturas e conexões quando deixarem de ser necessários. Não presumir que todos os módulos devam permanecer montados ou em memória. O fallback de rotas, a estratégia de carregamento e os detalhes do Docker permanecem abertos; Docker Compose e Nginx não são imposições desta decisão.

## FE-004 — Domain-Based + Layered

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Organizar o frontend prioritariamente por domínios, com separação em camadas dentro de cada domínio conforme suas necessidades. Manter próximas as responsabilidades relacionadas, evitando uma divisão exclusivamente horizontal por tipo de arquivo em toda a aplicação. Não impor a mesma quantidade de camadas ou diretórios a todos os módulos. Feature-Based pode ser utilizado seletivamente como subdivisão interna, sem obrigatoriedade de Feature-Sliced Design ou outra metodologia formal.

Separar páginas e composição da interface das funcionalidades e integrações. Preservar a preferência por agrupamentos de páginas inspirados nos Route Groups do Next.js, sem determinar nomes físicos ou estrutura definitiva; a biblioteca e o mecanismo de registro foram escolhidos em FE-005.

O tabletop deve separar explicitamente núcleo, renderização, coordenação de operações e apresentação. O núcleo deve ser independente de React e do renderizador quando viável, preservando geometria, transformações espaciais, movimentação local, comandos e histórico aplicável. O renderizador representa o estado visual; a interface React compõe a experiência e consome funcionalidades. A página do tabuleiro não deve concentrar as engines de renderização, movimentação ou combate, problema relatado pelo responsável no protótipo anterior. O backend Go permanece autoridade sobre regras oficiais, permissões e estado compartilhado.

Exemplo ilustrativo, não estrutura obrigatória:

```text
src/
├── app/
├── pages/
│   ├── (auth)/
│   ├── (dashboard)/
│   └── (tabletop)/
├── modules/
│   ├── auth/
│   ├── worlds/
│   ├── assets/
│   └── tabletop/
│       ├── presentation/
│       ├── application/
│       ├── core/
│       ├── renderer/
│       └── infrastructure/
├── shared/
└── main.tsx
```

Fronteiras da engine, direção de dependências e renderizador inicial foram aprofundados em FE-008 a FE-012; componentização foi consolidada em FE-013 a FE-016; contratos concretos permanecem em estudo. Navegação, gerenciamento de estado e comunicação foram consolidados em FE-005 a FE-007. Não há autorização de implementação.

## FE-005 — Navegação explícita com React Router

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar React Router em Data Mode, com registro central e explícito das rotas, inspirado no Vue Router. O registro deve permitir localizar URLs, páginas, layouts e requisitos de navegação sem percorrer a árvore de arquivos. Não utilizar File-Based Routing automático como mecanismo principal. Preservar a organização das páginas em grupos inspirados no Next.js (por exemplo, `(auth)`, `(dashboard)` e `(tabletop)`), sem vincular automaticamente os nomes dos diretórios às URLs.

Utilizar rotas e layouts aninhados e carregamento sob demanda, preservando seletivamente o contexto do mundo ativo nas transições internas. O registro central pode compor declarações menores quando necessário, sem concentrar a lógica dos módulos. Proteções de navegação no cliente servem à experiência de uso, não substituem autenticação ou autorização do servidor. URLs definitivas, política de acesso, carregadores e nomes físicos permanecem abertos.

## FE-006 — Gerenciamento de estado por responsabilidade

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar mecanismos nativos do React para estado local de interface, Zustand para estado compartilhado do cliente e TanStack Query para dados remotos consultados. Não adotar Redux inicialmente. Manter stores e integrações próximos dos respectivos domínios e camadas, evitando um depósito global de regras e informações.

| Categoria | Responsabilidade inicial |
|---|---|
| Interface local | React nativo (estado, reducers e contexto conforme necessidade) |
| Interface compartilhada | Zustand, com seletores e stores delimitados por contexto |
| Dados remotos consultados | TanStack Query, com funções de consulta REST ou GraphQL |
| Mundo ativo sincronizado | Store dedicado, com ciclo de vida associado ao mundo aberto; preferir Zustand vanilla na integração, independente dos componentes React |
| Edição e histórico aplicável | Núcleo do tabletop, separado do estado confirmado |
| Estado gráfico de alta frequência | Runtime de renderização, sem atualização global reativa a cada frame |
| Navegação | Router e URL, quando pertinente |

O backend Go mantém a autoridade oficial sobre o estado compartilhado. O cliente representa apenas dados autorizados e distingue estado confirmado, alterações locais e operações pendentes. Stores não substituem casos de uso nem devem concentrar algoritmos de domínio; o núcleo não precisa depender diretamente de Zustand. Definir um proprietário para cada informação, derivar visualizações e evitar caches mutáveis concorrentes (inclusive entre Zustand e TanStack Query). Atualizações devem ocorrer por operações explícitas, com fluxo previsível; utilizar confirmação prévia ou atualização otimista conforme a natureza da operação, sem apresentar resultados oficiais não confirmados como definitivos. SYNC-001 a SYNC-006 aprovam persistência de ações oficiais, snapshots/deltas autorizados e reconciliação conforme operação. Contratos, invalidação, reconexão, ordenação e limites do histórico ainda exigem detalhamento. Preservar salvamento manual e demais acordos de produto.

## FE-007 — API Client Layer, fachada e fronteira pública

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Centralizar a descoberta de endpoints e operações de comunicação em registros e uma API Facade, com métodos nomeados e tipados (por exemplo, `api.worlds.get(id)`). Manter clientes de transporte compartilhados para REST, GraphQL e WebSocket e implementações específicas nas camadas de infraestrutura dos domínios. Páginas e componentes não devem espalhar URLs, credenciais, cabeçalhos ou lógica de transporte; preferir operações de aplicação e métodos encapsulados. A fachada compõe interfaces públicas de módulos, não é um serviço monolítico de lógica. Preservar a direção de dependências e evitar ciclos entre composição da fachada e clientes compartilhados. Axios e WebSocket nativo foram aprovados em TECH-005; contratos, nomes de arquivos e distribuição concreta de operações seguem abertos.

Exemplo de pontos de descoberta (ilustrativo): `routes.tsx` para navegação, `endpoints.ts` para endereços públicos, `api/index.ts` para composição dos métodos e `worlds.api.ts` para implementação de chamadas do domínio. Estes pontos centrais não precisam concentrar todas as declarações em um único arquivo físico conforme a aplicação crescer.

Encapsular chamadas não é ocultá-las: URLs e operações executadas no navegador são observáveis, inclusive em DevTools. Minificação não é controle de acesso. Não introduzir um BFF adicional ou runtime Next.js apenas para ocultar endpoints. Adotar reverse proxy como fronteira pública HTTPS/WSS e rede privada Docker para backend e banco, restringindo exposição direta e encaminhando apenas interfaces públicas necessárias (REST, GraphQL e WebSocket). Endpoints exclusivamente internos não devem ser publicados. O proxy não substitui autorização no Go. Nginx é uma opção, não produto definitivamente escolhido.

Segurança deve permanecer efetiva mesmo quando todos os endpoints públicos forem conhecidos: validar autenticação, tenant, sessão, permissões e autoridade a cada operação, inclusive mensagens WebSocket; filtrar dados ocultos antes do envio; manter segredos exclusivamente no servidor; prever rate limiting, proteção contra XSS e CSRF conforme o mecanismo de sessão, limites de consultas GraphQL e controle de acesso a recursos. Cookies HttpOnly e Secure foram escolhidos posteriormente em [SEC-002](../architecture/security-decisions.md), com autenticação stateful; SEC-007 aprovou proteção CSRF por token associado à sessão, enviado pelo API Client e validado no Go; detalhes de sessão e configuração permanecem em avaliação. Definir posteriormente topologia, política de exposição, TLS, credenciais, CORS, limites, mecanismos de sessão e testes de segurança. SEC-011 a SEC-013 aprovam contratos de aplicação de exposição pública HTTPS/WSS, configuração por ambiente e ausência de segredos privilegiados no frontend. Topologia e configuração operacional permanecem parcialmente aprovadas, pendentes de levantamento da VPS existente. Nenhum ambiente foi provisionado por este contrato e nenhuma garantia de segurança foi validada.

## FE-008 — PixiJS como renderizador inicial do tabletop

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar PixiJS como renderizador principal inicial do tabuleiro, com um único adaptador gráfico em produção no primeiro corte. A escolha privilegia a composição 2D, sprites, máscaras, camadas e referências reutilizáveis identificadas em Tableloom e Atlas VTT. Não representa superioridade de desempenho comprovada. Three.js permanece alternativa de revisão caso um requisito concreto de profundidade ou uma limitação essencial do Pixi justifique a mudança; poderá atender experiências 3D independentes, carregadas sob demanda quando entrarem no escopo. Não construir dois adaptadores antecipadamente nem introduzir outra engine no mesmo tabuleiro sem necessidade demonstrada. Pixi Viewport é candidato condicionado à compatibilidade e aos testes de interação. Versões, API gráfica efetiva e desempenho em dispositivos-alvo permanecem por validar.

## FE-009 — Composição e independência da Aether Engine

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Construir uma engine especializada em edição, apresentação e interação de cenários RPG, não uma engine gráfica universal. Preservar FE-004: núcleo TypeScript independente de React, Zustand, PixiJS, Three.js e transporte, com documento lógico, IDs, coordenadas, geometria, grade e operações reversíveis aplicáveis. A sessão do editor coordena ferramentas, seleção, rascunho, histórico e operações de aplicação; React monta a experiência e observa apenas o estado necessário à interface. Uma projeção visual derivada alimenta o adaptador gráfico, sem instâncias de Sprite, Container ou Object3D no documento persistido. Recursos gráficos, partículas e atualizações por quadro pertencem ao runtime. A API Facade mantém a fronteira de comunicação e o Go permanece autoridade oficial.

Incorporar capacidades externas por bibliotecas especializadas, adaptação de trechos compatíveis ou reprodução de técnicas, com pontos internos explícitos e revisão de procedência, licenças, avisos e dependências. Não aprovar automaticamente todos os candidatos da pesquisa, nem criar framework próprio, abstração gráfica universal ou API pública de plugins. Contratos, nomes físicos e granularidade dos módulos são evolutivos; não exigir classes ou interfaces artificiais.

## FE-010 — Tool Registry, Tool Manager e ciclo de interação

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar registro explícito de ferramentas e gerenciador por viewport para seleção da ferramenta ativa, ativação/desativação, distribuição de input, captura e cancelamento de gestos. Manter um gesto de edição capturado por vez, identificar seu ponteiro e normalizar mouse, caneta e toque; atalhos respeitam foco e campos de texto. Cancelar e limpar prévia em Escape, perda de captura, troca de ferramenta ou cenário e desmontagem. A política inicial de cancelar a edição em prévia ao iniciar pinça com segundo dedo é candidata a validação. A confirmação usa a amostra final do gesto, independentemente de prévia pendente.

Ferramentas contínuas produzem prévia e intenção ao concluir; ações instantâneas podem compartilhar operações de aplicação entre botão e atalho sem implementar ciclo de gesto. Contextos estreitos fornecem coordenadas, consultas de seleção, prévia e despacho de intenção; ferramentas não dependem diretamente de URLs ou objetos gráficos. Separar prioridade de interação da ordem de desenho e da visibilidade autorizada. Definir precedência explícita e testável para alças, tokens, objetos e demais elementos conforme ferramenta ativa. A adição de ferramenta não deve exigir alterações desnecessárias no núcleo ou na página do tabuleiro. Contratos TypeScript da pesquisa são exemplos candidatos, não APIs congeladas.

## FE-011 — Sistema espacial, composição gráfica e gerenciamento de recursos

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Distinguir coordenadas de tela (pixels CSS), mundo (unidades contínuas) e grade (índices derivados). Zoom e densidade de pixels não alteram escala em metros. Preservar câmera superior individual, zoom e pan, calibração de mapa importado, origem e espaçamento de grade, escala independente e snap quando solicitado. Começar com seleção geométrica simples; indexação espacial e detecção automática de grade dependem de necessidade observada. Alças podem manter tamanho visual constante em tela. Regras de movimento e distância oficiais permanecem no Go.

Organizar a projeção em mapa base, grade, salas e zonas, objetos e tokens, efeitos ancorados, névoa coletiva, marcadores, ferramentas e efeitos ambientais, com interface React em espaço de tela. Ordem de desenho, prioridade de interação e visibilidade autorizada são políticas distintas; a ordem específica depende da visão e do efeito. Não enviar dados, eventos ou referências de assets privados a participantes não autorizados. Máscara gráfica não é barreira de segurança: pixels de uma imagem integral entregue ao cliente permanecem acessíveis. SEC-010 registra névoa visual como limitação inicial conhecida; avisar o mestre e não incluir conteúdo que exija sigilo real em pixels enviados integralmente a participantes não autorizados. Recortes/segmentação ou composição no servidor são evolução; política definitiva permanece aberta.

Manter recursos gráficos associados a IDs, compartilhar texturas quando apropriado dentro do escopo de acesso e liberar referências, listeners, efeitos e carregamentos obsoletos na troca de cenário. Impedir que carregamentos tardios contaminem outra montagem. Renderizar sob demanda por invalidação quando a cena está estática e continuamente enquanto animações ou efeitos exigirem, agrupando atualizações por quadro. Medir atividade em repouso, frame time, memória, troca de cenário e toque em dispositivos-alvo; não presumir consumo zero.

A primeira fatia pode usar névoa retangular com máscara derivada, régua local e efeito de chuva para validação. Isso não reduz o escopo funcional já aprovado. Polygon Clipping, RBush, efeitos avançados e outras dependências ficam condicionados a necessidade concreta; iluminação por obstáculos e visão individual não são promovidas a requisitos. Representação persistente da névoa, detalhes das camadas, recursos e métricas permanecem por validar.

## FE-012 — Comandos, prévias e histórico de edição

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Separar gesto transitório, prévia local, intenção tipada e operação confirmada. Não gravar cada movimento do ponteiro como operação oficial. Cancelamento descarta prévia sem entrada de histórico; conclusão de gesto de edição pode agrupar alterações reversíveis em uma única entrada. Ações locais e compartilhadas seguem fronteiras distintas. Manter rascunho e histórico local por cenário, separados do estado confirmado e do cenário apresentado; preservar salvamento manual, aviso de alterações não salvas e apresentação explícita.

No primeiro incremento, Ctrl+Z/Ctrl+Y cobre edições ainda não salvas do rascunho, com inversas ou valores anteriores necessários e invalidação do redo após nova edição. Essa limitação é inicial, não regra definitiva de produto: alcance após salvar, duração do histórico e undo publicado permanecem abertos. Não confundir salvar com apresentar. Se adotada reversão publicada, será nova operação autorizada, atômica, com verificação de conflito sobre o dado afetado e retry idempotente, sem restaurar snapshots que apaguem mudanças independentes.

Operações ao vivo exigem validação do Go e reconciliação com estado autorizado; rejeição descarta prévia pendente e conserva estado confirmado. Alterar posição não deve sobrescrever HP. Versão esperada do cenário no save é estratégia candidata; granularidade de versões, IDs de operação, conflitos, ordenação, retries, reconexão e momento de persistência das ações ao vivo serão detalhados na discussão de sincronização e consistência. Não introduzir Event Sourcing global ou CQRS completo.

### Referências e encerramento da pesquisa

A [pesquisa da engine](engine-research.md) e a [proposta final de composição](engine-composition-proposal.md) fundamentam FE-008 a FE-012. A exploração geral da engine está encerrada; novas investigações devem responder a problemas concretos de implementação. A sequência sugerida (mapa, grade, câmera, seleção; régua, arraste e undo local; névoa e confirmação autorizada; efeito de referência) orienta validação incremental, não constitui plano formal nem autorização de implementação. Não houve benchmark ou instalação de dependências.

## FE-013 — Componentização por domínio e componentes compartilhados

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Preservar Domain-Based + Layered (FE-004). Componentes genéricos de interface pertencem à área compartilhada (por exemplo, `shared/ui/`); componentes com semântica, comportamento ou composição específicos de uma funcionalidade permanecem na apresentação do respectivo domínio. Páginas compõem funcionalidades e layouts, sem concentrar regras ou mecanismos da engine. Componentes compartilhados não devem depender de domínios específicos. Promover componentes para a área compartilhada quando houver generalidade ou reutilização justificável, evitando abstrações antecipadas e depósitos genéricos de componentes.

Aplicar princípios de composição do Atomic Design, sem impor classificação rígida em átomos, moléculas e organismos ou diretórios obrigatórios. Exemplos: Button, Input e Dialog genéricos compartilhados; inspetor de cenário, toolbar, HUD de combate e ordem de turnos no domínio correspondente. Estrutura física, nomes e granularidade são ilustrativos e evolutivos.

## FE-014 — Tailwind CSS, CSS Variables e CSS complementar

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar Tailwind CSS como mecanismo principal de estilização utilitária da interface React, CSS Variables para tokens semânticos e CSS próprio quando necessário a estilos especializados, animações ou composições que não se expressem adequadamente em utilitários. Integrar a configuração do Tailwind aos tokens do Design System, evitando fontes concorrentes para valores semânticos e repetição desnecessária de valores visuais. Não exigir que todo estilo seja expresso em Tailwind. A renderização do tabuleiro e seus recursos gráficos continuam sob responsabilidade do adaptador PixiJS (FE-008 a FE-011), sem impor CSS como mecanismo de estilização da cena. Versões, configuração e organização física serão definidas na implementação.

## FE-015 — Primitivas de interface e componentes adaptáveis

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar Radix Primitives como base inicial para comportamentos complexos de interface quando apropriado, incluindo diálogos, menus, popovers e gerenciamento de foco; utilizar shadcn/ui seletivamente como fonte de código de componentes adaptáveis à identidade do Aether e Lucide (Lucide React) para ícones da interface. Preferir componentes HTML nativos quando suficientes. Componentes incorporados passam a integrar o código do projeto, com responsabilidade pela manutenção, acessibilidade e atualização; não importar todo o catálogo indiscriminadamente nem impor sua aparência original. Construir componentes próprios quando as necessidades específicas do domínio ou do editor justificarem.

Não adotar inicialmente uma biblioteca visual completa como base obrigatória nem reproduzir manualmente comportamentos complexos já atendidos por primitivas adequadas. Verificar compatibilidade de versões, licenças, dependências, navegação por teclado, foco e acessibilidade no contexto real. A adoção das primitivas não constitui garantia automática de acessibilidade. Não houve instalação nem testes de integração.

## FE-016 — Design System próprio, semântico e incremental

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Construir o Design System do Aether incrementalmente, como conjunto próprio de fundamentos visuais, tokens, componentes reutilizáveis, padrões de interação e composição, independente das regras de domínio. Preservar a direção visual Estúdio Dockável, escura e com destaque discreto, sem fixar nesta decisão paleta, tipografia, medidas, logotipo ou identidade visual definitiva.

Manter CSS Variables como fonte dos tokens semânticos, integradas ao Tailwind e ao CSS complementar (FE-014). Distinguir valores primitivos, funções semânticas (superfícies, texto, destaque, bordas, estados de erro e sucesso etc.) e tokens específicos de componente apenas quando necessários. Definir progressivamente tipografia, espaçamento, bordas, sombras e movimento. Evitar espalhar valores fixos para papéis semânticos recorrentes. Cores e recursos configuráveis de RPG não se confundem com tokens globais da interface.

Padronizar feedback de carregamento e erro, validação de campos, confirmações de ações destrutivas relevantes, alterações não salvas, estados desabilitados, foco visível, navegação por teclado e comportamento de diálogos. Respeitar acessibilidade e contexto, sem impor confirmação indiscriminada. Manter convenções localizáveis para desenvolvedores e agentes de IA. Utilizar componentes compartilhados e primitivas selecionadas em FE-013 e FE-015; componentes específicos de domínio seguem as mesmas convenções sem perder sua responsabilidade funcional.

Criar fundamentos e componentes conforme necessidades reais das funcionalidades; não exigir catálogo completo antes do desenvolvimento. `shared/styles/` e `shared/ui/` são exemplos de organização. Storybook, pacote independente de componentes, múltiplos temas e personalização de temas não são requisitos iniciais. A possibilidade de evolução não implica implementar essas capacidades agora. Valores finais dos tokens, documentação visual detalhada, critérios e testes de acessibilidade permanecem por definir.

## Segurança da interface e dos transportes

Conforme [SEC-007 a SEC-010](../architecture/security-decisions.md), utilizar conteúdo textual seguro, escape contextual, não aceitar HTML arbitrário inicialmente, evitar sinks inseguros, integrar token CSRF ao API Client, respeitar CSP/CORS e não armazenar credenciais de sessão em stores do cliente. Conexões e dados WebSocket são autorizados no Go. URLs assinadas de assets são temporárias; não persistir como identidade de arquivo ou registrar em logs. Controles iniciais acompanham cada funcionalidade; Markdown avançado e processamento de mapas para proteção de pixels são evoluções condicionadas à necessidade. Configurações e testes não foram realizados.

## Stack complementar e sincronização — aprovação de 2026-12-05

Ver [TECH](../architecture/tech-decisions.md) e [SYNC](../architecture/sync-decisions.md). Axios encapsulado na API Facade para REST/GraphQL HTTP; WebSocket nativo para tempo real; npm com lockfile e npm ci; React Hook Form, Zod, Vitest, React Testing Library, Playwright, ESLint e Prettier; geração incremental de contratos. Separar estado oficial, rascunho, prévia e pendências; reconciliar snapshots e deltas autorizados, preservar edição manual e confirmação pelo Go. Não impor CRDT, Socket.IO ou replay persistente inicialmente. Não houve instalação ou testes.

## Pendências

Versões e validação experimental do renderizador, dependências complementares, representação persistente da névoa, entrega de imagens privadas, alcance do histórico após salvar, sincronização e consistência, valores definitivos dos design tokens, organização exata dos painéis de posição inicialmente fixa, permissões e ciclo de vida das marcações, resolução mínima, acessibilidade, componentes e stores definitivos, estratégia de testes, persistência local e comportamento de reconexão. Nenhuma implementação foi autorizada.

## Referência de dados e integração

As interfaces externas aprovadas em 2026-12-05 são REST, GraphQL e WebSocket, conforme [ADR-003](../architecture/backend-decisions.md). A distribuição inicial privilegia operações convencionais em REST, consultas personalizadas e relacionais em GraphQL e interação/sincronização em tempo real em WebSocket. A organização dos clientes e da fachada foi aprovada em FE-007; contratos, bibliotecas de transporte e divisão exata das operações permanecem abertos.

A [baseline de banco 0.1](../architecture/database/README.md) separa assets, objetos espaciais, definições reutilizáveis e instâncias de atores. O token é uma representação visual de uma instância; o mestre pode escolher a quantidade a inserir a partir de um modelo. A cor opcional dos recursos serve apenas à apresentação. A estrutura do banco não define diretamente os contratos de API.

## Entrega de recursos visuais

Utilizar cache HTTP privado quando autorizado e carregar assets conforme necessidade. WebSocket sincroniza estado e referências, não imagens. Ver [decisão de armazenamento e projeção de tráfego](../infrastructure/storage.md); estratégia final de URLs e cache permanece em discussão.


## FE-017 — Experiência inicial de identidade e acesso

**Data:** 2026-12-05. **Estado:** aprovado pelo responsável para formalização da 002-identidade-e-acesso do frontend.

Login e cadastro em português, ambiente imersivo compartilhado inspirado em MMORPGs clássicos: paisagem ampla de mundo fantástico, castelos, montanhas, névoa, céu e profundidade, movimento ambiental/câmera sutil. Alternar formulários sem recarregar a cena. Experiência imersiva obrigatória; 2D, 2.5D ou 3D real são alternativas, Three.js/React Three Fiber/Drei não são dependências obrigatórias. Preservar PixiJS como direção do tabletop. Formulários legíveis e funcionais independentemente da cena, fallback leve, movimento reduzido e recursos licenciados para uso pretendido. Após login explícito confirmado pelo Go, avançar rumo ao horizonte, atravessar túnel branco de energia e chegar à Home, com duração inicial de 2–3 segundos, opção de pular e sem repetição no refresh ou retorno com sessão válida. Falha gráfica não bloqueia acesso. Home substitui nome provisório Estúdio e é somente página autenticada de destino, sem dashboard, gerenciador de mundos ou outra funcionalidade de negócio.

Cadastro com username, display_name, e-mail, senha e confirmação; regras DB-021/SEC-014. Feedback durante preenchimento e consulta de disponibilidade com debounce; permitir colagem e gerenciadores de senha; PasswordInput com olhinho acessível, inicialmente oculto. Cadastro retorna ao login manual. Sem links ou telas de verificação/recuperação inoperantes enquanto envio de e-mails estiver adiado. Login por username/e-mail e senha, lembrar de mim, mensagens genéricas de credenciais inválidas, feedback de loading, erros e limites; evitar submissões duplicadas. Logout confirmado no servidor.

Rotas explícitas /, /login, /register e /home. Raiz redireciona conforme sessão; páginas públicas redirecionam sessão válida para Home sem animação, Home protegida redireciona ausência de sessão ao login. Não exibir conteúdo protegido durante verificação; falha de rede é estado indisponível recuperável, não ausência de sessão. Após logout/expiração limpar dados autenticados e impedir retorno a conteúdo protegido pelo histórico. Cookie HttpOnly é credencial, TanStack Query mantém dados da sessão sem duplicação em Zustand; CSRF em memória da comunicação, renovado na mudança de sessão; React Hook Form e Zod nos formulários, React local para transição, Zustand apenas se necessário para cena. Estados initializing, unauthenticated, authenticated, unavailable. API Facade centraliza seis endpoints REST de SEC-014; contratos detalhados dependem da spec do backend. Sem GraphQL/WebSocket. Respeitar FE-004 a FE-007 e FE-013 a FE-016. A direção Estúdio Dockável para futuro editor permanece independente do nome Home.


## FE-018 — Home e administração de mundos (2026-12-05)

Aprovado para 003. Home evolui de destino vazio da 002 para biblioteca visual de mundos próprios, direção escura e fantástica discreta, cards com capa única opcional/fallback, pesquisa, paginação, filtros ativos/arquivados e ação Novo mundo em diálogo. Nome obrigatório, sistema livre e descrição opcionais, seleção de capa na criação; criar mundo e enviar capa em operações separadas, redirecionar ao detalhe e permitir retry se capa falhar sem duplicar mundo. Rotas /home, /worlds/:worldId, /settings, /rules, /documents sob o mundo; autenticação e autorização no servidor, sem tenant visível. Detalhe, edição, arquivamento/restauração, exclusão definitiva com confirmação digitando nome, regras textuais privadas e ordenação; arquivos privados com upload/download/renomear/excluir, nome/formato/tamanho/data, contador n/10, PDF em nova aba via leitor do navegador e download alternativo. Sem PDF.js ou leitor próprio obrigatório; capa não é mapa/background. Sem quota acumulada. Não mostrar ações fictícias para futuras features. Reusar API Facade, Query, RHF/Zod, Design System e rotas explícitas; sem cópia do estado remoto em Zustand. Estados vazios, loading, erro recuperável, autorização, falha parcial, acessibilidade e responsividade. Não antecipar galeria, mapas, cenários, convites, editor ou IA.


## FE-019 — Biblioteca de assets (2026-12-06)

Aprovado para 004. Área independente acessível pela Home, privada do mestre e reutilizável entre mundos próprios. Rotas protegidas /assets e /assets/folders/:folderId; navegação por pastas/subpastas e breadcrumbs, visualização em grade/lista, pesquisa, filtros categoria e ativo/arquivado, paginação, prévia, download, renomear, mover, categorizar, arquivar/restaurar e excluir com confirmação. Categorias únicas Mapas/Tokens/Objetos/Ícones/Outros, sem semântica obrigatória na engine. Pastas vazias somente podem ser excluídas; conteúdo físico não substituível. Seleção múltipla e drag-and-drop, PNG/JPEG/WebP, prévia local, pasta/categoria, progresso e resultado individual, retry apenas de falhas conhecidas, concorrência limitada; sem envio em lote atômico. Limites técnicos do backend antes de habilitar; sem quota comercial. Separar capas/documentos da galeria. Biblioteca vazia sem tenant é estado válido. Reusar API Facade, Query, RHF/Zod, router explícito, Design System, cache isolado e URLs temporárias; acessibilidade e responsividade. Sem editor de imagens, tags, marketplace, compartilhamento entre mestres, consulta detalhada de uso, seletor de cenário efetivo ou engine nesta entrega.


## FE-020 — Gerenciamento de cenários (2026-12-06)

Aprovado para 005. Área de cenários dentro do mundo, rotas /worlds/:worldId/scenes, /:sceneId e /:sceneId/settings sob a coleção; lista visual, pesquisa, paginação, hierarquia, criação, edição, mapa opcional, importação via 004 ou escolha de asset existente, dimensões e calibração manual de grade quadrada (origem, tamanho, escala em metros, snap, visibilidade, cor, espessura, opacidade). Prévia leve SVG/Canvas sem elementos por célula, sem PixiJS até 006. Núcleo geométrico TypeScript puro reutilizável, sem dependência de React/renderizador/transporte. Salvar explicitamente com versão esperada; preservar rascunho e indicar conflito, alertar ao sair sem salvar. Arquivar/restaurar/excluir, confirmação de nome e bloqueio de filhos, mundo arquivado somente leitura. Reusar galeria 004 e API Facade/Query; não duplicar bytes ou estado remoto. GraphQL adiado; REST para todas as operações 005. Sem editor completo, objetos, camadas, névoa, sessão ou duplicação.

Priorizar avaliação do protótipo próprio Tabletop-Frontend, revisão 86361ab2f6e3fa54124f0e71941d5f9265f1fd8c, e referências Tableloom/PlanarAlly da pesquisa; adaptar comportamento e funções isoláveis após verificar procedência/licença, não migrar runtime Vue/Pinia/Vuetify. Corrigir divergência entre espaçamento visual reajustado e coordenadas do protótipo; não gerar DOM por célula nem importar regra D&D em pés. Ver pesquisa e proposta de composição.


## FE-021 — Fundação da Aether Engine (2026-12-06)

Aprovado para 006: estúdio privado do mestre, layout fixo inspirado em Estúdio Dockável (menus, ferramentas, explorador de cenas/assets, abas, tabuleiro, layers, inspetor e status), rota /worlds/:worldId/scenes/:sceneId/editor. PixiJS único adaptador gráfico, Pixi Viewport candidato condicionado a testes, núcleo TS puro e geometria 005, Editor Session por cenário, Tool Registry/Manager, History e Change Tracker separados, projeção derivada, API Facade/Query. Mapa/grade, câmera local pan/zoom/pinça, seleção simples/múltipla, arraste, resize, rotação, snap opcional, régua local, inserir/copiar/excluir objetos gráficos, camadas editáveis, visibilidade/opacidade/bloqueio e ordem. Mapa/grade estruturais; camada inicial Objetos. Abas do mesmo mundo com rascunhos independentes, um viewport ativo, aviso dirty ao fechar/sair, cancelar gestos e liberar recursos ao trocar. Sem docking dinâmico.

Ctrl+C/V de objetos no editor cria novos IDs e reaproveita assets ativos/ready; clipboard interno por sessão, validar escopo, preservar posições relativas, colar perto do ponteiro ou centro do viewport. Ctrl+V de imagem binária cria prévia pendente e importa via 004, categoria object inicialmente, associação só após confirmação; não salvar pendência, tratar falha/resultado incerto sem duplicação automática, permitir remover/retentar falha conhecida, upload confirmado permanece na biblioteca mesmo após undo/descarte. Não buscar URL textual/HTML; atalhos respeitam campos de texto, foco e gestos, controles acessíveis alternativos. Colagem de imagem depende de limites 004; copiar objeto arquivado já associado não cria nova referência válida.

Undo/redo local por cenário até save, uma entrada por gesto, sem histórico de pan/zoom ou cancelamento. Change Tracker consolida diferenças da base para PATCH incremental atômico com command_id e versão, separado do histórico, não enviar documento completo; GET snapshot. Save incerto preserva lote/ID, bloqueia novas mutações daquele rascunho até reconciliar; resposta não regride base. Sem GraphQL/WebSocket, sessão de jogadores, atores, portas, névoa ou efeitos nesta entrega. Revisar fontes fixadas da pesquisa, licenças e protótipo próprio; adaptar somente trechos úteis, sem Vue/DOM por célula. Medir 100/500/1000 objetos como cargas experimentais, frame time, repouso, memória e troca de cena/toque; não são quotas ou garantias. Renderização sob demanda, texturas compartilhadas por escopo, limpeza e cargas tardias protegidas.


## Revisão operacional — armazenamento e renderizador

INF-007/SYNC-008: limites candidatos compartilhados, Idempotency-Key por upload em 003/004 e consulta contextual de tentativa antes de qualquer retry incerto; 005/006 reutilizam a operação 004. Não inferir asset por nome; preservar estados pending/ready/failed/deleting/removed, não repetir automaticamente nem prometer recuperação após expiração. Atualizar allowlists e DTOs; sem persistir conteúdo privado. Na tarefa inicial PixiJS da 006, validar CORS e texturas reais assinadas, expiração, reutilização, mapa/grade, 100/500/1000 objetos, troca de cena, pan/zoom/toque e capacidade de textura do dispositivo; fallback recuperável, sem perder rascunho. Medição final continua necessária. Sem instalar ou testar nesta publicação.


## FE-022 — Contratos e transformação de background (2026-12-06)

AUD-005: 002 backend é fonte canônica dos seis contratos REST de identidade, DTOs, Problem Details, cookies, CSRF e normalização. Sincronizar frontend com [spec fixada](https://github.com/CarlosVLemos/Aether-Backend/blob/1e1c0d44d9ee4d2e7c489dcea96e1a03fce37f23/specs/002-identidade-e-acesso/spec.md), sem redesenhar autenticação. Contar pontos de código Unicode, não UTF-16; preservar senha e display_name, username ASCII minúsculo, email trim externo/minúsculas conforme Go. Validar fronteira e casos Unicode, sem alterar autoridade.

background_fit obrigatório no DTO e na persistência de scene.scenes: VARCHAR(20) NOT NULL DEFAULT 'contain', CHECK contain/cover/stretch. Na criação, ausência usa contain; PATCH e scene.update ausente preserva, null/valor desconhecido rejeitado; PUT background aceita background_fit opcional e preserva se ausente. Remover background preserva modo; sem mapa, modo permanece configurável sem efeito visual. Substituir imagem não altera dimensões/mode/grade silenciosamente. Mudança de modo é estrutural e versionada, incluída no fingerprint de save. Não armazenar escala/offset derivados; nenhuma tabela ou rota nova.

Núcleo geométrico TS puro compartilhado 005/006: resolveBackgroundTransform(sceneSize,imageSize,fit). Para dimensões positivas W,H e iw,ih (dimensões naturais validadas, orientação visual consistente), contain usa s=min(W/iw,H/ih), cover usa max, stretch sx=W/iw e sy=H/ih. Largura/altura projetadas iw*sx, ih*sy, deslocamentos (W-largura)/2 e (H-altura)/2. Alinhamento central, origem lógica superior esquerda; clip de imagem no retângulo do cenário, sem recorte físico do arquivo. Contain padrão, espaço excedente vazio; cover recorta visualmente, stretch deforma explicitamente. Mostrar seleção e prévia antes de salvar, sem mudança silenciosa. Grade, coordenadas de objetos, câmera e escala em metros independentes. Usar floats derivados sem arredondar persistência; rejeitar dimensões inválidas, fallback sem alterar configuração. SVG/Canvas e Pixi aplicam mesma transformação; teste de equivalência com paisagem/retrato/quadrado, sem mapa, troca de imagem, resize, zoom/DPR e todos os modos.


## FE-023 — Proteção editorial, clipboard e dependências (2026-12-06)

locked permanece booleano persistido de layer/object, proteção editorial local, não autorização nem precondição de mutação REST do owner. Selecionar, inspecionar e copiar permitido para conteúdo visível bloqueado; edição, transformação, exclusão, inserção/transferência em camada bloqueada impedidas na interação normal até desbloqueio explícito no rascunho. Desbloquear objeto exige camada desbloqueada; desbloquear camada permitido. Histórico aplica inversas de edições anteriormente autorizadas no contexto local, restaurando estado completo sem exigir novo desbloqueio manual; validar invariantes estruturais. Go aceita diferenças consolidadas independentemente de locked anterior, preservando autoridade, versão, escopo, integridade, arquivo e atomicidade. Remover LAYER_LOCKED/OBJECT_LOCKED do contrato 006, não confundir com locks transacionais ou permissões futuras de jogador.

Clipboard Dispatcher único para eventos reais de copy/paste no editor, respeitar foco textual/modal e gestos. Dados lógicos copiados ficam somente em memória por sessão/mundo, com nonce opaco aleatório por cópia; tentar escrever somente marcador em MIME personalizado no evento copy, sem IDs de entidades, URLs ou conteúdo privado. Não exigir permissão de leitura/escrita em background; sem fallback de texto comum contendo marcador. No paste, foco textual mantém comportamento nativo; imagem binária presente tem precedência sobre marcador, inclusive se inválida (rejeitar sem colar objeto antigo); aceitar somente PNG/JPEG/WebP validados e fluxo 004. Sem imagem, marcador exato da cópia atual e escopo vigente permite colar objetos; marcador ausente/desconhecido, texto, URL, HTML ou formato não suportado não insere nada. Não interpretar texto/HTML, não buscar URL remota. Se navegador não preservar marcador, ação explícita Colar objetos usa cópia interna atual; alternativa acessível de importar imagem por input. Não guardar cópia em storage, limpar ao trocar mundo/conta/logout; marcador não é credencial nem autorização. Revalidar assets/destino e permissões; IDs novos, posições relativas preservadas. Testar precedência, fallback, clipboard externo posterior, formato inválido, foco, escopo e navegadores suportados.

Change Tracker deriva diff tipado determinístico base→rascunho; colapsar repetidos e criar+excluir, incluir locked somente se valor final divergir, sem emitir desbloqueio/rebloqueio intermediário. Ordem continua necessária para referências: criar layers antes de objetos, mover/remover objetos antes de layer.delete, IDs novos estritos, sem operação após delete, pelo menos uma layer final, sem cascata. Testar apply(base,batch)=draft normalizado, inclusive objeto inicialmente/finalmente bloqueado com posição alterada e camada bloqueada com conteúdo alterado. History separado; nenhum documento completo, histórico ou bytes no PATCH. Reaplicação após conflito respeita proteção editorial atual e exige decisão explícita, não auto-merge. Save mantém versão, command_id, receipt, congelamento em incerteza e reconciliação.

Tarefas frontend 006: 014 mantém 007,010,012,013 e upload 004 habilitado; 015 depende 002,009–012; 016 depende 003,004,012,015. 014 e 015–016 são ramos independentes; 017/018 convergem. Núcleo/save reconhecem estado provisório de objeto sem asset confirmado e impedem salvar enquanto existir pendência no rascunho, testável com fixtures sem bucket. Não desabilitar esse guard; integração real clipboard/storage obrigatória para aceite final. Validar contrato do Go independentemente do upload quando possível.

## FE-024 — Refinamento da fundação do tabletop (2026-12-10)

As onze discussões de refinamento da 006 Frontend foram aprovadas pelo responsável. A [consolidação oficial](refinamento-006-frontend.md) detalha inventário, reaproveitamento, estúdio híbrido com galeria inferior, menus, ferramentas, integração 004, renderização, arquitetura, estado, desempenho e execução. Complementa FE-021–023 e FE-004–016 somente nos pontos refinados, preservando DB-030, contratos, segurança e isolamento. Marcações temporárias são locais e não persistidas; 18 tarefas e nove blocos, construção seguida de auditorias/correções e novos testes. Backend permanece encerrado em desenvolvimento com restrições externas; nenhuma rota ou tabela nova. Publicação documental autorizada, sem autorização de implementação, instalações ou homologação.

## Ideia futura — Castelo medieval interativo

**Data:** 2026-12-07  
**Estado:** proposta de experiência do frontend, vinculada à [IDEA-001](../ideas.md#idea-001--área-de-personagens-e-entrada-imersiva-no-mundo).

Explorar um castelo 3D compacto com cerca de cinco cômodos funcionais. A navegação seria por clique ou toque em portas ou pontos de interesse, com movimento guiado de câmera entre enquadramentos, sem caminhada livre por WASD. Dentro de cada sala, um objeto interativo abre a função correspondente na interface.

| Cômodo sugerido | Interação |
| --- | --- |
| Grande salão | Mesa de mapas para acessar mundos |
| Biblioteca | Livro ou púlpito para consultar regras e anotações |
| Galeria | Estantes para acessar mapas, tokens e outros recursos |
| Salão de guerra | Mesa de campanha para preparar ou retomar sessões |
| Alojamento | Escrivaninha para abrir fichas de personagens |

Primeiro recorte sugerido para avaliação futura: salão e biblioteca ligados por uma porta. Ao clicar nela, a câmera cruza a passagem e enquadra o púlpito. Ao clicar no livro, abre-se o painel de regras. Avaliar Three.js para essa experiência de navegação, mantendo o tabletop com PixiJS (FE-008).

Referências: [Dream Home](https://aditano.github.io/Dream-Home/) para a navegação guiada do menu Rooms (código GPL-3.0, referência de comportamento); [interior do Teranox](https://sketchfab.com/3d-models/complete-medieval-tiled-castle-interior-7c41daa4d30544279b13286402491da8) como modelo candidato (CC BY), com planta e enquadramentos a validar; [kit modular do Pedram Ashoori](https://sketchfab.com/3d-models/medieval-castle-modular-kits-interior-bde29c804d6247c59d29a2ade11e69bc) (CC BY) e [Modular Dungeon Pack do Quaternius](https://quaternius.com/packs/medievaldungeon.html) (CC0) como alternativas para montar o interior.

## Recorte 007 — Gerenciamento de atores

[Consolidação técnica aprovada](../consolidacao-tecnica-007-atores.md): domínio Actor independente, estado confirmado compartilhado por instância, biblioteca/ficha/inspetor, integração incremental PixiJS com tokens compostos e LOD opcional. Rascunhos provisórios por aba, sem duplicar estado RPG nos tokens. REST exclusivo; contratos e benchmarks pendentes. Sem autorização de implementação.

## Recorte 008 — Habilidades e dados (19/12/2026)

[Consolidação funcional](../consolidacao-funcional-008-habilidades-e-dados.md) e [técnica](../consolidacao-tecnica-008-habilidades-e-dados.md) aprovadas: biblioteca e editor de habilidades reutilizando assets, categorias/grupos livres, ficha e inspetor contextual, custos e expressões repetíveis, autocomplete @ por contexto de ator/token, painel lateral com rolagem avulsa e histórico; resultados oficiais efêmeros acima do token contextual após confirmação. Sem chat completo, dados 3D, motor de regras, jogador delegado ou WebSocket nesta entrega. Domínios Ability/Dice independentes, TanStack Query para dados remotos, Zustand para estado local, PixiJS para apresentação, sem HTTP no renderizador ou parser oficial duplicado. Preservar diferenciação estado confirmado/rascunho/provisório e undo/redo; impedir ativações oficiais de provisórios. Emenda 007 restringe atributos numéricos/recursos a inteiros, sem alterar geometria; representação de precisão do REST será detalhada. Segredos jamais dependem apenas de ocultação UI. Sem implementação autorizada.

## Recorte 009 — Modo de sessão e experiência de mestragem (25/12/2026)

[Funcional](../consolidacao-funcional-009-modo-sessao.md) e [técnica](../consolidacao-tecnica-009-modo-sessao.md) aprovadas. Três etapas: integridade/estabilidade, experiência e modo sessão; incorporar diagnósticos estáticos anteriores, confirmar hipóteses e preservar aceite. Refinar FE-024: uma ferramenta principal de seleção e navegação contextual, cursores, régua automática informativa, preservar ferramentas especiais, snap, gesto, undo/redo e foco. Reutilizar núcleo PixiJS/Query/Design System no Estúdio, Sessão e Apresentação independente local; HUD manual por participantes e turnos com retratos em barra vertical, linguagem visual própria do Aether. Visão geral operacional, regras/arquivos acessíveis, fichas via URL, notas, névoa manual, guardas de saída e otimizações seletivas. Estúdio mantém save manual, sessão confirma operações concluídas automaticamente; sem comandos por frame nem exposição privada à apresentação. Nenhuma implementação, spec executável, instalação ou homologação autorizada.
