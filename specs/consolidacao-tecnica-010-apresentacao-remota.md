# 010 · Consolidação técnica da apresentação remota

Planejamento aprovado em 29/12/2026 com X10-01 a X10-10. Implementação e homologação pendentes. Esta publicação autoriza apenas documentação.

[Escopo funcional](consolidacao-funcional-010-apresentacao-remota.md) · [Segurança](architecture/security-decisions.md) · [Sincronização](architecture/sync-decisions.md) · [Baseline de dados](architecture/database/README.md)

O Go mantém autoridade no monólito modular com PostgreSQL. React e PixiJS consomem uma projeção própria. A 010 introduz sincronização remota somente leitura. Os contratos textuais orientam a futura formalização em B001 e F001.

## Base de integração

A auditoria considerou main do backend em 7a7e1d12ae6311bf8883983d3a1bae4ff80ac2c9 e do frontend em 4004861e3a4c33497bb268c888e263be3fb1395d. As bases dev anteriores à publicação documental são 1a27a1dac50256cdfdd36f2459fdd24c09f96bf1 e c9e3dccf1b50c753a339136d646182f382bd40b3, respectivamente. Cada dev estava dois commits atrás da main. Antes de integrar, conferir identidade, cadastro, clientes HTTP e proxy nas revisões efetivamente usadas. Esta publicação não sincroniza código nem encerra pendências de 008/009.

## Contrato compartilhado · revisão 2

Caminhos relativos a `/api/v1`. B001 formaliza OpenAPI e exemplos de eventos antes da integração. Manter intacto o GET de apresentação da 009. A rota SPA `/assistir#convite=…` extrai o segredo em memória e limpa o fragmento com replaceState antes de telemetria. O link só reaparece mediante rotação. Não persistir segredos em storage, cache de queries, URLs de API, eventos ou logs.

| Operação | Entrada e retorno mínimo |
|---|---|
| GET /worlds/{worldId}/sessions/{sessionId}/sharing | Mestre proprietário. Estado, server_time, versão de controle, expiração, cena liberada e lista com id, nome, situação e última presença. |
| POST no mesmo caminho | Ações open, rotate, extend, publish, hide, approve, reject, remove, close. command_id UUID, expected_version decimal textual, request_id para decisões individuais, preview_id obrigatório, seleção confirmada, scene_id e scene_version conferidos na publicação. Retorna estado atualizado e convite uma única vez em open/rotate. |
| GET …/sharing/preview | Mesmo filtro da futura visão, com revisão candidata própria, com mídia autorizada para prévia do mestre. Mudança de conteúdo entre prévia e publicação exige nova conferência por preview_id opaco vinculado à revisão completa. |
| POST /guest/requests | Corpo com convite, nome de 1–40 caracteres após trim e command_id. 202 pending, cookie temporário e CSRF. Validar origem e JSON antes de criar a identidade. |
| GET /guest/me | Estado, nome próprio, prazo e CSRF estável por contexto válido. Enquanto pendente consultar a cada 3 s, com recuo em falha. Nunca servir lista de convidados. |
| POST /guest/leave | CSRF e command_id. Liberar vaga e expirar cookie. |
| GET /guest/view | 200 com visão publicada ou cortina sem dados. ETag privado e condicional 304 só após revalidar acesso. |
| GET /guest/media/{id} | Somente bytes de mídia presente na projeção atual e permitida ao convidado. Revalidar inclusive Range e condicionais. Sem redirecionamento externo ou cache compartilhado. |
| GET /guest/live | Upgrade WSS de mesma origem, cookie válido e prova CSRF no primeiro frame em até 5 s. Sem inscrição ou dados antes da prova. Nenhum comando de jogo. |

Para mutações autenticadas exigir token sincronizador e checagem de Origin. Cookies independentes de conta e convidado, HttpOnly, Secure em produção, host-only, Path=/ e SameSite=Lax. Um contexto de convidado por perfil de navegador. Se já ativo, retornar 409 e pedir saída explícita. O acesso do mestre nunca é usado como fallback. Tokens opacos aleatórios de 256 bits com hash SHA-256 no banco. Replays equivalentes não repetem efeitos nem devolvem segredos. Se perder o segredo de abertura, consultar estado e rotacionar. Na perda do cookie de ingresso, repetir com nova intenção após expirar o pedido órfão. Revalidar antes do recibo. Retornar 401 sem credencial, 403 por origem/CSRF inválido, 404 para escopo desconhecido ou convite indisponível, 409 versão, lotação ou estado incompatível, 422 formato, 429 com Retry-After. Limites iniciais de pedidos por IP e convite, teto de 20 pendentes por janela e expiração em 2 minutos. Calibrar com dez pessoas na mesma rede.

