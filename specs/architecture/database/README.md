# Arquitetura de dados — baseline 0.2

**Estado:** baseline lógica 0.2 aprovada em 2026-12-05, preservando a estrutura original e incorporando DB-015 a DB-020. Detalhamento físico incremental por domínio. Não é schema físico homologado, migration ou autorização de implementação.

## Referências

- [Constituição](../../constitution.md)
- [Arquitetura](../README.md)
- [Backend](../../backend/README.md)
- [Frontend](../../frontend/README.md)
- [Infraestrutura](../../infrastructure/README.md)

## Objetivo

Modelar o Tabletop em um banco relacional compartilhado, com isolamento entre tenants, integridade referencial, suporte a sistemas Homebrew e operações em tempo real. O mestre é a autoridade narrativa; o banco não interpreta regras de combate.

## Organização candidata

PostgreSQL, um banco, schemas por domínio e não por tenant. Os schemas são namespaces, não serviços independentes nem fronteiras de autorização por si mesmos.

| Schema | Responsabilidade | Tabelas candidatas |
|---|---|---:|
| identity | Contas, tenants, vínculos, autenticação e identidades temporárias | 6 |
| world | Mundos, regras, documentos, vínculos permanentes e convites | 5 |
| asset | Arquivos e pastas | 2 |
| scene | Cenários, objetos, grade, ações, névoa, efeitos | 6 |
| actor | Definições, instâncias, recursos, marcadores e associações | 7 |
| combat | Habilidades, atribuições por modelo/instância e custos | 4 |
| session | Sessões, participantes, convites, controle e turnos | 6 |
| communication | Chat e rolagens | 2 |
| audit | Auditoria | 1 |
| integration | Idempotência e outbox | 2 |
| **Total** | Inventário candidato, incluindo evoluções | **41** |

## Princípio central de reutilização

O mestre cadastra uma vez e reutiliza quantas vezes quiser; cada instância possui estado independente. Arquivos físicos são referenciados por assets. Definições de atores contêm valores iniciais, enquanto instâncias contêm estado corrente. Tokens são objetos de cenário vinculados a instâncias, sem tabela dedicada. Recursos possuem definições genéricas, com cor de apresentação opcional.

## Documentos

- [Conventions](conventions.md): nomenclatura, tipos, ciclo de vida e JSONB.
- [Data dictionary](data-dictionary.md): inventário de tabelas e colunas candidatas.
- [Relationships](relationships.md): relações, cardinalidades e invariantes.
- [Multi-tenancy](multi-tenancy.md): isolamento, autorização e integridade composta.
- [Consistency](consistency.md): concorrência, transações, índices e tempo real.
- [Decisions](decisions.md): acordos e pendências.

## Revisão aprovada — 2026-12-05

