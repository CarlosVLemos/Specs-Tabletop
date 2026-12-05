# Backend — registro de discussão arquitetural

**Data:** 2026-12-03  
**Estado:** registro histórico e discussão em evolução; as decisões aprovadas em 2026-12-04 e 2026-12-05 estão em [decisões arquiteturais](backend-decisions.md). Não é desenho definitivo, especificação executável ou autorização de implementação.

## 1. Contexto e objetivo

O responsável pelo Aether deseja compreender as alternativas e defender autonomamente as decisões arquiteturais, em vez de aceitar uma composição sugerida pelo assistente. A arquitetura deve atender ao domínio de mestragem visual Homebrew, à sincronização em tempo real, ao isolamento entre tenants e à colaboração entre humanos e agentes de programação. A simplicidade e a capacidade de compreender mudanças localmente importam tanto quanto a reutilização.

Separar quatro dimensões de decisão: estrutura/deploy, organização interna e dependências, comunicação, modelagem de domínio e estado. São dimensões complementares, não uma taxonomia universal nem uma obrigação de utilizar vários padrões.

## 2. Estado das escolhas

| Tema | Estado | Registro |
|---|---|---|
| Go (Golang) | Escolha expressa do responsável | Linguagem do backend. Go e Golang são o mesmo nome de linguagem; não há framework chamado Golang. |
| Go nativo / Standard Library First | Aprovado após revisão em TECH-001 | Priorizar biblioteca padrão quando suficiente; Chi e bibliotecas especializadas aprovadas conforme [TECH](tech-decisions.md), sem framework abrangente ou ORM obrigatório. |
| Monólito modular | Aprovado em 2026-12-04 | Uma unidade de implantação com fronteiras modulares; ver ADR-001. |
| Registro central de interfaces externas | Preferência expressa | Um ponto de referência análogo ao api.php do Laravel, com áreas distintas por interface; centralizar a exposição e composição, não a implementação das funcionalidades. |
| REST, GraphQL e WebSocket | Aprovados em 2026-12-05 | Interfaces complementares; ver ADR-003. Contratos e divisão exata das operações em aberto. |
| Comunicação interna híbrida | Aprovada em 2026-12-05 | Chamadas diretas para execução; Event-Driven e Pub/Sub no processo para distribuição de fatos confirmados; ver ADR-004. |
| Coordenação seletiva inspirada no Actor Model | Aprovada em 2026-12-05 | Mundo ativo como unidade primária; mecanismos nativos do Go e consistência persistente no PostgreSQL; ver ADR-005. |
| Rich Domain Model | Aprovado em 2026-12-05 | Encapsular comportamentos e invariantes relevantes, preservando Homebrew; ver ADR-006. |
| Repositories | Preferência expressa | Organizar o acesso a dados com repositories. Escopo, contratos, localização e granularidade ainda não definidos. |
| Organização Hexagonal + Vertical Slice | Aprovada em 2026-12-04 | Organizar por funcionalidades e preservar independência das regras em relação à infraestrutura; começar simples, ver ADR-002. |
| Componentes reutilizáveis de backend | Preferência em elaboração | Composição de comportamentos parametrizados, inspirada em componentes Vue; mecanismos reutilizáveis recebem regras, funções e parâmetros do consumidor. |
| Tipos e métodos bem nomeados | Preferência expressa | Favorecer unidades de comportamento identificáveis, inspiradas na organização por classes do Python; em Go, structs com métodos quando apropriado. Não é uma proibição formal de funções independentes. |
| Compreensão local e eficiência para IA | Objetivo em elaboração | Tornar mudanças rastreáveis com contexto mínimo relevante, sem aumentar indireção ou complexidade desnecessariamente. |

## 3. Alternativas arquiteturais estudadas

| Dimensão | Alternativas discutidas | Questão a resolver |
|---|---|---|
| Estrutura | Monólito tradicional, monólito modular, microserviços | Fronteiras, unidade de deploy, transações e custo operacional. |
| Organização interna | Layered, Clean, Hexagonal (Ports and Adapters), Onion, Vertical Slice | Dependências, coesão, localização de regras, testabilidade e liberdade interna dos módulos. |
| Comunicação interna | Chamadas diretas síncronas, Event-Driven, publish/subscribe, event bus, mensageria, Actor Model | Quando exigir resposta/consistência imediata, quando distribuir fatos confirmados e como ordenar ações concorrentes. |
| Domínio e estado | DDD, CQRS seletivo, Event Sourcing, máquinas de estado, modelos ricos ou anêmicos, consistência forte/eventual | Como preservar invariantes, representar estado, consultar, recuperar e desfazer alterações. |