### Ciclo e concorrência

- Abrir somente em sessão active. Começar coberto. Aprovar em transação com trava da janela, descontando saídas e revogações. Contar aprovações vigentes, inclusive desconectados. Abas compartilham vaga. Distinguir homônimos por identificador curto no painel. Rejeição ou remoção exige novo pedido e nova aprovação para voltar. Rotação invalida o link e pendências antigas, preservando aprovados.
- O relógio do servidor determina o prazo da janela. Prorrogar antes de expirar soma 60 minutos ao prazo vigente de todos, inclusive do convite. Cookie de sessão do navegador com validade efetiva consultada no servidor. Pausa não congela o relógio. Suspender ingresso e visão durante pausa. Retomada exige republicação. Encerrar, fechar ou expirar revoga tudo. Fechar compartilhamento preserva a partida. Nunca reabrir acesso antigo.
- Presença do mestre por heartbeat autenticado POST …/sharing/heartbeat a cada 10 s, sem mudar versão de negócio. Após 30 s sem nenhum mestre válido, bloquear ingresso, mídia e visão, exigir nova publicação na volta. Logout do controlador invalida sua presença imediatamente. Reinício sem presença confirmada começa coberto. Validar também em cada leitura, independentemente do temporizador.
- Uma publicação autoriza a cena corrente e atualizações públicas posteriores. Troca de cenário, troca do fundo ou perda de autorização invalida publicação. Posição confirmada, nevoeiro, marcas e HUD autorizados atualizam sem reconfirmar. Dados ambíguos ficam ocultos. Nenhum efeito antes do commit.

### Visão e entrega

Exemplo de cortina `{"state":"covered","context_id":"exemplo","revision":"18"}`. Visão live contém context_id, revision, scene (dimensões, grade, ajuste e referência de fundo), objetos públicos (id opaco, geometria, ordem e mídia), fog, marks, hud e current_turn opcional. Coleções sempre presentes na visão live. Usar unidades e limites da 009, versões decimais textuais sem conversão para Number. Excluir objetos ocultos e tokens encobertos, inclusive parciais em caso de dúvida, e remover suas dependências de mídia, HUD e turno. Se o ator atual for privado, omitir indicação, sem índice ou contagem reveladora. Excluir notas, ficha, biblioteca, nomes internos, histórico, resultados, vínculos, IDs administrativos e URLs do proprietário. Usar apenas campos aprovados explicitamente. Renderizar texto como texto. Respostas privadas no-store, sem persistência IndexedDB. A cortina limpa canvas e recursos, inclusive carregamentos tardios.

Assinar primeiro, receber ready, depois buscar visão. Eventos mínimos `{"type":"changed","context_id":"exemplo","revision":"19"}`, covered, revoked e heartbeat. Ping a cada 5 s, ocultar após 15 s sem sinal. A revisão representa a projeção pública inteira, inclusive HUD, turno e visibilidade. Nunca derivar apenas de session_version ou divulgar atividade secreta. Manter geração por janela, incrementar sob trava nas mudanças públicas relevantes, comparar projeção autorizada quando a classificação for incerta. Produzir visão e revisão em leitura consistente. Publicar avisos após commit, coalescer revisões e limitar fila por conexão. Para interrupção de acesso, descartar a fila e fechar ou cobrir sem esperar atualização comum.

Guardar maior revisão avisada durante fetch. Descartar respostas de geração anterior e repetir se a resposta ficou atrás. Revalidar a cada 15 s com jitter de até 1 s e ao recuperar foco/rede. Reconectar com recuo de 0,5 a 4 s incluindo jitter, tentativa imediata ao voltar a rede. Revalidar no retorno de bfcache antes de renderizar. Desconexão não concede vaga adicional. Uma instância Go no piloto, PostgreSQL durável, sem broker. Se o custo de snapshots ultrapassar a meta, medir por seção e avaliar deltas antes de ampliar o piloto.

## Decisões vinculantes da auditoria · 29/12/2026

### X10-01 · Prévia e publicação

