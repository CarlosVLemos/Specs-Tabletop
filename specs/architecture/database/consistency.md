# Consistência, concorrência e tempo real

Referências: [backend](../../backend/README.md), [infraestrutura](../../infrastructure/README.md), [frontend](../../frontend/README.md), [dicionário](data-dictionary.md).

## Estado compartilhado

O banco guarda os dados duráveis; o runtime da sessão pode coordenar alterações em memória, mas não é garantia única de integridade. Presença, cursor e zoom local não exigem persistência por evento. Sincronizar estado lógico, não frames, partículas ou cada pixel do arraste.

Mundo persistente e sessão temporária de compartilhamento são acordos: o cenário é único, não há cópia por partida; posições e recursos correntes dos atores permanecem. O mestre pode utilizar o mundo sem iniciar formalmente uma sessão. Uma sessão ativa por mundo continua apenas hipótese; simultaneidade, reconexão e momento de gravação das ações ao vivo ainda precisam de decisão. Edição de cenário exige salvamento manual e aviso de alterações não salvas.

## Operações concorrentes

- Transações e atualizações incrementais/condicionais para recursos; locks de linha quando necessários. Um recurso com 200 de mana e duas ativações simultâneas de custo 120 não pode aceitar ambas se saldo negativo for proibido.
- Ativação de habilidade: validar autoridade, atribuição e custos; executar rolagem oficial, registrar resultado e descontar recursos atomicamente; publicar alterações confirmadas após commit.
- Inserção em lote de atores: criar instâncias, inicializar seus recursos e representações conforme operação consistente, sem alterar definição original.
- Transferências e revogações de controle precisam de consistência com a sessão e a autorização vigente, garantindo exclusividade bidirecional entre jogadores e atores. Validar autorização de movimentação concedida pelo mestre no servidor. Ajustes de HP/energia pelo mestre e jogador delegado devem evitar sobrescritas concorrentes.
- version BIGINT somente onde necessário para detectar conflitos de edição. Não confundir com histórico ou tornar obrigatório.
- Regras de allow_negative/allow_overflow devem ser verificadas com coerência transacional. CHECKs locais não consultam arbitrariamente outras tabelas; mecanismos adicionais serão decididos.

## Histórico de operações

Registrar operações aplicáveis do mestre para desfazer/refazer (Ctrl+Z/Ctrl+Y), inclusive remoção/reintrodução de elementos inseridos temporariamente quando aplicável. A abrangência, duração, granularidade, impacto de operações de outros participantes e persistência do histórico ainda serão definidos. Não equiparar version, auditoria, outbox e histórico de Undo/Redo nem pressupor Event Sourcing.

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

Avaliar índices das FKs compostas e evitar duplicar índices gerados por PK/UQ. Índices únicos parciais são candidatos para implementar o controle ativo exclusivo já acordado, nos dois sentidos; escopo físico e mecanismo definitivo permanecem abertos. Sessão ativa única por mundo continua hipótese. Não adotar particionamento, sharding ou PostGIS sem necessidade demonstrada. Nenhum benchmark foi executado.
