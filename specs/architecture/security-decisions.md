# Segurança e identidade — decisões iniciais

**Data:** 2026-12-05. **Estado:** contratos de segurança da aplicação aprovados; decisões operacionais SEC-011 a SEC-013 parcialmente aprovadas e pendentes de levantamento da VPS existente. Implementação e alterações operacionais não autorizadas.

## SEC-001 — Identidade global e participação contextual

Uma conta Aether possui username único, display_name não único (DB-021), e-mail e senha, independentemente de ser mestre ou jogador. A mesma identidade pode administrar seus próprios mundos e integrar outros como jogador. Não criar tipos globais de conta mestre/player. O vínculo permanente com um mundo não concede acesso administrativo ao tenant que o contém.

O mestre pode gerar convite de inscrição em um mundo; o destinatário cadastra uma conta ou autentica uma existente, e o servidor valida o convite antes de estabelecer o vínculo. O jogador pode realizar login futuramente sem novo convite enquanto o vínculo estiver ativo. Vínculo permanente significa não depender da duração de uma partida, e não convite sem expiração. Convites temporários de convidados sem conta continuam disponíveis: apenas nome, uma hora por padrão prorrogável pelo mestre, dez convidados por padrão, sem reconhecimento automático entre partidas.

Permitir consulta assíncrona pelo jogador permanente de suas fichas, habilidades, recursos atuais e demais informações previamente autorizadas, sem permitir exploração livre do tabuleiro ou alterações oficiais sem autorização. O mestre mantém autoridade narrativa e controle de apresentação. Associação permanente a personagens é distinta da delegação de controle em partida; preservar no máximo um ator controlado por jogador e um jogador por ator simultaneamente, sem limitar a autoridade do mestre. Revogar vínculo com o mundo sem excluir a conta ou personagens pertencentes ao mundo; revogar acessos e delegações dependentes. Conversão automática de convidado em jogador, anotações privadas, escopo exato de leitura assíncrona e regras detalhadas de convite permanecem em aberto.

## SEC-002 — Autenticação stateful e credenciais

Adotar autenticação stateful, com sessões de autenticação persistidas no PostgreSQL, tokens opacos de 256 bits gerados com `crypto/rand` e armazenamento de hash SHA-256 desses tokens, sem armazenar o token original no banco. Argon2id para senhas, com salt individual criptograficamente aleatório e parâmetros versionados, ajustados por medição na infraestrutura e proteção contra abuso. SHA-256 para tokens de alta entropia não substitui Argon2id para senhas. Não adotar JWT ou Redis inicialmente para autenticação. Login por username ou e-mail e senha.

Transportar a credencial de sessão web em cookie HttpOnly, Secure, host-only, preferencialmente prefixo `__Host-`, Path=/, SameSite=Lax como configuração inicial a validar. Não guardar credenciais em localStorage, Zustand ou TanStack Query. HTTPS/WSS obrigatório na fronteira pública. Cookies não eliminam XSS ou CSRF; definir proteção específica para requisições mutáveis e handshake WebSocket. Rotacionar identificadores quando apropriado, validar expiração e revogação no servidor e nunca registrar credenciais em logs. Expiração, logout e revogação devem afetar conexões ativas e operações posteriores; a implementação da propagação será detalhada na autorização e sincronização.

Separar autenticação de conta/identidade temporária, vínculo administrativo de tenant, vínculo de mundo, participação na sessão de RPG, associação de personagem e delegação de controle. Encerrar partida ou revogar controle não implica logout global; expirar autenticação não remove vínculo permanente. Remover participante não implica excluir conta. Convidado recebe identidade temporária autenticada e revogável de escopo limitado.

### Prazos iniciais de referência

| Credencial | Prazo inicial |
| --- | --- |
| Login convencional | 24 horas |
| Lembrar de mim | 30 dias |
| Acesso de convidado | 1 hora por padrão, prorrogável pelo mestre |
| Recuperação de senha | 15 minutos, uso único |
| Verificação de e-mail | 24 horas |
| Convite de inscrição | Configurável e revogável |

Os prazos de autenticação, recuperação e verificação são parâmetros iniciais aceitos como direção, sujeitos ao detalhamento de expiração absoluta/inatividade, rotação, reautenticação e políticas de abuso. Gerenciamento de dispositivos, login social e MFA são possibilidades futuras, não requisitos iniciais. Fluxos de recuperação e verificação, uso e validade de convites, revogação, autorização contextual e limites permanecem por detalhar.

## SEC-003 — Autorização contextual híbrida

**Estado:** aprovado para a implementação inicial em 2026-12-05.

Combinar RBAC (papéis contextuais), ReBAC (vínculos com tenant, mundo, sessão e ator) e ABAC (atributos e condições de acesso), com predominância relacional. Negar por padrão, aplicar privilégio mínimo e validar o recurso solicitado, a identidade, o escopo e a autoridade vigente. Não utilizar papel global de mestre ou jogador. Vínculo de mundo não implica acesso administrativo ao tenant, associação permanente de personagem não implica delegação ativa e autorização de movimento é distinta das regras operacionais de distância e turno. A matriz detalhada de permissões permanece aberta.

## SEC-004 — Políticas de autorização por domínio em Go

