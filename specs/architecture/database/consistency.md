# Consistência, concorrência e tempo real

Referências: [backend](../../backend/README.md), [infraestrutura](../../infrastructure/README.md), [frontend](../../frontend/README.md), [dicionário](data-dictionary.md).

## Estado compartilhado

O banco guarda os dados duráveis; o runtime do mundo ativo pode coordenar alterações em memória, mas não é garantia única de integridade. Presença, cursor e zoom local não exigem persistência por evento. Sincronizar estado lógico, não frames, partículas ou cada pixel do arraste.

Mundo persistente e sessão temporária de compartilhamento são acordos: o cenário é único, não há cópia por partida; posições e recursos correntes dos atores permanecem. O mestre pode utilizar o mundo sem iniciar formalmente uma sessão. Uma sessão ativa por mundo continua apenas hipótese. SYNC-001 aprova persistência das ações oficiais duráveis ao confirmar a operação; edição de cenário exige salvamento manual e aviso de alterações não salvas, sem sobrescrever estado oficial alterado ao vivo. Detalhes de simultaneidade e fronteiras de edição permanecem abertos. Ver [decisões de sincronização](../sync-decisions.md).

## Operações concorrentes

SYNC-002 aprova coordenação seletiva por mundo e Read Committed como isolamento inicial usual, complementado por transações, atualizações condicionais, constraints, locks pontuais e versões quando necessário.

- Transações e atualizações incrementais/condicionais para recursos; locks de linha quando necessários. Um recurso com 200 de mana e duas ativações simultâneas de custo 120 não pode aceitar ambas se saldo negativo for proibido.
- Ativação de habilidade: validar autoridade, atribuição e custos; executar rolagem oficial, registrar resultado e descontar recursos atomicamente; publicar alterações confirmadas após commit.
- Inserção em lote de atores: criar instâncias, inicializar seus recursos e representações conforme operação consistente, sem alterar definição original.
- Transferências e revogações de controle precisam de consistência com a sessão e a autorização vigente, garantindo exclusividade bidirecional entre jogadores e atores. Validar autorização de movimentação concedida pelo mestre no servidor. Ajustes de HP/energia pelo mestre e jogador delegado devem evitar sobrescritas concorrentes.
- version BIGINT somente onde necessário para detectar conflitos de edição. Não confundir com histórico ou tornar obrigatório.
- Regras de allow_negative/allow_overflow devem ser verificadas com coerência transacional. CHECKs locais não consultam arbitrariamente outras tabelas; mecanismos adicionais serão decididos.

## Histórico de operações

Registrar operações aplicáveis do mestre para desfazer/refazer (Ctrl+Z/Ctrl+Y), inclusive remoção/reintrodução de elementos inseridos temporariamente quando aplicável. A abrangência, duração, granularidade, impacto de operações de outros participantes e persistência do histórico ainda serão definidos. Não equiparar version, auditoria, outbox e histórico de Undo/Redo nem pressupor Event Sourcing.

## Eventos e recuperação

Comandos representam intenção; eventos representam alterações confirmadas. SYNC-003 aprova idempotência de operações críticas com identidade, escopo, intenção e resultado, atomicamente com efeitos duráveis. SYNC-004 aprova publicação inicial após commit, sem efeitos de negócio obrigatórios dependentes do Pub/Sub volátil. Transactional Outbox é evolução seletiva, não requisito inicial. SYNC-005 aprova snapshot autorizado e deltas, recuperação na reconexão e ressincronização; distinguir revisões de estado e sequência de entrega por visão autorizada. Outbox não garante entrega exatamente uma vez. Auditoria seletiva, retenção e contratos concretos ainda a definir.

Não pressupor Event Sourcing nem broker obrigatório. Runtime coordenado por mundo ativo conforme ADR-005 e SYNC-002; detalhes de publicação, recuperação, retenção e escalabilidade permanecem a definir. Watermill é candidato a validar durante implementação conforme TECH-007.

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

DB-017 a DB-020: grade incorporada ao cenário; atributos personalizados e atribuições individuais de habilidades não devem sobrescrever estados de outras instâncias. Comunicação e idempotência independem de sessão RPG; mundo obrigatório na comunicação, escopo coerente e unicidade idempotente sem ambiguidades de NULL. Definir mecanismos físicos por domínio. Outbox permanece evolução.


## Convenção transversal de locks — AUD-004 (2026-12-06)

Ordem inicial aprovada para validar: capacidade global de storage (advisory lock transacional de chave fixa e documentada, apenas operações que alteram reserva/contagem) → tenant → world → scene → folder → asset. Dentro de cada tipo, ordenar UUID e adquirir conjunto necessário antes de mutações; não adquirir tipo anterior após posterior. Locks opcionais conforme conflito real; leitura não exige todos, não criar fila global. Operações de identidade/autorização devem documentar coordenação com revogação sem inverter a ordem. Resolver IDs preliminares sem confiar neles, revalidar contexto, versão, status e referências sob locks; se conjunto mudar, reiniciar transação com ordem correta. Workers seguem mesma ordem, não segurar lock enquanto Supabase responde, usar leases e revalidar finalização. Não liberar capacidade até ausência física comprovada e ausência de escrita tardia. Testar corrida reserva global, first tenant, hierarquia, arquivo/exclusão vs referência, save vs delete, cleanup vs upload e deadlocks; SQLSTATE 40P01/40001 tratados com rollback, retry limitado apenas quando semanticamente seguro, não repetir efeitos externos. Refinar granularidade por evidência antes de homologação.

## Complemento 007 — Concorrência de atores

[Discussões 27–29 e 37](../../consolidacao-tecnica-007-atores.md#concorrência-e-backend-2729) aprovam versões por definição/instância, deltas transacionais, lotes atômicos, recibos generalizados e extensão candidata de AUD-004. READ COMMITTED e ordenação de UUIDs preservados; validar ordem física, conflitos entre catálogos e exclusões antes do aceite. Não criar fila global.

## Complemento 008 — Ativação, integridade e histórico

[Consolidação técnica 008](../../consolidacao-tecnica-008-habilidades-e-dados.md) e [SYNC](../sync-decisions.md): proteger habilidade, ator e referências compatíveis sob ordem de locks ampliada da 007, a validar sem fila global; custo rígido exige pagamento integral, política flexível pode extrapolar com aviso. Validação e RNG no backend, avaliação racional limitada. Evento, recursos e recibo confirmados conjuntamente; falha aborta tudo. Replay autorizado antes de conflito de versão e sem repetição. Materialização provisória integra save da 007; histórico de RPG e estado oficial não são revertidos por undo editorial.

Índice candidato de communication.rpg_events: (tenant_id, world_id, created_at, id) para cursor; índices adicionais somente por consulta medida. Uma linha por operação, JSONB versionado; visibilidade original preservada e revelação auditável sem modificar resultado. Sem GIN indiscriminado, agrupamento por período, partições, sharding ou arquivo automático nesta etapa. Retenção de recibos distinta dos acontecimentos, sem limpeza automática antes de política explícita. Medir crescimento, contenção, paginação e recuperação. Sem benchmark executado.

Complemento X02/X05/X09: [auditoria cruzada](../../auditoria-cruzada-008-habilidades-e-dados.md). Serializar mesma chave antes de aleatoriedade; proteger presença do valor no proprietário além do catálogo, sob locks; lista leve sem JSONB completo, validar orçamento antes de commit.
