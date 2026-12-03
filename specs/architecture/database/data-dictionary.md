# Dicionário de dados — proposta lógica 0.1

Referências: [baseline](README.md), [convenções](conventions.md), [relacionamentos](relationships.md), [backend](../../backend/README.md), [frontend](../../frontend/README.md).

Inventário de tabelas e colunas candidatas. PK = chave primária; FK = referência; UQ = unicidade. As listas são indicativas, não DDL. As FKs devem respeitar os escopos compostos descritos em [multi-tenancy](multi-tenancy.md); a nulabilidade, defaults, tipos exatos, ações referenciais, CHECKs e índices definitivos são pendências. Em particular, version é seletivo, não convenção obrigatória. UUID nas chaves é a direção inicial.

## identity

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| users | id UUID PK; email TEXT UQ; password_hash TEXT (se autenticação local); display_name VARCHAR(100); status VARCHAR(20); email_verified_at TIMESTAMPTZ opcional; created_at, updated_at TIMESTAMPTZ | Conta global. Cadastro requer nome de usuário, e-mail e senha; decidir se nome de usuário é campo distinto de display_name, unicidade, normalização e mecanismo de autenticação. Não possui is_master. |
| tenants | id UUID PK; name VARCHAR(150); status VARCHAR(20); created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Espaço administrativo. |
| tenant_memberships | tenant_id, user_id UUID PK composta/FKs; role VARCHAR(30); created_at TIMESTAMPTZ | Vínculo administrativo; papéis candidatos owner/admin/editor. Jogadores convidados não recebem membership automaticamente. |

## world

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| worlds | id UUID PK; tenant_id UUID FK; name VARCHAR(150); description TEXT; cover_asset_id UUID FK opcional; system_name VARCHAR(150) opcional; settings JSONB; created_by UUID FK; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Mundo pertencente a um tenant, sem entidade própria de campanha/cidade; cenários representam esses conceitos. system_name apenas descritivo. |
| rules | id UUID PK; tenant_id, world_id UUID FKs; title VARCHAR(200); content TEXT; visibility VARCHAR(20); sort_order INTEGER; created_at, updated_at TIMESTAMPTZ | Regras Homebrew textuais; inicialmente gerenciamento privado pelo mestre. |

## asset

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| assets | id UUID PK; tenant_id UUID FK; folder_id UUID FK opcional (se pastas adotadas); name VARCHAR(200); original_filename TEXT; storage_key TEXT UQ; media_type VARCHAR(100); size_bytes BIGINT; width, height INTEGER opcionais; checksum TEXT opcional; status VARCHAR(20); metadata JSONB opcional; created_by UUID FK; created_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Metadados e referência a um arquivo físico, sem duplicar imagens por cenário. |
| folders | id UUID PK; tenant_id UUID FK; parent_id UUID FK opcional; name VARCHAR(150); created_at TIMESTAMPTZ | Organização opcional da biblioteca; impedir ciclos de hierarquia. |

Exemplo: storage_key = tenants/tenant-001/assets/chest-001.png. Cem objetos podem usar o mesmo asset; a posição de cada objeto é independente. Mapas e retratos também referenciam assets. O provedor inicial é Supabase Storage Free; storage_key permanece independente do fornecedor. Ver [decisão de infraestrutura](../../infrastructure/storage.md).

