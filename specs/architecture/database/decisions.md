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
| DB-010 | Acordo revisado em 2026-12-03 | Mundo persistente, cenários únicos e sessões temporárias de compartilhamento; posições e recursos continuam entre partidas. Uma sessão ativa por mundo continua hipótese. |
| DB-011 | Acordo revisado em 2026-12-03 | Convidados sem conta, nome, link, uma hora por padrão prorrogável pelo mestre, dez convidados por padrão, sem reconhecimento entre partidas. Mecanismo e permissões detalhadas abertos. |
| DB-012 | Acordo inicial | Supabase Storage Free para objetos privados; PostgreSQL permanece na VPS. Estratégia de URL e ciclo de vida ainda a decidir. Ver [decisão de infraestrutura](../../infrastructure/storage.md). |
| DB-013 | Acordo parcial em 2026-12-03 | Edição individual de atores permitida; atribuição de habilidades a definições e política de propagação, cópia ou override físico ainda em discussão. |
| DB-014 | Acordo parcial em 2026-12-03 | Múltiplas representações por instância permitidas e névoa coletiva. Movimento/localização, geometria de névoa, efeitos globais e exclusão ainda abertos. |

## Revisão da proposta anterior

actor.actors foi substituída conceitualmente por actor.definitions e actor.instances. actor.tokens foi removida do inventário; actor.default_resources foi introduzida. Referências de controle, rolagem, recursos e turnos apontam a instâncias. Atribuição de habilidades a definições é candidata à revisão. O inventário resultante tem 33 tabelas candidatas, não um compromisso de implementação integral.

## Pendências transversais

Precisão numérica, tipos, nulabilidade, constraints compostas, integridade de subtipos, políticas de visibilidade, índices definitivos, exclusão/arquivamento, mecanismo de autenticação, capacidade e latência, contratos de eventos, fronteiras e detalhes de persistência e recuperação conforme SYNC, configuração de migrations Goose e testes, backup e recuperação (detalhamento adiado).

O princípio de simplicidade permanece: a autoridade narrativa do mestre não deve ser substituída por simulação obrigatória. Ver [constituição](../../constitution.md).

## Revisão conceitual 0.2 — 2026-12-03

Acordos de produto consolidados após discussão e autorização de registro. Complementam a baseline 0.1, sem homologar schema físico ou autorizar implementação. Os IDs abaixo identificam decisões de produto nesta revisão.

| ID | Decisão |
|---|---|
| ID-001 | Cadastro de conta: nome de usuário, e-mail e senha. |
| ID-002 | Convidado sem conta informa apenas nome. |
| ID-003 | Acesso temporário de uma hora por padrão, prorrogável pelo mestre. |
| ID-004 | Ingresso por link de compartilhamento. |
| ID-005 | Limite padrão de dez convidados. |
| ID-006 | Não reconhecer automaticamente convidados em partidas futuras. |
| WRL-001 | Mundo contém cenários; campanhas, cidades, regiões e ambientes podem ser compostos por cenários, sem entidades específicas. |
| WRL-002 | Mestre usa o mundo sem convidados ou início formal de sessão. |
| WRL-003 | Mestre pode compartilhar a tela externamente ou disponibilizar link de acesso ao mundo. |
| WRL-004 | Sessão é contexto temporário de participação/interação dentro do mundo, não campanha independente. |
| WRL-005 | Sessões compartilham cenários e atores do próprio mundo, sem cópias isoladas. |
| WRL-006 | Encerramento do acesso não reinicializa mundo ou personagens. |
| PER-001 | Posições e localização de atores persistem entre partidas. |
| PER-002 | HP, energia e demais recursos correntes persistem entre partidas. |
| PER-003 | Salvamento manual das alterações de edição do cenário. |
| PER-004 | Aviso ao tentar sair com alterações não salvas. |
| PER-005 | Cenário único, diretamente editável antes e durante a partida; sem separação original/partida. |
| PER-006 | Registrar operações aplicáveis do mestre. |
| PER-007 | Desfazer/refazer operações aplicáveis do mestre via Ctrl+Z/Ctrl+Y. |
| ACT-001 | Uma instância de ator pode ter múltiplas representações visuais. |
| ACT-002 | Mestre pode editar características de cada ator individualmente. |
| ACT-003 | Estado dos personagens pertence ao mundo, independente da identidade temporária de quem controla. |
| CMB-001 | Organizador de turnos ativável/desativável pelo mestre. |
| CMB-002 | Mestre escolhe participantes e ordena turnos, sem iniciativa automática obrigatória. |
| CMB-003 | Mestre controla turnos e ações dos inimigos. |
| CMB-004 | Jogador movimenta ator delegado no próprio turno, respeitando limite de distância quando habilitado. |
| CMB-005 | Jogador pode encerrar o próprio turno e avançar ao próximo. |
| CMB-006 | Mestre pode encerrar/avançar turnos a qualquer momento. |
| CMB-007 | Organizador predominantemente visual, sem simular sistema de combate específico. |
| CMB-008 | Barra lateral compacta de retratos, inspirada visualmente na barra de mobilidade de Black Clover Mobile. |
| CMB-009 | Mostrar ator atual e próximos, sem importar mecânica de mobilidade do jogo. |
| VIS-001 | Névoa compartilhada entre todos os jogadores. |
| VIS-002 | Névoa individual fora do escopo atual. |
| VIS-003 | Detalhes de aplicação/comportamento de efeitos visuais decididos durante desenvolvimento. |
| CHT-001 | Chat público conforme permissões. |
| CHT-002 | Sem chat privado ou mensagens privadas entre jogadores. |
| CHT-003 | Rolagens secretas do mestre, não entregues aos jogadores. |
| CHT-004 | Histórico de mensagens e rolagens persiste entre partidas. |
| CHT-005 | Acesso híbrido: mestre consulta histórico autorizado do mundo; convidados acessam contexto atual autorizado. |
| CHT-006 | Limites operacionais das expressões matemáticas detalhados durante implementação. |
| SCP-001 | Clonagem/duplicação de mundos e cenários adiada. |
| SCP-002 | Importação/exportação de mundos completos adiada; importação de imagens e assets permanece. |
| SCP-003 | Detalhamento de backup e restauração adiado. |

