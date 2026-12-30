# 010 · Apresentação remota por convite — consolidação funcional

Planejamento aprovado em 29/12/2026 com X10-01 a X10-10. Implementação e homologação pendentes. Esta publicação autoriza apenas documentação.

Evolução do [MVP 009](checkpoint-009-mvp-v1.md). A apresentação local continua independente. Ver [contrato e matriz X10](consolidacao-tecnica-010-apresentacao-remota.md).

## Resultado para a mesa

O mestre inicia a sessão no Estúdio, abre **Compartilhar mesa**, confere uma prévia da visão remota e gera um link. O amigo entra pelo navegador, informa o nome e aguarda autorização. Após a aprovação, acompanha o cenário, os movimentos confirmados, a névoa, as marcações públicas, os indicadores liberados e o turno visível. Pode ajustar zoom e posição da própria câmera. Ao pausar, todos veem uma cortina. Ao retomar, recebem o estado atual.

A primeira demonstração precisa funcionar em dois dispositivos com apenas um mapa e um token. O mestre move o token, corta a conexão do convidado, move outra vez e verifica a recuperação automática. Ao remover o convidado, confirma que nem a recarga nem uma nova requisição de imagem devolvem conteúdo.

## Por que esta entrega vem agora

A 009 resolveu a condução local. O endpoint de apresentação pertence ao mestre e seu contrato inclui referências de mídia e resultados recentes. Abrir essa rota ao público misturaria dois níveis de acesso. A 010 cria uma projeção própria e testa a distribuição do estado antes de aceitar comandos de outras pessoas. Compartilhar a tela continua disponível para quem depende da câmera do mestre ou de material sensível.

A constituição já prevê ingresso por nome, dez convidados por padrão e uma hora prorrogável. As escolhas seguintes foram aprovadas para a 010.

| Decisão | Consequência |
|---|---|
| Um link por janela compartilhada, com aprovação individual | O mestre precisa aprovar cada entrada, inclusive de quem recebeu um link encaminhado. |
| Uma hora a partir da abertura, prorrogável em blocos de uma hora | Quem entra no minuto 50 recebe os dez minutos restantes. Avisar o mestre quando faltarem dez minutos. |
| Acesso somente leitura e câmera independente | O mestre escolhe a cena. O convidado pode explorar a área publicada inteira. |
| Publicação explícita por cenário | A troca cobre a tela até o mestre conferir e liberar a nova cena. O retorno a uma cena também exige confirmação. |
| WebSocket para avisos, HTTP para a visão oficial | Simplifica a recuperação. Aumenta tráfego em cenas grandes, por isso há medição antes da liberação. |
| Resultados e histórico fora da visão remota | A 009 local permanece intacta. Rolagens públicas remotas exigirão uma política própria de audiência e tempo. |

**Limite de privacidade.** Uma imagem integral enviada ao navegador pode ser inspecionada sob a névoa. A prévia deve avisar isso e exigir confirmação antes de liberar o fundo. Se houver segredos desenhados no mapa, usar uma versão própria para jogadores. Ocultar um token, por outro lado, deve excluir seus dados e sua mídia da resposta. Remover acesso interrompe entregas futuras e não recupera bytes já recebidos.

## Sequência de entrega

| Marco | Dependências e trabalho | Demonstração para avançar |
|---|---|---|
| A · Base e contratos | B001 → F001. Registrar o que ainda falta da 009 e congelar exemplos de fronteira. | O mesmo exemplo é aceito em Go e TypeScript. Um campo privado falha nos dois lados. |
| B · Porta de entrada | B002–004 e F002–003 com fixtures após F001. | Um segundo navegador pede acesso, o mestre aprova e a tentativa de ocupar a 11ª vaga falha. |
| C · Mesa remota | B005–006 e F004–005. | Inspecionar a visão por cliente HTTP de teste e renderizar a mesma fixture. Verificar bloqueios de mídia. |
| D · Sincronização | B007–008 e F006–007. | Dois dispositivos completam a jornada. O convidado recupera o último movimento após perda do aviso final, sem F5. |
| E · Piloto | B009 e F008 em conjunto. | Partida completa, relatório de custos e regressões, ensaio de desligamento e decisão de liberação. |

C é uma inspeção controlada. D é a primeira demonstração remota completa. Liberar a amigos somente após D e validações de E em homologação. Não fixar prazo antes de medir o tamanho das projeções, o custo da névoa e a concorrência na VPS.

