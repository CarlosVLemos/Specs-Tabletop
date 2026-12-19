# Dicionário de dados — baseline lógica 0.2

Referências: [baseline](README.md), [convenções](conventions.md), [relacionamentos](relationships.md), [backend](../../backend/README.md), [frontend](../../frontend/README.md).

Inventário lógico aprovado para evolução incremental por domínio em 2026-12-05. Tabelas e colunas continuam candidatas ao desenho físico; não criar todas antecipadamente. PK = chave primária; FK = referência; UQ = unicidade. As listas são indicativas, não DDL. As FKs devem respeitar os escopos compostos descritos em [multi-tenancy](multi-tenancy.md); a nulabilidade, defaults, tipos exatos, ações referenciais, CHECKs e índices definitivos são pendências. Em particular, version é seletivo, não convenção obrigatória. UUID nas chaves é a direção inicial.

## identity

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| users | id UUID PK; email TEXT UQ; password_hash TEXT; username TEXT UQ; display_name VARCHAR(100); status VARCHAR(20); email_verified_at TIMESTAMPTZ opcional; created_at, updated_at TIMESTAMPTZ | Conta global. Cadastro requer username, display_name, e-mail e senha. Username único globalmente, 3–32 caracteres ASCII (letras minúsculas, números, pontos e underscores), sem distinção de caixa; display_name obrigatório, não único, 1–100 caracteres, permite espaços, acentos, Unicode e emojis. UUID permanece identificador relacional estável. Ambos poderão ser alterados futuramente, com restrições de username a definir. Ver DB-021; constraints e normalização física a detalhar. E-mail permanece não verificado na entrega inicial sem serviço de envio. Argon2id conforme SEC-002. Não possui is_master. |
| tenants | id UUID PK; personal_owner_id UUID FK opcional UQ; name VARCHAR(150); status VARCHAR(20); created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Espaço administrativo. |
| tenant_memberships | tenant_id, user_id UUID PK composta/FKs; role VARCHAR(30); created_at TIMESTAMPTZ | Vínculo administrativo; papéis candidatos owner/admin/editor. Jogadores convidados não recebem membership automaticamente. |
| auth_sessions | id UUID PK; user_id ou guest_identity_id UUID FK (exclusivos); token_hash UQ; created_at, expires_at, revoked_at TIMESTAMPTZ; dados de rotação e CSRF a detalhar | Sessão de autenticação stateful, independente da partida. Uma identidade exclusivamente; hash de token opaco conforme SEC-002. |
| account_tokens | id UUID PK; user_id UUID FK; purpose; token_hash UQ; expires_at, consumed_at, revoked_at, created_at TIMESTAMPTZ | Recuperação de senha e verificação de e-mail, separados da autenticação e convites. Consumo único quando aplicável. |
| guest_identities | id UUID PK; tenant_id, world_id e escopo de sessão RPG; display_name; expires_at, revoked_at, created_at TIMESTAMPTZ | Identidade técnica temporária, sem conta global nem reconhecimento entre partidas; referências, retenção e ciclo de vida a detalhar. |

## world

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| worlds | id UUID PK; tenant_id UUID FK; name VARCHAR(150); description TEXT; cover_asset_id UUID FK opcional; system_name VARCHAR(150) opcional; settings JSONB; created_by UUID FK; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Mundo pertencente a um tenant, sem entidade própria de campanha/cidade; cenários representam esses conceitos. system_name apenas descritivo. |
| rules | id UUID PK; tenant_id, world_id UUID FKs; title VARCHAR(200); content TEXT; visibility VARCHAR(20); sort_order INTEGER; created_at, updated_at TIMESTAMPTZ | Regras Homebrew textuais; inicialmente gerenciamento privado pelo mestre. |
| documents | id UUID PK; tenant_id, world_id, asset_id UUID FKs por escopo; name VARCHAR(200); created_by UUID FK; created_at, updated_at TIMESTAMPTZ | Documento privado de um mundo; limite padrão configurável 10, incluindo reservas ativas. Sem quota acumulada definida. Ver DB-023. |
| memberships | id UUID PK; tenant_id, world_id, user_id UUID FKs; status; created_at, revoked_at TIMESTAMPTZ; unicidade por mundo/usuário a detalhar | Vínculo permanente de jogador, independente de sessão RPG; não concede acesso administrativo ao tenant. |
| invites | id UUID PK; tenant_id, world_id, created_by UUID FKs; token_hash UQ; expires_at, revoked_at, created_at TIMESTAMPTZ; limites/consumo a detalhar | Convite de inscrição permanente, exige conta existente ou cadastrada; distinto de session.invites. |