### Histórico e pontos não aprovados nesta revisão

DB-010 e DB-011 eram hipóteses abertas; DB-013 e DB-014 também eram hipóteses, agora parcialmente resolvidas. A mudança decorre da preferência por mundo único persistente, liberdade do mestre e redução de complexidade. O limite de dez é o padrão; a menção anterior a 19 não fixa um máximo absoluto.

Permanecem abertos: limite absoluto e validade/uso do link versus acesso individual; detalhes de fronteiras de edição e ações oficiais conforme SYNC-001; duração, abrangência e limites de Undo/Redo; movimento/localização de múltiplas representações; propagação de alterações de modelos; permissões adicionais sobre recursos além de HP/energia e detalhes de habilidades; comunicação privada mestre-jogador (distinta de mensagens entre jogadores); arraste e animações da barra; simultaneidade de contextos de compartilhamento; política de exclusão/arquivamento, reconexão e detalhamento físico. Não inferir aprovação de novas tabelas, código, migrations ou infraestrutura.

## Complemento de decisões — controle de atores e HUD (2026-12-03)

| ID | Decisão |
|---|---|
| ACT-004 | Cada jogador controla no máximo um ator por vez, atribuído pelo mestre, que pode substituir ou revogar o controle. |
| ACT-005 | Controle exclusivo: cada ator pode ser delegado a no máximo um jogador por vez. A autoridade do mestre permanece independente. |
| ACT-006 | Mestre e jogador delegado podem alterar HP e energia do ator controlado. |
| CMB-010 | Movimentação por mouse ou toque exige autorização concedida pelo mestre. Com turnos desativados, jogador autorizado pode mover livremente, respeitando eventual limite de distância habilitado. Com turnos ativos, aplicar CMB-004. |
| CMB-011 | Jogador pode ativar diretamente as habilidades cadastradas do ator sob seu controle, com desconto automático de custos e rolagem quando configurados. |
| CMB-012 | Habilidades podem ser utilizadas independentemente do turno; não criar bloqueio automático por turno. Validade narrativa permanece a critério do mestre. |
| VIS-004 | Jogadores podem visualizar HP e energia dos personagens do grupo. HUD coletivo inspirado visualmente em Left 4 Dead, com retrato e duas barras por personagem: vida e energia. |
| VIS-005 | HP e energia dos inimigos ocultos por padrão para jogadores; filtrar informações não autorizadas no servidor. |

Estas decisões complementam ACT-001 a ACT-003, CMB-004 e os acordos de autoridade e visibilidade anteriores. Não definem permissões de edição integral de fichas, outros recursos genéricos, associação de recursos às barras, forma de revelação de inimigos, duração da autorização de movimento ou implementação física da exclusividade em contextos simultâneos. Não importar mecânicas de Left 4 Dead; a referência é visual. Não se aprova tabela, migration ou implementação nesta revisão.