Uma composição sugerida pelo assistente foi monólito modular + princípios hexagonais + casos de uso verticais + comunicação orientada a eventos + DDD seletivo + CQRS seletivo. A proposta histórica de runtime para mundos/sessões evoluiu para coordenação seletiva inspirada no Actor Model por mundo ativo, aprovada no ADR-005. Rich Domain Model foi aprovado no ADR-006. DDD completo, CQRS formal e Event Sourcing global não são requisitos iniciais. Event Sourcing global e microserviços iniciais não foram recomendados, mas não há rejeição arquitetural definitiva. Não confundir eventos de domínio com Event Sourcing, nem goroutines/channels com uma implementação completa do Actor Model.

A biblioteca padrão de Go (net/http, ServeMux, context, encoding/json, sync, log/slog, testing, httptest) é candidata para infraestrutura básica. pgx, sqlc, coder/websocket, goose, bibliotecas de validação/criptografia, OpenTelemetry e Testcontainers foram exemplos históricos de dependências a avaliar. A seleção revisada consta em [TECH-001 a TECH-008](tech-decisions.md); OpenTelemetry permanece evolução e Watermill é candidato a validar durante implementação.

## 4. Exposição e distribuição de comunicação

O responsável deseja conseguir localizar as capacidades expostas ao frontend sem pesquisar cada módulo. Um registro central ou índice por interface pode cumprir papel equivalente ao api.php, delegando a implementação aos casos de uso. Separar os registros de REST, GraphQL e WebSocket, interfaces aprovadas em 2026-12-05. Se o registro crescer, pode agregar registros menores, mantendo descoberta previsível.

- REST: contratos orientados a recursos; consultas e operações convencionais de formato previsível.
- GraphQL: consultas de campos e relacionamentos disponibilizados e autorizados pelo backend, com queries, mutations e subscriptions. Não é uma tecnologia de banco de dados. Pode complementar REST quando diferentes telas precisarem de projeções distintas; custo de resolução, autorização, limites de consulta e cache precisam ser avaliados.
- RPC: chamadas de operações remotas, por exemplo JSON-RPC, gRPC ou Connect RPC. Estudar contratos tipados, clientes Go/TypeScript e restrições de navegador; não é requisito aprovado.
- WebSocket: canal bidirecional para ações e atualizações de estado; adotado em 2026-12-05. SSE com comandos HTTP, polling/long polling e WebTransport também foram discutidos como alternativas, sem adoção.
- Adaptadores distintos podem reutilizar os mesmos casos de uso, sem duplicar regras, permissões ou efeitos.

Exemplo didático: HUD, ficha e galeria podem solicitar projeções diferentes via GraphQL; REST com endpoints especializados também pode ser igualmente adequado. A divisão geral por responsabilidades foi aprovada em 2026-12-05 (ADR-003); nenhum endpoint, schema GraphQL, protocolo de mensagens ou divisão exata de operações por transporte está aprovado. O servidor sempre filtra dados e eventos por tenant, sessão, autoridade e visibilidade.

## 5. Composição de componentes — ideia do responsável

A referência é um formulário Vue reutilizável, que fornece estrutura e funcionamento, recebe campos, regras, validação, estilo e opções do consumidor. A analogia é comportamental: no backend, um mecanismo deve ser reutilizável e parametrizável sem incorporar conhecimento específico de cada funcionalidade.

Exemplo: mover ator, usar habilidade e alterar HP podem consumir o mesmo adaptador de execução de requisições, fornecendo suas entradas, funções e regras próprias. Cada funcionalidade mantém sua responsabilidade. Reutilização não significa um handler universal que escolhe operações por switch, nem concentrar regras de todos os módulos em um arquivo. O responsável explicitamente rejeitou essa interpretação.

Exemplo ilustrativo de composição (pseudocódigo, não API implementada):

```go
moveHandler := Handler(DecodeMove, movement.Execute)
abilityHandler := Handler(DecodeAbility, ability.Execute)
hpHandler := Handler(DecodeHP, health.Execute)
```

O mecanismo Handler poderia tratar decodificação, chamada e resposta; os contratos e regras específicas permanecem no consumidor. A mesma ideia pode se aplicar a componentes menores de validação de formato, transação, paginação, serialização, auditoria, telemetria e distribuição de eventos, desde que exista necessidade real e responsabilidades separadas. Não há obrigação de implementar todos esses componentes.

Conceitos relacionados: composição, inversão de controle, parametrização comportamental, funções de ordem superior, generics, Strategy, Template Method por composição, Functional Options, middleware, decorators e pipelines. Não se reivindica um paradigma novo; a combinação e suas convenções específicas ainda estão sendo formuladas.

