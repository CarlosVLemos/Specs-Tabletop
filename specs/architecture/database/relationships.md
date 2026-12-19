# Relacionamentos e invariantes

Referências: [dicionário](data-dictionary.md), [arquitetura](../README.md), [multi-tenancy](multi-tenancy.md).

## Diagrama conceitual consolidado

```mermaid
erDiagram
    USERS ||--o{ TENANT_MEMBERSHIPS : participates
    TENANTS ||--o{ TENANT_MEMBERSHIPS : contains
    USERS o|--o{ AUTH_SESSIONS : authenticates
    GUEST_IDENTITIES o|--o{ AUTH_SESSIONS : authenticates
    USERS ||--o{ ACCOUNT_TOKENS : receives
    TENANTS ||--o{ WORLDS : owns
    USERS ||--o{ WORLD_MEMBERSHIPS : joins
    WORLDS ||--o{ WORLD_MEMBERSHIPS : contains
    WORLDS ||--o{ WORLD_INVITES : enrolls
    WORLD_MEMBERSHIPS ||--o{ ACTOR_ASSIGNMENTS : associates
    ACTOR_INSTANCES ||--o{ ACTOR_ASSIGNMENTS : assigned
    TENANTS ||--o{ ASSETS : owns
    FOLDERS o|--o{ ASSETS : organizes
    WORLDS ||--o{ WORLD_RULES : defines
    WORLDS ||--o{ SCENES : contains
    SCENES ||--o{ LAYERS : contains
    SCENES ||--o{ SCENE_OBJECTS : contains
    LAYERS ||--o{ SCENE_OBJECTS : groups
    ASSETS o|--o{ SCENE_OBJECTS : represents
    SCENE_OBJECTS ||--o{ OBJECT_ACTIONS : supports
    SCENES o|--o{ OBJECT_ACTIONS : destination
    SCENE_OBJECTS ||--o| SCENE_EFFECTS : configures
    SCENES ||--o{ FOG_REGIONS : contains
    WORLDS ||--o{ ACTOR_DEFINITIONS : defines
    WORLDS ||--o{ RESOURCE_DEFINITIONS : defines
    ACTOR_DEFINITIONS ||--o{ ACTOR_INSTANCES : generates
    ACTOR_DEFINITIONS ||--o{ DEFAULT_RESOURCES : initializes
    RESOURCE_DEFINITIONS ||--o{ DEFAULT_RESOURCES : describes
    ACTOR_INSTANCES ||--o{ ACTOR_RESOURCES : holds
    RESOURCE_DEFINITIONS ||--o{ ACTOR_RESOURCES : describes
    ACTOR_INSTANCES o|--o{ SCENE_OBJECTS : represented_by
    ACTOR_INSTANCES ||--o{ MARKERS : receives
    WORLDS ||--o{ ABILITIES : defines
    ABILITIES ||--o{ ABILITY_COSTS : consumes
    RESOURCE_DEFINITIONS ||--o{ ABILITY_COSTS : defines
    ABILITIES ||--o{ ACTOR_ABILITIES : assigned
    ACTOR_DEFINITIONS ||--o{ ACTOR_ABILITIES : learns
    ACTOR_INSTANCES ||--o{ INSTANCE_ABILITIES : learns
    ABILITIES ||--o{ INSTANCE_ABILITIES : assigned
    WORLDS ||--o{ SESSIONS : hosts
    SCENES o|--o{ SESSIONS : presented_in
    SESSIONS ||--o{ PARTICIPANTS : contains
    USERS o|--o{ PARTICIPANTS : joins
    GUEST_IDENTITIES o|--o{ PARTICIPANTS : joins
    SESSIONS ||--o{ GUEST_IDENTITIES : scopes
    SESSIONS ||--o{ INVITES : generates
    PARTICIPANTS ||--o{ ACTOR_CONTROLS : receives
    ACTOR_INSTANCES ||--o{ ACTOR_CONTROLS : controlled_by
    SESSIONS ||--o{ TURN_TRACKERS : maintains
    TURN_TRACKERS ||--o{ TURN_ENTRIES : orders
    ACTOR_INSTANCES ||--o{ TURN_ENTRIES : participates
    WORLDS ||--o{ MESSAGES : records
    WORLDS ||--o{ DICE_ROLLS : records
    SESSIONS o|--o{ MESSAGES : receives
    SESSIONS o|--o{ DICE_ROLLS : contextualizes
    MESSAGES ||--o| DICE_ROLLS : records
```

Cardinalidades físicas são candidatas. As relações alternativas de conta/convidado em auth_sessions e participants são mutuamente exclusivas, não duas autorizações simultâneas. Grade pertence ao cenário sem tabela separada. Múltiplas representações visuais de uma mesma instância de ator são permitidas; a localização operacional e a semântica de movimento/transferência ainda precisam ser definidas. Não duplicar recursos correntes entre tokens.

## Invariantes

- Relações devem respeitar tenant, mundo, cenário e sessão conforme o domínio; uma camada precisa pertencer ao cenário do objeto; uma ação de navegação não pode referenciar cenário de outro mundo sem regra explicitamente futura.
- Um objeto de token aponta para uma instância, não para a definição; recursos e marcadores pertencem à instância. A definição é reutilizável.
- Alterações de HP de uma instância não alteram outras nem os valores iniciais. Uma nova instância nasce com seus próprios recursos.
- Asset é independente da posição; não duplicar arquivos por uso. Proteger referências e evitar exclusão de arquivos ainda utilizados.
- Visibilidade editorial, bloqueio de manipulação e autorização de leitura são conceitos distintos.
- Cenário apresentado pertence ao mundo da sessão; transferir ator entre cenários não equivale a apresentar outro cenário.
- Participante, concessão de controle, mensagem, rolagem e tracker devem referenciar a mesma sessão quando associados. current_entry_id pertence ao próprio tracker; evitar inconsistência ao remover uma entrada.
- Hierarquias opcionais de pastas/cenários não devem formar ciclos.
- Controle ativo exclusivo: cada jogador controla no máximo uma instância por vez e cada instância é delegada a no máximo um jogador por vez, sem restringir a autoridade do mestre. A implementação das constraints e o escopo físico diante de possíveis sessões simultâneas permanecem abertos.
- A política de exclusão, comportamento operacional das múltiplas representações e propagação das definições ainda exigem decisão. Sessões usam o estado do mundo sem duplicação; posições e recursos persistem entre partidas. O histórico de comunicação pertence ao mundo; sessão opcional conforme DB-020, com integridade física a detalhar.