## Complemento de decisões — HUD, navegação e marcações (2026-12-03)

| ID | Decisão |
|---|---|
| VIS-006 | HUD coletivo composto automaticamente pelos personagens atribuídos aos jogadores, acompanhando mudanças de atribuição. |
| VIS-007 | Ao atingir 0 de HP, retrato do personagem no HUD em escala de cinza com X vermelho sobreposto. Sem bloqueio automático de movimento ou habilidades por HP zero; consequências a critério do mestre. |
| VIS-008 | Mestre pode escolher as cores das barras de vida e energia. |
| VIS-009 | Ao clicar no retrato, jogador pode consultar atributos dos personagens do grupo, mas não as habilidades dos outros jogadores. Mestre pode consultar todas. |
| VIS-010 | Jogador pode consultar e ativar habilidades do ator delegado diretamente pelo HUD, sem abrir a ficha completa. |
| VIS-011 | Mestre pode ocultar e reexibir o HUD coletivo dos jogadores. |
| VIS-012 | Elementos da interface com posições fixas inicialmente; personalização e movimentação dos painéis ficam em aberto. |
| VIS-013 | Visualização do tabuleiro em perspectiva superior, com zoom e deslocamento horizontal e vertical, sem rotação livre em 360 graus. Cada jogador controla a própria visualização, respeitando visibilidade e névoa. |
| VIS-014 | Não implementar centralização forçada da visualização dos jogadores pelo mestre. |
| VIS-015 | Disponibilizar marcações compartilhadas no tabuleiro, mantidas até remoção manual, sem expiração automática. |

VIS-006 resolve a composição do HUD anteriormente aberta. Atributos disponíveis e sua modelagem, identificação de recursos para as barras, escopo de configuração das cores e visibilidade do HUD, detalhes visuais e permissões de criação/remoção de marcações, sua retenção entre sessões e modelagem física continuam abertos. Marcações espaciais não são necessariamente os marcadores de condição dos atores. Nenhuma tabela, migration, engine gráfica ou implementação é aprovada neste complemento.

## Complemento conceitual de identidade e autenticação — 2026-12-05

SEC-001 e SEC-002 aprovam conta global, vínculo permanente de jogador por mundo, acesso assíncrono autorizado e autenticação stateful. Preservam convidados temporários e autoridade contextual. Complementam DB-001, DB-002, DB-010, DB-011 e decisões ID anteriores. A revisão da baseline deve separar os ciclos de vida de identidade, autenticação, convites, vínculos, participação, associação de personagem e controle, sem homologar tabelas agora. Ver [decisões de segurança e lembrete de modelagem](../security-decisions.md).

## Consolidação de sincronização e stack — 2026-12-05

[SYNC-001 a SYNC-006](../sync-decisions.md) aprovam persistência das ações oficiais duráveis, salvamento manual de rascunho, coordenação seletiva por mundo, transações, idempotência crítica, publicação pós-commit e snapshots/deltas autorizados. Outbox permanece evolução seletiva. [TECH-002, TECH-003 e TECH-006](../tech-decisions.md) aprovam pgx/sqlc, Goose e Testcontainers para integração com PostgreSQL. DB-009 deve ser lida com SEC-005/006 e SYNC: RLS e Outbox são evoluções, transações e idempotência crítica são iniciais. Revisar baseline, sem homologar tabelas, migrations ou tipos físicos neste registro.

## Revisão lógica 0.2 — 2026-12-05

**Estado:** aprovada pelo responsável para evolução incremental por domínio, não schema físico homologado.

| ID | Decisão |
|---|---|
| DB-015 | Separar identidade global, autenticação e participação: acrescentar identity.auth_sessions, identity.account_tokens e identity.guest_identities. Conta e convidado são identidades alternativas, sem usuários fictícios. |
| DB-016 | Acrescentar world.memberships, world.invites e actor.assignments para vínculo permanente, inscrição e associação de personagens. Preservar session.invites e session.actor_controls como conceitos temporários distintos. |
| DB-017 | Incorporar grid_settings em scene.scenes, com campos tipados para grade, escala e alinhamento. Não eliminar funcionalidade da grade. Manter camadas, objetos, ações, névoa e efeitos; geometria e vínculo espacial a detalhar. |
| DB-018 | Atributos personalizados em JSONB validado inicialmente, copiados de definição para instância, distintos de recursos consumíveis; normalização especializada somente conforme necessidade. |
| DB-019 | Acrescentar combat.instance_abilities, preservando atribuições por definição e permitindo conjuntos individuais. Política de propagação, cópia e overrides da habilidade permanece aberta. |
| DB-020 | Comunicação pertence ao mundo, com sessão RPG opcional; idempotência de operações críticas também não exige sessão. Preservar identidade, escopo, audiência e atomicidade conforme SEC e SYNC. |

