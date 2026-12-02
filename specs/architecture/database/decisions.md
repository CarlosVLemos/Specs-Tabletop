# Registro de decisões — baseline 0.1

Data: 2026-12-02. Revisão aprovada pelo responsável como ponto de partida evolutivo, não como schema físico final.

| ID | Estado | Decisão |
|---|---|---|
| DB-001 | Acordo | Usuário não possui is_master; autoridade é contextual. Separar conta, tenant e vínculo administrativo. |
| DB-002 | Acordo | Isolamento lógico em banco compartilhado entre mestres; convidados não recebem acesso administrativo automaticamente. |
| DB-003 | Acordo | Asset referencia arquivo via storage_key; objetos e mapas referenciam asset_id/background_asset_id. Posição física no cenário é independente. |
| DB-004 | Acordo | Separar definições reutilizáveis e instâncias individuais de atores. Gerar quantidade de instâncias a partir do modelo, com recursos próprios. |
| DB-005 | Acordo | Eliminar actor.tokens como tabela dedicada; scene.objects possui actor_instance_id opcional. Token continua sendo conceito visual. |
| DB-006 | Acordo | Recursos genéricos do mundo; separar valores iniciais do modelo e correntes da instância. Cor opcional para visualização, sem semântica de combate. |
| DB-007 | Acordo | version seletivo, não obrigatório; archived_at é data de arquivamento, não caminho. |
| DB-008 | Baseline candidata | PostgreSQL relacional, schemas por domínio, UUID, JSONB seletivo, integridade por FKs compostas. |
| DB-009 | Baseline candidata | RLS como defesa adicional, transações e idempotência; outbox e auditoria seletiva a avaliar. |
| DB-010 | Hipótese aberta | Mundo persistente e uma sessão ativa por mundo; campanhas paralelas e política de retomada ainda não fechadas. |
| DB-011 | Hipótese aberta | Convites com acesso sem conta, identidade temporária e granularidade das permissões. |
| DB-012 | Acordo inicial | Supabase Storage Free para objetos privados; PostgreSQL permanece na VPS. Estratégia de URL e ciclo de vida ainda a decidir. Ver [decisão de infraestrutura](../../infrastructure/storage.md). |
| DB-013 | Hipótese aberta | Habilidades atribuídas a definições, com política de propagação, cópia ou override individual nas instâncias a definir. |
| DB-014 | Hipótese aberta | Cardinalidade de tokens por instância, representação de névoa, efeitos globais e política de exclusão. |

## Revisão da proposta anterior

actor.actors foi substituída conceitualmente por actor.definitions e actor.instances. actor.tokens foi removida do inventário; actor.default_resources foi introduzida. Referências de controle, rolagem, recursos e turnos apontam a instâncias. Atribuição de habilidades a definições é candidata à revisão. O inventário resultante tem 33 tabelas candidatas, não um compromisso de implementação integral.

## Pendências transversais

Precisão numérica, tipos, nulabilidade, constraints compostas, integridade de subtipos, políticas de visibilidade, índices definitivos, exclusão/arquivamento, autenticação, capacidade e latência, contratos de eventos, persistência/retomada, estratégia de migration, testes, backup e recuperação.

O princípio de simplicidade permanece: a autoridade narrativa do mestre não deve ser substituída por simulação obrigatória. Ver [constituição](../../constitution.md).
