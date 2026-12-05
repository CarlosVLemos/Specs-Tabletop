# Segurança e identidade — decisões iniciais

**Data:** 2026-12-05. **Estado:** decisões conceituais aprovadas; implementação não autorizada.

## SEC-001 — Identidade global e participação contextual

Uma conta Aether possui username, e-mail e senha, independentemente de ser mestre ou jogador. A mesma identidade pode administrar seus próprios mundos e integrar outros como jogador. Não criar tipos globais de conta mestre/player. O vínculo permanente com um mundo não concede acesso administrativo ao tenant que o contém.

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

## Lembrete obrigatório para revisão da modelagem de dados

Revisar separadamente os conceitos de conta global, vínculo administrativo de tenant, vínculo permanente de mundo, sessão de autenticação, identidade temporária, convite de inscrição versus convite temporário, participação em sessão RPG, associação persistente de personagem e delegação ativa. Definir cardinalidades, escopos, integridade referencial, unicidade, expiração, revogação, retenção e impactos na baseline 0.1. Não presumir uma tabela por conceito nem alterar agora o inventário candidato, dicionário ou relacionamentos físicos. A etapa de revisão de dados deve reconciliar estes acordos antes da implementação. Ver [baseline](database/README.md) e [decisões de dados](database/decisions.md).

A revisão de dados deve também preservar escopos coerentes de tenant/mundo e avaliar integridade composta, permitindo evolução posterior para RLS sem impor políticas SQL na primeira entrega. Não houve implementação, instalação de dependências, teste de segurança, medição de RLS ou benchmark de Argon2id.
