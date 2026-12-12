# Decisões de sincronização e consistência

**Data:** 2026-12-05. **Estado:** aprovado conceitualmente pelo responsável; não autoriza implementação, schema físico, migrations ou provisionamento. Complementa ADR-003 a ADR-006, FE-006, FE-007, FE-012 e SEC-001 a SEC-013.

## SYNC-001 — Persistência imediata de ações oficiais e salvamento manual de rascunhos

Persistir ações oficiais duráveis ao confirmar a operação: posições confirmadas, recursos correntes, chat, rolagens e demais alterações duráveis de partida. A confirmação oficial só ocorre após sucesso da transação necessária. Preservar edição estrutural de cenário como rascunho local até salvamento explícito pelo mestre, aviso de alterações não salvas e publicação/apresentação controlada. Separar rascunho de edição e estado oficial; salvar cenário não deve sobrescrever posições ou recursos alterados ao vivo. Rascunhos locais, prévias de arraste, câmera, zoom, seleção, partículas e animações não exigem gravação por frame. Presença e demais dados transitórios podem permanecer em memória. Não confundir marcações compartilhadas persistentes até remoção manual com cursor ou presença; persistência entre sessões ainda aberta.

Ações oficiais de partida não dependem do salvamento manual do cenário. Fronteiras precisas de edição versus operação ao vivo, conflitos de edição, publicação da cena, undo/redo após salvamento e representação persistente da névoa permanecem para detalhamento.

## SYNC-002 — Coordenação seletiva por mundo e consistência transacional

Manter mundo ativo como unidade primária de coordenação de operações conflitantes, independentemente de REST, GraphQL ou WebSocket. Usar mecanismos nativos do Go conforme ADR-005; não impor fila global, ator por entidade ou estado integral em memória. Operações independentes podem executar concorrentemente. PostgreSQL permanece fonte oficial durável; usar Read Committed como isolamento inicial usual, atualizações condicionais/incrementais, constraints, locks pontuais e controle de versão quando necessário. Níveis mais fortes somente quando invariantes exigirem, com tratamento de conflitos/retries apropriado.

Validar autorização vigente no momento da execução e preservar invariantes no banco, inclusive exclusividade de delegação, recursos, custos e rolagens. Operações compostas devem ser atômicas; evitar sobrescrita de alterações concorrentes. Respeitar regras Homebrew, inclusive saldo negativo quando permitido. Ciclo de vida do runtime, capacidade e espera das filas, fronteiras transacionais, granularidade de locks e simultaneidade de contextos de compartilhamento continuam em aberto. Uma sessão por mundo não foi homologada.

## SYNC-003 — Idempotência de operações críticas

Operações duráveis com risco de efeitos duplicados devem possuir identificador de comando (exemplo: commandId), associado à identidade emissora, escopo, intenção e resultado. Reenvio equivalente autorizado não repete efeitos já confirmados; reutilização de identificador para comando incompatível deve ser rejeitada. Registro idempotente e efeitos obrigatórios confirmados atomicamente, inclusive custo e resultado da rolagem. Revalidar autorização antes de devolver resultado previamente registrado; não revelar dados que deixaram de estar autorizados. Considerar perda de resposta após commit e retries concorrentes.

Aplicar prioritariamente a habilidades, rolagens, criação de entidades e alterações de recursos quando necessário. Formato de identificadores, escopo exato, retenção, deduplicação, contrato de resposta e schema físico permanecem para detalhamento. Não pressupor entrega exatamente uma vez por transporte.

## SYNC-004 — Publicação após commit; Outbox como evolução

Inicialmente, publicar fatos confirmados após commit via Pub/Sub interno ao processo, com recuperação de clientes por snapshot autorizado, ressincronização e verificações periódicas adequadas. Nenhum efeito de negócio obrigatório pode depender exclusivamente de evento volátil ou consumidor assíncrono sem garantias de entrega. Registrar efeitos duráveis necessários na transação correspondente. Falha entre commit e publicação pode perder notificação; não reverter conceitualmente um commit por falha de distribuição. Recuperar estado oficial sem repetir efeitos.

Transactional Outbox é evolução planejada para eventos cuja entrega durável e recuperação independente se mostrem necessárias, não exigência universal inicial. Se adotado, registro do evento e alteração durável na mesma transação; tratar duplicatas, retenção, retries e ordem conforme o consumidor. Outbox não garante exatamente uma vez. Auditoria seletiva, undo/redo e idempotência são responsabilidades distintas; não adotar Event Sourcing global ou broker externo por antecipação. Watermill/GoChannel é candidato de infraestrutura a validar durante implementação conforme TECH-007; não substitui coordenação de mundo ou garantias persistentes.