- Vínculo administrativo, vínculo permanente de mundo, autenticação, participação, associação permanente de ator e delegação ativa possuem ciclos independentes. Revogação de vínculo invalida acessos dependentes sem excluir conta ou ator.
- Atribuições de habilidade por instância não devem sobrescrever conjuntos de outros atores; propagação de mudanças de definições/habilidades será decidida no domínio.
- Mensagens, rolagens e idempotência não exigem sessão RPG. Escopos opcionais e unicidade idempotente devem impedir ambiguidades de NULL; efeitos e registro idempotente atômicos conforme SYNC-003.


## Complemento DB-023

Tenant pessoal pertence a uma conta via personal_owner_id único e opcional; membership owner é a autoridade, não o identificador isolado. Mundo contém documentos (1:N); cada documento referencia asset do mesmo tenant. Capa opcional referencia asset do mesmo tenant. Na 003 ambos são exclusivos do mundo, não recursos de galeria. Usar integridade composta e garantir ausência de referências antes de limpeza física. Regras e documentos pertencem ao mundo; exclusão definitiva do mundo remove dependências atuais em transação e agenda limpeza recuperável por estado persistente dos assets; nunca excluir tenant/conta por consequência.


## Complemento DB-024

Folders possuem parent_id opcional no mesmo tenant, hierarquia acíclica, raiz lógica NULL. Assets gallery podem pertencer a uma pasta ou raiz; capas/documentos não pertencem à galeria. O asset gallery independe de mundo e permanece ao excluir qualquer mundo. Referências futuras de cenário/objeto/ator usam mesmo tenant, sem duplicar arquivo; somente ativos/ready podem receber novas referências, arquivados preservam existentes. Proteger criação de referência e exclusão concorrentes por coordenação transacional; FK e restrições de domínio, sem cascata destrutiva sobre galeria. Não implementar consultas de uso de tabelas futuras.


## Complemento DB-025

Cenários pertencem a um mundo e podem ter pai opcional do mesmo mundo, sem ciclos. Background opcional referencia gallery do tenant; proteger criação de referência, arquivamento e exclusão conforme DB-024. Asset arquivado existente continua associado; não permitir novas referências a ele. Cenário filho não herda autorização nem ciclo de vida do pai. Exclusão individual bloqueada por filhos; exclusão do mundo remove sua árvore atomicamente preservando galeria. Sem materializar relações com camadas/objetos/atores futuros.


## Complemento DB-026

Layer pertence ao cenário do tenant, object pertence ao mesmo mundo/cenário/layer e referencia asset gallery do tenant; FKs compostas e restrição de deleção do asset. Nova associação/cópia exige asset ativo e ready; referência já existente arquivada permanece válida. Excluir layer somente vazia no estado final e manter pelo menos uma. Excluir cena/mundo remove objetos, layers e recibos editor no mesmo commit, preservando galeria. integration.processed_commands ligado a emissor e escopo editor, sem sessão RPG; não criar relações físicas com atores/sessões futuras. Locks e versão compartilhada 005/006 preservam integridade.

## Complemento 007 — Relações de atores

Consultar [consolidação técnica](../../consolidacao-tecnica-007-atores.md#dados-1626) para escopos exclusivos, catálogos, tags e condições. FKs compostas tenant/world; preservar entidades independentes, restringir exclusão de definição com instâncias e instância com tokens. Excluir cena preserva atores; exclusão coordenada de mundo preserva galeria. O diagrama histórico não representa as nove novas tabelas; desenho relacional definitivo pendente.

## Complemento 008 — Relações de habilidades e eventos

[Consolidação técnica](../../consolidacao-tecnica-008-habilidades-e-dados.md#3-modelagem-lógica-candidata): o diagrama histórico acima não representa as novas candidaturas. Um mundo contém categorias e habilidades; cada habilidade possui exatamente um escopo/proprietário (mundo, definição ou instância), grupo opcional coerente com o proprietário, origem opcional e zero ou mais custos e expressões; cada expressão possui vínculos estáveis a atributos numéricos. Cópia remapeia referências, não propaga alterações. Restringir exclusão/troca de tipo de característica incompatível e assets em uso; nenhuma associação pelo nome. FKs compostas tenant/world quando aplicáveis; não impor FK viva de ator/habilidade ao histórico. Um mundo contém eventos oficiais, associados opcionalmente a contexto de cenário; cada evento guarda todo o snapshot da operação, sem depender de mensagem, sessão ou existência atual do cadastro. communication.rpg_events substitui DICE_ROLLS; os antigos nós de atribuição ACTOR_ABILITIES e INSTANCE_ABILITIES não são tabelas da 008. Constraints físicas pendentes.

Complemento X05–X07: [auditoria cruzada](../../auditoria-cruzada-008-habilidades-e-dados.md). Categoria opcional, reclassificação explícita inclusive sem categoria; grupos privados copiados e remapeados por proprietário. Referências atribuídas exigem valor na ficha, não somente definição de catálogo.
