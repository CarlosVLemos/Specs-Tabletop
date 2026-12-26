# Arquitetura — visão inicial

**Estado:** contrato conceitual; fronteiras propostas, não desenho definitivo.

## Domínio

- **World Builder:** mestre organiza mundos, cenários, personagens, biblioteca de recursos, habilidades e regras Homebrew privadas e gerenciáveis pelo mestre.
- **Scene Builder:** imagem base, dimensões, grade, camadas, objetos, tokens, zonas, névoa, efeitos e conexões com outros cenários. Não desenha mapas do zero.
- **Combat Engine:** movimentação livre ou limitada, medição, gerenciamento de HP e recursos, marcadores, turnos flexíveis e habilidades simples. Não decide a validade de ataques ou consequências narrativas.
- **Session Engine:** contexto temporário de compartilhamento de um mundo existente: participantes, permissões, controle de personagens, chat, dados e apresentação sincronizada; não exige início formal de partida para utilizar o mundo.
- **Scene Effects:** clima, iluminação, fogo, gelo, vento, tornados e outros efeitos visuais associados a um cenário, sem física ou dano obrigatório.

## Organização conceitual

```mermaid
flowchart TD
  Tenant --> World
  Tenant --> AssetLibrary
  World --> Scene
  World --> Character
  World --> Ability
  World --> Rules
  Scene --> SceneObject
  Scene --> Token
  Scene --> SceneEffect
  SceneObject --> SceneAction
  SceneAction -->|navegação| Scene
  Character --> Token
  World --> Session
  Session --> Participant
  Session --> PresentedScene
  Participant -->|controle delegado exclusivo| Character
```

O diagrama representa relações conceituais, não tabelas ou cardinalidades definitivas. Mundo contém cenários; campanhas, cidades e regiões são organizadas por cenários, sem entidades próprias. O mestre pode utilizar o mundo sozinho, compartilhar sua tela externamente ou conceder acesso por link. Não se cria cópia do mundo ou dos cenários para uma sessão. A conta global, o tenant e o vínculo administrativo são conceitos distintos; SEC-001 também aprova vínculo permanente de jogador por mundo sem autoridade administrativa sobre o tenant. A biblioteca reutilizável pode reunir recursos do mestre para diferentes cenários; o escopo exato de compartilhamento entre mundos ainda está aberto.

Separar asset (arquivo visual), definição reutilizável (objeto/personagem/habilidade) e instância posicionada no cenário é uma proposta útil. Personagem possui identidade e recursos independentes do token que o representa. Uma instância pode ter múltiplas representações visuais; sua edição individual é permitida. A semântica de localização/movimento dessas representações e a propagação de alterações do modelo continuam abertas. Cada jogador controla no máximo um ator por vez, e cada ator admite no máximo um jogador com controle ativo; a autoridade do mestre é independente. O mestre concede autorização de movimento. Mestre e jogador delegado podem ajustar HP/energia; o jogador ativa habilidades com custos e rolagens automáticos, sem bloqueio por turno. O grupo exibido no HUD é derivado dos personagens atribuídos aos jogadores. HP, energia e atributos do grupo são consultáveis pelos jogadores; habilidades somente do próprio ator delegado (mestre pode consultar todas). Recursos de inimigos são ocultos por padrão. O mestre pode configurar cores das barras e ocultar/reexibir o HUD; HP zero tem indicação visual, sem bloqueios automáticos.

## Navegação e direção de sessão

Porta, seta, escada ou outro componente pode apontar para um cenário de destino. A navegação não depende de sequência linear, colisão ou scripts arbitrários. O mestre pode abrir qualquer cenário diretamente e escolher onde começar a próxima sessão.

Distinguir localização do personagem, cenário em edição e cenário apresentado. Um grupo pode estar em uma casa e outro em outra; o mestre alterna o foco narrativo sem transportar todos os personagens. A exploração autônoma simultânea não é pressuposto inicial.

## Fronteiras de estado

| Estado | Conteúdo |
|---|---|
| Mundo/documento | Cenários, regras, definições, configurações, instâncias, posições e recursos correntes persistentes; histórico de comunicação |
| Sessão compartilhada | Participantes temporários, controle delegado, apresentação e coordenação de alterações ao vivo sobre o próprio mundo |
| Presença | Conexões e informações transitórias |
| Local | Zoom e deslocamento horizontal/vertical da visualização superior do tabuleiro, seleção; posições da interface fixas inicialmente |