## scene

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| scenes | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(150); description TEXT; background_asset_id UUID FK opcional; parent_scene_id UUID FK opcional; width, height INTEGER; version BIGINT se necessário; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Mapa importado e dimensões lógicas; hierarquia organizacional opcional, sem determinar a navegação. |
| grid_settings | scene_id UUID PK/FK; tenant_id UUID FK; enabled, snap_enabled BOOLEAN; cell_size, distance_per_cell, line_width, line_opacity, offset_x, offset_y NUMERIC; distance_unit, line_color VARCHAR(20) | Grade, escala, aparência e alinhamento, em relação 1:1. |
| layers | id UUID PK; tenant_id, scene_id UUID FKs; name VARCHAR(100); layer_type VARCHAR(30); sort_order INTEGER; visible, locked BOOLEAN; opacity NUMERIC | Organização espacial e renderização. Visibilidade visual não substitui autorização. |
| objects | id UUID PK; tenant_id, world_id, scene_id, layer_id UUID FKs; asset_id UUID FK opcional; actor_instance_id UUID FK opcional; name VARCHAR(150); object_type VARCHAR(30); position_x, position_y, width, height, rotation, opacity NUMERIC; sort_order INTEGER; visibility VARCHAR(20); locked BOOLEAN; properties JSONB; version BIGINT se necessário; created_at, updated_at TIMESTAMPTZ | Objeto genérico: imagem, marcador, zona, token etc. A imagem referenciada e a transformação espacial são independentes. |
| object_actions | id UUID PK; tenant_id, world_id, object_id UUID FKs; action_type, trigger_type, authorization VARCHAR(30); target_scene_id UUID FK opcional; target_position_x, target_position_y NUMERIC opcionais; enabled BOOLEAN; configuration JSONB | Ações configuráveis, sobretudo navegação. Destino relacional, não escondido no JSONB. |
| fog_regions | id UUID PK; tenant_id, scene_id UUID FKs; geometry JSONB; operation VARCHAR(20); sort_order INTEGER; created_at TIMESTAMPTZ | Regiões de ocultação/revelação compartilhadas por todos os jogadores. Representação vetorial ou raster ainda em avaliação. |
| effects | id UUID PK; tenant_id, scene_id UUID FKs; object_id UUID FK UQ; effect_type VARCHAR(50); configuration JSONB; enabled BOOLEAN; started_at, expires_at TIMESTAMPTZ opcionais | Fenômeno visual ligado ao objeto espacial, sem processamento de partículas no banco. Efeitos globais e temporários precisam de validação de modelagem. |

Uma porta não precisa de um tipo próprio: pode ser uma imagem com ação navigate_scene. Uma zona pode não possuir asset. actor_instance_id preenchido representa um token de ator; NULL representa objeto comum. Não criar tabela actor.tokens.

## actor

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| definitions | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(150); actor_type VARCHAR(30); description TEXT; portrait_asset_id UUID FK opcional; movement_limit_enabled BOOLEAN; movement_limit NUMERIC opcional; metadata JSONB; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Modelo reutilizável de personagem, NPC ou monstro. |
| instances | id UUID PK; tenant_id, world_id, definition_id UUID FKs; name VARCHAR(150); status VARCHAR(20); metadata JSONB; created_at, updated_at, archived_at TIMESTAMPTZ (arquivamento opcional) | Entidade individual com identidade persistente. Edição individual permitida; representação física de overrides e estados finais ainda a definir. |
| resource_definitions | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(100); description TEXT; color VARCHAR(20) opcional; icon_asset_id UUID FK opcional; allow_negative, allow_overflow BOOLEAN | Recurso genérico do mundo. Cor apenas para apresentação; fallback ao tema. |
| default_resources | tenant_id, world_id, actor_definition_id, resource_definition_id UUID FKs; PK composta (actor_definition_id, resource_definition_id); initial_value NUMERIC; max_value NUMERIC opcional | Valores iniciais para gerar novas instâncias. |
| resources | tenant_id, world_id, actor_instance_id, resource_definition_id UUID FKs; PK composta (actor_instance_id, resource_definition_id); current_value NUMERIC; max_value NUMERIC opcional; version BIGINT somente se necessário; updated_at TIMESTAMPTZ | Valores independentes de cada entidade; não EAV irrestrito. |
| markers | id UUID PK; tenant_id, actor_instance_id UUID FKs; name VARCHAR(100); description TEXT; color VARCHAR(20) opcional; icon_asset_id UUID FK opcional; created_at TIMESTAMPTZ | Condições narrativas manuais, sem automação obrigatória por turno. |

