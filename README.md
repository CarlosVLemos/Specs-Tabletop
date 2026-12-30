# Aether — Specs-Tabletop

Repositório de documentação e decisões do Aether, uma plataforma de mestragem visual de RPG em tempo real, independente de sistemas de regras específicos.

**Nome oficial do produto:** Aether (anteriormente referido como Tabletop). O nome do repositório permanece Specs-Tabletop.

**Estado:** contrato conceitual revisado (v0.2); primeira baseline estável do MVP publicada em 29/12/2026, com homologação local aprovada e aceite integral da 009 ainda aberto. Ver [checkpoint do MVP](specs/checkpoint-009-mvp-v1.md).

O objetivo desta base é preservar a visão do produto, os acordos, as hipóteses técnicas e os checkpoints de execução. Os registros conceituais não são especificações executáveis nem autorização de novas implementações; as evidências de entrega são identificadas separadamente nos checkpoints.

## Organização

- [AGENTS.md](AGENTS.md) — orientações de trabalho para agentes e manutenção documental.
- [Constituição](specs/constitution.md) — princípios, escopo e limites globais.
- [Arquitetura](specs/architecture/README.md) — visão do domínio e fronteiras entre módulos.
  - [Decisões arquiteturais do backend](specs/architecture/backend-decisions.md) — monólito modular, Hexagonal + Vertical Slice, comunicação interna e externa, coordenação seletiva inspirada no Actor Model e Rich Domain Model aprovados em 2026-12-04 e 2026-12-05.
  - [Discussão arquitetural do backend](specs/architecture/backend-design-discussion.md) — preferências de organização, composição e alternativas ainda em estudo.
- [Infraestrutura](specs/infrastructure/README.md) — direções operacionais e escolhas ainda abertas.
  - [Engenharia de contexto: contexto.md e MCPs](specs/infrastructure/context-engineering.md) — planejamento registrado em 2026-12-09, candidatos e etapas de avaliação; sem autorização de instalação.
