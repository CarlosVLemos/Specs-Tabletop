# Multi-tenancy e segurança dos dados

Referências: [constituição](../../constitution.md), [infraestrutura](../../infrastructure/README.md), [backend](../../backend/README.md), [relacionamentos](relationships.md).

## Direção

Um PostgreSQL compartilhado, tabelas compartilhadas com tenant_id. Schemas agrupam domínios; não criar schema por mestre. Usuário global separado de tenant e membership. Não existe is_master global. Uma conta pode administrar seu tenant e integrar outros mundos como jogador permanente ou participar de sessões com autoridade limitada. Vínculo de mundo não concede membership administrativo do tenant. Ver [SEC-001 e SEC-002](../security-decisions.md).

Participantes convidados não ganham acesso ao tenant. O mestre delega, substitui e revoga controle por ator e sessão. Controle exclusivo entre jogadores (no máximo um ator por jogador e um jogador por ator), sem limitar a autoridade do mestre. Movimentação por mouse/toque exige autorização do mestre; jogador delegado pode ajustar HP/energia e ativar habilidades do ator, sem bloqueio automático de habilidade por turno. Convidados sem conta entram por link informando apenas nome; não são reconhecidos automaticamente em partidas futuras. Acesso temporário com duração padrão de uma hora, prorrogável pelo mestre, e dez convidados por padrão. Deve existir identidade temporária autenticada e revogável. Limite absoluto, semântica de validade do link e reconexão ainda estão abertos.

## Integridade referencial

Chaves globais isoladas não garantem que o pai pertence ao mesmo tenant. A proposta é usar unicidade e FKs compostas por escopo, por exemplo chave candidata (tenant_id, id) no mundo, e referência (tenant_id, world_id) no cenário. Para relacionamentos intramundo, incluir world_id nas chaves candidatas quando necessário. Aplicar também à associação camada/cenário, destino de navegação, atores/recursos, participantes/sessões e controles.

Campos de escopo redundantes são intencionais somente quando protegidos por constraints; não confiar em valores declarados pelo cliente. Para referências opcionais, preservar coerência e tratar nulabilidade explicitamente. A matriz definitiva de FKs e constraints será elaborada em revisão física.

## Defesa em profundidade

SEC-003 a SEC-006 aprovam autorização contextual híbrida e políticas Go como barreira inicial. RLS é evolução planejada posterior, não requisito da primeira implementação nem substituto da autorização no backend. Delimitar o escopo validado por operação e transação quando aplicável desde o início; preservar privilégio mínimo e separar credenciais de runtime e administração/migrations. A role da aplicação não deve ser superusuária, possuir BYPASSRLS ou ser proprietária das tabelas a proteger. Na evolução RLS, usar contexto limitado à transação, não configuração persistente da conexão reutilizada; avaliar políticas por tenant/mundo, convidados, identidade global e operações administrativas. Ver [decisões de segurança](../security-decisions.md#sec-005--isolamento-multi-tenant-em-duas-etapas).

Validar a autoridade da sessão em cada comando, e filtrar respostas, snapshots, eventos WebSocket, chat e acesso aos arquivos. O jogador não deve receber objetos secretos, regras privadas ou dados ocultos apenas porque o frontend consegue escondê-los.

Névoa coletiva não elimina a necessidade de filtrar dados ocultos. HP e energia dos personagens do grupo são visíveis aos jogadores; recursos dos inimigos ficam ocultos por padrão, inclusive em snapshots, respostas e eventos. O grupo do HUD é derivado das atribuições de atores aos jogadores. Jogadores podem consultar atributos dos personagens do grupo, mas não as habilidades dos demais jogadores; o mestre pode consultar todas. A filtragem deve ocorrer no servidor, não apenas na interface. Identificação dos recursos das barras, política de revelação de inimigos e permissões de criação/remoção de marcações compartilhadas permanecem abertas. Histórico de chat e rolagens é persistente com acesso híbrido; convidados só acessam o contexto atual autorizado, e rolagens secretas do mestre não podem ser entregues aos jogadores. Não há mensagens privadas entre jogadores.

Assets privados: armazenar chaves de objetos; SEC-010 aprova URLs assinadas de curta duração inicialmente, emitidas somente mediante autorização. Avaliar expiração, cache e revogação; URLs já emitidas podem continuar válidas até expiração. Entrega intermediada e proteção avançada de pixels são evoluções. Hash de tokens de convite, limitação de uso e expiração são propostas. Nunca registrar credenciais ou tokens em logs/auditoria.

## Pendências

Matriz de autorização, detalhamento de identidade temporária e revogação, revisão dos vínculos de mundo e sessões de autenticação, política de RLS e contexto transacional do pool (evolução posterior), visibilidade por participante, retenção e testes de isolamento.

## Revisão lógica 0.2

DB-015/016/020 incorporam identidades temporárias, sessões de autenticação, vínculos permanentes de mundo, convites de inscrição e associações de atores. Separar autorização administrativa, leitura autorizada, participação e controle ativo; identidade de convidado não é conta global. Comunicação tem mundo obrigatório e sessão opcional. Definir integridade composta, revogação e caminhos de acesso por domínio antes das migrations; RLS permanece evolução.


## Complemento DB-024 — Tenant pessoal e biblioteca

A partir de 004, primeira mutação válida de mundo, pasta ou reserva de upload provisiona tenant pessoal e owner atomicamente; consulta sem tenant retorna biblioteca vazia, não cria dados. Resolver tenant no Go e autorizar owner ativo, nunca aceitar tenant_id de entrada. Biblioteca privada compartilhada entre mundos próprios, não entre mestres; vínculo de jogador não concede acesso. Filtrar purpose gallery e escopo em toda consulta/mutação de galeria; impedir uso de endpoints de galeria para capas/documentos 003. Preservar isolamento composto e deny-by-default.