Correção do inventário histórico: baseline 0.1 declarava 33, mas possuía 34 tabelas no dicionário (scene tinha sete). Revisão 0.2: sete adições, uma incorporação, total de 40 candidatas em dez schemas. Não implica criação simultânea. RLS e Outbox são evoluções; auditoria e pastas conforme necessidade; idempotência crítica inicial. A revisão preserva DB-001 a DB-014 e os acordos de produto anteriores.

O responsável aprovou discutir detalhes restantes ao entrar em cada domínio. A revisão global de modelagem está concluída no nível lógico; não antecipar DDL, migrations, especificações formais ou código sem autorização. Permanecem abertas localização/movimento de múltiplas representações, propagação de modelos/habilidades, identificação de recursos no HUD, permissões e atributos, cardinalidades e integridade física, validade de convites, retenção, undo/redo publicado, névoa e efeitos. Resolver as questões pertinentes antes de implementar cada domínio; não presumir aprovação de detalhes ilustrativos de colunas.


## Complemento de identidade — 2026-12-05

| ID | Estado | Decisão |
|---|---|---|
| DB-021 | Acordo | Formalizar colunas existentes identity.users.username e display_name: username globalmente único, 3–32 caracteres ASCII minúsculos, números, pontos e underscores, sem distinção de caixa, sem @ armazenado; display_name obrigatório, não único, 1–100 caracteres, admite espaços, acentos, Unicode e emojis. UUID é a identidade relacional estável. Alteração futura de ambos permitida, restrições do username a detalhar. Cadastro exige ambos, e-mail e senha. |

Complementa ID-001 e DB-015 sem alterar inventário de 40 tabelas e dez schemas. Não cria coluna, tabela, DDL ou migration. A confirmação de senha é apenas de interface. Unicidade atômica, normalização, contagem de caracteres Unicode e constraints físicas serão detalhadas na spec do backend. Consulta de disponibilidade não garante reserva. Busca e convites por username são evolução, não requisito atual. Na entrega 002, email_verified_at permanece nulo e account_tokens fica adiada, conforme SEC-014.


## DB-022 — Recorte físico inicial de Identity (2026-12-05)

Aprovado para especificação 002, não execução. Materializar somente identity.users e identity.auth_sessions. users: id UUID v4 PK; username VARCHAR(32) UNIQUE NOT NULL canonicalizado para minúsculas; display_name VARCHAR(100) NOT NULL; email TEXT UNIQUE NOT NULL canonicalizado para minúsculas e sem espaços externos; password_hash TEXT NOT NULL (PHC Argon2id); status VARCHAR(20) NOT NULL (active/disabled, inicial active); email_verified_at TIMESTAMPTZ nulo inicialmente; created_at/updated_at TIMESTAMPTZ NOT NULL. auth_sessions: id UUID v4 PK; user_id UUID FK NOT NULL; token_hash BYTEA UNIQUE NOT NULL; csrf_token_hash BYTEA NOT NULL; created_at/expires_at TIMESTAMPTZ NOT NULL; revoked_at TIMESTAMPTZ opcional. Hashes de 32 bytes, expiração posterior à criação; revogação não anterior à criação. Unicidade atômica no PostgreSQL, índices por usuário e expiração, sem redundância do índice UNIQUE. Não armazenar remember_me, IP, fingerprint ou último acesso. Logout revoga somente a sessão atual; retenção e limpeza de registros expirados/revogados por detalhar. Sem guest FK nesta migration: evolução futura explícita, mantendo exclusividade das identidades na baseline. Não criar tenants, account_tokens ou outras tabelas antecipadamente. Goose, sqlc, roles separadas e privilégio mínimo conforme TECH-002/003 e SEC-006. Inventário lógico continua 40 tabelas.


## DB-023 — Gerenciamento de mundos (2026-12-05)

Aprovado para formalização 003, não execução. Tenant pessoal provisionado ao primeiro mundo, numa transação com membership owner e criação do mundo, idempotente quanto ao tenant mediante personal_owner_id opcional UNIQUE FK users; outros vínculos e tipos de tenant permanecem possíveis. Nenhum tenant criado no cadastro/login. Somente owner contextual ativo inicialmente; sem is_master. Materializar identity.tenants, identity.tenant_memberships, world.worlds, world.rules, world.documents (nova tabela) e asset.assets; 41 tabelas lógicas, dez schemas, oito tabelas de negócio após 002+003. Sem pastas, memberships de mundo, convites, cenas ou assets de tabletop nesta entrega.

