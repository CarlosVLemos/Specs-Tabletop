# Decisões de stack complementar

**Data:** 2026-12-05. **Estado:** escolhas conceituais aprovadas após revisão pelo responsável; candidatos condicionais não são dependências definitivamente selecionadas. Não autoriza instalação, código, migrations ou infraestrutura. Complementa ADR-001 a ADR-006, FE-001 a FE-016, SEC e SYNC.

## TECH-001 — Standard Library First, not Standard Library Only

Priorizar recursos nativos suficientes, sem transformar redução de dependências em aumento de complexidade, risco ou manutenção. Adotar bibliotecas especializadas quando reduzem complexidade total e preservam fronteiras. Go continua linguagem do backend; não adotar framework web abrangente inicialmente (Gin, Fiber, Echo). Utilizar net/http, context, encoding/json, sync, time, crypto/rand, crypto/sha256, log/slog, testing e httptest onde pertinentes. Chi é roteador escolhido na revisão, compatível com net/http, não um framework abrangente; manter composição e descoberta explícita de rotas e middlewares, restrita ao adaptador HTTP. ServeMux é alternativa nativa, não roteador inicial escolhido.

## TECH-002 — PostgreSQL com pgx e sqlc

Adotar pgx/pgxpool e sqlc para acesso ao PostgreSQL e geração de código Go tipado a partir de consultas SQL explícitas. Repositories integram persistência aos casos de uso e domínio; tipos gerados não substituem entidades ricas. Usar pgx diretamente em consultas que realmente necessitem SQL dinâmico, com parametrização e allowlist de partes estruturais. Preservar transações, escopo autorizado e privilégio mínimo conforme SEC e SYNC. Não adotar ORM obrigatório ou GORM inicialmente. Contratos concretos de repositories e configuração de geração permanecem abertos.

## TECH-003 — Migrations com Goose

Adotar Goose para versionamento e execução de migrations PostgreSQL quando a implementação for autorizada. Preservar separação de credenciais de runtime e migrations, revisão de mudanças, integridade dos dados e estratégia de evolução. Convenções, execução em ambientes e recuperação ainda a detalhar. Não criar migrations nesta fase.

## TECH-004 — Coder WebSocket e gqlgen

Adotar coder/websocket para protocolo WebSocket Go e gqlgen para GraphQL schema-first com geração de código. Adaptadores reutilizam casos de uso, políticas de segurança e contratos explícitos, sem introduzir regras de domínio no transporte. WebSocket Hub, coordenação por mundo e protocolo de sincronização permanecem específicos do Aether. Aplicar SEC-008/009 quando cada interface for implementada; GraphQL não implica subscriptions obrigatórias. Versões e integração ainda a validar.

## TECH-005 — Comunicação e formulários do frontend

Adotar Axios como cliente HTTP inicial, encapsulado na API Client Layer/API Facade para REST e transporte HTTP GraphQL. A revisão substitui Fetch como escolha inicial por ergonomia de configuração, interceptors, cancelamento, erros e uploads; não construir abstração equivalente desnecessariamente. Axios não substitui TanStack Query. Interceptors não substituem autorização nem a proteção CSRF aprovada: integrar token de sessão conforme SEC-007, restringindo credenciais/cabeçalhos às origens autorizadas. Não reexecutar operações mutáveis automaticamente sem semântica idempotente apropriada. Não acoplar componentes/núcleo à biblioteca.

WebSocket nativo do navegador para tempo real, sem Socket.IO inicialmente. Reconexão, heartbeat, validação e reconciliação são responsabilidades do protocolo e cliente Aether; biblioteca de reconexão especializada pode ser avaliada se necessária. React Hook Form para formulários complexos; Zod para validação de dados em runtime, incluindo contratos externos e mensagens. Validação cliente não substitui validação no Go. Não tornar toda estrutura simples dependente de uma biblioteca.

## TECH-006 — Testes, análise estática e gerenciamento de dependências

