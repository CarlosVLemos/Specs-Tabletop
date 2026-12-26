# Backend — visão inicial

**Estado:** contrato de capacidades, sem schema, endpoints ou plano de implementação definidos.

## Responsabilidades

Go é a linguagem escolhida pelo responsável; monólito modular e organização Hexagonal + Vertical Slice foram aprovados em 2026-12-04 (ver [decisões arquiteturais](../architecture/backend-decisions.md)). A comunicação externa (REST, GraphQL e WebSocket) e interna (chamadas diretas, Event-Driven e Pub/Sub interno) foi aprovada em 2026-12-05. Coordenação seletiva por mundo ativo inspirada no Actor Model e Rich Domain Model foram aprovados em 2026-12-05 (ADR-005 e ADR-006). Detalhes de organização, composição de componentes, repositories e contratos de comunicação ainda estão em estudo (ver [registro da discussão arquitetural](../architecture/backend-design-discussion.md)). Identidade/tenancy, mundos, cenários, assets, personagens, habilidades, combate, sessões, chat/dados e distribuição em tempo real são fronteiras conceituais, não serviços independentes.

### Mundos e cenários

O mestre cria mundos com cenários reutilizáveis, regras textuais do sistema Homebrew e biblioteca de recursos. Cada cenário pode ter imagem, dimensões, grade, escala de distância, objetos, camadas, tokens, névoa e fenômenos ambientais.

Um objeto pode possuir uma ação configurável de navegação para outro cenário (porta, seta, escada etc.). O mestre decide a transição. Outras ações, como exibir texto ou imagem e revelar objetos, são possibilidades futuras, não requisitos fechados.

### Personagens e combate

Personagens, NPCs e monstros podem ser representados por tokens derivados de imagens. Vida e energia são ajustáveis tanto pelo mestre quanto pelo jogador que controla o ator. Outros recursos permanecem genéricos, com permissões específicas a detalhar. Utilizar conceitos genéricos para recursos (nome, valor atual e, quando aplicável, máximo), evitando colunas específicas para cada sistema Homebrew. A baseline relacional separa definições, instâncias e recursos correntes; os detalhes físicos ainda serão discutidos.

Movimento por distância pode ser habilitado ou desabilitado; o mestre decide a regra de deslocamento e suas exceções. O organizador de turnos é opcional, predominantemente visual, com atores e ordem definidos pelo mestre. O jogador movimenta seu ator delegado mediante autorização de movimentação concedida pelo mestre (mouse ou toque), livremente quando turnos estão desativados e no próprio turno quando ativos, respeitando o limite de distância quando habilitado; pode encerrar seu turno; o mestre controla inimigos e pode encerrar/avançar turnos a qualquer momento. Sem iniciativa automática obrigatória, simulação de combate ou regras rígidas de dano, cura, duração ou colisão. Atores admitem edição individual e múltiplas representações da mesma instância.

### Habilidades e dados

Cadastro simples: nome, descrição, expressão de dados e custo vinculado a um recurso. Dados e custo podem ser opcionais. Exemplo: uma habilidade com `3d20+15` e custo de 120 de energia desconta o recurso correspondente e gera um resultado; o mestre lê a descrição e interpreta o efeito. Não é necessário classificar a rolagem como ataque, dano ou cura.

O jogador pode ativar diretamente as habilidades cadastradas do ator sob seu controle, com desconto automático dos custos configurados e execução da rolagem quando prevista. Não bloquear automaticamente a ativação por estar fora do turno; o mestre interpreta a validade narrativa. Reutilização de habilidades por diferentes personagens, ajustes individuais, custos múltiplos e exceções manuais são extensões a discutir. A habilidade não deve exigir uma ficha ou motor de regras completo.

Chat deve aceitar expressões como `1d20`, `1d100` e, como evolução natural, bônus como `2d6+3`. Rolagens oficiais são geradas pelo backend; o mestre pode realizar rolagens secretas, não entregues aos jogadores. Chat público conforme permissões, sem mensagens privadas entre jogadores. Histórico de mensagens e rolagens persiste entre partidas, com acesso híbrido: mestre acessa histórico autorizado do mundo e convidados, apenas contexto atual autorizado. Limites e gramática das expressões serão definidos durante a implementação. Comunicação privada mestre-jogador ainda não decidida.

### Identidade e autenticação