Mundo: nome obrigatório até 150 caracteres, descrição opcional até 5000, system_name texto livre opcional até 150, settings JSONB objeto vazio inicial, created_by da sessão, tenant resolvido pelo Go, archived_at opcional, cover_asset_id opcional com referência composta por tenant. Nomes não únicos. Arquivar/restaurar preserva dados; exclusão definitiva com confirmação do nome e autorização owner, transacional no banco, remove regras e associações privadas, preserva conta/tenant/outros mundos; limpeza recuperável de objetos sem referências conforme INF-005. Revisar política a cada dependência nova. Regras: título até 200, conteúdo textual, ordem, visibilidade exclusivamente privada nesta entrega; CRUD sem interpretar regras.

Documentos: associação privada world.documents com UUID, tenant_id/world_id/asset_id, nome editável, criador, timestamps; limite padrão configurável 10 por mundo, reservas concorrentes contam; capa não conta. Chaves candidatas e FKs compostas (tenant_id,id), (tenant_id,world_id), (tenant_id,asset_id), referências por escopo, exclusão sem cascata indiscriminada. Asset metadados da baseline, estados pending/ready/failed/deleting, chave de objeto gerada pelo servidor; rastrear trabalho pendente/limpeza persistente sem tabela adicional obrigatória. Capa e documentos inicialmente exclusivos do mundo, sem reuso entre mundos; não remover objeto referenciado. Limites de bytes individuais e conteúdo textual permanecem por definir antes da execução das respectivas superfícies; sem quota acumulada de 100 MB ou outra quota total aprovada.


## DB-024 — Biblioteca de assets e provisionamento sob demanda (2026-12-06)

Aprovado para especificação 004, não execução. Biblioteca privada do tenant pessoal, independente dos mundos, acessível pela Home. Evolui DB-023: provisionar tenant pessoal e membership owner na primeira mutação válida que necessite deles (criar mundo, pasta ou reservar primeiro upload), atomicamente com o registro inicial. Cadastro, login e consultas não provisionam; biblioteca sem tenant retorna vazia. Se já existir tenant, exigir membership owner e status ativo, sem recriar ou recuperar autoridade automaticamente. Falha externa de upload após reserva não desfaz tenant já provisionado.

Materializar asset.folders e evoluir asset.assets; baseline permanece 41 tabelas, dez schemas, nove tabelas de negócio após 004. Folders: id UUID PK, tenant_id FK, parent_id opcional FK composta, name VARCHAR(150), created_at/updated_at. Raiz NULL; impedir ciclos inclusive sob concorrência, referências entre tenants e exclusão de pasta não vazia (incluindo filhos, reservas e arquivados vinculados). Assets: purpose interno imutável gallery/world_cover/world_document, category opcional para não galeria e obrigatória para galeria (map/token/object/icon/other, uma categoria editável, apenas organização), folder_id opcional somente galeria, updated_at se ainda ausente. Migrar registros 003 com classificação inequívoca pelas referências e metadados de reserva/limpeza; não converter órfãos ou ambíguos em galeria por default, bloquear migração insegura e resolver explicitamente. Constraints e FKs compostas; não criar tabela de tags, categorias ou uso.

Galeria: upload PNG/JPEG/WebP, nomes editáveis, pesquisa, filtros, pastas/subpastas, arquivar/restaurar, excluir definitivamente somente sem referências, preservar estado e arquivo quando arquivado, impedir novas referências a arquivados. Conteúdo físico e storage_key imutáveis após criação; novo arquivo = novo asset. Renomear/mover/categorizar não afeta referências nem objeto físico. Não deduplicar automaticamente uploads por hash nesta etapa. Reuso futuro por referência ao mesmo ID em mundos do tenant; excluir mundo não exclui galeria. Capas/documentos 003 continuam exclusivos, não listados nem mutáveis por API de galeria. Consultas de utilização detalhadas adiadas; domínios posteriores devem proteger referências, exclusão e arquivamento sob concorrência. Sem quota comercial de quantidade ou acumulada aprovada; limites técnicos operacionais obrigatórios antes de habilitar uploads.


## DB-025 — Gerenciamento de cenários (2026-12-06)

