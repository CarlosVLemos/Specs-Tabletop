# Arquitetura — visão inicial

**Estado:** contrato conceitual; fronteiras propostas, não desenho definitivo.

## Domínio

- **World Builder:** mestre organiza mundos, cenários, personagens, biblioteca de recursos, habilidades e regras Homebrew privadas e gerenciáveis pelo mestre.
- **Scene Builder:** imagem base, dimensões, grade, camadas, objetos, tokens, zonas, névoa, efeitos e conexões com outros cenários. Não desenha mapas do zero.
- **Combat Engine:** movimentação livre ou limitada, medição, gerenciamento de HP e recursos, marcadores, turnos flexíveis e habilidades simples. Não decide a validade de ataques ou consequências narrativas.
- **Session Engine:** participantes, permissões, controle de personagens, chat, dados, apresentação e edição sincronizadas durante a partida.
- **Scene Effects:** clima, iluminação, fogo, gelo, vento, tornados e outros efeitos visuais associados a um cenário, sem física ou dano obrigatório.

## Organização conceitual

```mermaid
flowchart TD
  Tenant --> World
  Tenant --> AssetLibrary
  World --> Scene
  World --> Character
  World --> Ability
  World --> Rules
  Scene --> SceneObject
  Scene --> Token
  Scene --> SceneEffect
  SceneObject --> SceneAction
  SceneAction -->|navegação| Scene
  Character --> Token
  World --> Session
  Session --> Participant
  Session --> PresentedScene
  Participant -->|controle delegado| Character
```

O diagrama representa relações conceituais, não tabelas ou cardinalidades definitivas. A conta de usuário, o tenant e o vínculo administrativo são conceitos distintos como proposta de evolução. A biblioteca reutilizável pode reunir recursos do mestre para diferentes cenários; o escopo exato de compartilhamento entre mundos ainda está aberto.

Separar asset (arquivo visual), definição reutilizável (objeto/personagem/habilidade) e instância posicionada no cenário é uma proposta útil. Personagem possui identidade e recursos independentes do token que o representa.

## Navegação e direção de sessão

Porta, seta, escada ou outro componente pode apontar para um cenário de destino. A navegação não depende de sequência linear, colisão ou scripts arbitrários. O mestre pode abrir qualquer cenário diretamente e escolher onde começar a próxima sessão.

Distinguir localização do personagem, cenário em edição e cenário apresentado. Um grupo pode estar em uma casa e outro em outra; o mestre alterna o foco narrativo sem transportar todos os personagens. A exploração autônoma simultânea não é pressuposto inicial.

## Fronteiras de estado

| Estado | Conteúdo |
|---|---|
| Mundo/documento | Cenários, recursos, regras, definições e configurações |
| Sessão compartilhada | Participantes, controle, apresentação, posições, recursos correntes, marcadores e alterações ao vivo |
| Presença | Conexões e informações transitórias |
| Local | Zoom, câmera, seleção e organização dos painéis |

A duração da conexão não deve, por si só, definir a duração dos dados. A política de salvar, restaurar, descartar ou incorporar alterações ao mundo e o modelo de campanhas permanecem abertos.

## Integração proposta

```mermaid
flowchart LR
  UI[Frontend Vue] <-->|REST / WebSocket| API[Backend Go]
  API --> Domain[Domínios modulares]
  Domain --> DB[(PostgreSQL)]
  Domain --> Assets[Armazenamento de recursos]
  Domain --> Events[Eventos de domínio]
  Events --> API
```

O servidor é autoridade sobre o estado compartilhado e permissões; o cliente executa renderização, animações e interações locais. Ações de edição devem poder ser reutilizadas antes e durante a sessão. Comandos expressam intenção; eventos representam alterações confirmadas. Monólito modular orientado a eventos é a direção inicial sugerida, não uma decisão de microserviços ou Event Sourcing.

## Arquitetura de dados

A [baseline de banco 0.1](database/README.md) registra a modelagem revisada: definições e instâncias de atores, objetos com referência opcional à instância (sem tabela dedicada de tokens), recursos genéricos e assets reutilizáveis. Os diagramas acima são conceituais; o dicionário de dados revisado é a referência para nomes de tabelas candidatos.