Conta global, vínculo permanente de jogador por convite de inscrição e acesso assíncrono autorizado, além de convidados temporários. Autenticação stateful no PostgreSQL, tokens opacos com hash, cookies HttpOnly/Secure e Argon2id para senhas. Não adotar JWT ou Redis inicialmente. Separar autenticação, vínculo administrativo, vínculo de mundo, participação e delegação; ver [SEC-001 e SEC-002](../architecture/security-decisions.md). A revisão lógica DB-015/016 consolidou esses conceitos; detalhamento físico por domínio sem antecipar migrations. SEC-003 a SEC-006 aprovam políticas de autorização híbrida por domínio em Go, aplicáveis a REST, GraphQL e WebSocket, com negação por padrão, validação do recurso e escopo autorizado. O isolamento inicial é responsabilidade do Go; RLS é evolução planejada posterior, mantendo contexto limitado e privilégio mínimo. Ver [decisões de segurança](../architecture/security-decisions.md).

### Sessão

O mestre usa o mundo sem início formal de sessão, compartilha a tela externamente ou disponibiliza link de acesso. Sessão é o contexto temporário de participação e interação no mundo existente, sem cópia de cenário. Cadastro de conta com username, display_name, e-mail e senha (DB-021 e SEC-014); convidado sem conta informa somente nome, sem reconhecimento persistente em partidas futuras. Acesso de uma hora por padrão, prorrogável pelo mestre; dez convidados por padrão. O limite máximo absoluto e a relação entre validade do link e acesso individual ainda estão abertos.

Sessões temporárias controladas pelo mestre:
- Apresentação passiva, participação ativa ou combinação das duas.
- Entrada, expulsão, desabilitação, atribuição de personagem e retirada/retomada do controle. Controle exclusivo: cada jogador controla no máximo um ator por vez, e cada ator é delegado a no máximo um jogador por vez. O mestre pode substituir ou revogar a atribuição, sem perder sua própria autoridade. Movimentação exige autorização do mestre.
- O grupo exibido no HUD é derivado automaticamente das atribuições de personagens aos jogadores. Jogadores podem consultar HP, energia e atributos dos personagens do grupo, mas somente as habilidades do próprio ator delegado; o mestre consulta todas. Recursos dos inimigos ficam ocultos por padrão. Aplicar filtragem no servidor, inclusive em respostas e eventos.
- Mestre pode ocultar/reexibir o HUD coletivo e configurar cores das barras de HP/energia. HP igual a zero não implica bloqueio automático de movimentação ou habilidades; consequências a critério do mestre.
- Marcações compartilhadas no tabuleiro permanecem até remoção manual, sem expiração automática. Autorização de criação/remoção e persistência entre sessões ainda abertas.
- Alternância de cenário apresentado sem alterar automaticamente a localização dos personagens.
- Personagens podem permanecer em ambientes distintos; o mestre alterna a narrativa.
- Construção e alterações do cenário em tempo real, com publicação/visibilidade controlada pelo mestre.
- O mestre escolhe o cenário de início, inclusive o anterior, sem progressão obrigatória.
- Posições e recursos correntes dos atores persistem entre partidas; encerrar o acesso não reinicia o mundo. O cenário é único, editável antes e durante a partida.
- Edição do cenário com salvamento manual e aviso de alterações não salvas; registrar operações aplicáveis do mestre para Ctrl+Z/Ctrl+Y. SYNC-001 aprova persistência de ações oficiais duráveis ao confirmar, distinta do salvamento manual de rascunhos; abrangência do histórico ainda aberta.
- Névoa compartilhada por todos os jogadores; detalhes de efeitos visuais serão definidos durante o desenvolvimento.

## Sincronização e consistência — decisões aprovadas

REST principalmente para operações convencionais, GraphQL para consultas personalizadas e relacionais, e WebSocket para interação e sincronização em tempo real. Os adaptadores reutilizam casos de uso. Chamadas diretas executam operações que exigem resultado; Pub/Sub interno distribui eventos confirmados. A divisão exata das operações, os contratos e o mecanismo de entrega ainda estão em estudo. Exemplos conceituais: `PresentScene`, `TransferCharacter`, `MoveEntity`, `AdjustResource`, `ActivateAbility`, `ChangeVisibility`; eventos confirmados como `ScenePresented`, `EntityMoved`, `DiceRolled`, `ResourceChanged`.