**Estado:** aprovado para a implementação inicial em 2026-12-05.

Implementar políticas explícitas e tipadas em Go, próximas aos casos de uso e domínios, com mecanismos compartilhados apenas onde úteis. Aplicar as mesmas políticas independentemente da entrada REST, GraphQL ou WebSocket; middleware e interface não substituem autorização do caso de uso. Evitar verificações dispersas, um avaliador monolítico de todas as regras e uma engine genérica de políticas. Não exigir Casbin, OpenFGA, OPA ou outro serviço externo inicialmente.

Validar autoridade no momento efetivo da execução, inclusive operações enfileiradas e alterações concorrentes de permissões; coordenar revogação e distribuição de eventos para que acessos antigos não permaneçam válidos. Filtrar respostas, snapshots, eventos e referências de assets antes do envio. Testes negativos de autorização e isolamento são parte da implementação inicial, inclusive recursos de outro tenant, mundos distintos do mesmo tenant, convidados, delegações revogadas e acesso sem mestre online.

## SEC-005 — Isolamento multi-tenant em duas etapas

**Estado:** estratégia evolutiva aprovada em 2026-12-05. RLS explicitamente postergado para evolução posterior.

**Etapa inicial:** aplicar isolamento lógico por escopo e autorização contextual em Go, com políticas limpas, consultas parametrizadas e filtros explícitos em acesso e mutação de dados. Resolver e validar o tenant e o mundo no servidor; não confiar em IDs ou cabeçalhos fornecidos pelo cliente como prova de autorização. Preservar PostgreSQL compartilhado, tabelas compartilhadas e schemas por domínio. A integridade referencial por escopo permanece diretriz de modelagem; chaves e FKs compostas quando necessárias serão avaliadas na revisão de dados, sem homologação física agora.

**Evolução planejada:** acrescentar PostgreSQL Row-Level Security (RLS) como defesa em profundidade, sem substituir as políticas Go. Avaliar políticas por tenant e, nas tabelas pertinentes, por mundo ou outro escopo autorizado. Considerar identidade global, convidados, jogadores permanentes, consultas legitimamente multi-escopo, operações internas e manutenção. Uma política apenas por tenant não distingue mundos com acessos diferentes. RLS não garante proteção contra comprometimento do backend ou SQL arbitrário capaz de alterar o contexto. Não reproduzir integralmente regras de domínio no SQL.

RLS não é requisito da primeira implementação. A evolução exige validação das políticas, roles, pool, operações de leitura/escrita e impacto de desempenho. Não tratar o isolamento inicial como protegido por RLS antes de sua efetiva adoção e testes. O momento da adoção, inclusive eventual requisito antes de exposição pública, permanece aberto.

## SEC-006 — Contexto limitado e privilégio mínimo na persistência

**Estado:** princípio aprovado em 2026-12-05; mecanismos específicos de RLS pertencem à evolução de SEC-005.

Desde a primeira etapa, delimitar escopo de acesso por operação/caso de uso e transação quando aplicável, derivado da autoridade validada no Go, sem contexto global mutável compartilhado entre requisições. Aplicar privilégio mínimo à conexão da aplicação e separar credenciais de runtime das credenciais administrativas e de migrations. A role de runtime não deve ser superusuária, proprietária das tabelas a proteger ou ter BYPASSRLS. Nomes, grants, roles adicionais e mecanismos de manutenção ficam por detalhar.

Na evolução com RLS, estabelecer o contexto autorizado limitado à transação (por exemplo, `set_config(..., true)`), utilizando a mesma transação para todas as consultas dependentes desse contexto. Não manter tenant de uma requisição como configuração persistente da conexão reutilizada pelo pool. Avaliar ausência de contexto com negação por padrão, políticas USING/WITH CHECK, FORCE ROW LEVEL SECURITY quando pertinente e testes de commit, rollback, cancelamento, concorrência e reutilização de conexões. Consultas de identidade global, resolução segura do escopo e operações administrativas requerem caminhos explícitos e limitados, não bypass genérico. Os mecanismos SQL, políticas por tabela, helper transacional específico para RLS e testes de integração de RLS ficam para sua adoção futura; não implementá-los antecipadamente apenas por esta decisão.

## SEC-007 — Proteção de entradas, SQL Injection, XSS, CSRF e navegador

**Estado:** aprovado em 2026-12-05; proteções iniciais acompanham as respectivas funcionalidades.

### Primeira implementação

- Consultas SQL parametrizadas; allowlist para identificadores, ordenação e outras partes estruturais não parametrizáveis. Validar entradas e limites no Go, sem confiar na validação do cliente.
- Tratar chat, regras Homebrew, descrições, nomes e anotações como dados não confiáveis. Preferir texto simples e escape adequado ao contexto; não aceitar HTML arbitrário inicialmente. Evitar `dangerouslySetInnerHTML`; eventual uso excepcional exige sanitização apropriada. Validar protocolos de URLs e evitar sinks inseguros.
- Adotar Content Security Policy (CSP) restritiva e compatível com React, PixiJS e origens de assets autorizadas, sem flexibilização indiscriminada. Configurar cabeçalhos de proteção do navegador conforme contexto.
- Para autenticação stateful, adotar Synchronizer Token Pattern: token CSRF imprevisível associado à sessão, entregue por resposta autorizada e enviado pelo API Client em cabeçalho nas operações protegidas, validado pelo Go. Não confundir esse token com credencial de autenticação. Proteger login, logout e demais operações mutáveis, inclusive mutations GraphQL; não modificar estado por GET. Complementar com validação de origem, SameSite e CORS restritivo; não tratar CORS ou SameSite como defesa suficiente isoladamente.
- Testar rejeição de entradas inválidas, operações sem autorização/token CSRF válido e conteúdo potencialmente executável. Não registrar credenciais ou tokens.