Fluxo: cadastrar Goblin uma vez, escolher quantidade 10, criar dez instâncias e copiar valores iniciais em uma operação consistente; colocar os respectivos objetos no cenário. Cada goblin perde vida independentemente. Se todos forem derrotados, basta inserir outra quantidade a partir da mesma definição. Alterar HP inicial afeta futuras instâncias, não sobrescreve HP atual. Não impor morte automática nem bloquear movimento ou habilidades automaticamente ao atingir zero; o HUD indica HP zero com retrato em escala de cinza e X vermelho. Múltiplas representações da mesma instância são permitidas; recursos correntes e posições persistem entre partidas. Propagação de atributos da definição e semântica operacional de movimento/localização com múltiplas representações permanecem abertas.

## combat

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| abilities | id UUID PK; tenant_id, world_id UUID FKs; name VARCHAR(150); description TEXT; dice_expression VARCHAR(200) opcional; icon_asset_id UUID FK opcional; created_at, updated_at TIMESTAMPTZ | Habilidade reutilizável: descrição, dado e custo opcional. |
| ability_costs | tenant_id, world_id, ability_id, resource_definition_id UUID FKs; PK composta (ability_id, resource_definition_id); amount NUMERIC | Custo ligado ao recurso correto; suporte estrutural candidato a vários custos. |
| actor_abilities | tenant_id, world_id, actor_definition_id, ability_id UUID FKs; PK composta (actor_definition_id, ability_id); sort_order INTEGER; assigned_at TIMESTAMPTZ | Atribuição candidata de habilidade a um modelo reutilizável. Política de cópia, atualização e overrides individuais em instâncias permanece aberta. |

O resultado da rolagem não é semanticamente dano/cura; o mestre interpreta. Não criar tabelas de resistências ou fórmulas universais. Validar custo e expressão; a aplicação da habilidade deve ser atômica. Jogador delegado pode ativar habilidades do próprio ator, com custo e rolagem configurados automáticos e sem bloqueio por turno. Mestre e jogador delegado podem ajustar HP/energia; visibilidade desses recursos é coletiva para o grupo e oculta por padrão para inimigos. O HUD deriva a composição do grupo das atribuições ativas de atores aos jogadores. O mestre escolhe as cores das barras e pode ocultar/reexibir o HUD. Jogadores consultam atributos dos personagens do grupo, mas somente habilidades do próprio ator delegado. Não introduzir colunas obrigatórias específicas de HP/energia nesta revisão; associação das barras aos recursos e representação física das configurações ainda abertas.

## session

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| sessions | id UUID PK; tenant_id, world_id, host_user_id UUID FKs; presented_scene_id UUID FK opcional; name VARCHAR(150); status, participation_mode VARCHAR(20); settings JSONB; version BIGINT se necessário; created_at, started_at, ended_at TIMESTAMPTZ (início/fim opcionais) | Contexto temporário de compartilhamento e interação em mundo existente, distinto da localização dos atores; uso do mundo sozinho não exige início formal de sessão. |
| participants | id UUID PK; tenant_id, session_id UUID FKs; user_id UUID FK opcional para convidados sem conta; display_name VARCHAR(100); role, status VARCHAR(20); permissions JSONB; joined_at, removed_at TIMESTAMPTZ (remoção opcional) | Participação temporária autenticada tecnicamente; convidado informa apenas nome e não tem identidade persistente entre partidas. Acesso de uma hora por padrão, prorrogável; representação de expiração individual a detalhar. |
| invites | id UUID PK; tenant_id, session_id UUID FKs; token_hash TEXT UQ; expires_at TIMESTAMPTZ; max_uses INTEGER opcional; use_count INTEGER; revoked_at TIMESTAMPTZ opcional; created_by UUID FK; created_at TIMESTAMPTZ | Convite por link; token original não armazenado na proposta. Dez convidados por padrão; limite absoluto, semântica de usos e validade do link versus acesso individual ainda abertos. Consumo atômico candidato. |
| actor_controls | id UUID PK; tenant_id, world_id, session_id, participant_id, actor_instance_id UUID FKs; permissions JSONB; granted_at, revoked_at TIMESTAMPTZ (revogação opcional) | Concessão/revogação de controle exclusivo entre jogadores: no máximo um ator por jogador e um jogador por ator. Autorização de movimentação concedida pelo mestre; autoridade do mestre independente. Constraints físicas e representação de permissões a detalhar. |
| turn_trackers | id UUID PK; tenant_id, session_id, scene_id UUID FKs; current_entry_id UUID FK opcional; round_number INTEGER; enabled BOOLEAN | Organização opcional de turnos, ordem manual e avanço pelo mestre ou pelo jogador no próprio turno; escopo por cenário permanece candidato. |
| turn_entries | id UUID PK; tenant_id, tracker_id, actor_instance_id UUID FKs; sort_order INTEGER; movement_used NUMERIC | Ordem e movimentação consumida, se habilitada. |