Uma ativação com custo e rolagem deve ser consistente; reenvios não devem descontar duas vezes. O backend valida tenant, sessão, autoridade e restrições operacionais antes de publicar o resultado aos destinatários autorizados. Não interpreta a narrativa.

A unidade primária de coordenação é o mundo ativo, não a sessão. Operações conflitantes são coordenadas por mensagens e ordenação seletiva, com mecanismos nativos do Go; operações independentes podem executar concorrentemente. O desenho concreto do runtime com goroutines/channels permanece em estudo. PostgreSQL é a fonte oficial do estado persistente. SYNC-001 a SYNC-006 aprovam persistência imediata de ações oficiais duráveis, salvamento manual de rascunhos, Read Committed com proteção transacional adequada, idempotência crítica, publicação pós-commit e snapshot/deltas autorizados com reconciliação. Outbox é evolução seletiva. Contratos e mecanismos concretos permanecem por detalhar; não se assume Event Sourcing. Ver [decisões de sincronização](../architecture/sync-decisions.md).

## Stack complementar

[TECH-001 a TECH-008](../architecture/tech-decisions.md) aprovam Standard Library First, not Standard Library Only; net/http + Chi, pgx/pgxpool + sqlc, Goose, coder/websocket, gqlgen, x/time/rate, go-playground/validator, x/crypto/argon2, Testcontainers e geração incremental de contratos. Watermill/GoChannel é candidato prioritário para PoC durante a implementação do Pub/Sub, não dependência definitiva. Não exigir framework web abrangente, ORM, broker externo ou pesquisa adicional antecipada.

## Segurança da aplicação

SEC-007 a SEC-010 aprovam validação de entrada, SQL parametrizado, proteção CSRF e navegador, limites locais de abuso e custo GraphQL, autorização WebSocket por mensagem/execução/destinatário, revogação de acessos ativos e entrega autorizada de assets privados. Cada controle inicial acompanha a implementação da superfície correspondente; limites distribuídos, consultas persistidas, WAF e processamento avançado de mapas são evoluções. Ver [decisões de segurança](../architecture/security-decisions.md). Limites numéricos, mecanismos concretos e testes permanecem pendentes. SEC-011 a SEC-013 aprovam contratos de configuração por ambiente, segredos protegidos no runtime, privilégio mínimo e comunicação segura na fronteira pública, sem acoplamento a detalhes físicos da VPS. Configuração operacional da infraestrutura permanece parcialmente aprovada e pendente de levantamento.

## Pendências

Schema definitivo, semântica operacional de múltiplas representações, propagação de modelos, fronteiras de persistência e edição, regras de unidades/distância, contrato de comandos/eventos, detalhamento dos fluxos de autenticação, convite e revogação, permissões detalhadas, limites de recursos e expressões de dados, simultaneidade e reconexão.

## Referência de modelagem de dados

Consultar a [baseline de banco 0.2](../architecture/database/README.md) para as estruturas candidatas, separação de definições e instâncias, valores iniciais/correntes de recursos e consistência de comandos. A modelagem física e os detalhes das fronteiras de gravação permanecem abertos; a continuidade de posições e recursos e a persistência das ações oficiais duráveis estão acordadas.

## Armazenamento de assets

Supabase Storage Free é o provedor inicial de arquivos; o PostgreSQL permanece na VPS. O backend autoriza acesso e mantém uma abstração de armazenamento, sem acoplar o domínio ao fornecedor. Ver [decisão de armazenamento](../infrastructure/storage.md).

DB-015 a DB-020 consolidam a baseline lógica 0.2, com 40 tabelas candidatas. Discutir colunas, contratos, constraints e pendências pertinentes ao iniciar cada domínio. Não criar estruturas de evolução antecipadamente.


## Identidade e acesso — recorte 002 aprovado em 2026-12-05