Cada participante controla sua visualização local, sem centralização forçada pelo mestre e sem rotação livre em 360 graus. Marcações de tabuleiro são compartilhadas e mantidas até remoção manual, não simples presença transitória; autorização e escopo de persistência entre sessões ainda abertos. A duração da conexão não define a duração dos dados. O fim do acesso não reinicializa o mundo. Posições e recursos correntes persistem entre partidas; não há separação entre cenário original e cenário em partida. A edição do cenário exige salvamento pelo mestre e aviso de alterações não salvas. Operações aplicáveis do mestre são registradas para desfazer/refazer (Ctrl+Z/Ctrl+Y). SYNC-001 a SYNC-006 aprovam persistência imediata das ações oficiais duráveis, salvamento manual de rascunhos e direção de concorrência e reconciliação; abrangência/duração do histórico e contratos concretos permanecem abertos. O histórico do chat é persistente, com acesso híbrido: mestre acessa histórico autorizado do mundo; convidados acessam o contexto atual. Rolagens secretas do mestre não são entregues aos jogadores; mensagens privadas entre jogadores ficam fora do escopo.

## Integração conceitual

```mermaid
flowchart LR
  UI[Frontend React + Vite] <-->|REST / GraphQL / WebSocket| API[Backend Go]
  API --> Domain[Domínios modulares]
  Domain --> DB[(PostgreSQL)]
  Domain --> Assets[Armazenamento de recursos]
  Domain --> Events[Eventos de domínio]
  Events --> API
```

O servidor é autoridade sobre o estado compartilhado e permissões; o cliente executa renderização, animações e interações locais. Ações de edição devem poder ser reutilizadas antes e durante a sessão. Comandos expressam intenção; eventos representam alterações confirmadas. Monólito modular é a estrutura aprovada. REST, GraphQL e WebSocket são as interfaces externas aprovadas. Internamente, combinar chamadas diretas para execução e eventos confirmados distribuídos por Pub/Sub no processo Go. O desenho é conceitual; não implica Event Sourcing nem define contratos ou garantias de entrega.