## 6. Diretrizes candidatas para compreensão local

**Centralizar mecanismos, descentralizar comportamentos e manter a composição explícita.**

- Manter as regras específicas de uma operação no módulo/funcionalidade ou em contratos de domínio apropriados; compartilhar invariantes reais do mesmo domínio para evitar inconsistência.
- O componente compartilhado não precisa conhecer seus consumidores. Explicitar entradas, saídas e etapas através de tipos, nomes e parâmetros previsíveis.
- Preferir leitura local do fluxo e dependências rastreáveis. Evitar reflexão, registros dinâmicos opacos, cadeias de factories/resolvers e configurações universais que ocultam o comportamento.
- Não confundir redução de arquivos/linhas com redução de complexidade. Extrair abstrações por necessidade comprovada, não por antecipação de reutilização.
- Identificação, isolamento de tenant, autorização e invariantes obrigatórias não podem depender de opções que um consumidor possa esquecer. Distinguir mecanismos técnicos de políticas específicas de domínio.
- Transações, auditoria e publicação de eventos exigem definição de fronteiras e falhas. Eventos confirmados não devem ser anunciados antes da confirmação do estado; Outbox transacional é evolução seletiva aprovada em SYNC-004.

A organização sugerida abaixo é ilustrativa, não convenção obrigatória. A aprovação de 2026-12-04 privilegia uma estrutura inicial simples, sem compositor próprio obrigatório:

```text
cmd/server/
internal/
  transport/
    rest/
    graphql/
    websocket/
  modules/
    actor/
      repository/
      move/
      adjusthp/
    combat/
      useability/
  components/          # mecanismos pequenos, quando justificados
  platform/            # infraestrutura
```

Não há exigência de um pacote por operação, nem de todos os módulos seguirem a mesma estrutura. Em Go, nomes de tipos e métodos, funções simples, interfaces pequenas e generics podem coexistir; a escolha deve favorecer clareza.

## 7. Colaboração com agentes de IA

Hipótese: organização por funcionalidade, tipagem estática, registro de interfaces descobrível e componentes com contratos explícitos podem reduzir leituras de arquivos, contexto e regressões. Abstrações excessivas, dependências implícitas, documentação redundante e fluxos assíncronos opacos podem produzir o efeito contrário.

O objetivo não é necessariamente menos código ou menos tokens em qualquer situação, mas compreender menos código irrelevante para executar uma alteração correta. Agentes devem conseguir localizar as regras, identificar dependências e validar o escopo sem reconstruir todo o sistema. Documentação curta no nível geral e referências locais quando úteis; não criar hierarquias documentais desnecessárias.

Experimento proposto, ainda não autorizado para execução: prototipar funcionalidades equivalentes em duas organizações, com tarefas, modelos, ferramentas e condições comparáveis; medir tokens de entrada/saída/raciocínio quando disponíveis, chamadas a ferramentas, tempo, arquivos lidos e alterados, taxa de sucesso, regressões e violações de escopo. Priorizar correção e segurança ao comparar custo. Nenhum ganho percentual ou benchmark do Aether foi verificado.

## 8. Questões abertas e próximos estudos

1. Quais fronteiras concretas de domínio e módulos adotar no monólito modular aprovado?
2. Como detalhar a organização Hexagonal + Vertical Slice aprovada, sem complexidade prematura?
3. Quais mecanismos podem ser compartilhados sem ocultar regras? Onde ficam os componentes e repositories e como impor dependências?
4. Detalhar integração e configuração da stack aprovada em TECH; não reabrir seleção geral sem necessidade concreta.
5. Como detalhar contratos e divisão de operações entre REST, GraphQL e WebSocket, preservando autorização comum? RPC e SSE não são requisitos iniciais.
6. Detalhar a implementação da comunicação híbrida e coordenação seletiva por mundo conforme SYNC; validar Watermill durante a implementação conforme TECH-007.
7. Como detalhar o Rich Domain Model aprovado, estado persistente e transitório, Undo/Redo e o runtime dos mundos? Outros mecanismos seriam úteis em pontos específicos?
8. Como avaliar compreensão local e custo de agentes sem sacrificar segurança, desempenho ou manutenção?

Estudar cada alternativa por problema motivador, mecanismo, princípios, trade-offs, situações inadequadas, implementação em Go e aplicação ao Aether. A decisão final deve ser formulada e defendida pelo responsável; o assistente pode contestar e ajudar a testar. Registrar ADRs aprovados separadamente quando houver decisão explícita.

Este registro não altera acordos de produto, baseline relacional, infraestrutura aprovada ou autorização de implementação. Exemplos, nomes de diretórios e avaliações qualitativas são propostas.