A identidade da prévia usa conteúdo público estável, incluindo seleção de recursos, cena, fundo, HUD, turno e mídia. Excluir URLs temporárias, notas e demais dados secretos. Vincular preview_id ao proprietário e à janela. Distinguir revisão candidata da revisão entregue aos convidados. Na publicação, revalidar e confirmar atomicamente. Ausência do identificador gera 422. Divergência pública gera 409 PREVIEW_STALE, preserva o estado anterior e exige nova conferência. Replay já confirmado não republica. Mudança exclusivamente privada não invalida a prévia.

### X10-02 · Visibilidade por publicação

A prévia permite selecionar explicitamente recursos, começando com seleção vazia. A lista permitida é limitada ao HUD efetivo de cada ator. Congelar a seleção ao publicar. Valores confirmados podem mudar. Ampliar permissões exige nova confirmação e perda de visibilidade revoga acesso imediatamente. Permitir rótulo público, valor atual, máximo opcional autorizado e cor. Excluir expressões e atributos não selecionados. Marcas sem classificação pública segura ficam fora. B001 define a representação da seleção na prévia e na confirmação, sem expor IDs administrativos ao convidado.

Filtrar no Go pela geometria transformada e pela névoa efetiva após revelações antes de derivar HUD, turno, ordem e mídias. Omitir tokens parcialmente ocultos ou ambíguos. Uma imagem também utilizada por objeto visível mantém apenas a associação permitida. O fundo integral exige aviso e confirmação explícita.

### X10-03 · Contexto e interrupção

context_id opaco identifica participação e janela. Vincular ready, eventos, respostas de visão e ETag ao contexto. A revisão decimal monotônica inclui covered. Ao cobrir, revogar, sair ou trocar contexto, avançar a geração local, cancelar leituras e descartar texturas e callbacks anteriores. revoked encerra a participação. Após covered só uma visão nova autorizada pode revelar. Usar condicional apenas com corpo correspondente em memória. Se faltar corpo após 304, buscar novamente sem condicional. Descartar avisos antigos, nunca comparar revisões entre contextos.

### X10-04 · Marcos executáveis

B001/F001 definem descritores e fixtures. B004/F003 habilitam a fronteira HTTP exata de desenvolvimento para ingresso e painel, incluindo presença. F002 e F003 começam com fixtures e dependem de B004 para o aceite integrado. B006/F005 completam prévia, visão e mídia em desenvolvimento. Em C, usar cliente de teste HTTP e a mesma fixture controlada na renderização. B007/F006 integram ready antes do GET no cliente final. B008/F007 concluem WSS e paridade dos proxies. Só D demonstra a jornada completa entre dispositivos.

### X10-05 · Concorrência administrativa

expected_version refere-se à versão de controle, separada da revisão pública e do estado individual do pedido. GET fechado retorna versão válida para open. Incluir server_time e expiração. Consultas e presença não invalidam comandos. Validar estado do pedido e lotação sob trava. Revalidar autoridade e reconhecer replay equivalente antes de acusar conflito de versão. Rejeitar command_id reutilizado com intenção diferente.

### X10-06 · Identidade temporária

B001/F001 fixam nomes de cookies e cabeçalhos, origem, validade e erros. CSRF estável enquanto o contexto convidado for válido, inclusive entre abas. Isolar cliente, renovação, tratamento de 401 e saída dos interceptadores de conta. Sair como convidado não encerra a conta. Impedir que uma aba antiga exiba a nova mesa sem reconfirmar o contexto.

### X10-07 · Fronteira HTTP e WSS

Adotar UUID opaco por publicação em /guest/media/{id}, compatível com o parâmetro id do compilador existente. O identificador não concede autoridade. Métodos e caminhos exatos, sem fallback HTML nas APIs. Upgrade exclusivo de /guest/live. Verificar no-store na resposta final, incluindo proxy externo, Vite e Nginx conforme o ambiente.

### X10-08 · Limites e origem de rede

Aplicar limite por IP na borda confiável após confirmar a topologia real e por convite no Go. Não confiar em cabeçalhos de encaminhamento fornecidos pelo cliente. Calibrar taxa e concorrência com rede compartilhada antes do piloto.

### X10-09 · Relógios de presença

Contar 30 s desde a última presença válida do mestre. Cobrir ao vencer mesmo sem nova leitura. Na conexão saudável, contar 2 s desde a transição do servidor. No convidado sem sinal, contar 15 s desde o último sinal válido. Heartbeat do socket não comprova presença do mestre. Após ausência, exigir republicação.