Aprovado para 005. Materializar apenas scene.scenes; baseline 41 tabelas em dez schemas, dez tabelas de negócio após 005. Cenário pertence a mundo do tenant; nome obrigatório até 150, descrição opcional até 5000 (refinamento técnico), parent_scene_id opcional no mesmo mundo, hierarquia organizacional sem ciclos, raiz NULL, sem implicar navegação. background_asset_id opcional, referência a asset gallery ready do tenant, categoria não restringe seleção; nova referência exige ativo, referência existente arquivada permanece legível ao owner autorizado. Dimensões lógicas inteiras positivas independentes da imagem e da grade; dimensões naturais sugeridas na criação, sem redimensionamento silencioso ao substituir mapa. Cenário vazio permitido. Importação direta usa upload 004 e referencia o ID retornado; falha de criação não exclui automaticamente asset da biblioteca.

Grade quadrada incorporada conforme DB-017: enabled, snap_enabled, cell_size, distance_per_cell, distance_unit (m inicialmente), line_color, line_width, line_opacity, offset_x/y. Espaçamento único em ambas as direções, origem ajustável, células parciais nas bordas; não reajustar espaçamento para preencher área. Escala independente da visibilidade, do zoom e da limitação de movimento. Valores e limites técnicos candidatos detalhados na spec. Version BIGINT positiva iniciada em 1; mutações estruturais com versão esperada, incremento atômico e conflito sem perda do rascunho. Não equivale a histórico ou versão de recursos/posições de atores futuros.

Arquivar/restaurar preserva dados e referência; arquivado somente leitura administrativa, restore/delete. Excluir cenário exige confirmação do nome, versão e ausência de filhos (inclusive arquivados); excluir mundo remove toda sua árvore de cenários atomicamente, sem excluir galeria. Proteger hierarquia e referências sob concorrência, FKs compostas por tenant/mundo e tenant/asset, sem cascata sobre asset. Arquivamento de pai não arquiva filhos, hierarquia não concede autoridade; permitir navegação administrativa pela hierarquia completa. Revisar exclusão quando novos domínios passarem a referenciar cenas. Sem camadas/objetos/ações/névoa nesta entrega.


## DB-026 — Fundação do editor e idempotência (2026-12-06)

Aprovado para formalização 006: materializar scene.layers, scene.objects e integration.processed_commands (já candidatas, a terceira necessária ao salvamento idempotente aprovado). Baseline 41 tabelas em dez schemas, 13 tabelas de negócio/apoio após 006; não confundir as duas tabelas espaciais com o total físico. Sem atores, ações, névoa, efeitos, sessões, Outbox ou auditoria genérica.

Camadas de conteúdo: id, tenant_id, scene_id, name até 100, layer_type=content inicialmente, sort_order, visible, locked, opacity. Mapa e grade são projeções estruturais da 005, não registros de layer. Uma camada Objetos criada atomicamente com cenário novo; backfill dos cenários existentes, inclusive arquivados, sem duplicação. Pelo menos uma camada; exclusão somente vazia ao final do lote. Ordem determinística. Objetos gráficos: id UUID, tenant_id/world_id/scene_id/layer_id, asset_id obrigatório gallery ready, name até 150, object_type=image, position_x/y, width/height, rotation, opacity, sort_order, visibility (visible/hidden, visual administrativa), locked, properties JSONB objeto vazio inicial, timestamps. Sem actor_instance_id físico até domínio Actor. Coordenadas contínuas em mundo, âncora central, rotação em graus normalizada, dimensões positivas; permitir posições parcialmente fora da cena, recorte visual sem destruir dados. FKs compostas para escopo, referência asset restritiva, categoria não limita uso. Arquivado já associado pode permanecer; nova referência exige ativo. Não duplicar arquivo ao copiar objeto. Limites técnicos candidatos na spec. Camada/objeto bloqueado impede transformação e remoção até desbloqueio explícito, sem confundir com autorização; visibilidade não é segurança.

GET editor carrega snapshot estrutural autorizado coerente; PATCH editor recebe command_id UUID, expected_version decimal string int64, lote ordenado e tipado de alterações incrementais, não documento inteiro. Versão compartilhada de scene.scenes com 005, incremento uma vez por lote aceito. Operações de camada e objeto, campos permitidos de configuração de cenário (dimensões, background, grid) quando editados no estúdio; não incluir dados futuros. IDs novos UUID gerados no cliente e validados, nunca upsert sobre ID alheio. Aplicar lote integralmente ou nada, validar estado final e dependências, locks de mundo/cenário/asset compatíveis com 004/005; exclusão de cena/mundo remove conteúdo e recibos correspondentes, preserva galeria. Reusar processed_commands conforme SYNC-007; sem sessão RPG obrigatória. Histórico local não persistido como log de comandos.


## DB-027 — Revisão de reservas de assets (2026-12-06)

