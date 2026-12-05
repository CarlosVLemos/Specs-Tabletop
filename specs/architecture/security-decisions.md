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

## Lembrete obrigatório para revisão da modelagem de dados

Revisar separadamente os conceitos de conta global, vínculo administrativo de tenant, vínculo permanente de mundo, sessão de autenticação, identidade temporária, convite de inscrição versus convite temporário, participação em sessão RPG, associação persistente de personagem e delegação ativa. Definir cardinalidades, escopos, integridade referencial, unicidade, expiração, revogação, retenção e impactos na baseline 0.1. Não presumir uma tabela por conceito nem alterar agora o inventário candidato, dicionário ou relacionamentos físicos. A etapa de revisão de dados deve reconciliar estes acordos antes da implementação. Ver [baseline](database/README.md) e [decisões de dados](database/decisions.md).

Não houve implementação, instalação de dependências, teste de segurança ou benchmark de Argon2id.