### Evoluções futuras

Formatação avançada por subconjunto seguro de Markdown somente se necessária, sem HTML arbitrário e com renderização/sanitização apropriada. Endurecimento adicional de CSP, instrumentação e auditorias conforme risco observado. WAF especializado não é dependência inicial (SEC-008). Configuração exata de CSP, CSRF, CORS e cabeçalhos fica para implementação e validação; nenhuma proteção foi testada.

## SEC-008 — Controle de abuso, limites de recursos e segurança do GraphQL

**Estado:** aprovado em 2026-12-05; limites iniciais por superfície, sem infraestrutura distribuída obrigatória.

### Primeira implementação

- Limitar tamanho de requisições, tempo de execução, concorrência e frequência conforme custo e risco da operação; usar limites no reverse proxy e limitador local no Go, com memória limitada, expiração de contadores e identidade/IP de origem obtida de forma confiável. Não confiar em cabeçalhos de encaminhamento arbitrários.
- Proteger login e verificação Argon2id por conta, IP e concorrência; recuperação de senha, convites e demais fluxos sensíveis por escopos apropriados, evitando enumeração de contas e bloqueio abusivo de terceiros. Limitar REST por identidade e custo, WebSocket por conexão/participante/operação, uploads por tamanho/frequência/quota e expressões de dados por tamanho e complexidade. Definir limites numéricos durante implementação, antes de expor cada superfície.
- GraphQL: autorização dos recursos e campos conforme SEC-003/004, limites de profundidade, complexidade/custo, paginação, aliases, batching, tamanho e tempo de execução. Validar consultas e impedir mutations via GET. Não pressupor que uma requisição equivale a uma operação barata ou que autorização de objeto pai autoriza todas as relações.
- Aplicar proteções no momento em que a funcionalidade entrar no produto; não implementar infraestrutura de GraphQL antes da própria interface.

### Evoluções futuras

Rate limiting distribuído quando existirem múltiplas instâncias ou necessidade observada de contadores compartilhados/duráveis; consultas GraphQL persistidas ou allowlist de operações; WAF especializado se risco justificar. Contadores locais são perdidos no reinício e não são compartilhados entre réplicas. Não introduzir Redis, serviço de políticas ou WAF por antecipação. Limites e eficácia deverão ser medidos e testados; não há benchmark aprovado.

## SEC-009 — Segurança de conexões e mensagens WebSocket

**Estado:** aprovado em 2026-12-05.

### Primeira implementação

- WSS na fronteira pública; handshake com autenticação stateful válida e allowlist de origem explícita para clientes web. Cookies não substituem proteção contra conexões cross-site. Não transmitir credenciais de autenticação em URLs.
- Autorizar inscrição no mundo e sessão, validar tipo, esquema, tamanho e frequência das mensagens, e aplicar políticas de domínio no recebimento e no momento efetivo da execução, inclusive comandos enfileirados.
- Filtrar eventos e snapshots por destinatário e autoridade vigente; não publicar indiscriminadamente eventos privados no canal compartilhado. Validar novamente acesso na reconexão.
- Expiração, logout, remoção de vínculo/participante e revogação de delegação devem invalidar inscrições, operações e entregas afetadas, encerrando a conexão quando apropriado. Não confundir revogação de controle com logout global. A validação inicial do handshake não concede acesso indefinido.
- Limitar conexões, mensagens, filas e inatividade; lidar com clientes lentos e desconexão sem crescimento ilimitado de memória. Testar origem inválida, acesso a outro mundo, mensagens inválidas, revogação durante conexão/execução e filtragem de destinatários.

### Evoluções futuras

Coordenação distribuída de limites, inscrições e revogações quando houver múltiplas instâncias. Proteções adicionais de disponibilidade conforme medições e risco. Contratos de mensagens, heartbeat, backpressure, revalidação, consistência e reconexão serão detalhados com a sincronização; não antecipar broker ou Redis.

## SEC-010 — Segurança de assets, uploads e visibilidade

**Estado:** aprovado em 2026-12-05; entrega inicial por URLs assinadas e limitação de névoa visual explicitamente registradas.

### Primeira implementação

