# Arquitetura de dados — baseline 0.1

**Estado:** contrato inicial aprovado para evolução documental em 2026-12-02, alinhado ao contrato conceitual 0.2 em 2026-12-03. Não é schema físico homologado, migration ou autorização de implementação.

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
| identity | Usuários, tenants, vínculos | 3 |
| world | Mundos e regras | 2 |
| asset | Arquivos e pastas | 2 |
| scene | Cenários, objetos, grade, ações, névoa, efeitos | 6 |
| actor | Definições, instâncias, recursos e marcadores | 6 |
| combat | Habilidades, atribuições e custos | 3 |
| session | Sessões, participantes, convites, controle e turnos | 6 |
| communication | Chat e rolagens | 2 |
| audit | Auditoria | 1 |
| integration | Idempotência e outbox | 2 |
| **Total** | Inventário candidato, não escopo de primeira entrega | **33** |

## Princípio central de reutilização

O mestre cadastra uma vez e reutiliza quantas vezes quiser; cada instância possui estado independente. Arquivos físicos são referenciados por assets. Definições de atores contêm valores iniciais, enquanto instâncias contêm estado corrente. Tokens são objetos de cenário vinculados a instâncias, sem tabela dedicada. Recursos possuem definições genéricas, com cor de apresentação opcional.

## Documentos

- [Conventions](conventions.md): nomenclatura, tipos, ciclo de vida e JSONB.
- [Data dictionary](data-dictionary.md): inventário de tabelas e colunas candidatas.
- [Relationships](relationships.md): relações, cardinalidades e invariantes.
- [Multi-tenancy](multi-tenancy.md): isolamento, autorização e integridade composta.
- [Consistency](consistency.md): concorrência, transações, índices e tempo real.
- [Decisions](decisions.md): acordos e pendências.

O modelo deve ser revisado antes de qualquer implementação. Mundo e cenários possuem estado persistente único; posições e recursos dos atores continuam entre partidas, sem entidades próprias de campanha. O momento de gravação das ações ao vivo, tipos finais, constraints, permissões detalhadas, índices e estratégias de recuperação permanecem sujeitos à validação. As decisões novas não homologam colunas ou tabelas físicas nem exigem novas tabelas neste momento.

## Lembrete para revisão de dados — 2026-12-05

A baseline de 33 tabelas candidatas antecede SEC-001 e SEC-002. A próxima revisão deve reconciliar conta global, vínculos de tenant e mundo, autenticação stateful, identidade temporária, dois propósitos de convite, participação RPG, associação permanente a personagens e delegação ativa. Ver [decisões de segurança](../security-decisions.md#lembrete-obrigatório-para-revisão-da-modelagem-de-dados). O inventário, dicionário e relacionamentos físicos não foram alterados neste registro; não inferir novas tabelas ou migrations.

SEC-003 a SEC-006 aprovam isolamento inicial no Go com contexto limitado e evolução posterior para RLS. A revisão de dados deve avaliar integridade por escopo e preservar condições para a evolução, sem exigir políticas RLS na primeira implementação. Ver [decisões de segurança](../security-decisions.md).

SYNC-001 a SYNC-006 e TECH-002/003/006 devem orientar a revisão da baseline: persistência imediata de ações oficiais duráveis, salvamento manual de rascunhos, atomicidade, idempotência crítica, snapshots/deltas e pgx/sqlc, Goose, Testcontainers. Outbox e RLS são evoluções; o inventário de 33 tabelas candidatas não representa requisitos iniciais nem foi alterado. Ver [sincronização](../sync-decisions.md) e [stack complementar](../tech-decisions.md).