## asset

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| assets | id UUID PK; tenant_id UUID FK; folder_id UUID FK opcional (se pastas adotadas); name VARCHAR(200); original_filename TEXT; storage_key TEXT UQ; media_type VARCHAR(100); size_bytes BIGINT; width, height INTEGER opcionais; checksum TEXT opcional; status VARCHAR(20); metadata JSONB opcional; created_by UUID FK; created_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Metadados e referência a um arquivo físico, sem duplicar imagens por cenário. |
| folders | id UUID PK; tenant_id UUID FK; parent_id UUID FK opcional; name VARCHAR(150); created_at TIMESTAMPTZ | Organização opcional da biblioteca; impedir ciclos de hierarquia. |

Exemplo conforme [INF-008](../../infrastructure/storage.md#inf-008--organização-física-das-chaves-de-objetos-2026-12-07): `storage_key = {tenant_id}/gallery/{asset_id}` (UUIDs canônicos, sem extensão); capas e documentos usam respectivamente `covers` e `documents` no lugar de `gallery`. Mundo, categoria e pasta lógica permanecem no PostgreSQL. A chave física é imutável e gerada pelo servidor. Cem objetos podem usar o mesmo asset; a posição de cada objeto é independente. Mapas e retratos também referenciam assets. O provedor inicial é Supabase Storage Free; storage_key permanece independente do fornecedor. Ver [decisão de infraestrutura](../../infrastructure/storage.md).

## scene

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| scenes | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(150); description TEXT; background_asset_id UUID FK opcional; parent_scene_id UUID FK opcional; width, height INTEGER; grid_enabled, grid_snap_enabled BOOLEAN; grid_cell_size, grid_distance_per_cell, grid_line_width, grid_line_opacity, grid_offset_x, grid_offset_y NUMERIC; grid_distance_unit, grid_line_color VARCHAR(20); version BIGINT se necessário; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Mapa importado e dimensões lógicas; grade incorporada com campos tipados (DB-017), sem ciclo de vida independente; hierarquia organizacional opcional, sem determinar a navegação. |
| layers | id UUID PK; tenant_id, scene_id UUID FKs; name VARCHAR(100); layer_type VARCHAR(30); sort_order INTEGER; visible, locked BOOLEAN; opacity NUMERIC | Organização espacial e renderização. Visibilidade visual não substitui autorização. |
| objects | id UUID PK; tenant_id, world_id, scene_id, layer_id UUID FKs; asset_id UUID FK opcional; actor_instance_id UUID FK opcional; name VARCHAR(150); object_type VARCHAR(30); position_x, position_y, width, height, rotation, opacity NUMERIC; sort_order INTEGER; visibility VARCHAR(20); locked BOOLEAN; properties JSONB; version BIGINT se necessário; created_at, updated_at TIMESTAMPTZ | Objeto genérico: imagem, marcador, zona, token etc. A imagem referenciada e a transformação espacial são independentes. |
| object_actions | id UUID PK; tenant_id, world_id, object_id UUID FKs; action_type, trigger_type, authorization VARCHAR(30); target_scene_id UUID FK opcional; target_position_x, target_position_y NUMERIC opcionais; enabled BOOLEAN; configuration JSONB | Ações configuráveis, sobretudo navegação. Destino relacional, não escondido no JSONB. |
| fog_regions | id UUID PK; tenant_id, scene_id UUID FKs; geometry JSONB; operation VARCHAR(20); sort_order INTEGER; created_at TIMESTAMPTZ | Regiões de ocultação/revelação compartilhadas por todos os jogadores. Representação vetorial ou raster ainda em avaliação. |
| effects | id UUID PK; tenant_id, scene_id UUID FKs; object_id UUID FK UQ; effect_type VARCHAR(50); configuration JSONB; enabled BOOLEAN; started_at, expires_at TIMESTAMPTZ opcionais | Fenômeno visual ligado ao objeto espacial, sem processamento de partículas no banco. Efeitos globais e temporários precisam de validação de modelagem. |

Uma porta não precisa de um tipo próprio: pode ser uma imagem com ação navigate_scene. Uma zona pode não possuir asset. actor_instance_id preenchido representa um token de ator; NULL representa objeto comum. Não criar tabela actor.tokens.

## actor

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| definitions | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(150); actor_type VARCHAR(30); description TEXT; portrait_asset_id UUID FK opcional; movement_limit_enabled BOOLEAN; movement_limit NUMERIC opcional; attributes JSONB; metadata JSONB; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Modelo reutilizável de personagem, NPC ou monstro. |
| instances | id UUID PK; tenant_id, world_id, definition_id UUID FKs; name VARCHAR(150); status VARCHAR(20); attributes JSONB; metadata JSONB; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Entidade individual com identidade persistente. Edição individual permitida; representação física de overrides e estados finais ainda a definir. |
| resource_definitions | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(100); description TEXT; color VARCHAR(20) opcional; icon_asset_id UUID FK opcional; allow_negative, allow_overflow BOOLEAN | Recurso genérico do mundo. Cor apenas para apresentação; fallback ao tema. |
| default_resources | tenant_id, world_id, actor_definition_id, resource_definition_id UUID FKs; PK composta (actor_definition_id, resource_definition_id); initial_value NUMERIC; max_value NUMERIC opcional | Valores iniciais para gerar novas instâncias. |
| resources | tenant_id, world_id, actor_instance_id, resource_definition_id UUID FKs; PK composta (actor_instance_id, resource_definition_id); current_value NUMERIC; max_value NUMERIC opcional; version BIGINT somente se necessário; updated_at TIMESTAMPTZ | Valores independentes de cada entidade; não EAV irrestrito. |
| markers | id UUID PK; tenant_id, actor_instance_id UUID FKs; name VARCHAR(100); description TEXT; color VARCHAR(20) opcional; icon_asset_id UUID FK opcional; created_at TIMESTAMPTZ | Condições narrativas manuais, sem automação obrigatória por turno. |
| assignments | id UUID PK; tenant_id, world_id, world_membership_id, actor_instance_id UUID FKs; assigned_at, revoked_at TIMESTAMPTZ | Associação permanente de personagem a jogador vinculado ao mundo; distinta de session.actor_controls. Cardinalidades e unicidade a detalhar. |

Atributos personalizados inicialmente em JSONB validado, copiados da definição para a instância, distintos dos recursos consumíveis e de metadata genérica. Estrutura, tipos, limites e autorização de atributos a detalhar; normalização em tabelas especializadas é evolução se necessária (DB-018).

Fluxo: cadastrar Goblin uma vez, escolher quantidade 10, criar dez instâncias e copiar valores iniciais em uma operação consistente; colocar os respectivos objetos no cenário. Cada goblin perde vida independentemente. Se todos forem derrotados, basta inserir outra quantidade a partir da mesma definição. Alterar HP inicial afeta futuras instâncias, não sobrescreve HP atual. Não impor morte automática nem bloquear movimento ou habilidades automaticamente ao atingir zero; o HUD indica HP zero com retrato em escala de cinza e X vermelho. Múltiplas representações da mesma instância são permitidas; recursos correntes e posições persistem entre partidas. Propagação de atributos da definição e semântica operacional de movimento/localização com múltiplas representações permanecem abertas.

## combat

**Histórico:** o complemento 008 deste documento substitui as candidatas de habilidades deste schema pela entidade unificada de ability; não materializar o quadro histórico.

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| abilities | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(150); description TEXT; dice_expression VARCHAR(200) opcional; icon_asset_id UUID FK opcional; created_at, updated_at TIMESTAMPTZ | Habilidade reutilizável: descrição, dado e custo opcional. |
| ability_costs | tenant_id, world_id, ability_id, resource_definition_id UUID FKs; PK composta (ability_id, resource_definition_id); amount NUMERIC | Custo ligado ao recurso correto; suporte estrutural candidato a vários custos. |
| actor_abilities | tenant_id, world_id, actor_definition_id, ability_id UUID FKs; PK composta (actor_definition_id, ability_id); sort_order INTEGER; assigned_at TIMESTAMPTZ | Atribuição candidata de habilidade a um modelo reutilizável. Política de cópia, atualização e overrides individuais em instâncias permanece aberta. |
| instance_abilities | tenant_id, world_id, actor_instance_id, ability_id UUID FKs; sort_order; assigned_at TIMESTAMPTZ; chave candidata por instância/habilidade | Atribuições individuais de habilidades, independentes do conjunto do modelo. Inicialização a partir do modelo e política de propagação/overrides a detalhar. |

O resultado da rolagem não é semanticamente dano/cura; o mestre interpreta. Não criar tabelas de resistências ou fórmulas universais. Validar custo e expressão; a aplicação da habilidade deve ser atômica. Jogador delegado pode ativar habilidades do próprio ator, com custo e rolagem configurados automáticos e sem bloqueio por turno. Mestre e jogador delegado podem ajustar HP/energia; visibilidade desses recursos é coletiva para o grupo e oculta por padrão para inimigos. O HUD deriva a composição do grupo das atribuições ativas de atores aos jogadores. O mestre escolhe as cores das barras e pode ocultar/reexibir o HUD. Jogadores consultam atributos dos personagens do grupo, mas somente habilidades do próprio ator delegado. Não introduzir colunas obrigatórias específicas de HP/energia nesta revisão; associação das barras aos recursos e representação física das configurações ainda abertas.

## session

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| sessions | id UUID PK; tenant_id, world_id, host_user_id UUID FKs; presented_scene_id UUID FK opcional; name VARCHAR(150); status, participation_mode VARCHAR(20); settings JSONB; version BIGINT se necessário; created_at, started_at, ended_at TIMESTAMPTZ (início/fim opcionais) | Contexto temporário de compartilhamento e interação em mundo existente, distinto da localização dos atores; uso do mundo sozinho não exige início formal de sessão. |
| participants | id UUID PK; tenant_id, session_id UUID FKs; user_id ou guest_identity_id UUID FK (exclusivos); world_id UUID FK; display_name VARCHAR(100); role, status VARCHAR(20); permissions JSONB; joined_at, removed_at TIMESTAMPTZ (remoção opcional) | Participação temporária autenticada tecnicamente; convidado informa apenas nome e não tem identidade persistente entre partidas. Acesso de uma hora por padrão, prorrogável; expiração individual e vínculo com identidade temporária a detalhar. |
| invites | id UUID PK; tenant_id, session_id UUID FKs; token_hash TEXT UQ; expires_at TIMESTAMPTZ; max_uses INTEGER opcional; use_count INTEGER; revoked_at TIMESTAMPTZ opcional; created_by UUID FK; created_at TIMESTAMPTZ | Convite por link; token original não armazenado na proposta. Dez convidados por padrão; limite absoluto, semântica de usos e validade do link versus acesso individual ainda abertos. Consumo atômico candidato. |
| actor_controls | id UUID PK; tenant_id, world_id, session_id, participant_id, actor_instance_id UUID FKs; permissions JSONB; granted_at, revoked_at TIMESTAMPTZ (revogação opcional) | Concessão/revogação de controle exclusivo entre jogadores: no máximo um ator por jogador e um jogador por ator. Autorização de movimentação concedida pelo mestre; autoridade do mestre independente. Constraints físicas e representação de permissões a detalhar. |
| turn_trackers | id UUID PK; tenant_id, session_id, scene_id UUID FKs; current_entry_id UUID FK opcional; round_number INTEGER; enabled BOOLEAN | Organização opcional de turnos, ordem manual e avanço pelo mestre ou pelo jogador no próprio turno; escopo por cenário permanece candidato. |
| turn_entries | id UUID PK; tenant_id, tracker_id, actor_instance_id UUID FKs; sort_order INTEGER; movement_used NUMERIC | Ordem e movimentação consumida, se habilitada. |

A localização é representada pelos objetos de cenário vinculados às instâncias, não por presented_scene_id. A sessão pode apresentar outra cena sem transportar atores. Múltiplas representações são permitidas; localização operacional e movimento ainda requerem definição. Identidade temporária e autenticação são representadas em identity; participação e delegação continuam distintas. Posições e recursos correntes persistem no mundo, sem cópia do cenário por sessão.

## communication

**Histórico:** o complemento 008 substitui a candidata dice_rolls por rpg_events, sem exigir mensagem ou sessão. As demais candidaturas de comunicação permanecem futuras.

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| messages | id UUID PK; tenant_id, world_id UUID FKs; session_id UUID FK opcional; participant_id UUID FK opcional; identidade do autor (conta, convidado ou sistema), a detalhar; message_type VARCHAR(20); content TEXT; visibility VARCHAR(20); created_at TIMESTAMPTZ | Chat, mensagens de sistema e eventos apresentados. |
| dice_rolls | id UUID PK; tenant_id, world_id UUID FKs; session_id UUID FK opcional; message_id UUID FK UQ; actor_instance_id, ability_id UUID FKs opcionais; expression TEXT; results JSONB; total NUMERIC; created_at TIMESTAMPTZ | Registro da expressão executada e resultado oficial. Exemplo 3d20+15: dados 17, 8, 12, total 52. |

Chat público conforme autorização, sem mensagens privadas entre jogadores; rolagens secretas do mestre exigem controle de audiência no servidor. Histórico de mensagens e rolagens persistente entre partidas, com acesso híbrido: mestre consulta histórico autorizado do mundo, convidados apenas contexto atual autorizado. Vínculo durável obrigatório ao mundo e sessão RPG opcional (DB-020); permitir rolagens no uso individual. Quando houver sessão/participante, referências devem ser coerentes com mundo, escopo e autor. Audiência e histórico autorizado continuam sujeitos às políticas do Go. Comunicação privada mestre-jogador permanece aberta.

## audit e integration

| Tabela | Colunas candidatas (a detalhar) | Finalidade |
|---|---|---|
| audit.events | id UUID PK; tenant_id UUID FK; world_id/session_id UUID opcionais conforme escopo; event_type TEXT; identificação do autor; payload JSONB; created_at TIMESTAMPTZ | Auditoria de alterações relevantes, sem pressupor Event Sourcing. |
| integration.processed_commands | tenant_id UUID FK; world_id e session_id UUID FKs conforme escopo (sessão opcional); command_id UUID; identidade do emissor; fingerprint e resultado conforme política; processed_at TIMESTAMPTZ; unicidade por identidade/escopo/comando a detalhar | Idempotência de comandos e prevenção de desconto duplicado. |
| integration.outbox_events | id UUID PK; tenant_id UUID FK; session_id UUID opcional; event_type TEXT; payload JSONB; created_at, published_at TIMESTAMPTZ (publicação opcional) | Publicação confiável após commit, ordenação e retry a definir. |

processed_commands integra as funcionalidades críticas iniciais conforme SYNC-003; audit.events é seletiva conforme necessidade; outbox_events é evolução posterior conforme SYNC-004. Não criar estruturas auxiliares indiscriminadamente. O histórico de operações aplicáveis do mestre deve suportar desfazer/refazer; não se assume que audit.events seja suficiente ou que Event Sourcing seja obrigatório. Os campos introduzidos para materializar as relações revisadas são candidatos; nenhuma definição de DDL foi validada.


## Recorte físico aprovado da entrega 002

Ver [DB-022](decisions.md#db-022--recorte-físico-inicial-de-identity-2026-12-05) para tipos e constraints de users e auth_sessions. O inventário acima permanece a baseline lógica evolutiva; a FK de convidado e demais tabelas não são implementadas nesta entrega.


## Recorte 003 aprovado

DB-023 detalha tenant pessoal, owner, integridade composta de mundos/regras/documentos/capa, ciclo de vida de assets e exclusão recuperável. A capa é uma imagem opcional exclusivamente identificadora, não mapa nem background. world.documents é a única tabela lógica adicionada. Estados pending/ready/failed/deleting, metadados técnicos de recuperação no asset; não criar outras tabelas antecipadamente.


## Complemento DB-024 — Biblioteca (004)

asset.assets recebe purpose imutável (gallery/world_cover/world_document), category (map/token/object/icon/other, obrigatória apenas gallery), folder_id opcional com FK composta para asset.folders, updated_at. asset.folders: id UUID PK, tenant_id UUID FK, parent_id UUID opcional com FK composta, name VARCHAR(150), created_at/updated_at TIMESTAMPTZ; raiz NULL e hierarquia sem ciclos. Pastas só organizam gallery; impedir exclusão se houver filhos/assets vinculados. Campos técnicos de recuperação de INF-005 preservados. Backfill seguro dos assets 003, sem presumir purpose de órfãos. Nenhuma tabela lógica nova: materializar folders já candidata, total lógico 41; nove tabelas de negócio após 004. Ver [DB-024](decisions.md).


## Complemento DB-025 — Cenários (005)

scene.scenes materializada conforme baseline: id, tenant_id, world_id, parent_scene_id nullable, background_asset_id nullable, name, description, width/height, campos tipados de grade já enumerados, version obrigatória positiva, created_at/updated_at/archived_at. UNIQUE (tenant_id,world_id,id), FKs compostas para mundo, pai do mesmo mundo e asset do tenant. Grade quadrada, distância em metros inicialmente; geometria e aparência independentes. Sem tabela grid_settings; 41 candidatas, dez tabelas de negócio após 005. Ver DB-025.


## Complemento DB-026 — Editor (006)

Materializar scene.layers e scene.objects conforme baseline, recorte exclusivamente gráfico: layer_type content, object_type image, asset_id obrigatório, actor_instance_id adiado, properties objeto vazio inicial, version por cenário (não por objeto nesta etapa). Layer tem ao menos uma instância por cena; índices de ordem e FK composta com tenant/scene. Object tem FK composta para scene e layer, FK tenant/asset, campos de transformação e aparência tipados. integration.processed_commands: tenant_id, world_id, scene_id (escopo editor), issuer_user_id, command_id UUID, operation_type, fingerprint, resultado mínimo (versão confirmada e timestamp, sem URL/segredo), processed_at, chave única por emissor/escopo/comando; session_id ainda não materializado pois sessão não existe. Recibos mantidos durante vida do cenário nesta entrega, política geral de retenção futura; FKs e limpeza no ciclo de vida. Baseline permanece 41; 13 tabelas físicas previstas após 006 (12 de domínio + recibos).


## Complemento DB-027 — Reservas e recuperação de upload

asset.assets recebe desde 003 purpose NOT NULL (world_cover/world_document, gallery em 004), upload_id UUID, issuer_user_id UUID, original_world_id UUID opcional de escopo histórico, upload_fingerprint BYTEA de 32 bytes, cleanup_completed_at TIMESTAMPTZ opcional e metadados mínimos de resultado/tempo necessários. UNIQUE(tenant_id,issuer_user_id,upload_id); scope/purpose validados. Tombstone derivado de limpeza confirmada, sem vínculo ativo, URL ou reutilização de chave; conservar mínimo necessário pelo prazo candidato INF-007, então remover somente sob política de retenção. Não liberar capacidade antes de ausência física e garantia de não escrita tardia. Sem FK do escopo histórico que impeça exclusão do mundo. Nenhuma nova tabela.


## Complemento DB-028 — Ajuste de background

background_fit obrigatório no DTO e na persistência de scene.scenes: VARCHAR(20) NOT NULL DEFAULT 'contain', CHECK contain/cover/stretch. Na criação, ausência usa contain; PATCH e scene.update ausente preserva, null/valor desconhecido rejeitado; PUT background aceita background_fit opcional e preserva se ausente. Remover background preserva modo; sem mapa, modo permanece configurável sem efeito visual. Substituir imagem não altera dimensões/mode/grade silenciosamente. Mudança de modo é estrutural e versionada, incluída no fingerprint de save. Não armazenar escala/offset derivados; nenhuma tabela ou rota nova.


## Complemento DB-029 — locked

Booleanos locked de scene.layers e scene.objects preservados; significam proteção editorial do rascunho, não precondição do PATCH autorizado. Validar tipo e persistir valor final; não confundir com locks PostgreSQL. Sem alteração de coluna, tabela ou FK.


## Complemento DB-030 — Tipos físicos e ordenação do editor 006

Ver [DB-030](decisions.md#db-030--refinamentos-de-implementação-do-editor-006-2026-12-10). scene.layers.opacity e scene.objects.opacity NUMERIC(4,3); scene.objects.position_x/y NUMERIC(10,3), width/height NUMERIC(8,3), rotation NUMERIC(6,3); sort_order INTEGER não negativo em ambas. Precisão validada antes de persistir, limites explícitos conforme spec. Ordem por sort_order ASC, id ASC, escopo cena para layers e layer para objects, intervalo inicial 1024, empates permitidos. Reorganização no lote versionado do editor, sem atualização silenciosa no servidor. FK de layer por tenant/cena, usando chave candidata de scene conforme plano; demais referências compostas preservadas. Backfill simples e criação atômica de camada inicial comum, sem nova coluna. Nenhuma tabela ou rota adicional; nenhum tipo homologado por execução neste registro.

## Complemento 007 — Direção lógica aprovada (12/12/2026)

A [consolidação técnica](../../consolidacao-tecnica-007-atores.md#dados-1626) prevalece nos pontos alterados sobre o inventário histórico: adicionar actor.attribute_definitions, actor.default_attributes, actor.attributes, actor.categories, actor.folders, actor.tags, actor.definition_tags, actor.instance_tags e actor.marker_definitions. Substituir atributos JSONB por valores tipados relacionais, actor_type por categoria, marcadores diretos por associações a catálogo; recursos e atributos com escopo e propriedade, valores/limites independentes. NUMERIC(15,4) candidato. Definições/instâncias com versão própria; actor_token exige referência à instância e pode herdar imagem; asset opcional para token, não para image. Generalizar recibos de comandos sem cena. Sem HP obrigatório ou indicador automático de morte. O dicionário físico completo, constraints e índices permanecem pendentes; não executar DDL.

## Complemento 008 — Direção lógica de Ability e histórico (19/12/2026)

Prevalece sobre as seções históricas combat e communication.dice_rolls nos pontos abaixo. Inventário indicativo, não DDL. Ver [consolidação técnica 008](../../consolidacao-tecnica-008-habilidades-e-dados.md#3-modelagem-lógica-candidata).

| Tabela candidata | Campos e invariantes indicativos |
|---|---|
| ability.abilities | Identidade, tenant/world, escopo world/definition/instance e proprietário exclusivo, origem opcional, nome, descrição, ícone, categoria/grupo, ordem, favorito, habilitação e arquivamento; versão apropriada |
| ability.categories | Catálogo do mundo, classificação sem efeito mecânico |
| ability.groups | Proprietário coerente com escopo de habilidade, organização de um nível |
| ability.costs | Habilidade, referência estável de recurso, custo inteiro positivo |
| ability.expressions | Habilidade, nome, ordem e expressão canônica |
| ability.expression_attributes | Expressão, vínculo estável para atributo numérico, coerência com proprietário; editar expressão e vínculos juntos |
| communication.rpg_events | Identidade, tenant/world, cenário opcional, emissor, tipo, created_at, visibilidade original/atual, revelação (autor/data), payload JSONB versionado de expressão, atributos, lançamentos, resultados e custos |

Entidade de habilidade substitui combat.abilities, combat.ability_costs, combat.actor_abilities e combat.instance_abilities: não criar tabelas de atribuição adicional. Cópias com identidade independente; exclusão da origem preserva cópias. Histórico substitui communication.dice_rolls; sem message_id obrigatório, sem cascata por exclusão da habilidade/ator histórico, sem tabela de Dice. Recibos existentes são distintos dos eventos. Proteger características e assets referenciados; exclusão de grupo move para sem grupo, categoria exige reclassificação quando utilizada.

Emenda à 007: valores iniciais, atuais, limites e custos/modificadores são inteiros; atributos textuais preservados. BIGINT e inteiros textuais no transporte são candidatos, não DDL. Geometria mantém precisão anterior. Não converter frações silenciosamente. Projeção candidata 52 tabelas, não materializar chat, sessão ou combate nesta entrega.

Complemento X03/X06/X09: [auditoria cruzada](../../auditoria-cruzada-008-habilidades-e-dados.md). Categoria de habilidade nullable; BIGINT/strings inteiras após preflight sem perda, preservando receipts legados. Lista de eventos projeta resumo sem carregar payload completo; detalhe sob demanda.
