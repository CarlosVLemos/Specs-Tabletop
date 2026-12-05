# Frontend — visão inicial

**Estado:** direção visual e funcional acordada em alto nível; migração para React aprovada em 2026-12-03 e React + Vite como base aprovados em 2026-12-05; TypeScript, Docker, SPA modular e Domain-Based + Layered confirmados em 2026-12-05; sem especificações de componentes ou plano de refatoração.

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
- Permitir ao mestre utilizar o mundo sozinho ou disponibilizar link temporário; ingresso de convidados apenas com nome.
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

### Stack complementar candidata (não aprovada como definitiva)

| Responsabilidade | Direção em avaliação |
|---|---|
| Linguagem e build | TypeScript aprovado em FE-003; Vite aprovado em FE-002 |
| Navegação | React Router |
| Estado local | Zustand, em substituição candidata ao Pinia |
| Estado remoto | TanStack Query |
| Componentes e estilo | Radix UI, Tailwind CSS, CSS próprio e design tokens |
| Renderização 3D | Three.js, React Three Fiber e Drei |
| Renderização do tabletop | Three.js em projeção ortográfica ou PixiJS; avaliar por protótipos |
| Testes | Vitest e Playwright como candidatos |

As decisões FE-001 a FE-004 não equivalem à aprovação das bibliotecas complementares, versões ou de uma engine gráfica específica. A [IDEA-001](../ideas.md#idea-001--área-de-personagens-e-entrada-imersiva-no-mundo) permanece uma ideia de produto, não requisito de MVP.

### Diretriz de arquitetura e custos aceitos

React deve atuar como camada de interface, não aprisionar o núcleo do domínio. Conforme a diretriz aprovada em FE-004, preservar em TypeScript independente do framework, quando viável, geometria, transformações espaciais, comandos, histórico reversível e contratos de domínio. Manter atualizações de alta frequência da câmera, partículas e renderização fora do estado reativo global quando possível. O servidor continua autoridade sobre estado compartilhado e permissões.

O responsável aceita a perda de reaproveitamento direto de componentes Vue, a reconstrução de partes do frontend, a curva de aprendizado, a responsabilidade adicional por renderizações/efeitos e a manutenção de componentes visuais próprios. A estratégia de transição, escolha do renderizador, bibliotecas complementares, métricas e testes seguem abertas.

## FE-002 — React + Vite como base do frontend

**Data:** 2026-12-05  
**Estado:** aprovado pelo responsável; implementação ainda não autorizada.

Adotar React + Vite como base do novo frontend do Aether, consolidando FE-001. TypeScript foi confirmado em FE-003. Não adotar Next.js como framework de base nesta etapa.

A aplicação é predominantemente interativa no navegador, com backend Go independente responsável por regras oficiais, autorização, persistência e comunicação REST, GraphQL e WebSocket. Não há necessidade identificada de SSR ou de um runtime Node.js permanente para o núcleo do produto. A escolha privilegia simplicidade de build, implantação e manutenção na VPS, sem presumir vantagem de FPS ou desempenho não medida.

A direção de implantação, confirmada em FE-003, é um frontend SPA compilado em arquivos estáticos e servido em container Docker na VPS. Node.js pode ser usado no build sem permanecer no runtime de produção. Servidor de arquivos (por exemplo, Nginx), fallback de rotas, proxy, imagens base, Dockerfile e orquestração definitiva serão detalhados posteriormente. A decisão não autoriza provisionamento.

Bibliotecas e frameworks complementares podem ser adotados conforme problemas concretos, sem impor um framework full-stack. Roteamento, organização física de páginas, gerenciamento de estado, clientes de comunicação, componentes, renderizador e testes continuam em avaliação; a organização por domínio e camadas foi aprovada em FE-004. A preferência por agrupamento de páginas inspirado nos Route Groups do Next.js não determina uma biblioteca nem uma estrutura física definitiva.

A separação entre página/interface, núcleo do tabletop e renderização permanece diretriz de arquitetura: não concentrar algoritmos de movimentação, renderização e combate na página do tabuleiro. O backend mantém a autoridade sobre regras e estado compartilhado. A separação foi consolidada em FE-004; seu desenho detalhado permanece em aberto.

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

Separar páginas e composição da interface das funcionalidades e integrações. Preservar a preferência por agrupamentos de páginas inspirados nos Route Groups do Next.js, sem determinar biblioteca de roteamento, nomes físicos ou estrutura definitiva.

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

Fronteiras concretas, direção detalhada de dependências, contratos entre camadas, gerenciamento de estado, roteamento, renderizador, componentização e bibliotecas permanecem em estudo. Não há autorização de implementação.

## Pendências

Motor gráfico final, design tokens, organização exata dos painéis de posição inicialmente fixa, permissões e ciclo de vida das marcações, resolução mínima, acessibilidade, componentes e stores definitivos, estratégia de testes, persistência local e comportamento de reconexão. Nenhuma implementação foi autorizada.

## Referência de dados e integração

As interfaces externas aprovadas em 2026-12-05 são REST, GraphQL e WebSocket, conforme [ADR-003](../architecture/backend-decisions.md). A distribuição inicial privilegia operações convencionais em REST, consultas personalizadas e relacionais em GraphQL e interação/sincronização em tempo real em WebSocket. Contratos, clientes e divisão exata das operações permanecem abertos.

A [baseline de banco 0.1](../architecture/database/README.md) separa assets, objetos espaciais, definições reutilizáveis e instâncias de atores. O token é uma representação visual de uma instância; o mestre pode escolher a quantidade a inserir a partir de um modelo. A cor opcional dos recursos serve apenas à apresentação. A estrutura do banco não define diretamente os contratos de API.

## Entrega de recursos visuais

Utilizar cache HTTP privado quando autorizado e carregar assets conforme necessidade. WebSocket sincroniza estado e referências, não imagens. Ver [decisão de armazenamento e projeção de tráfego](../infrastructure/storage.md); estratégia final de URLs e cache permanece em discussão.