### X10-10 · Convergência sob carga

Manter uma leitura comum em voo por contexto. Agregar avisos pela maior revisão sem cancelar repetidamente uma leitura válida. Ao concluir, atualizar novamente se necessário. Cobertura e revogação têm prioridade imediata. Limitar o recuo total incluindo jitter e medir o retorno silencioso da rede, consumo por cliente e filas.

## Matriz de paridade e aceite integrado

Cada tarefa responde pela sua camada. B009 e F008 conferem a matriz integral na homologação.

| Decisão | Tarefas | Verificação |
|---|---|---|
| X10-01 | B001 B005 F001 F004 | Publicar prévia após alterar apenas HUD retorna 409 PREVIEW_STALE. Alterar só nota privada mantém a prévia e não gera aviso. |
| X10-02 | B005 B006 F004 F005 | Selecionar um de dois recursos, ocultar parcialmente o token atual e revalidar JSON, HUD, turno, marca sem classificação e mídia exclusiva ou compartilhada. |
| X10-03 | B003 B005 B007 F004 F005 F006 | Entregar live 18 após covered 19, trocar contexto com o mesmo número e revogar durante download. Nenhum quadro antigo ou 304 indevido. |
| X10-04 | B001 B004 B006 B007 B008 F001 F002 F003 F005 F006 F007 | Demonstrar somente capacidades disponíveis no marco. Validar ingresso HTTP em B, projeção e fixture em C e jornada WSS em D. |
| X10-05 | B001 B003 B004 F001 F002 | Abrir com a versão de controle inicial, consultar presença em paralelo e repetir extend após perda da resposta. Somar uma única hora. |
| X10-06 | B001 B004 B007 F001 F003 F006 | Combinar conta ativa e duas abas convidadas. Consultar /guest/me sem invalidar a outra aba. Sair, entrar em nova mesa e verificar isolamento. |
| X10-07 | B001 B006 B008 F001 F005 F007 | Validar UUID opaco, método e rota exatos, 101 exclusivo de live e no-store no cliente final, inclusive após proxies. |
| X10-08 | B003 B004 B008 F002 F003 | Simular dez pessoas no mesmo NAT, teto de 20 pendências e 429 com Retry-After. Não confiar em cabeçalhos externos. |
| X10-09 | B003 B007 F002 F006 | Medir separadamente perda de presença do mestre, logout, aba em segundo plano, perda de sinal do convidado e republicação. |
| X10-10 | B007 B009 F006 F008 | Com rede lenta e mudanças contínuas, medir fila, bytes e convergência final. Recuperar sem evento online e interromper imediatamente ao cobrir. |

## Validação e retorno

- Nenhum conteúdo privado nos payloads, objetos Pixi, tráfego de mídia, logs ou caches inspecionados. Incluir dois mundos do mesmo tenant e outro tenant.
- Com dez convidados, executar 30 minutos de carga e uma partida de pelo menos 60 minutos com prorrogação. Registrar separadamente cenário típico e cenário de estresse, IDs sintéticos, objetos, tamanho da névoa, rede, CPU, RAM, consultas, tráfego e versão usada.
- Metas propostas para o cenário típico de 100 tokens, 20 marcas, névoa de até 100 KiB, imagens já carregadas, RTT até 100 ms e um movimento por segundo. Em 100 movimentos, p95 de confirmação até renderização ≤ 1 s. Recuperação após a rede voltar ≤ 5 s em 20 tentativas. Aviso final perdido corrigido em até 20 s com rede disponível. Medir com relógio comum do teste. No estresse, incluir 5.000 objetos e mídia fria, registrar saturação e exigir fila limitada, isolamento e recuperação.
- Nenhuma nova leitura autorizada após revogação confirmada. Cortina em até 2 s na conexão saudável e em até 15 s sem sinal. Registrar qualquer falha como impedimento de liberação até correção ou revisão explícita da meta.
- Preservar início, pausa, retomada, encerramento, apresentação local, autosave, undo/redo, HUD e turnos da 009 com o recurso ligado e desligado. Conferir os registros pendentes das tasks B009 e F018 da **009** separadamente. Evidência de deploy informada pelo responsável e HTTP 200 na raiz não comprovam a jornada autenticada.
- Desligar primeiro no servidor, invalidar janelas e conexões, depois ocultar a interface. Confirmar que a sessão local segue utilizável e que religar exige novo convite. Manter migrations aditivas.
