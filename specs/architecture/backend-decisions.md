# Decisões arquiteturais do backend

Atualizado em 2026-12-05. ADR-001 e ADR-002 aprovados em 2026-12-04. Decisões aprovadas pelo responsável para o planejamento do Aether; não autorizam implementação.

## ADR-001 — Monólito modular

**Estado:** aprovado.

O backend Go será estruturado como monólito modular: uma unidade de implantação, organizada em módulos com responsabilidades e fronteiras explícitas. A escolha favorece simplicidade operacional e separação lógica sem introduzir distribuição prematura. As fronteiras concretas dos módulos continuam sujeitas a refinamento. Microserviços não fazem parte da estrutura inicial.

## ADR-002 — Hexagonal + Vertical Slice

**Estado:** aprovado.

Organizar o código por funcionalidades (Vertical Slice), mantendo comportamentos relacionados próximos uns dos outros. Aplicar princípios de arquitetura hexagonal (Ports and Adapters) para preservar a independência das regras de negócio em relação a transporte, banco e demais tecnologias externas.

Começar simples e evoluir conforme necessidades reais. Exemplo meramente ilustrativo:

```text
actor/
├── movement/
├── resources/
├── repository/
└── domain/
```

Não exigir um compositor próprio, framework arquitetural interno, generics, interfaces para toda dependência, granularidade uniforme ou estrutura rígida de diretórios. Composição explícita por recursos comuns de Go e reutilização de componentes pequenos continuam possibilidades, sem obrigação de criar abstrações antecipadamente.

A organização deve facilitar a compreensão local por humanos e agentes, sem presumir ganhos de produtividade ou tokens não medidos.

## ADR-003 — Comunicação externa: REST, GraphQL e WebSocket

**Data:** 2026-12-05. **Estado:** aprovado.

Adotar as três interfaces complementares entre React e Go. REST atende principalmente operações convencionais e gerenciamento de recursos; GraphQL atende principalmente consultas com projeções e relacionamentos específicos; WebSocket atende interações e sincronização em tempo real. Essa distribuição é uma orientação inicial, não um contrato definitivo de operações por interface.

Os adaptadores reutilizam os mesmos casos de uso e regras de negócio, sem duplicar autorização ou invariantes. O servidor filtra dados e mensagens por tenant, sessão, autoridade e visibilidade. Preservar a preferência por registros de interfaces descobríveis e separados por tecnologia, sem impor estrutura física agora. RPC e SSE não fazem parte da direção inicial.

## ADR-004 — Comunicação interna híbrida: chamadas diretas + Event-Driven + Pub/Sub

**Data:** 2026-12-05. **Estado:** aprovado.

Utilizar chamadas diretas para operações de negócio cujo resultado é necessário para continuar; utilizar eventos para comunicar acontecimentos confirmados aos consumidores interessados, distribuídos por Pub/Sub interno ao processo Go.

Princípio: utilizar chamadas diretas para fazer acontecer e eventos para comunicar o que aconteceu.

Distinguir comandos (intenções que podem ser aceitas ou rejeitadas) de eventos (fatos confirmados). Não anunciar uma alteração oficial antes da confirmação do estado; preservar a consistência das operações de negócio. Começar com mecanismos pequenos, explícitos e rastreáveis. Não exigir broker externo, Kafka, RabbitMQ, Redis Pub/Sub, fila dedicada ou framework próprio de eventos inicialmente. Event-Driven não implica Event Sourcing.

Os consumidores de eventos respeitam as mesmas fronteiras de autorização. Operações que exigem atomicidade, inclusive registros duráveis necessários ao resultado, não devem depender de consumidores assíncronos sem garantias adequadas.