## Critérios para liberar

- Nenhum conteúdo privado nos payloads, objetos Pixi, tráfego de mídia, logs ou caches inspecionados. Incluir dois mundos do mesmo tenant e outro tenant.
- Com dez convidados, executar 30 minutos de carga e uma partida de pelo menos 60 minutos com prorrogação. Registrar separadamente cenário típico e cenário de estresse, IDs sintéticos, objetos, tamanho da névoa, rede, CPU, RAM, consultas, tráfego e versão usada.
- Metas de validação para o cenário típico de 100 tokens, 20 marcas, névoa de até 100 KiB, imagens já carregadas, RTT até 100 ms e um movimento por segundo. Em 100 movimentos, p95 de confirmação até renderização ≤ 1 s. Recuperação após a rede voltar ≤ 5 s em 20 tentativas. Aviso final perdido corrigido em até 20 s com rede disponível. Medir com relógio comum do teste. No estresse, incluir 5.000 objetos e mídia fria, registrar saturação e exigir fila limitada, isolamento e recuperação.
- Nenhuma nova leitura autorizada após revogação confirmada. Cortina em até 2 s na conexão saudável e em até 15 s sem sinal. Registrar qualquer falha como impedimento de liberação até correção ou revisão explícita da meta.
- Preservar início, pausa, retomada, encerramento, apresentação local, autosave, undo/redo, HUD e turnos da 009 com o recurso ligado e desligado. Conferir os registros pendentes das tasks B009 e F018 da **009** separadamente. Evidência de deploy informada pelo responsável e HTTP 200 na raiz não comprovam a jornada autenticada.
- Desligar primeiro no servidor, invalidar janelas e conexões, depois ocultar a interface. Confirmar que a sessão local segue utilizável e que religar exige novo convite. Manter migrations aditivas.

## Limites e evolução

Ficam fora controle de personagens, ficha privada, movimentação por jogador, ações de turno, dados, habilidades, chat, voz, contas permanentes, câmera forçada e composição de imagens no servidor. Recomenda-se avaliar delegação de um ator por jogador após o piloto. Nenhuma numeração futura é reservada.

## Regras de publicação e interrupção

### X10-01 · Prévia e publicação

A identidade da prévia usa conteúdo público estável, incluindo seleção de recursos, cena, fundo, HUD, turno e mídia. Excluir URLs temporárias, notas e demais dados secretos. Vincular preview_id ao proprietário e à janela. Distinguir revisão candidata da revisão entregue aos convidados. Na publicação, revalidar e confirmar atomicamente. Ausência do identificador gera 422. Divergência pública gera 409 PREVIEW_STALE, preserva o estado anterior e exige nova conferência. Replay já confirmado não republica. Mudança exclusivamente privada não invalida a prévia.

### X10-02 · Visibilidade por publicação

A prévia permite selecionar explicitamente recursos, começando com seleção vazia. A lista permitida é limitada ao HUD efetivo de cada ator. Congelar a seleção ao publicar. Valores confirmados podem mudar. Ampliar permissões exige nova confirmação e perda de visibilidade revoga acesso imediatamente. Permitir rótulo público, valor atual, máximo opcional autorizado e cor. Excluir expressões e atributos não selecionados. Marcas sem classificação pública segura ficam fora. B001 define a representação da seleção na prévia e na confirmação, sem expor IDs administrativos ao convidado.

Filtrar no Go pela geometria transformada e pela névoa efetiva após revelações antes de derivar HUD, turno, ordem e mídias. Omitir tokens parcialmente ocultos ou ambíguos. Uma imagem também utilizada por objeto visível mantém apenas a associação permitida. O fundo integral exige aviso e confirmação explícita.

### X10-03 · Contexto e interrupção

context_id opaco identifica participação e janela. Vincular ready, eventos, respostas de visão e ETag ao contexto. A revisão decimal monotônica inclui covered. Ao cobrir, revogar, sair ou trocar contexto, avançar a geração local, cancelar leituras e descartar texturas e callbacks anteriores. revoked encerra a participação. Após covered só uma visão nova autorizada pode revelar. Usar condicional apenas com corpo correspondente em memória. Se faltar corpo após 304, buscar novamente sem condicional. Descartar avisos antigos, nunca comparar revisões entre contextos.
