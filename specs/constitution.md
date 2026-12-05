# Constituição — Aether

**Versão:** 0.2 — contrato conceitual revisado  
**Estado:** em discussão; não é uma especificação executável.

## Visão

Aether é uma plataforma de mestragem visual de RPG em tempo real. O mestre importa mapas existentes, configura um tabuleiro, adiciona elementos e organiza mundos; durante a partida, apresenta cenários, improvisa e delega controle aos participantes.

## Identidade do produto

**Nome oficial: Aether.** Decisão registrada em 2026-12-02. O nome anterior, Tabletop, permanece como referência histórica e categoria do produto, não como marca oficial. Identidade visual, logotipo e domínio permanecem em aberto.

## Acordos de produto

1. **Autoridade narrativa:** o mestre interpreta as regras, decide consequências, dano, cura, validade de ataques e efeitos. A aplicação organiza estado e automatiza operações objetivas, não substitui o mestre.
2. **Homebrew first:** nenhuma dependência obrigatória de D&D ou de um sistema específico. Recursos, marcadores, regras textuais e habilidades são flexíveis.
3. **Image-first:** importar imagem, definir dimensões, grade e escala e usar o tabuleiro imediatamente. Não construir editor de mapas do zero.
4. **Construção ao vivo:** criar e modificar cenários, objetos, personagens, efeitos e conexões enquanto a sessão acontece, sem sair da partida.
5. **Sessões temporárias:** o mundo é independente da sessão. O mestre pode utilizá-lo sozinho, compartilhar a tela externamente ou disponibilizar link de acesso temporário. Convidados entram apenas com nome, sem identidade persistente entre partidas; duração padrão de uma hora, prorrogável pelo mestre, e limite padrão de dez convidados. O mestre controla apresentação, ingresso, retirada e delegação de controle.
6. **Navegação não linear:** componentes do cenário podem acionar transições, como hiperlinks/botões de ação do PowerPoint. O mestre conduz a troca de cenário.
7. **Isolamento multi-tenant:** mestres compartilham infraestrutura de dados, mas não os dados privados uns dos outros. Acesso temporário não confere acesso administrativo ao mundo.
8. **Simplicidade:** adicionar capacidades somente quando elas melhorarem a experiência; não exigir cadastro completo de regras para iniciar uma sessão.
9. **Continuidade do mundo:** mundos contêm cenários; campanhas, cidades e regiões podem ser representadas por um ou mais cenários, sem entidades específicas. Sessões usam o mesmo estado do mundo, sem cópia de cenário. Posições e recursos correntes dos atores persistem entre partidas. O mestre salva a edição do cenário, recebe aviso de alterações não salvas e pode desfazer/refazer operações aplicáveis (Ctrl+Z/Ctrl+Y).
10. **Identidade global e jogadores permanentes:** uma conta pode administrar seus mundos e integrar outros como jogador por convite de inscrição, sem acesso administrativo ao tenant alheio. Permitir consulta assíncrona de fichas e conteúdo previamente autorizado, sem interação oficial não autorizada. Associação permanente de personagem e delegação ativa são distintas; revogação do vínculo não exclui conta ou personagens. Convidados temporários continuam disponíveis.
11. **Comunicação e visibilidade:** névoa coletiva; chat público conforme autorização, sem mensagens privadas entre jogadores, com rolagens secretas do mestre e histórico persistente de acesso híbrido.

## Limites iniciais

Não são objetivos atuais: desenho de mapas do zero, tile editor completo, física, colisão obrigatória, pathfinding, simulação de combate, automação de efeitos narrativos, linguagem de scripts arbitrários, multiplayer massivo ou marketplace. Clonagem, duplicação e importação/exportação de mundos completos ficam para evolução futura; a importação de imagens e assets permanece no escopo. O detalhamento de backup e restauração também é posterior.

Movimento limitado por distância é opcional. Habilidades podem automatizar custo e rolagem, mas não interpretar resultados automaticamente. Marcadores representam condições sem exigir duração por turno ou regras complexas. Fenômenos ambientais pertencem ao cenário.

## Direção técnica em discussão