Aplicar [DB-021](../architecture/database/decisions.md) e [SEC-014](../architecture/security-decisions.md#sec-014--identidade-e-acesso-inicial-sem-serviço-de-e-mail). Cadastro, disponibilidade de username, login, logout, sessão atual e CSRF via seis rotas REST acordadas em SEC-014. E-mail obrigatório e único, ainda não verificado; login manual após cadastro permitido temporariamente. Sem envio, recuperação ou verificação de e-mail nesta entrega; sem tenant/mundo/convidados ou tabelas antecipadas. Os contratos detalhados e a modelagem física serão formalizados na spec 002-identidade-e-acesso do backend, ainda pendente; não inferir implementação autorizada.


## Detalhamento técnico aprovado — 002 (2026-12-05)

[DB-022](../architecture/database/decisions.md) e [SEC-015](../architecture/security-decisions.md#sec-015--contrato-técnico-inicial-de-autenticação-2026-12-05) consolidam o recorte físico, contratos REST e mecanismos de segurança da 002. Identity organizado em Vertical Slices register, login, logout, current_session, username_availability e csrf, domínio e infraestrutura compartilhados no módulo, interfaces pequenas pelo consumidor e composição explícita; preservar ADRs e Foundation. A spec executável pertence ao Aether-Backend. Valores candidatos de custo/limites devem ser medidos; não houve benchmark, migration, código ou implantação nesta revisão.


## 003 — Gerenciamento de mundos aprovado

DB-023/SEC-016/INF-005: tenancy provisionada no primeiro mundo, owner contextual, CRUD, arquivamento/restauração, exclusão definitiva com confirmação, regras privadas, capa e documentos privados (10 padrão; sem quota acumulada), armazenamento por adaptador. Módulos Tenancy, World e Asset, Vertical Slices e chamadas diretas, sem engine/PubSub/Actor Model nesta entrega. 18 rotas REST: POST/GET /api/v1/worlds; GET/PATCH/DELETE /api/v1/worlds/{id}; POST /{id}/archive e /restore; PUT/DELETE /{id}/cover; GET/POST /{id}/rules e PATCH/DELETE /{id}/rules/{ruleId}; GET/POST /{id}/documents, PATCH/DELETE /{id}/documents/{documentId}, GET /{id}/documents/{documentId}/access (todos sob /api/v1/worlds). Capa entregue por URL temporária nos DTOs autorizados de list/detail; detalhes na spec. Listagem paginada, pesquisa por nome e filtro ativo/arquivado. Sem novas tabelas além do recorte aprovado; sem implementação autorizada.


## 004 — Biblioteca de assets aprovada

DB-024/SEC-017/INF-006: evoluir Tenancy para provisionamento sob demanda da primeira mutação válida; evoluir Asset e materializar folders, sem nova tabela lógica. Biblioteca tenant-wide, purpose separado, categoria única, pastas e recursos reutilizáveis, conteúdo imutável, arquivamento/restauração e exclusão sem referências. 12 endpoints REST: GET/POST /api/v1/assets; GET/PATCH/DELETE /api/v1/assets/{id}; POST /{id}/archive e /restore; GET /{id}/access; GET/POST /api/v1/assets/folders; PATCH/DELETE /api/v1/assets/folders/{id}. Upload individual, múltiplo coordenado pelo cliente. Reusar composição, segurança, storage e reconciliação 003; sem broker, engine, GraphQL ou WebSocket. Specs executáveis nos repositórios de implementação. Não autoriza execução.


## 005 — Gerenciamento de cenários aprovado

DB-025/SEC-018/FE-020: módulo Scene, CRUD e ciclo de vida, hierarquia, background gallery opcional, dimensões, grade quadrada incorporada, versão otimista, exclusão de mundo com árvore preservando galeria. Dez operações REST sob /api/v1/worlds/{worldId}/scenes, GET/POST coleção, GET/PATCH/DELETE /{sceneId}, POST archive/restore, PUT/DELETE background e PUT grid. GraphQL adiado por decisão do responsável, sem revisar ADR-003/TECH-004. Sem engine, camadas ou sincronização nesta entrega. Especificações nos repositórios de implementação; não autoriza execução.


## 006 — Fundação do tabletop aprovada

DB-026/SYNC-007/SEC-019/FE-021. Evoluir Scene com layers/objects e materializar integration.processed_commands para recibos idempotentes. GET/PATCH /api/v1/worlds/{worldId}/scenes/{sceneId}/editor: snapshot coerente e lote incremental tipado, validação de escopo/referências/versão, atomicidade e replay autorizado. Compartilhar versão 005, preservar galeria e integrar exclusões 003–005. Não criar endpoints por gesto nem documento JSONB integral. Upload via 004, sem clipboard remoto. Sem GraphQL/WebSocket/PubSub ou engine gráfica no Go. Specs executáveis em repositórios próprios, sem execução autorizada.


## Revisão operacional — AUD-001/002/003/004/009/012/015

Aplicar INF-007, DB-027, SYNC-008, SEC-020 à execução 001 e 003–006. Purpose obrigatório desde reserva 003, recuperação de tentativa de upload no próprio asset, Idempotency-Key e GET contextual (003) e galeria (004); sem nova tabela. Capacidade global e convenção transversal de locks. Revisar buffer HTTP 64 KiB e políticas por operação antes de habilitar respostas/uploads maiores; preservar segurança e consistência. Limites candidatos, validação real pendente.


## Revisão AUD-005/006

AUD-005: 002 backend é fonte canônica dos seis contratos REST de identidade, DTOs, Problem Details, cookies, CSRF e normalização. Sincronizar frontend com [spec fixada](https://github.com/CarlosVLemos/Aether-Backend/blob/1e1c0d44d9ee4d2e7c489dcea96e1a03fce37f23/specs/002-identidade-e-acesso/spec.md), sem redesenhar autenticação. Contar pontos de código Unicode, não UTF-16; preservar senha e display_name, username ASCII minúsculo, email trim externo/minúsculas conforme Go. Validar fronteira e casos Unicode, sem alterar autoridade.

background_fit obrigatório no DTO e na persistência de scene.scenes: VARCHAR(20) NOT NULL DEFAULT 'contain', CHECK contain/cover/stretch. Na criação, ausência usa contain; PATCH e scene.update ausente preserva, null/valor desconhecido rejeitado; PUT background aceita background_fit opcional e preserva se ausente. Remover background preserva modo; sem mapa, modo permanece configurável sem efeito visual. Substituir imagem não altera dimensões/mode/grade silenciosamente. Mudança de modo é estrutural e versionada, incluída no fingerprint de save. Não armazenar escala/offset derivados; nenhuma tabela ou rota nova.

## Recorte 007 — Gerenciamento de atores

[Consolidação técnica aprovada](../consolidacao-tecnica-007-atores.md): módulo Actor independente, contratos explícitos, transações Actor/Scene, REST com CRUD e comandos, projeções seletivas, decimais em strings, limites candidatos e homologação incremental. Não há inventário definitivo de endpoints nem autorização de implementação.

## Recorte 008 — Habilidades e dados (19/12/2026)

[Consolidação funcional](../consolidacao-funcional-008-habilidades-e-dados.md) e [técnica](../consolidacao-tecnica-008-habilidades-e-dados.md) aprovadas, prevalecendo sobre o cadastro simples histórico no recorte 008. Habilidades com três escopos, cópias independentes, categorias/grupos livres, zero ou múltiplos custos e expressões nomeadas. Atributos numéricos e recursos inteiros (emenda 007); parser próprio Dice Go, aritmética racional e truncamento final, d agregado e # independente, @ com referências estáveis de um ator. Atributos textuais preservados. Ativação completa consome custos uma vez, rolagem individual e avulsa não consomem. Ação associada somente a ator persistido; mestre autorizado agora, jogadores/sessões futuros. Histórico oficial por mundo, visibilidade original e revelação auditável, atomicidade com recibo; REST e casos de uso reutilizáveis, sem combate, chat, sorte adaptativa ou tempo real. Limites, tipos físicos e contratos finais dependem de especificação e benchmarks; sem implementação autorizada.

## Recorte 009 — Modo de sessão e experiência de mestragem (25/12/2026)

[Funcional](../consolidacao-funcional-009-modo-sessao.md) e [técnica](../consolidacao-tecnica-009-modo-sessao.md) aprovadas. Sessão persistida e exclusiva em andamento por mundo, participantes como instâncias e não convidados, cenário apresentado, notas, HUD, turnos manuais e névoa por cenário. Mundo/Scene/Actor/Ability/Dice permanecem autoridades de suas responsabilidades; reaproveitar comunicação RPG com sessão opcional e recibos. REST, comandos confirmados por gesto com versão/idempotência, sem autosave genérico do Estúdio; apresentação local somente leitura. Sem WebSocket, convites, delegação, chat, novos serviços ou execução autorizada. Contratos, migrations e modelo físico dependem de especificação executável posterior.