- Preservar Supabase Storage como provedor inicial de arquivos, buckets privados e autenticação própria no Go, sem Supabase Auth. Armazenar chaves de objetos, não URLs assinadas permanentes. Credenciais privilegiadas do provedor ficam exclusivamente no servidor.
- Emitir URLs assinadas de curta duração somente após validar identidade, tenant, mundo, recurso e visibilidade. Permitir download direto pelo navegador para reduzir tráfego na VPS. Definir validade e cache conforme risco, sem pré-carregar assets não autorizados. URLs são credenciais de acesso temporárias: não registrar em logs, não persistir como identidade de asset e evitar divulgação indevida.
- Reconhecer que URLs já emitidas podem continuar válidas até expiração e que bytes já entregues não podem ser recuperados por revogação. Não prometer revogação imediata de downloads previamente autorizados.
- Restringir uploads inicialmente a imagens necessárias (PNG, JPEG, WebP); validar formato real, tamanho, dimensões, custo de decodificação/descompressão, identidade, autorização, frequência e quota. Gerar chaves no servidor e impedir sobrescrita de recursos alheios. Não aceitar HTML, SVG arbitrário ou executáveis inicialmente. Validar antes de disponibilizar o arquivo; mecanismo e limites exatos de upload permanecem abertos.
- Filtrar no Go dados, referências de assets, monstros, objetos ocultos, regras privadas e rolagens secretas antes do envio. A névoa gráfica é representação visual, não autorização. Se a imagem base integral for entregue ao jogador, pixels nela presentes poderão ser examinados independentemente da máscara. Informar essa limitação ao mestre e não tratar a imagem integral como confidencial em suas regiões ocultas. Conteúdo que exija sigilo real não deve integrar uma imagem entregue integralmente a participantes sem autorização.

### Evoluções futuras

Avaliar entrega intermediada pelo Go para assets que exijam verificação a cada novo download, sem presumir recuperação de bytes previamente entregues. Avaliar mapas segmentados, recortes autorizados ou composição no servidor para proteger pixels ainda não revelados; não implementar esse processamento avançado na primeira entrega. Evoluir formatos, processamento e verificações de arquivos conforme necessidade. Limites numéricos, TTL, cache, política de entrega de imagens secretas e implementação concreta ficam por detalhar.

## Regra de implementação incremental da segurança

SEC-007 a SEC-010 distinguem proteções essenciais de evoluções futuras. Cada funcionalidade deve incluir seus controles iniciais e testes antes de exposição a usuários não confiáveis; não é necessário construir todos os controles de interfaces ainda inexistentes. Evoluções não são requisitos da primeira implementação e não devem ser antecipadas sem necessidade concreta ou autorização. Antes de exposição pública, avaliar riscos residuais e se alguma evolução precisa ser promovida a requisito de lançamento. Não confundir primeira implementação com homologação para produção. Nenhum controle foi implementado ou validado neste registro.

## SEC-011 — Segmentação de redes, exposição mínima e comunicação segura

**Estado:** contrato de aplicação aprovado em 2026-12-05; topologia e configuração operacional parcialmente aprovadas, pendentes de levantamento da VPS existente.

### Contrato aprovado para a aplicação

Preservar FE-007: entrada pública HTTPS/WSS por reverse proxy, sem exposição pública direta das portas do backend ou PostgreSQL, e somente interfaces públicas necessárias. Aplicação não depende de ocultar endpoints. Frontend estático sem credenciais privilegiadas; backend acessa banco por interface privada e Supabase por HTTPS. Validar identidade e autoridade mesmo atrás do proxy. Não confiar em cabeçalhos encaminhados sem configuração explícita de proxies confiáveis. Configuração de endereços, portas internas e origens por ambiente, sem acoplamento a topologia física específica.

### Primeira implantação — direção parcialmente aprovada