A localização é representada pelos objetos de cenário vinculados às instâncias, não por presented_scene_id. A sessão pode apresentar outra cena sem transportar atores. Múltiplas representações são permitidas; localização operacional e movimento ainda requerem definição. Identidade temporária segura precisa ser projetada. Posições e recursos correntes persistem no mundo, sem cópia do cenário por sessão.

## communication

| Tabela | Colunas candidatas e tipos | Finalidade |
|---|---|---|
| messages | id UUID PK; tenant_id, session_id UUID FKs; participant_id UUID FK opcional para sistema; message_type VARCHAR(20); content TEXT; visibility VARCHAR(20); created_at TIMESTAMPTZ | Chat, mensagens de sistema e eventos apresentados. |
| dice_rolls | id UUID PK; tenant_id, session_id UUID FKs; message_id UUID FK UQ; actor_instance_id, ability_id UUID FKs opcionais; expression TEXT; results JSONB; total NUMERIC; created_at TIMESTAMPTZ | Registro da expressão executada e resultado oficial. Exemplo 3d20+15: dados 17, 8, 12, total 52. |

Chat público conforme autorização, sem mensagens privadas entre jogadores; rolagens secretas do mestre exigem controle de audiência no servidor. Histórico de mensagens e rolagens persistente entre partidas, com acesso híbrido: mestre consulta histórico autorizado do mundo, convidados apenas contexto atual autorizado. As FKs de sessão acima são candidatas; vínculo durável ao mundo e suporte a rolagens no uso individual, sem exigir início formal de sessão, devem ser revistos na modelagem física. Comunicação privada mestre-jogador permanece aberta.

## audit e integration

| Tabela | Colunas candidatas (a detalhar) | Finalidade |
|---|---|---|
| audit.events | id UUID PK; tenant_id UUID FK; world_id/session_id UUID opcionais conforme escopo; event_type TEXT; identificação do autor; payload JSONB; created_at TIMESTAMPTZ | Auditoria de alterações relevantes, sem pressupor Event Sourcing. |
| integration.processed_commands | tenant_id, session_id UUID FKs; command_id UUID; identidade do emissor; fingerprint e resultado conforme política; processed_at TIMESTAMPTZ; unicidade candidata por sessão/comando | Idempotência de comandos e prevenção de desconto duplicado. |
| integration.outbox_events | id UUID PK; tenant_id UUID FK; session_id UUID opcional; event_type TEXT; payload JSONB; created_at, published_at TIMESTAMPTZ (publicação opcional) | Publicação confiável após commit, ordenação e retry a definir. |

As três tabelas auxiliares são propostas, não requisitos de primeira entrega. O histórico de operações aplicáveis do mestre deve suportar desfazer/refazer; não se assume que audit.events seja suficiente ou que Event Sourcing seja obrigatório. Os campos introduzidos para materializar as relações revisadas são candidatos; nenhuma definição de DDL foi validada.