## SYNC-005 — Snapshot + Delta Updates e reconciliação

Entrada e reconexão devem fornecer snapshot autorizado do estado oficial, seguido por deltas/alterações confirmadas. Revalidar autenticação, escopo e permissões na reconexão. Recuperar automaticamente sem exigir reload integral da página; indicar estado desatualizado enquanto não reconciliado. Na transição snapshot/eventos, garantir que mudanças concorrentes não sejam perdidas; aplicar atualização coerente, detectar lacunas, duplicatas e mensagens fora de ordem, ressincronizar quando necessário. Uma perda de evento final também deve poder ser detectada/recuperada por verificação ou ressincronização periódica.

Distinguir revisão de estado e sequência de entrega da visão autorizada. Não exigir eventos secretos para completar sequência visível, nem expor existência ou conteúdo privado indevidamente por metadados. Tratar alterações de visibilidade/revogação removendo dados que já não devem permanecer na representação ativa. Não presumir que bytes entregues possam ser recuperados. Snapshot e deltas compartilham políticas de autorização; nunca publicar rascunhos privados como estado oficial.

Inicialmente recuperar por snapshot, sem replay persistente completo de eventos. Handshake, inscrição, buffering, cursores, revisões, granularidade de projeções, frequência de ressincronização, heartbeat, backpressure, limites e contratos de mensagens serão definidos durante implementação.

## SYNC-006 — Atualizações conforme natureza da operação

Manter estado confirmado, rascunho, prévia local e operações pendentes distinguíveis; evitar caches mutáveis concorrentes. Movimento tem prévia local imediata e confirmação/reconciliação pelo Go; rejeição retorna à posição oficial. Habilidades e rolagens aguardam resultado oficial; alteração de HP pode apresentar estado pendente sem tratá-lo como confirmado; exclusão aguarda confirmação. Zoom, câmera, seleção e animações locais não dependem de resposta remota. Edição estrutural preserva rascunho e salvamento manual. Utilizar atualização otimista ou pessimista conforme risco, com tratamento de falhas, conflitos, duplicatas e resultados tardios.

Zustand, TanStack Query, núcleo e renderizador mantêm responsabilidades de FE-006 a FE-012; atualizar projeções autorizadas e reconciliar estado sem acoplar domínio à biblioteca de transporte. Não impor CRDT, edição colaborativa irrestrita ou replay completo inicialmente.

## Evoluções e validações

Outbox seletiva, replay quando necessário, coordenação entre réplicas, broker distribuído e mecanismos avançados de colaboração permanecem evoluções condicionadas a necessidades concretas. Validar concorrência, atomicidade, idempotência, queda após commit, reconexão, snapshot/deltas concorrentes, ordenação, filtragem, revogação e falhas de consumidores junto da implementação. Nenhum teste, benchmark ou garantia quantitativa foi produzido nesta discussão.


## SYNC-007 — Salvamento incremental do estúdio (2026-12-06)

Aprovado para 006. REST GET editor snapshot e PATCH editor lote de alterações tipadas, não PUT documento integral. Rascunho, prévia, histórico undo/redo local e diferenças a persistir são responsabilidades distintas. Consolidar diferenças entre base confirmada e rascunho (edições repetidas de campo colapsam, criar+excluir antes do save desaparece), preservar dependências e semântica de bloqueio/desbloqueio, sem enviar histórico nem cada gesto. Comandos internos independentes do transporte. Save explícito, uma versão compartilhada com 005, transação integral, conflito preserva rascunho; sem auto-merge. Enquanto save incerto, congelar mutações estruturais daquela sessão local e preservar lote/ID exatos em memória para retry deliberado; navegação/descarte com aviso. Não persistir credenciais ou rascunho privado em storage do navegador.

Idempotência por command_id UUID + identidade/tenant/world/scene + fingerprint canônico do lote e expected_version; revalidar autoridade antes de consultar/devolver recibo, verificar replay equivalente antes de conflito de versão; ID reutilizado com intenção diferente rejeitado. Registrar recibo mínimo (command_id, versão confirmada, timestamp) e efeitos na mesma transação; sem URL assinada no recibo. Retenção enquanto cenário existir nesta entrega (refinamento conservador, monitorar crescimento; política geral posterior). Não reexecutar lote confirmado; após resposta repetida ou perda de resposta, reconciliar snapshot autorizado sem regredir versão ou descartar mudanças externas. Não garantir exatamente uma vez no transporte. Sem Pub/Sub, WebSocket, GraphQL, replay de eventos ou apresentação a jogadores nesta entrega.