Complementa DB-023/024 e prevalece sobre introdução tardia de purpose. Desde 003, asset.assets possui purpose obrigatório e imutável world_cover/world_document, definido pelo Go na reserva e preservado inclusive após falha/desvinculação/limpeza. 004 amplia CHECK para gallery, acrescenta category/folder, sem reconstruir propósito por vínculos desaparecidos; legado ambíguo ainda bloqueia migration insegura. Acrescentar upload_id UUID, issuer_user_id, escopo original (world_id para capa/doc, sem mundo para gallery), fingerprint SHA-256 tipado, timestamps e cleanup_completed_at/tombstone mínimo conforme SYNC-008. Unicidade por tenant/emissor/upload_id, evitando NULL ambíguo; scope/purpose integram fingerprint e consulta autorizada. Escopo histórico do mundo não pode exigir FK que impeça exclusão do mundo: manter ID histórico para isolamento, consulta exige mundo ainda existente e autorizado, sem revelar mundo removido. Tombstone não conta em capacidade/limite de documentos após limpeza confirmada, não aparece em listas e não mantém FK de pasta/associação que bloqueie exclusão. Sem outra tabela; 41 candidatas e 13 físicas até 006. Capacidade global reservada atomicamente por advisory lock transacional dedicado e soma de bytes potencialmente presentes; reconciliar com bucket sem chamadas externas sob lock. Ordem em consistency.md. Números candidatos INF-007; nenhuma DDL executada.


## DB-028 — Ajuste persistente do mapa (2026-12-06)

Complementa DB-025/026. background_fit obrigatório no DTO e na persistência de scene.scenes: VARCHAR(20) NOT NULL DEFAULT 'contain', CHECK contain/cover/stretch. Na criação, ausência usa contain; PATCH e scene.update ausente preserva, null/valor desconhecido rejeitado; PUT background aceita background_fit opcional e preserva se ausente. Remover background preserva modo; sem mapa, modo permanece configurável sem efeito visual. Substituir imagem não altera dimensões/mode/grade silenciosamente. Mudança de modo é estrutural e versionada, incluída no fingerprint de save. Não armazenar escala/offset derivados; nenhuma tabela ou rota nova.


## DB-029 — Bloqueio editorial persistido (2026-12-06)

Refina e substitui a exigência de desbloqueios REST explícitos de DB-026. locked permanece booleano persistido de layer/object, proteção editorial local, não autorização nem precondição de mutação REST do owner. Selecionar, inspecionar e copiar permitido para conteúdo visível bloqueado; edição, transformação, exclusão, inserção/transferência em camada bloqueada impedidas na interação normal até desbloqueio explícito no rascunho. Desbloquear objeto exige camada desbloqueada; desbloquear camada permitido. Histórico aplica inversas de edições anteriormente autorizadas no contexto local, restaurando estado completo sem exigir novo desbloqueio manual; validar invariantes estruturais. Go aceita diferenças consolidadas independentemente de locked anterior, preservando autoridade, versão, escopo, integridade, arquivo e atomicidade. Remover LAYER_LOCKED/OBJECT_LOCKED do contrato 006, não confundir com locks transacionais ou permissões futuras de jogador.


## DB-030 — Refinamentos de implementação do editor 006 (2026-12-10)

Aprovados pelo responsável durante a preparação do backend 006. Complementa DB-026/028/029 e SYNC-007/009; não altera requisitos, as sete operações, os dois endpoints ou o recorte de três novas tabelas. Os limites de capacidade da spec continuam candidatos.

