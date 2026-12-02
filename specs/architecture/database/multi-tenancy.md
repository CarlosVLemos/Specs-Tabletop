# Multi-tenancy e segurança dos dados

Referências: [constituição](../../constitution.md), [infraestrutura](../../infrastructure/README.md), [backend](../../backend/README.md), [relacionamentos](relationships.md).

## Direção

Um PostgreSQL compartilhado, tabelas compartilhadas com tenant_id. Schemas agrupam domínios; não criar schema por mestre. Usuário global separado de tenant e membership. Não existe is_master global. Uma conta pode administrar seu tenant e participar de outra sessão com autoridade limitada.

Participantes convidados não ganham acesso ao tenant. O mestre delega e revoga controle por ator e sessão. A decisão de suportar pessoas sem conta permanece aberta; caso adotada, deve existir identidade temporária autenticada e revogável.

## Integridade referencial

Chaves globais isoladas não garantem que o pai pertence ao mesmo tenant. A proposta é usar unicidade e FKs compostas por escopo, por exemplo chave candidata (tenant_id, id) no mundo, e referência (tenant_id, world_id) no cenário. Para relacionamentos intramundo, incluir world_id nas chaves candidatas quando necessário. Aplicar também à associação camada/cenário, destino de navegação, atores/recursos, participantes/sessões e controles.

Campos de escopo redundantes são intencionais somente quando protegidos por constraints; não confiar em valores declarados pelo cliente. Para referências opcionais, preservar coerência e tratar nulabilidade explicitamente. A matriz definitiva de FKs e constraints será elaborada em revisão física.

## Defesa em profundidade

RLS é proposta de defesa adicional, não substituto da autorização no backend. Se adotado, a role da aplicação não deve possuir BYPASSRLS nem ser proprietária das tabelas protegidas; avaliar contexto transacional em conexões reutilizadas e políticas explícitas para convidados. Separar roles de aplicação, manutenção e migrations.

Validar a autoridade da sessão em cada comando, e filtrar respostas, snapshots, eventos WebSocket, chat e acesso aos arquivos. O jogador não deve receber objetos secretos, regras privadas ou dados ocultos apenas porque o frontend consegue escondê-los.

Assets privados: armazenar chaves de objetos; entregar acesso somente mediante autorização (URLs temporárias ou mecanismo equivalente). Avaliar expiração, cache e revogação. Hash de tokens de convite, limitação de uso e expiração são propostas. Nunca registrar credenciais ou tokens em logs/auditoria.

## Pendências

Matriz de autorização, identidade temporária, política de RLS, gerenciamento de contexto do pool, visibilidade por participante, retenção e testes de isolamento.
