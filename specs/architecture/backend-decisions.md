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

Não se decide nesta revisão se assinantes serão síncronos ou assíncronos, nem implementação do barramento, persistência, Outbox, entrega, ordenação, retries, idempotência, reconexão ou coordenação concorrente. Esses detalhes permanecem em estudo.

## Pendências

Concorrência, domínio e estado, contratos das interfaces e eventos, garantias de entrega e persistência, granularidade de slices, propriedade e implementação de repositories, bibliotecas e detalhes de implantação permanecem em aberto. Não há autorização para implementação, migrations, provisionamento ou novos requisitos de produto.

Histórico e alternativas: [discussão arquitetural](backend-design-discussion.md).
