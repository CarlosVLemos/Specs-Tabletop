# Relacionamentos e invariantes

Referências: [dicionário](data-dictionary.md), [arquitetura](../README.md), [multi-tenancy](multi-tenancy.md).

## Diagrama conceitual consolidado

```mermaid
erDiagram
    USERS ||--o{ TENANT_MEMBERSHIPS : participates
    TENANTS ||--o{ TENANT_MEMBERSHIPS : contains
    TENANTS ||--o{ WORLDS : owns
    TENANTS ||--o{ ASSETS : owns
    FOLDERS o|--o{ ASSETS : organizes
    WORLDS ||--o{ WORLD_RULES : defines
    WORLDS ||--o{ SCENES : contains
    SCENES ||--|| GRID_SETTINGS : configures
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
    WORLDS ||--o{ SESSIONS : hosts
    SCENES o|--o{ SESSIONS : presented_in
    SESSIONS ||--o{ PARTICIPANTS : contains
    USERS o|--o{ PARTICIPANTS : joins
    SESSIONS ||--o{ INVITES : generates
    PARTICIPANTS ||--o{ ACTOR_CONTROLS : receives
    ACTOR_INSTANCES ||--o{ ACTOR_CONTROLS : controlled_by
    SESSIONS ||--o{ TURN_TRACKERS : maintains
    TURN_TRACKERS ||--o{ TURN_ENTRIES : orders
    ACTOR_INSTANCES ||--o{ TURN_ENTRIES : participates
    SESSIONS ||--o{ MESSAGES : receives
    MESSAGES ||--o| DICE_ROLLS : records
```

Cardinalidades são candidatas. Em especial, múltiplas representações do mesmo ator podem ser úteis, mas uma localização operacional inequívoca precisa ser definida para transferência de personagem. Não duplicar estado corrente entre tokens.

## Invariantes

- Relações devem respeitar tenant, mundo, cenário e sessão conforme o domínio; uma camada precisa pertencer ao cenário do objeto; uma ação de navegação não pode referenciar cenário de outro mundo sem regra explicitamente futura.
- Um objeto de token aponta para uma instância, não para a definição; recursos e marcadores pertencem à instância. A definição é reutilizável.
- Alterações de HP de uma instância não alteram outras nem os valores iniciais. Uma nova instância nasce com seus próprios recursos.
- Asset é independente da posição; não duplicar arquivos por uso. Proteger referências e evitar exclusão de arquivos ainda utilizados.
- Visibilidade editorial, bloqueio de manipulação e autorização de leitura são conceitos distintos.
- Cenário apresentado pertence ao mundo da sessão; transferir ator entre cenários não equivale a apresentar outro cenário.
- Participante, concessão de controle, mensagem, rolagem e tracker devem referenciar a mesma sessão quando associados. current_entry_id pertence ao próprio tracker; evitar inconsistência ao remover uma entrada.
- Hierarquias opcionais de pastas/cenários não devem formar ciclos.
- A política de exclusão, unicidade de controle ativo, quantidade de tokens por instância e propagação das definições ainda exige decisão.