Go para backend; React como framework escolhido para a evolução do frontend, substituindo Vue, e retirada do Vuetify da nova stack (decisão FE-001, 2026-12-03); React + Vite como base aprovada em 2026-12-05 (FE-002), TypeScript, Docker na VPS e SPA modular aprovados em FE-003; Domain-Based + Layered e separação entre núcleo, renderização e interface aprovados em FE-004; React Router em Data Mode com registro explícito (FE-005), React nativo, Zustand e TanStack Query para estado por responsabilidade (FE-006), API Client Layer + API Facade, reverse proxy e rede privada Docker (FE-007) aprovados em 2026-12-05; PixiJS como renderizador inicial, engine TypeScript independente, registro e gerenciador de ferramentas, sistema espacial e composição gráfica, prévias e histórico inicial aprovados em FE-008 a FE-012 em 2026-12-05; componentização por domínio e compartilhada, Tailwind CSS com CSS Variables e CSS complementar, Radix Primitives, shadcn/ui seletivo, Lucide e Design System próprio incremental aprovados em FE-013 a FE-016 em 2026-12-05; stack complementar aprovada conforme [TECH](architecture/tech-decisions.md), versões e detalhes ainda em avaliação; monólito modular e organização Hexagonal + Vertical Slice aprovados em 2026-12-04 (ver [decisões arquiteturais](architecture/backend-decisions.md)); comunicação externa REST, GraphQL e WebSocket e comunicação interna híbrida (chamadas diretas, Event-Driven e Pub/Sub interno) aprovadas em 2026-12-05; coordenação concorrente seletiva por mundo ativo inspirada no Actor Model e Rich Domain Model aprovados em 2026-12-05 (ADR-005 e ADR-006); PostgreSQL como fonte oficial do estado persistente, compartilhado com isolamento lógico, self-hosted na VPS; Supabase Storage Free como provedor inicial exclusivo de arquivos, conforme [decisão de armazenamento](infrastructure/storage.md). Docker Compose é uma proposta inicial, não uma obrigação de implantação.

A escolha inicial de armazenamento não aprova outras versões, bibliotecas, protocolos detalhados, fornecedores ou topologias.

## Segurança e qualidade

SEC-001 e SEC-002, aprovadas em 2026-12-05, estabelecem identidade global, vínculos contextuais e autenticação stateful com PostgreSQL, tokens opacos, cookies seguros e Argon2id, sem JWT ou Redis inicialmente. Separar os ciclos de vida de autenticação, vínculo de tenant/mundo, participação e controle. Ver [decisões de segurança](architecture/security-decisions.md); revisão lógica da modelagem concluída em DB-015 a DB-020; detalhamento físico por domínio. SEC-003 a SEC-006 estabelecem autorização híbrida RBAC/ReBAC/ABAC com políticas por domínio em Go, isolamento por escopo e contexto limitado, privilégio mínimo no banco e RLS como evolução posterior, não requisito da implementação inicial.

O servidor deve verificar tenant, sessão, permissões e autoridade sobre entidades. Informações ocultas do mestre não devem ser entregues indevidamente aos clientes. Estado oficial não pode depender da confiança no navegador. Endpoints públicos são observáveis; não depender de ocultação para autorização. Expor somente interfaces necessárias pelo reverse proxy, preservar segredos no servidor e restringir acesso direto ao backend e banco por rede privada, conforme FE-007. Preferir evolução incremental, validação de dados, testes de operações críticas, recuperação de sessão e proteção de credenciais.

SEC-007 a SEC-010 estabelecem proteção de entradas e navegador (incluindo CSRF com token associado à sessão), limites de abuso e GraphQL, segurança WebSocket, buckets privados com URLs assinadas e validação de uploads. Aplicar controles essenciais junto de cada funcionalidade; deixar RLS, limites distribuídos, consultas persistidas, WAF e proteção avançada de pixels como evoluções. Névoa visual não garante sigilo da imagem integral entregue. Ver [decisões de segurança](architecture/security-decisions.md).

SEC-011 a SEC-013 aprovam os contratos de segurança que afetam a aplicação, incluindo fronteira HTTPS/WSS, configuração de runtime sem segredos no código, privilégio mínimo, dependências controladas e recuperação antes da disponibilização pública. Topologia concreta, hardening da VPS, configuração Docker e controles operacionais estão parcialmente aprovados, sujeitos ao levantamento do ambiente existente informado pelo responsável. Não presumir implantação ou auditoria concluída. Kubernetes não é requisito inicial. Ver [decisões de segurança](architecture/security-decisions.md) e [infraestrutura](infrastructure/README.md).

## Modelagem de dados

Baseline lógica 0.2 aprovada em 2026-12-05, preservando dez schemas e 40 tabelas candidatas (correção do inventário anterior: 34, não 33). DB-015 a DB-020 consolidam identidade, vínculos permanentes, grade incorporada, atributos JSONB validados, habilidades individuais e comunicação/idempotência sem sessão RPG obrigatória. Detalhar por domínio, sem exigir criação simultânea das tabelas, DDL ou migrations agora. Ver [baseline](architecture/database/README.md).

## Questões abertas

Momento de persistência das ações ao vivo em relação ao salvamento manual, alcance e duração do histórico de operações, simultaneidade de contextos de compartilhamento, permissões detalhadas, limites de escala e de expressões de dados, identidade visual final, validação experimental do renderizador e dependências gráficas, representação persistente da névoa e entrega de imagens privadas, modelagem definitiva de dados e infraestrutura de produção. Ver [registro de decisões](architecture/database/decisions.md).