A escolha de React substitui a direção anterior de Vue para evolução do frontend (ver [FE-001](../frontend/README.md#fe-001--migração-para-react)). React + Vite é a base aprovada em 2026-12-05, (ver [FE-002](../frontend/README.md#fe-002--react--vite-como-base-do-frontend)). TypeScript, Docker na VPS e SPA modular com CSR predominante foram confirmados em FE-003. Domain-Based + Layered, com separação do núcleo, renderizador e interface, foi aprovado em FE-004 (ver [frontend](../frontend/README.md)). Manter geometria, transformações espaciais, comandos, histórico e contratos de domínio independentes do framework de interface quando viável. O backend permanece autoridade sobre o estado compartilhado.

Em 2026-12-05 foram aprovados React Router em Data Mode com registro central explícito e layouts aninhados (FE-005); gerenciamento de estado por responsabilidade com React nativo, Zustand e TanStack Query, runtime gráfico separado e store de mundo ativo (FE-006); API Client Layer e API Facade com endpoints descobríveis, clientes compartilhados e implementações por domínio, reverse proxy e rede privada Docker (FE-007). Ver [decisões do frontend](../frontend/README.md). Não depender da ocultação de endpoints públicos para segurança. Contratos de sincronização e detalhes de infraestrutura permanecem abertos.

## Discussão arquitetural do backend

Go é a linguagem escolhida pelo responsável. Monólito modular e organização Hexagonal + Vertical Slice foram aprovados em 2026-12-04; ver [decisões arquiteturais](backend-decisions.md). A comunicação interna e externa foi aprovada em 2026-12-05 (ADR-003 e ADR-004). Coordenação concorrente seletiva por mundo ativo inspirada no Actor Model e Rich Domain Model foram aprovados em 2026-12-05 (ADR-005 e ADR-006). PostgreSQL é a fonte oficial do estado persistente. Detalhes de runtime, concorrência, modelagem de domínio e estado, organização e comunicação permanecem em estudo. Ver [registro da discussão](backend-design-discussion.md) para organização vertical, componentes reutilizáveis, interfaces centralizadas e critérios de compreensão local e colaboração com agentes.

## Arquitetura de dados

A [baseline de banco 0.1](database/README.md) registra a modelagem revisada: definições e instâncias de atores, objetos com referência opcional à instância (sem tabela dedicada de tokens), recursos genéricos e assets reutilizáveis. Os diagramas acima são conceituais; o dicionário de dados revisado é a referência para nomes de tabelas candidatos.

Em 2026-12-05, FE-008 a FE-012 consolidaram PixiJS como renderizador inicial, engine TypeScript independente, projeção visual, registro e gerenciador de ferramentas, sistema espacial, recursos gráficos, prévias e histórico local por rascunho. O Go mantém a autoridade sobre operações compartilhadas e entrega autorizada; a máscara de névoa não substitui restrição de acesso. Undo publicado, representação persistente da névoa e detalhes de sincronização permanecem abertos. Ver [decisões do frontend](../frontend/README.md#fe-008--pixijs-como-renderizador-inicial-do-tabletop). A exploração da engine está encerrada, sem autorização de implementação.

Em 2026-12-05, FE-013 a FE-016 consolidaram componentização por domínio e componentes compartilhados, Tailwind CSS com CSS Variables e CSS complementar, Radix Primitives, shadcn/ui seletivo, Lucide e Design System próprio, semântico e incremental. Componentes compartilhados não dependem de domínios específicos; padrões visuais e comportamentais não substituem regras do núcleo, autorização do Go ou renderização PixiJS. Ver [decisões do frontend](../frontend/README.md#fe-013--componentização-por-domínio-e-componentes-compartilhados). Valores visuais definitivos e detalhes de implementação permanecem abertos.

SEC-001 e SEC-002 consolidam identidade global, jogadores permanentes, convidados temporários e autenticação stateful. Os ciclos de vida de autenticação, vínculos, participação e delegação são independentes. Ver [decisões de segurança](security-decisions.md); revisão de dados e autorização detalhada permanecem abertas.

SEC-003 a SEC-006 aprovam autorização híbrida predominantemente relacional, políticas tipadas por domínio em Go compartilhadas entre transportes, isolamento inicial por escopo e contexto limitado com privilégio mínimo no banco. RLS será uma evolução posterior de defesa em profundidade, não requisito da primeira implementação. Ver [decisões de segurança](security-decisions.md).

## Sincronização e stack complementar

[SYNC-001 a SYNC-006](sync-decisions.md) e [TECH-001 a TECH-008](tech-decisions.md) aprovadas em 2026-12-05. Ações oficiais duráveis persistidas ao confirmar, idempotência crítica, Pub/Sub pós-commit, snapshots/deltas autorizados e reconciliação. Outbox é evolução seletiva. Stack Go com bibliotecas especializadas, Axios e npm no frontend, testes e geração incremental de contratos; Watermill/GoChannel candidato a validar durante implementação, sem nova etapa de pesquisa. Revisão lógica de dados concluída em DB-015 a DB-020; detalhamento físico incremental por domínio.

Baseline lógica 0.2: [40 tabelas candidatas](database/README.md), dez schemas preservados, identidade/autenticação/vínculos separados, grade incorporada ao cenário, atributos personalizados, habilidades individuais e comunicação sem sessão RPG obrigatória. Detalhar por domínio antes de implementação; nenhuma migration autorizada.

## Recorte 008 — Habilidades e dados (19/12/2026)

[Consolidação funcional](../consolidacao-funcional-008-habilidades-e-dados.md) e [técnica](../consolidacao-tecnica-008-habilidades-e-dados.md) aprovadas. Ability é um domínio independente de Actor e de Combat: modelos de mundo, habilidades de definição e de instância com cópias independentes, custos e expressões. Dice é um núcleo independente sem banco/HTTP/atores, com parser próprio e fonte de aleatoriedade uniforme controlada pelo Go, reutilizável em futuras funcionalidades. A coordenação entre módulos compõe os casos de uso transacionais; Communication registra histórico oficial, distinto do histórico editorial. REST exclusivo na 008, sem materializar sessões, chat, WebSocket ou combate. A [baseline de dados](database/README.md) recebe o complemento 008; inventários anteriores são históricos. A emenda numérica da 007 restringe atributos numéricos e recursos a inteiros, sem alterar geometria.

## Recorte 009 — Modo de sessão e experiência de mestragem (25/12/2026)

[Consolidação funcional](../consolidacao-funcional-009-modo-sessao.md) e [técnica](../consolidacao-tecnica-009-modo-sessao.md) aprovadas: integridade/estabilidade, experiência do mestre e modo sessão. Monólito Go e Aether Engine preservados; módulo lógico Session candidato, sessão persistida exclusiva em andamento por mundo, atores participantes sem contas adicionais, operações concluídas confirmadas automaticamente na sessão, save manual no estúdio. Apresentação local independente, somente leitura; sem multiplayer ativo, WebSocket, broker ou GraphQL. Modelo lógico candidato e contratos pendentes de especs executáveis; nenhum novo inventário físico nem execução autorizada.