O inventário anterior declarava 33 tabelas, mas o dicionário continha 34 (sete em scene, não seis). A revisão acrescenta sete tabelas e incorpora grid_settings em scenes: 34 + 7 - 1 = 40. Preservados os dez schemas e o núcleo do modelo. Ver [DB-015 a DB-020](decisions.md#revisão-lógica-02--2026-12-05).

A revisão atende SEC-001/002 (identidade e autenticação), SEC-003 a SEC-006 (autorização e integridade por escopo), SYNC-001 a SYNC-006 (persistência, idempotência e sincronização) e TECH-002/003/006 (pgx/sqlc, Goose e testes). O detalhamento de cada domínio ocorrerá quando suas funcionalidades forem especificadas, antes das migrations correspondentes, sem exigir uma segunda fase de revisão global. Tipos finais, cardinalidades, constraints, índices, retenção, permissões e questões abertas permanecem sujeitos à discussão incremental.

Não implementar as 40 tabelas antecipadamente. Estruturas iniciais acompanham as respectivas funcionalidades; pastas e auditoria seletiva conforme necessidade; outbox e RLS são evoluções. Não criar tabelas para conexão WebSocket, câmera, prévias ou filas em memória. O histórico de undo/redo após salvamento continua aberto. Nenhum DDL ou migration foi produzido.


## Complemento DB-023 — 003 (2026-12-05)

Aprovação incremental de world.documents: 40 + 1 = 41 tabelas candidatas; dez schemas preservados. A 003 materializa seis tabelas adicionais (tenants, tenant_memberships, worlds, rules, documents, assets), totalizando oito após 002. O recorte não autoriza migrations. Os totais anteriores são históricos.


## Complemento DB-024 — 004 (2026-12-06)

Materializar asset.folders, já existente na baseline, e evoluir asset.assets. Inventário lógico continua 41 tabelas em dez schemas; nove tabelas de negócio após 002–004. Provisionamento de tenant pessoal passa a primeira mutação válida que necessite dele, sem alteração retroativa das specs históricas. Ver [DB-024](decisions.md).


## Complemento DB-025 — 005 (2026-12-06)

Materializar scene.scenes, já candidata. Total lógico 41 tabelas em dez schemas; dez tabelas de negócio após 002–005. Grade incorporada, hierarquia opcional e versão otimista; ver [DB-025](decisions.md).


## Complemento DB-026 — 006

Materializar scene.layers, scene.objects e integration.processed_commands, candidatas existentes. Baseline lógica 41 em dez schemas; 13 tabelas físicas previstas após 006, das quais 12 de domínio e uma de apoio à idempotência. Ver [DB-026](decisions.md).

## Complemento 007 — Gerenciamento de atores (12/12/2026)

[Consolidação técnica aprovada](../../consolidacao-tecnica-007-atores.md#dados-1626): 50 tabelas candidatas em dez schemas, 16 em actor (7 históricas + 9 novas), 15 de actor previstas na 007, excluindo assignments; 28 físicas previstas após 007 (13 anteriores + 15). As contagens anteriores são históricas. Atributos relacionais, catálogos por escopo, categorias, pastas, tags e condições; scene.objects representa tokens, sem nova tabela de tokens. Desenho físico e migrations não autorizados.

## Complemento 008 — Habilidades e dados (19/12/2026)

A [consolidação técnica 008](../../consolidacao-tecnica-008-habilidades-e-dados.md#3-modelagem-lógica-candidata) substitui as quatro tabelas históricas candidatas de combat por seis candidatas de ability: abilities, categories, groups, costs, expressions e expression_attributes. communication.rpg_events substitui communication.dice_rolls, sem aumento líquido nesta fronteira; integration.processed_commands é reutilizada. Dice não tem schema próprio.

| Inventário | 007 (projeção anterior) | 008 (projeção candidata) |
|---|---:|---:|
| Tabelas candidatas | 50 | 52 |
| Schemas candidatos | 10 | 10 (ability substitui combat vazio) |
| Tabelas físicas previstas | 28 | 35 (28 + 6 + 1) |

Contagens condicionadas à conferência do estado real; o quadro inicial deste documento é histórico. Modelo unificado com três escopos, cópias independentes, vínculos estáveis, histórico por mundo sem sessão obrigatória. A emenda 007 torna valores e limites de atributos numéricos/recursos inteiros; tipos físicos e transporte pendentes. Nenhum DDL ou migration autorizado. Ver [dicionário](data-dictionary.md), [relações](relationships.md), [consistência](consistency.md) e [registro de decisões](decisions.md).

## Complemento 009 — Sessão do mestre (25/12/2026)

A [consolidação técnica](../../consolidacao-tecnica-009-modo-sessao.md) delimita unidades lógicas: sessão, associação de instâncias participantes, HUD, ordem/rodada/ator atual, notas de campanha e de sessão, névoa por cenário e contexto de sessão opcional em communication.rpg_events. Não materializar convidados, convites, vínculos de jogadores, chat ou delegações. O schema session permanece candidato histórico; associação de atores não equivale a participação autenticada. Contagem de tabelas físicas e lógicas da 009 depende da auditoria de migrations reais, inclusive 00012, e desenho físico posterior; não alterar os totais históricos da 008 nem assumir nova tabela por conceito. Ver [registro de decisões](decisions.md). Nenhum DDL ou execução autorizados.