Topologia candidata com duas redes Docker: aether-web para proxy/frontend/backend e aether-data para backend/PostgreSQL, sem acesso direto do frontend/proxy à rede de dados. Os nomes, redes, publicação de portas, firewall e configuração de proxy devem ser reconciliados com o ambiente existente antes de aprovação operacional. Entrada pública 443 e, se necessário, 80 para redirecionamento/validação de certificados; SSH administrativo restrito. Não publicar portas de banco e backend. TLS público com certificados e renovação automatizada (Let's Encrypt é opção); comunicação interna na VPS por rede privada inicialmente como hipótese a confirmar. Verificar exposição efetiva, inclusive interação entre regras Docker e firewall; não assumir que UFW bloqueia toda porta publicada.

### Evoluções futuras

TLS interno ou mTLS, segmentação adicional, VPN administrativa e outras medidas conforme risco e topologia. Nenhuma adoção de Kubernetes inicialmente; possibilidade de estudo/experimentação futura, sem compromisso de migração.

## SEC-012 — Hardening da VPS, containers e gerenciamento de segredos

**Estado:** contratos de aplicação aprovados em 2026-12-05; medidas de host e Docker parcialmente aprovadas, pendentes de inventário e verificação.

### Contratos aprovados para a aplicação

Não incluir segredos em Git, frontend, imagens de build ou logs. Receber configuração e credenciais protegidas no runtime, por mecanismos compatíveis com o ambiente; separar credenciais de aplicação e administração/migrations, conceder somente acessos necessários. Fornecer exemplos de configuração sem valores reais. Projetar processos para execução sem privilégios elevados, sem exigir acesso ao socket Docker, modo privileged ou volumes/capabilities excessivos. Controlar procedência das dependências e imagens, e prever limites de recursos. Não exigir Vault, Kubernetes ou gerenciador dedicado de segredos inicialmente.

### Primeira implantação — direção parcialmente aprovada

Linux com suporte ativo e correções de segurança; SSH por chave, usuário administrativo com sudo, restrição de acesso remoto root e por senha após verificar acesso alternativo seguro; firewall com negação de entradas não autorizadas e restrição por origem quando viável. Containers com privilégio mínimo, volumes e capabilities restritos, imagens de procedência conhecida e limites compatíveis com a VPS. Segredos em armazenamento protegido no servidor e injeção no runtime; arquivos montados por Compose são possibilidade, não garantia de criptografia em repouso. Não impor alterações de SSH, usuários, firewall, distribuição, Docker ou segredos antes de conhecer as configurações existentes.

### Evoluções futuras

Docker rootless, filesystem somente leitura quando aplicável, isolamento adicional, gestão centralizada de segredos e VPN administrativa. Detalhar conforme necessidade, sem obrigatoriedade na primeira implantação.

## SEC-013 — Segurança operacional e requisitos de disponibilização pública

**Estado:** contratos de aplicação aprovados em 2026-12-05; controles operacionais parcialmente aprovados, pendentes de contextualização e validação do ambiente.

### Durante o desenvolvimento — contratos aprovados

Configuração reproduzível, segredos fora do Git, logs sem credenciais, dependências controladas e configuração separável por ambiente. Não misturar dados reais de usuários com testes sem controle. Projetar a persistência para recuperação e prever verificação de saúde e falhas sem expor detalhes sensíveis. Não antecipar infraestrutura completa de observabilidade, CI/CD ou backup nesta etapa.

### Antes de disponibilização pública — critérios de segurança e direção operacional

Não expor dados reais de usuários sem estratégia mínima de backup e restauração testada. Verificar portas realmente expostas, configuração de segurança, vulnerabilidades e riscos residuais, incluindo controles das SEC anteriores. Direção operacional: backups automatizados, cópias fora da VPS, teste de restauração, monitoramento básico e alertas de disco/falhas. Ferramentas, frequência, retenção, objetivos de recuperação e procedimentos concretos permanecem abertos. A aprovação conceitual não confirma que esses controles já existem nem homologa a VPS para produção.

### Evoluções futuras

Recuperação point-in-time, replicação, alta disponibilidade, observabilidade avançada, WAF e proteção adicional de disponibilidade conforme necessidade. Kubernetes permanece possibilidade de experimentação futura, não requisito nem decisão de implantação.

## Levantamento da infraestrutura existente — pendência explícita

O responsável informou que algumas configurações de acesso à VPS já foram realizadas e fornecerá contexto posteriormente. Não há inventário técnico ou evidência suficiente para identificar quais controles estão efetivamente configurados ou sua eficácia. Registrar como relato do responsável, não como verificação técnica. Antes de fechar as decisões operacionais SEC-011 a SEC-013, distinguir: (1) configuração existente confirmada; (2) configuração proposta ainda não aplicada; (3) lacuna/risco; (4) evolução futura. Revisar acesso administrativo, sistema operacional, firewall e portas efetivas, Docker/redes e serviços existentes, proxy/TLS, segredos, backups e monitoramento, sem coletar credenciais ou valores secretos.

Preservar o ambiente existente; nenhuma alteração operacional, auditoria ativa, acesso à VPS ou provisionamento está autorizado por esta decisão. A discussão arquitetural de segurança da aplicação pode ser encerrada sem bloquear o início do desenvolvimento pela pendência de inventário operacional. A validação de implantação e disponibilização pública permanece necessária. Ver [infraestrutura](../infrastructure/README.md).

## Lembrete de modelagem — revisão lógica atendida

Revisar separadamente os conceitos de conta global, vínculo administrativo de tenant, vínculo permanente de mundo, sessão de autenticação, identidade temporária, convite de inscrição versus convite temporário, participação em sessão RPG, associação persistente de personagem e delegação ativa. Definir cardinalidades, escopos, integridade referencial, unicidade, expiração, revogação, retenção e impactos na baseline 0.1. Não presumir uma tabela por conceito nem alterar agora o inventário candidato, dicionário ou relacionamentos físicos. A etapa de revisão de dados deve reconciliar estes acordos antes da implementação. Ver [baseline](database/README.md) e [decisões de dados](database/decisions.md).

A revisão de dados deve também preservar escopos coerentes de tenant/mundo e avaliar integridade composta, permitindo evolução posterior para RLS sem impor políticas SQL na primeira entrega. Não houve implementação, instalação de dependências, teste de segurança, medição de RLS ou benchmark de Argon2id.

Em 2026-12-05, DB-015 a DB-020 atenderam à revisão lógica deste lembrete na [baseline 0.2](database/README.md). Cardinalidades, escopos físicos, retenção, unicidade e integridade serão discutidos por domínio; RLS segue evolução posterior. Não interpretar a revisão lógica como homologação de schema.


## SEC-014 — Identidade e acesso inicial sem serviço de e-mail

**Data:** 2026-12-05. **Estado:** escopo aprovado pelo responsável; implementação e exposição pública não autorizadas por este registro.

Cadastro exige username e display_name conforme DB-021, e-mail único e senha entre 12 e 128 caracteres, permitindo espaços e símbolos, sem composição artificial obrigatória; não truncar senha. Confirmação de senha na interface, não persistida. Validação definitiva no Go. Consulta de disponibilidade de username com debounce no cliente, limites contra abuso no servidor e unicidade definitiva na criação. Login aceita username ou e-mail e senha; mensagens de credenciais inválidas genéricas. Sessões stateful, cookie HttpOnly/Secure, Argon2id, CSRF e prazos iniciais de 24 horas ou 30 dias com lembrar de mim preservados de SEC-002/007/008.

A decisão inicial de exigir verificação de e-mail antes do primeiro login foi substituída temporariamente pela ausência de infraestrutura de envio: cadastro bem-sucedido retorna ao login manual, mesmo com email_verified_at nulo. Não autenticar automaticamente nem marcar e-mails como verificados. Verificação, recuperação de senha, reenvio, account_tokens e serviço de e-mail ficam para entrega posterior. Configuração exclusivamente no servidor AUTH_REQUIRE_EMAIL_VERIFICATION=false na fase inicial; ativação só após fluxos reais disponíveis. Não simular envio nem permitir que cliente altere verificação. Antes de exposição pública, implementar verificação e recuperação, inclusive política para contas preexistentes e endereços não verificados. Prazos de tokens anteriores continuam referência futura.

Contratos de fronteira aprovados para 002: GET /api/v1/auth/csrf, GET /api/v1/auth/username/availability, POST /api/v1/auth/register, POST /api/v1/auth/login, POST /api/v1/auth/logout, GET /api/v1/auth/session. Detalhar payloads, status, códigos, expiração, limites e CSRF pré-autenticação na spec do backend; manter Synchronizer Token Pattern inclusive para login e cadastro, renovação na mudança de sessão, validação de origem e não modificar estado de negócio via GET. Não implementar GraphQL, WebSocket, convites ou autorização contextual de mundos nesta entrega. Não confundir guard cliente com autorização servidor.


## SEC-015 — Contrato técnico inicial de autenticação (2026-12-05)

Aprovado para especificação 002. Complementa SEC-002/007/008/014. Normalizar username ASCII para minúsculas e e-mail para minúsculas após trim externo como política do produto (não remover pontos ou +); preservar senha sem normalização/truncamento, contar pontos de código Unicode em senha e display_name; rejeitar nome vazio/controles inadequados. Validar no Go e garantir unicidade atômica. Status active/disabled; não revelar conta ausente, desabilitada ou senha incorreta no login. Verificação Argon2id equivalente para conta ausente, respeitando limites. PHC versionado, salt 16 bytes e hash 32 bytes; parâmetros candidatos m=65536 KiB, t=3, p=1, concorrência 4, sujeitos a medição e limites de parsing; permitir evolução/rehash. Tokens de sessão opacos 256 bits, crypto/rand, SHA-256 no banco; expiração absoluta 24h/30 dias, sem renovação automática ou last_access. Cookie __Host-aether_session HttpOnly Secure host-only Path=/ SameSite=Lax; convencional de sessão do navegador, persistente quando lembrar de mim, prazo servidor soberano. HTTPS local preferido; eventual exceção explicitamente limitada a desenvolvimento, nunca produção. Logout revoga sessão atual e limpa cookie; múltiplas sessões independentes.

CSRF: contexto anônimo em memória limitada, cookie próprio HttpOnly/Secure/host-only, token imprevisível entregue em GET /api/v1/auth/csrf e enviado em X-CSRF-Token, TTL candidato 15min, expiração/limpeza e capacidade limitada, comparação constante. Não é identidade convidada. Login bem-sucedido invalida contexto anônimo e cria nova sessão/token CSRF; cadastro não autentica. Para sessão autenticada, derivar token recuperável e estável por sessão via HMAC-SHA256 com segredo exclusivo servidor e separação de domínio, manter hash associado à sessão; renovar na mudança de sessão, não em cada GET. Chave persistente protegida entre reinícios; rotação coordenada e invalidação explícita quando necessária, não prometer continuidade com chave perdida. Validar origem nas mutações e contexto/token; GET de bootstrap não altera estado de negócio. Não guardar credenciais no cliente/JSON/logs. Cache-Control no-store nos retornos auth. Contextos anônimos perdidos no reinício; sessões persistidas não dependem deles. Sem Redis; topologia inicial de instância única.

Rate limiting local via x/time/rate, por IP e identificador normalizado, limites de capacidade/expiração, origem IP confiável, sem bloqueio permanente. Candidatos: login 20/min/IP e 5/min/identificador, cadastro 5/10min/IP, disponibilidade e CSRF 30/min/IP cada, concorrência Argon2id 4. Definir burst, filas limitadas, capacidade e tratamento de saturação no plano/implementação; 429 Retry-After quando aplicável. Limites não medidos. Configuração tipada de TTLs, Argon2id, origens e segredo CSRF; AUTH_REQUIRE_EMAIL_VERIFICATION=false, rejeitar true até suporte real. Não expor publicamente sem verificação/recuperação conforme SEC-014.

Contratos REST: seis caminhos de SEC-014. Cadastro POST recebe username/display_name/email/password, 201 id/username/display_name; login POST identifier/password/remember_me, 200 user (id, username, display_name, email, email_verified) e expires_at, cookie separado; GET session retorna mesmo DTO ou 401 UNAUTHENTICATED; GET username/availability?username=... retorna username/available; GET csrf retorna csrf_token; POST logout 204 sem corpo após revogação. Erros Problem Details conforme Foundation; códigos INVALID_REQUEST, INVALID_CREDENTIALS, UNAUTHENTICATED, CSRF_INVALID, ORIGIN_NOT_ALLOWED, USERNAME_UNAVAILABLE, REGISTRATION_CONFLICT, VALIDATION_ERROR, RATE_LIMIT_EXCEEDED, INTERNAL_ERROR, SERVICE_UNAVAILABLE. Disponibilidade de username deliberadamente pública, conflito de e-mail genérico (não garantia de ausência de enumeração no cadastro). Contratos OpenAPI na implementação, geração de código condicionada a compatibilidade. Testes unitários, HTTP e integração PostgreSQL real, concorrência, limites e segurança; parâmetros sujeitos a validação. Sem autorização de execução nesta decisão.


## SEC-016 — Autorização e uploads da 003 (2026-12-05)

Aprovado para especificação. Aplicar SEC-003–008 e SEC-015: conta/sessão ativa, owner contextual de tenant ativo, resolução de tenant no servidor e escopo em cada consulta/mutação; negar por padrão, responder sem revelar recurso alheio. CSRF e origem em todas as mutações, limites de corpo/frequência/concorrência. RLS permanece evolução. Testar IDOR, revogação, FK composta, concorrência e isolamento em banco real. Arquivamento preserva dados; exclusão exige confirmação do nome e autoridade vigente.

Complementa e atualiza SEC-010 somente no recorte 003: capa PNG/JPEG/WebP e documentos PDF/TXT/PNG/JPEG/WebP; todos privados. Validar formato real, tamanho, dimensões/custo de decodificação quando aplicável, conteúdo e nomes seguros; rejeitar SVG/HTML/executáveis e formatos não autorizados, não confiar em extensão ou Content-Type. PDF/TXT não interpretados pelo Go, sem scripts ou renderização própria; servir conteúdo de origem isolada do aplicativo, com tipo e disposição seguros, download como fallback, PDF em nova aba com noopener/noreferrer, não executar conteúdo no origin Aether. Não prometer que validação de formato elimina malware; avaliar risco antes de exposição pública. Buckets privados, segredo só no Go, URLs assinadas breves emitidas após autorização e estado ready; não persistir URLs, não logar tokens; revogação não recupera bytes entregues e URL pode valer até expiração. Limites técnicos por upload configuráveis, valores a definir e testar antes de habilitar; sem quota acumulada por mundo. Dez documentos padrão, reservas pending contadas atomicamente, capa separada. INF-005 rege recuperação de falhas. Sem autorização de deployment.


## SEC-017 — Segurança da biblioteca de assets (2026-12-06)

Aprovado para 004. Reusar SEC-010/015/016 e autorização contextual owner; consulta sem tenant pessoal retorna vazio, tenant existente sem autoridade não concede acesso. Endpoints de galeria autorizam somente purpose gallery do tenant resolvido; recursos alheios ou de outra finalidade não revelados. Aplicar CSRF/origem às mutações, validar UUID, pasta/categoria, formato PNG/JPEG/WebP real, tamanho, dimensões e custo de decodificação; rejeitar SVG/HTML/executáveis, conteúdo não permitido e URL externa. Limites de request, frequência, concorrência, capacidade e TTL configurados e testados antes de upload; sem quota comercial definida. URLs assinadas curtas para ready autorizados, inclusive arquivados para leitura administrativa; impedir novas referências a arquivados, preservar usos legítimos existentes. Não persistir/logar URLs ou credenciais. Testar isolamento, mudança de autorização, purpose, ciclos concorrentes, referências e falhas. Sem RLS, compartilhamento entre mestres ou exposição pública autorizada.


## SEC-018 — Cenários privados (2026-12-06)

Aplicar SEC-016/017 ao contexto tenant/mundo/cenário, owner ativo e mundo ativo para mutações, leitura administrativa de arquivados, 404 para recursos alheios, CSRF/origem e limites. Validar background gallery do tenant, ready e ativo para nova referência, autorizar URLs temporárias de referências existentes inclusive asset arquivado; não expor storage_key ou acesso a galeria de outro tenant. Proteger hierarquia, versão e referência sob concorrência, sem confiar em escopo do cliente. Somente REST na 005; GraphQL/gqlgen permanece aprovado conceitualmente para necessidade relacional concreta posterior, sem infraestrutura antecipada. Sem acesso de jogadores, publicação, WebSocket ou deployment.


## SEC-019 — Editor privado (2026-12-06)

Aplicar SEC-018/017/015: sessão/owner vigente, tenant/world/scene resolvidos no Go, arquivado leitura administrativa, CSRF/origem nas mutações. GET snapshot coerente e autorizado, assinar somente assets referenciados; PATCH lote tipado com limite de bytes, operações, entidades, campos, precisão, concorrência e tempo antes de habilitar. IDs cliente não autorizam acesso, proibir upsert alheio, validar FKs/purpose/ready/arquivo, bloquear sobrescrita por versão e replay incompatível. Revalidar autoridade antes do recibo, sem segredo/URL em logs ou registro idempotente. Visibilidade e locked são propriedades de edição, não segurança de jogador. Colagem apenas bytes de imagem permitidos pelo fluxo 004; não buscar URL remota fornecida pelo clipboard, não interpretar HTML/SVG, não enviar texto privado. Restringir conteúdo e escopo de clipboard interno, limpar em logout/troca de conta. Sem exposição pública/deployment.


## SEC-020 — Controles operacionais de upload e HTTP (2026-12-06)

INF-007/DB-027/SYNC-008 complementam SEC-016–019. Limites configuráveis e validados antes de habilitar, verificar dimensões/pixels antes de decodificar, orçamento agregado de memória/spool/concurrency, capacidade global transacional, sem quota comercial. Consulta/replay por identidade e escopo original, 404 alheio, CSRF/origem para mutações, GET no-store, sem chave de storage/segredo em recibos/logs. Proibir reenvio automático de resultado incerto e upload remoto por URL. Validar CORS/texturas de origem privada com URLs assinadas sem credenciais API. AUD-015: revisar buffer de resposta de 64 KiB registrado em 001 backend; política por operação com limite de corpo/resposta/timeout e memória agregada, preservando recovery, cancelamento, status final/log e ausência de dupla escrita. Snapshot candidato 8 MiB, PATCH candidato 4 MiB; não ampliar buffer global indiscriminadamente. Testar respostas acima de 64 KiB, limite/excesso/panic/timeout e upload lento/abortado em ambiente autorizado. Sem implantação.


## SEC-021 — Separação de proteção editorial e autorização (2026-12-06)

locked permanece booleano persistido de layer/object, proteção editorial local, não autorização nem precondição de mutação REST do owner. Selecionar, inspecionar e copiar permitido para conteúdo visível bloqueado; edição, transformação, exclusão, inserção/transferência em camada bloqueada impedidas na interação normal até desbloqueio explícito no rascunho. Desbloquear objeto exige camada desbloqueada; desbloquear camada permitido. Histórico aplica inversas de edições anteriormente autorizadas no contexto local, restaurando estado completo sem exigir novo desbloqueio manual; validar invariantes estruturais. Go aceita diferenças consolidadas independentemente de locked anterior, preservando autoridade, versão, escopo, integridade, arquivo e atomicidade. Remover LAYER_LOCKED/OBJECT_LOCKED do contrato 006, não confundir com locks transacionais ou permissões futuras de jogador.

Clipboard Dispatcher único para eventos reais de copy/paste no editor, respeitar foco textual/modal e gestos. Dados lógicos copiados ficam somente em memória por sessão/mundo, com nonce opaco aleatório por cópia; tentar escrever somente marcador em MIME personalizado no evento copy, sem IDs de entidades, URLs ou conteúdo privado. Não exigir permissão de leitura/escrita em background; sem fallback de texto comum contendo marcador. No paste, foco textual mantém comportamento nativo; imagem binária presente tem precedência sobre marcador, inclusive se inválida (rejeitar sem colar objeto antigo); aceitar somente PNG/JPEG/WebP validados e fluxo 004. Sem imagem, marcador exato da cópia atual e escopo vigente permite colar objetos; marcador ausente/desconhecido, texto, URL, HTML ou formato não suportado não insere nada. Não interpretar texto/HTML, não buscar URL remota. Se navegador não preservar marcador, ação explícita Colar objetos usa cópia interna atual; alternativa acessível de importar imagem por input. Não guardar cópia em storage, limpar ao trocar mundo/conta/logout; marcador não é credencial nem autorização. Revalidar assets/destino e permissões; IDs novos, posições relativas preservadas. Testar precedência, fallback, clipboard externo posterior, formato inválido, foco, escopo e navegadores suportados.

## Complemento 007 — Autorização de atores

[Discussão 34](../consolidacao-tecnica-007-atores.md#segurança-34): exclusivamente mestre autorizado, referências por tenant/mundo, assets do tenant, validação contextual e deny-by-default. Visibilidade não equivale a autorização; ACL granular e delegação fora do escopo. Não autoriza implementação.

## Complemento 009 — Apresentação local e autoridade do mestre (25/12/2026)

D02/D03/D12 na [consolidação técnica](../consolidacao-tecnica-009-modo-sessao.md): exclusivamente proprietário autenticado, escopo tenant/world/session e referências revalidadas; não há convidados, sessão pública ou delegação. Apresentação em janela local somente leitura, filtrada por projeção autorizada antes da renderização/distribuição: sem notas, fichas privadas, segredos, rascunhos, objetos ocultos ou assets indevidos. Canal local não é identidade/credencial; escopar, recuperar após F5, invalidar em logout/encerramento e jamais transferir link público/segredo. A conta mestre continua administrativa, não prometer proteção contra acesso ao seu dispositivo/conta. SEC-010: máscara de névoa não protege pixels do mapa integral já entregue; não tratar ocultação gráfica como autorização ou confidencialidade criptográfica. Preservar CSRF, grants, allowlist e política de apresentação; sem autorização de implementação.