- **Ordenação:** manter sort_order INTEGER não negativo (int32). Ordenação de layers no cenário e de objects na layer por sort_order ASC, id ASC; maior valor desenhado acima. Usar posições inteiras espaçadas inicialmente por 1024, inserindo/movendo entre valores quando houver intervalo. Empates são válidos e desempatados por UUID; não impor UNIQUE de posição. Quando não houver intervalo útil, inclusive no início/fim, em empate ou próximo do limite int32, o editor reorganiza somente o conjunto necessário, preservando ordem relativa, e inclui os valores resultantes no mesmo lote versionado. Go valida e persiste valores recebidos, sem reordenação oculta, normalização automática nem novo endpoint. A estratégia de cálculo pertence ao futuro editor, não ao domínio de persistência; observar limite de operações e testar fronteiras.
- **Precisão:** NUMERIC no PostgreSQL, float64 no domínio Go, três casas decimais persistíveis e validação antes da conversão. position_x/y NUMERIC(10,3), width/height NUMERIC(8,3), rotation NUMERIC(6,3), opacity de objeto/layer NUMERIC(4,3). Constraints explícitas conforme limites da 006 (posições ±1000000, dimensões 0,001–32768, rotação [0,360), opacidade 0–1). Reutilizar padrão da grade 005, sem aceitar arredondamento silencioso de entrada fora da precisão ou dos limites. Representação lógica e contrato JSON numérico mantidos.
- **Backfill simples:** fase de desenvolvimento local, sem usuários externos ou necessidade de compatibilidade simultânea de versões. Manter backfill transacional de uma camada Objetos para cenas sem layers, inclusive arquivadas, sem modificar dados/versão/timestamps existentes desnecessariamente. Criação de cena e layer inicial atômicas, sem trigger, sem atributo de camada especial. Não criar mecanismos de migração online/retrocompatibilidade sem necessidade. Preservar proteções contra rollback destrutivo; esta decisão não autoriza apagar dados nem aplicar migrations em ambiente real.
- **Persistência incremental:** reutilizar operações de domínio e queries tipadas sqlc na mesma transação, preservando ordem referencial, INSERT estrito, validação por operação/estado final, versão única e recibo atômico. Começar simples; agrupamento de queries ou pgx.Batch somente com evidência de custo e equivalência semântica. Não substituir todo o documento, criar otimizador genérico, alterar identidade, eliminar validações intermediárias ou mudar o contrato para otimizar.
- **Reafirmação, sem requisito novo:** snapshot consistente, completo, assets deduplicados, assinaturas fora da transação e revalidação de autoridade/referências já previstos em F06/DB-026. Reusar infraestrutura de acesso a imagens; não adicionar Redis, cache distribuído, snapshots persistidos ou paginação estrutural neste recorte.

Planejamento aprovado, sem DDL executada ou benchmark. Validação de precisão/roundtrip, ordenação, limites agregados, concorrência, migrações e integração permanece exigida na spec. Escopo inicial de execução a preparar: tarefas backend 001–004; restante segue dependências oficiais.

## Complemento 008 — Habilidades, dados e histórico (19/12/2026)

As 30 discussões da 008 e AUD-008-01–08 foram aprovadas pelo responsável. Ver [consolidação funcional](../../consolidacao-funcional-008-habilidades-e-dados.md) e [técnica](../../consolidacao-tecnica-008-habilidades-e-dados.md). Este complemento prevalece exclusivamente nos pontos atualizados da baseline e de DB-019/DB-020: três escopos em entidade unificada de habilidade, cópias independentes, categorias/grupos sem mecânica, custos e expressões múltiplos, referências por identidade. Schema ability substitui a área histórica combat para habilidades; seis tabelas candidatas substituem quatro, sem implementação de combate. communication.rpg_events substitui dice_rolls; não exige mensagem ou sessão, uma linha por operação oficial, JSONB com snapshot e metadados de visibilidade; referências históricas sem dependência de existência atual do cadastro.

Emenda numérica 007: retirar candidatura NUMERIC(15,4) para atributos numéricos/recursos; inteiros, sem perda silenciosa, preservando texto e geometria. Avaliação racional limitada com truncamento final. Reuso de recibos, atomicidade, autoridade do Go, autorização e histórico separado do editorial. Índices e paginação por cursor; política evolutiva de crescimento mediante benchmarks, sem partições/arquivo automático agora. Faixas, tipos físicos, constraints, ordem de locks, retenção final e limites pendentes de especificação; inventário projetado 52 candidatas em dez schemas, 35 físicas após 008 condicionalmente. Nenhuma migração, spec executável ou homologação produzida neste registro.

## Complemento 009 — Sessão de mestragem, apresentação e estado (25/12/2026)

D01–D14 aprovados na [consolidação funcional](../../consolidacao-funcional-009-modo-sessao.md) e [técnica](../../consolidacao-tecnica-009-modo-sessao.md), refinando DB-010–014 e DB-020 exclusivamente para esta entrega: sessão persistida, única não encerrada por mundo (inclusive pausada), atores participantes sem identidade de jogador, mundo/cenário únicos, turnos manuais e notas persistentes, configuração HUD Homebrew, névoa por cena. Comunicação RPG mantém escopo obrigatório de mundo e sessão opcional verificada; não reclassificar eventos antigos. Versionamento, exclusividade, referências compostas, autorização e idempotência aplicáveis; física, limites, índices, lifecycle, FK e migrações para futura spec. Nenhuma tabela de convidado/convite/controle delegado, chat ou runtime WebSocket materializada. Direção multiplayer futura preservada; nenhuma DDL ou execução autorizada.