## SYNC-008 — Recuperação de upload individual (2026-12-06)

Idempotency-Key UUID obrigatório nas três superfícies POST/PUT multipart de 003/004; cliente gera por intenção e conserva enquanto pendente/incerta. Reserva durável no asset, unicidade tenant/emissor/chave, fingerprint sobre operação, purpose, escopo original, metadados normalizados (inclusive destino) e SHA-256 dos bytes, sem confiar em hash cliente. Mesmo ID/intenção não cria novo asset/Put; incompatível 409 UPLOAD_ID_CONFLICT após autorização. Validar bytes/spool limitado antes de reservar; concorrência devolve estado existente, não repetir envio. POST/PUT inicial mantém sucesso original 201/200 quando ready; replay ready devolve mesmo identificador e representação atual autorizada (não URL antiga); se vínculo de capa/documento não for mais atual, devolver 409 UPLOAD_RESULT_UNAVAILABLE e orientar consulta. Replay pending 409 UPLOAD_PENDING, failed/deleting/removed 409 UPLOAD_RESULT_UNAVAILABLE. GET consulta por chave sob escopo original, 200 {upload_id,status,asset_id?,result_id?}, status pending/ready/failed/deleting/removed, result_id documento ou mundo da operação quando vínculo atual autorizado; gallery ready inclui asset DTO autorizado, capa/documento reusar GET contextual para representação atual. ready somente quando resultado ainda válido e disponível; resultado removido/desvinculado não promete acesso anterior. 404 uniforme para alheio/inexistente/expirado; sem segredo, URL persistida ou detalhes de falha interna. Endpoints INF-007. Revalidar sessão/owner/purpose e mundo antes de replay/consulta, sem GET provisionar tenant. Retenção candidata: registro enquanto arquivo existir, recibo mínimo 7 dias após confirmação de limpeza; não garantir idempotência após expiração, não reusar ID antigo nem repetir automaticamente em 404/resultado incerto. Após expiração/refresh sem ID em memória, nova tentativa somente intenção explícita após revisar estado disponível, sem prometer identificar tentativa perdida. Sem nova tabela, sem exactly-once externo. Testar concorrência, crash, perda de resposta, arquivo/deleção e revogação.


## SYNC-009 — Consolidação sem sequência de bloqueios (2026-12-06)

Refina SYNC-007; Change Tracker deriva diff tipado determinístico base→rascunho; colapsar repetidos e criar+excluir, incluir locked somente se valor final divergir, sem emitir desbloqueio/rebloqueio intermediário. Ordem continua necessária para referências: criar layers antes de objetos, mover/remover objetos antes de layer.delete, IDs novos estritos, sem operação após delete, pelo menos uma layer final, sem cascata. Testar apply(base,batch)=draft normalizado, inclusive objeto inicialmente/finalmente bloqueado com posição alterada e camada bloqueada com conteúdo alterado. History separado; nenhum documento completo, histórico ou bytes no PATCH. Reaplicação após conflito respeita proteção editorial atual e exige decisão explícita, não auto-merge. Save mantém versão, command_id, receipt, congelamento em incerteza e reconciliação.

Tarefas frontend 006: 014 mantém 007,010,012,013 e upload 004 habilitado; 015 depende 002,009–012; 016 depende 003,004,012,015. 014 e 015–016 são ramos independentes; 017/018 convergem. Núcleo/save reconhecem estado provisório de objeto sem asset confirmado e impedem salvar enquanto existir pendência no rascunho, testável com fixtures sem bucket. Não desabilitar esse guard; integração real clipboard/storage obrigatória para aceite final. Validar contrato do Go independentemente do upload quando possível.

## Complemento 007 — Estado de atores e editor

[Consolidação técnica](../consolidacao-tecnica-007-atores.md) detalha SYNC-001/002/003 no recorte 007: estado de atores persistidos confirmado imediatamente, versão independente da cena, instâncias provisórias restritas à aba e materializadas com tokens no save atômico idempotente. Undo/redo editorial separado. REST exclusivo; sem GraphQL/WS nesta entrega. Contratos definitivos e validação pendentes.