Não se decide nesta revisão se assinantes serão síncronos ou assíncronos, nem implementação do barramento, persistência, Outbox, entrega, ordenação, retries, idempotência ou reconexão. A direção de coordenação concorrente está definida no ADR-005. Esses detalhes foram posteriormente aprofundados em [SYNC-001 a SYNC-006](sync-decisions.md) e [TECH-007](tech-decisions.md#tech-007--pubsub-watermill-como-candidato-prioritário); contratos concretos permanecem em estudo.

## ADR-005 — Coordenação concorrente inspirada no Actor Model

**Data:** 2026-12-05. **Estado:** aprovado.

Adotar o mundo ativo como unidade primária de coordenação concorrente. Operações potencialmente conflitantes sobre o estado compartilhado devem passar pela coordenação adequada, por mensagens e ordenação seletiva, independentemente da interface de entrada. Operações independentes podem executar concorrentemente; uploads, processamento de imagens e informações transitórias não precisam bloquear a fila de alterações do mundo.

Utilizar mecanismos nativos do Go, como goroutines, channels e sincronização pontual. A inspiração no Actor Model não exige sua adoção integral, um framework de atores, um ator computacional por entidade, uma única fila para todas as operações ou manter o mundo inteiro em memória. A coordenação não concentra regras de negócio, que permanecem nos casos de uso e no domínio.

PostgreSQL é a fonte oficial do estado persistente, com transações, constraints e mecanismos de controle de concorrência conforme as invariantes. A decisão posterior SYNC-001 determina persistência das ações oficiais duráveis ao confirmar a operação e preserva salvamento manual de rascunhos de edição. Estado transitório pode permanecer em memória quando adequado.

Quantidade e capacidade de filas, ciclo de vida do runtime, limites de espera, detalhes de recuperação e idempotência conforme SYNC, ordenação exata e eventual coordenação entre réplicas permanecem em aberto. Não há garantia de escala ou desempenho sem validação.

## ADR-006 — Rich Domain Model

**Data:** 2026-12-05. **Estado:** aprovado.

Encapsular estado, comportamentos e invariantes nas entidades e demais tipos de domínio quando existirem regras relevantes. Casos de uso das slices coordenam operações e reutilizam comportamentos de domínio, sem duplicar regras ou acoplar o domínio à infraestrutura.

Preservar a natureza Homebrew e a autoridade narrativa do mestre: distinguir garantias obrigatórias de segurança, isolamento e consistência das regras configuráveis do mundo e dos acordos de produto já aprovados. Entidades simples não precisam de comportamentos artificiais. Não confundir entidade de domínio com ator computacional.

Não impor DDD completo, CQRS formal ou Event Sourcing global inicialmente. Máquinas de estado e outros mecanismos podem ser avaliados pontualmente conforme necessidade. Fronteiras de agregados, contratos, modelagem física e regras detalhadas permanecem em aberto.

## Pendências

Detalhes de concorrência e runtime, modelagem de domínio e estado, fronteiras e detalhes de persistência conforme SYNC, Undo/Redo, contratos das interfaces e eventos, garantias de entrega, granularidade de slices, propriedade e implementação de repositories, versões/configuração das bibliotecas aprovadas em TECH e detalhes de implantação permanecem em aberto. Não há autorização para implementação, migrations, provisionamento ou novos requisitos de produto.

Histórico e alternativas: [discussão arquitetural](backend-design-discussion.md).

## Complemento 008 — Fronteiras Ability/Dice (19/12/2026)

Os ADR-001–006 continuam vigentes. No recorte [008](../consolidacao-tecnica-008-habilidades-e-dados.md), Ability mantém configuração, custos, expressões e referências; Actor mantém características e estado; Dice é um núcleo de cálculo independente, sem persistência ou conhecimento de identidade/transportes. Casos de uso compõem módulos por contratos públicos e transação explícita, integrando histórico oficial sem acesso aos repositories internos alheios. Autoridade de rolagens no Go; fonte uniforme nesta entrega, preparada para futura substituição controlada sem mecanismo de sorte agora. REST exclusivo no recorte, sem broker, Pub/Sub, GraphQL, WebSocket, runtime adicional ou Outbox por antecipação.