Frontend: npm (não pnpm inicialmente), package-lock.json versionado, npm ci em builds automatizados, ESLint, Prettier, Vitest, React Testing Library e Playwright. A revisão privilegia familiaridade e simplicidade operacional; pnpm não foi rejeitado definitivamente. Go: testing/httptest e ferramentas nativas apropriadas; Testcontainers for Go para testes de integração reais com PostgreSQL descartável desde os primeiros testes dessa integração. Não reduzir testes transacionais e de segurança a mocks. Separar ambientes de teste e dados reais. Configuração de CI, versões, cobertura e estratégia detalhada ainda abertas; testes acompanham implementação, não exigir suite inteira antecipadamente.

## TECH-007 — Pub/Sub: Watermill como candidato prioritário

**Estado:** avaliação aprovada; adoção definitiva condicionada a validação durante a implementação. Não abrir nova pesquisa ou benchmark antecipado como bloqueio do planejamento.

Quando iniciar a comunicação interna, realizar pequena prova de conceito com Watermill/GoChannel em memória, sem Kafka, RabbitMQ ou Redis. Eventos fictícios como ActorMoved, ResourceChanged e DiceRolled são suficientes; não depender de engine de combate pronta. Validar:

- Publicação de um evento para múltiplos consumidores.
- Ordem necessária de operações conflitantes, respeitando a coordenação do mundo.
- Consumidor lento sem bloqueio indefinido do mundo ativo; limites e backpressure.
- Falha de consumidor sem comprometer indevidamente os demais.
- Concorrência entre mundos independentes.
- Memória, filas e goroutines sem crescimento descontrolado sob condições de teste.
- Encerramento seguro, cancelamento e liberação de assinaturas/goroutines.

Usar contrato interno de publicação pequeno e explícito, independente da biblioteca, sem abstração universal. Watermill não substitui coordenador de mundo, autorização, persistência, idempotência, snapshots ou protocolo de sincronização. Não presumir garantias de ordenação, durabilidade, retries ou isolamento de falhas sem validação. Se atender às necessidades e reduzir complexidade, adotar; caso contrário, avaliar alternativa especializada ou implementação própria pequena. Outbox permanece evolução SYNC-004. Nenhuma PoC foi executada, nenhuma dependência instalada.

## TECH-008 — Dependências auxiliares especializadas e geração de contratos

Adotar golang.org/x/time/rate para algoritmo de rate limiting local, mantendo escopo, quotas, memória, expiração e política de abuso próprios conforme SEC-008. Adotar go-playground/validator para validações convencionais/declarativas de entrada; invariantes de negócio e autorização permanecem no domínio/casos de uso. Usar golang.org/x/crypto/argon2 para Argon2id conforme SEC-002; não implementar primitivas criptográficas manualmente.

Adotar geração incremental de contratos REST/GraphQL entre Go e TypeScript, baseada em OpenAPI e schema GraphQL quando as respectivas interfaces forem implementadas. oapi-codegen e GraphQL Code Generator são ferramentas candidatas indicadas para essa abordagem, com configuração e compatibilidade a validar; não transformar tipos gerados em entidades de domínio nem impor geração de código para todo protocolo. CORS especializado (rs/cors ou go-chi/cors) se necessário, google/uuid condicionado à modelagem de identificadores, biblioteca SMTP e reconexão WebSocket a avaliar. OpenTelemetry é evolução, não dependência obrigatória inicial.

## Limites e evoluções

Preservar arquitetura, políticas de autorização, coordenador de mundo, protocolo de sincronização, reconciliação, Aether Engine e Rich Domain Model como responsabilidades específicas do produto. Bibliotecas podem fundamentar mecanismos sem assumir essas responsabilidades. Redis, Kafka, RabbitMQ, Kubernetes, ORM obrigatório, Socket.IO, CRDT e Event Sourcing global não são requisitos iniciais. Não selecionar versões ou licenças sem verificar compatibilidade, procedência, manutenção e segurança na adoção efetiva. Nenhuma instalação, benchmark ou teste de integração ocorreu neste registro.
