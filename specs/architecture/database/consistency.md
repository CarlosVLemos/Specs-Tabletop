# Consistência, concorrência e tempo real

Referências: [backend](../../backend/README.md), [infraestrutura](../../infrastructure/README.md), [frontend](../../frontend/README.md), [dicionário](data-dictionary.md).

## Estado compartilhado

O banco guarda os dados duráveis; o runtime da sessão pode coordenar alterações em memória, mas não é garantia única de integridade. Presença, cursor e zoom local não exigem persistência por evento. Sincronizar estado lógico, não frames, partículas ou cada pixel do arraste.

A política candidata mais simples é mundo persistente com sessão temporária, possivelmente uma sessão ativa por mundo para evitar conflitos. Não foi fechada como regra definitiva; campanhas paralelas, retomada de progresso e separação do estado base/estado em partida precisam de decisão.

## Operações concorrentes

- Transações e atualizações incrementais/condicionais para recursos; locks de linha quando necessários. Um recurso com 200 de mana e duas ativações simultâneas de custo 120 não pode aceitar ambas se saldo negativo for proibido.
- Ativação de habilidade: validar autoridade, atribuição e custos; executar rolagem oficial, registrar resultado e descontar recursos atomicamente; publicar alterações confirmadas após commit.
- Inserção em lote de atores: criar instâncias, inicializar seus recursos e representações conforme operação consistente, sem alterar definição original.
- Transferências e revogações de controle precisam de consistência com a sessão e a autorização vigente.
- version BIGINT somente onde necessário para detectar conflitos de edição. Não confundir com histórico ou tornar obrigatório.
- Regras de allow_negative/allow_overflow devem ser verificadas com coerência transacional. CHECKs locais não consultam arbitrariamente outras tabelas; mecanismos adicionais serão decididos.

## Eventos e recuperação

Comandos representam intenção; eventos representam alterações confirmadas. Propostas: idempotência por sessão/comando com associação à identidade do emissor, Transactional Outbox para registrar eventos na mesma transação de negócio, e auditoria seletiva. Outbox não garante por si só entrega exatamente uma vez ao cliente; duplicatas, ordenação, reconnect e ressincronização exigem protocolo próprio.

Não pressupor Event Sourcing nem broker obrigatório. Runtime por sessão com goroutines/channels é hipótese do backend; publicação confiável, recuperação após falha, retenção e eventual escalabilidade ainda a definir.

## Índices candidatos

| Tabela | Índice candidato |
|---|---|
| world.worlds | (tenant_id) |
| scene.scenes | (tenant_id, world_id) |
| scene.objects | (tenant_id, scene_id, layer_id, sort_order) |
| asset.assets | (tenant_id, created_at) |
| actor.definitions / actor.instances | (tenant_id, world_id) |
| actor.resources | PK composta (actor_instance_id, resource_definition_id) |
| session.sessions | (tenant_id, world_id, status) |
| session.participants | (session_id, status) |
| session.actor_controls | (session_id, actor_instance_id) |
| communication.messages | (session_id, created_at, id) |
| integration.outbox_events | Índice parcial para publicação pendente, se adotado |

Avaliar índices das FKs compostas e evitar duplicar índices gerados por PK/UQ. Índices únicos parciais podem implementar controle exclusivo ativo ou sessão ativa única se essas políticas forem aprovadas. Não adotar particionamento, sharding ou PostGIS sem necessidade demonstrada. Nenhum benchmark foi executado.