- [Backend](specs/backend/README.md) — capacidades, dados e sincronização.
- [Frontend](specs/frontend/README.md) — experiência do mestre e do jogador, editor, renderização e decisões de [migração para React](specs/frontend/README.md#fe-001--migração-para-react) e [React + Vite](specs/frontend/README.md#fe-002--react--vite-como-base-do-frontend), [TypeScript, Docker e SPA modular](specs/frontend/README.md#fe-003--typescript-docker-e-spa-modular) e [Domain-Based + Layered](specs/frontend/README.md#fe-004--domain-based--layered); [navegação explícita](specs/frontend/README.md#fe-005--navegação-explícita-com-react-router), [gerenciamento de estado](specs/frontend/README.md#fe-006--gerenciamento-de-estado-por-responsabilidade) e [camada de comunicação](specs/frontend/README.md#fe-007--api-client-layer-fachada-e-fronteira-pública).

  - [Engine do tabletop](specs/frontend/README.md#fe-008--pixijs-como-renderizador-inicial-do-tabletop) — FE-008 a FE-012 aprovadas em 2026-12-05: PixiJS, composição, ferramentas, sistema espacial e histórico inicial. [Pesquisa](specs/frontend/engine-research.md) e [proposta técnica](specs/frontend/engine-composition-proposal.md) preservadas como referências.

  - [Componentização e Design System](specs/frontend/README.md#fe-013--componentização-por-domínio-e-componentes-compartilhados) — FE-013 a FE-016 aprovadas em 2026-12-05: componentes por domínio e compartilhados, Tailwind CSS e CSS Variables, Radix Primitives, shadcn/ui seletivo, Lucide e Design System incremental.

- [Segurança e identidade](specs/architecture/security-decisions.md) — SEC-001 a SEC-010 aprovadas em 2026-12-05: identidade global, autenticação stateful, autorização contextual em Go, isolamento por escopo, segurança da aplicação, GraphQL, WebSocket e assets; controles iniciais separados de evoluções, incluindo RLS. SEC-011 a SEC-013: contratos de aplicação aprovados, decisões de infraestrutura parcialmente aprovadas, pendentes de levantamento da VPS existente. Revisão lógica da modelagem concluída em DB-015 a DB-020; detalhes físicos por domínio.

- [Sincronização e consistência](specs/architecture/sync-decisions.md) — SYNC-001 a SYNC-006 aprovadas em 2026-12-05: persistência imediata das ações oficiais, transações, idempotência, publicação após commit, snapshots/deltas e reconciliação; Outbox como evolução.
- [Stack complementar](specs/architecture/tech-decisions.md) — TECH-001 a TECH-008 aprovadas em 2026-12-05, incluindo Go/Chi, pgx/sqlc, Goose, Coder WebSocket, gqlgen, Axios, npm, validação e testes; Watermill candidato a validar durante implementação.

## Refinamento da 006 Frontend

- [FE-024 — Consolidação das onze discussões](specs/frontend/refinamento-006-frontend.md), aprovada em 10/12/2026. Complementa a fundação da engine; sem autorização de implementação.

## Evolução futura

Cada área poderá receber diretórios de funcionalidades, quando o responsável decidir iniciar a especificação formal:

```text
specs/<area>/<nome-da-feature>/
├── spec.md
├── plan.md
└── tasks/
```

A estrutura acima é uma convenção futura. Nenhuma feature, plano de execução ou tarefa será criada nesta etapa.

As decisões de produto registradas são o ponto de partida; propostas técnicas são revisáveis e questões pendentes não devem ser tratadas como requisitos aprovados.

## Ideias para evolução

- [Registro de ideias](specs/ideas.md) — possibilidades de produto ainda não aprovadas como requisitos, incluindo área de personagens e entrada imersiva no mundo.

## Arquitetura de dados

- [Baseline de banco de dados 0.2](specs/architecture/database/README.md) — modelagem relacional inicial, dicionário, relacionamentos, isolamento e decisões.

## Revisão conceitual de 2026-12-03

As decisões de identidade, compartilhamento temporário, continuidade do mundo, edição, turnos, visibilidade e chat estão consolidadas no [registro de decisões](specs/architecture/database/decisions.md#revisão-conceitual-02--2026-12-03). A baseline relacional foi revisada em 2026-12-05 (0.2, 40 tabelas candidatas); detalhes físicos serão discutidos por domínio, sem homologação de schema ou autorização de implementação.

## Armazenamento

- [Decisão inicial e projeções de armazenamento](specs/infrastructure/storage.md) — Supabase Storage, PostgreSQL na VPS, capacidade e tráfego.
- [INF-008 — Organização física das chaves](specs/infrastructure/storage.md#inf-008--organização-física-das-chaves-de-objetos-2026-12-07) — aprovada em 2026-12-07: prefixos por tenant e finalidade, sem espelhar a hierarquia lógica; adaptação da 003 e alinhamento da 004 pendentes.


## Recorte 003 — Gerenciamento de mundos

Aprovado em 2026-12-05: DB-023, SEC-016, INF-005 e FE-018. Evolução incremental da baseline 0.2: 41 tabelas candidatas em dez schemas (40 anteriores + world.documents). Especificações executáveis nos repositórios Aether-Backend e Aether-Frontend; não autoriza implementação. Consultar [dados](specs/architecture/database/README.md), [segurança](specs/architecture/security-decisions.md), [armazenamento](specs/infrastructure/storage.md) e [frontend](specs/frontend/README.md).


## Recorte 004 — Biblioteca de assets

Aprovado em 2026-12-06: DB-024, SEC-017, INF-006 e FE-019. Biblioteca privada independente dos mundos, provisionamento sob demanda, organização e reuso; 41 tabelas candidatas preservadas. Consultar [dados](specs/architecture/database/decisions.md), [segurança](specs/architecture/security-decisions.md), [storage](specs/infrastructure/storage.md) e [frontend](specs/frontend/README.md). Sem autorização de implementação.


## Recorte 005 — Gerenciamento de cenários

Aprovado em 2026-12-06: DB-025, SEC-018, FE-020. Cenários hierárquicos, mapa opcional reutilizável, grade quadrada, versão otimista e reaproveitamento avaliado do protótipo próprio. GraphQL adiado; REST inicial. Ver [dados](specs/architecture/database/decisions.md), [frontend](specs/frontend/README.md) e [pesquisa](specs/frontend/engine-research.md). Sem autorização de implementação.


## Recorte 006 — Fundação da Aether Engine

Aprovado em 2026-12-06: DB-026, SEC-019, SYNC-007 e FE-021. Estúdio privado, PixiJS, camadas/objetos, clipboard, undo/redo e salvamento incremental idempotente via REST. 41 tabelas candidatas preservadas; 13 previstas fisicamente até 006 incluindo recibos. Ver [dados](specs/architecture/database/decisions.md), [sincronização](specs/architecture/sync-decisions.md), [frontend](specs/frontend/README.md). Sem autorização de implementação.


## Revisão de auditoria — armazenamento e integridade

Publicação aprovada em 2026-12-06: INF-007, DB-027, SYNC-008, SEC-020 e convenção de locks em [consistência](specs/architecture/database/consistency.md). Resolve documentalmente AUD-001/002/003/004/009/012/015; validações experimentais e execução permanecem pendentes. 41 tabelas candidatas, 13 físicas previstas até 006, sem novo serviço. Dois GET de consulta de tentativa (mundo e galeria) refinam a proposta de um único GET para preservar isolamento contextual.


## Revisão de auditoria — contratos e geometria (2026-12-06)

AUD-005/006 aprovados: sincronizar contrato 002 frontend e ajuste de mapa DB-028/FE-022. Sem nova tabela, endpoint ou tarefa; execução/validação pendentes.


## Revisão de auditoria — engine e interação (2026-12-06)

AUD-007/008/010 aprovados: DB-029, SYNC-009, FE-023, SEC-021. Proteção editorial local, diff simplificado, clipboard com identificação opaca e ramos independentes de implementação. Sem novas tabelas, rotas ou tarefas; sem execução.

## Checkpoint 006 e discussão funcional 007 (2026-12-12)

- [Checkpoint de homologação da 006](specs/checkpoint-006-homologacao.md): implementação com homologação parcial, evidências e pendências; sem encerramento integral.
- [Consolidação funcional da 007 — Gerenciamento de atores](specs/consolidacao-funcional-007-atores.md): quinze discussões aprovadas, fronteiras, proposta preliminar e questões abertas. Não é spec executável nem autorização de implementação. A baseline de dados requer revisão posterior.

## Consolidação técnica 007 — 12/12/2026

[Decisões técnicas aprovadas (discussões 16–37)](specs/consolidacao-tecnica-007-atores.md) complementam as quinze discussões funcionais. Baseline candidata evolui para 50 tabelas, 28 físicas previstas ao final da 007. Os totais anteriores continuam históricos. Sem autorização de spec executável ou implementação; homologação 006 permanece parcial.

## Consolidação 008 — Habilidades e dados (19/12/2026)

- [Consolidação funcional](specs/consolidacao-funcional-008-habilidades-e-dados.md) — decisões de produto: habilidades independentes com três escopos, categorias/grupos organizacionais, custos múltiplos, expressões nomeadas, rolagens avulsas e histórico de RPG.
- [Consolidação técnica](specs/consolidacao-tecnica-008-habilidades-e-dados.md) — 30 discussões e AUD-008-01–08 aprovados: Dice independente, parser próprio, autoridade Go, expressões e resultados inteiros, consistência transacional, histórico paginado e REST. Emenda conceitual à 007 registrada; amplitude/representação física, limites e benchmarks ainda pendentes.
- [Baseline de dados](specs/architecture/database/README.md#complemento-008--habilidades-e-dados-19122026), [sincronização](specs/architecture/sync-decisions.md), [backend](specs/backend/README.md) e [frontend](specs/frontend/README.md) complementados no recorte 008. Planejamento aprovado para registro, sem spec executável, DDL ou implementação autorizada.

- [Auditoria cruzada 008](specs/auditoria-cruzada-008-habilidades-e-dados.md) — dez refinamentos X01–X10 aprovados, contratos antecipados, tarefas preservadas; execução não autorizada.

## Consolidação 009 — Modo de sessão e experiência de mestragem (25/12/2026)

- [Consolidação funcional](specs/consolidacao-funcional-009-modo-sessao.md): três etapas e D01–D14 aprovadas, modo Estúdio/Sessão/Apresentação local, interação contextual, HUD, névoa, notas, turnos e visão geral; multiplayer ativo adiado.
- [Consolidação técnica](specs/consolidacao-tecnica-009-modo-sessao.md): arquitetura, persistência, integridade, duas auditorias frontend, modelo lógico candidato, contratos a detalhar e homologação conjunta 008/009. As decisões anteriores de multiplayer permanecem para evolução.
- Publicação documental autorizada na main; não autoriza specs executáveis, migrations, testes ou implementação. Meta de primeira partida 29/12, condicionada à homologação.

## Checkpoint 009 — MVP v1.0 (29/12/2026)

- [Baseline estável e homologação local](specs/checkpoint-009-mvp-v1.md): referências imutáveis dos dois repositórios, evidências de validação e limites do aceite. A implementação e a validação técnica estão concluídas; a Spec 009 permanece aberta quanto aos critérios obrigatórios ainda não comprovados. Deploy e partida experimental pendentes.

## Spec 010 — Apresentação remota por convite (29/12/2026)

[Consolidação funcional](specs/consolidacao-funcional-010-apresentacao-remota.md) e [consolidação técnica](specs/consolidacao-tecnica-010-apresentacao-remota.md). Planejamento aprovado em 29/12/2026 com X10-01 a X10-10. Implementação e homologação pendentes. Esta publicação autoriza apenas documentação.
