# Consolidação técnica — 007 Gerenciamento de atores

**12/12/2026 — discussões 16–37 aprovadas pelo responsável.** Complementa a [consolidação funcional](consolidacao-funcional-007-atores.md). Planejamento aprovado, não spec executável, DDL, implementação ou homologação. Preservar decisões anteriores fora dos pontos explicitamente evoluídos.

## Dados (16–26)

Baseline candidata: 50 tabelas em dez schemas (41 anteriores + nove); actor passa de 7 para 16 candidatas, 15 previstas na 007 (assignments permanece futura). Total físico previsto após 007: 28, incluindo recibos existentes; 13 previstos após 006.

Novas tabelas: actor.attribute_definitions, actor.default_attributes, actor.attributes, actor.categories, actor.folders, actor.tags, actor.definition_tags, actor.instance_tags, actor.marker_definitions. Atributos relacionais, separados dos recursos; JSONB apenas complementar. Catálogos de atributos/recursos com escopo world/definition/instance e proprietário exclusivo coerente; mundo compartilhado, definição exclusiva copiada para catálogo independente da instância; promoção cria nova entrada compartilhada sem reatribuição silenciosa. Metadados compartilhados (nome, descrição, cor) refletem alterações; valores, limites e políticas operacionais copiados e independentes. Tipo e exclusão de características referenciadas restritos. Atributos numéricos/textuais em colunas distintas, recursos numéricos. NUMERIC(15,4) candidato, sem arredondamento silencioso. Limites opcionais rígidos por padrão; edição absoluta fora do limite rejeitada, delta limitado com feedback, flexível admite extrapolação com aviso; alteração de limite incompatível exige resolução explícita. Sem consequências automáticas.

Categorias editáveis substituem actor_type; iniciais Personagem, NPC, Monstro; exclusão exige reclassificação. Pastas hierárquicas sem ciclos, raiz opcional, exclusão move conteúdo para pai/raiz explicitamente. Tags relacionais por definição/instância; remoção limpa associações; favorito compartilhado do mestre por entidade. Arquivamento preserva organização. Catálogo de condições por mundo, nome/descrição/cor/ícone nativo ou asset opcional; actor.markers referencia instância e definição de condição, unicidade por par, contador inteiro e notas opcionais; reaplicação não incrementa automaticamente; arquivamento impede novas aplicações, preserva existentes; restauração e exclusão sem referências.

scene.objects distingue image e actor_token, token exige actor_instance_id, asset opcional como override, imagem herdada da instância ou fallback genérico; não criar actor.tokens. Transformações independentes, estado RPG exclusivamente em Actor. Preferências globais de cena e overrides de token em JSONB validado, ausência herda; referências de recursos validadas. Retrato e imagem de token independentes. FKs compostas tenant/world; RESTRICT entre entidades independentes, inclusive definição→instância, instância→token, catálogos referenciados e assets; CASCADE apenas dependentes subordinados (valores, associações, condições e objetos da cena). Exclusão de mundo coordenada em transação, preserva galeria do tenant. Exclusão de pasta explícita, não destrutiva. Detalhar constraints, índices, referências visuais JSONB, ordem e limpeza de catálogos exclusivos.

Instâncias criadas pela biblioteca persistem imediatamente; arraste de definição gera instância provisória local à aba e token, materializados atomicamente no save editorial idempotente. Arraste de instância existente gera somente representação provisória. Descarte não cria registros; falha/conflito preserva rascunho; undo remove criação provisória quando sem referências, não apaga ator persistido. Edição de estado persistido imediata após confirmação; estado provisório integra save; undo/redo editorial independente.

## Concorrência e backend (27–29)

Versões próprias de definição e instância, independentes da versão editorial; recursos/atributos/condições protegidos pela instância, sem versão individual inicialmente. Alteração absoluta desatualizada rejeitada; delta opera sobre estado corrente em transação. Operações coletivas atômicas, deduplicadas por instância. Idempotência impede reexecução; generalizar integration.processed_commands para comandos de ator sem cena, preservar recibos, escopo, emissor, fingerprint e resultado; retenção e constraints pendentes.

Módulo Actor independente, monólito modular Go, Hexagonal + Vertical Slice, Rich Domain Model, Chi, pgx/sqlc, Goose. Contratos públicos de aplicação entre módulos; não acessar repositories internos alheios. Coordenação transacional explícita Actor/Scene. World responde por ciclo de vida e escopo; Asset por arquivos; Identity/Tenancy por autorização; Scene por transformação e save; Actor por regras e fichas. Sem Redis, broker, microserviço ou runtime dedicado Actor Model nesta entrega.

READ COMMITTED, locks pontuais, atualizações condicionais, constraints e retry limitado semanticamente seguro. Ordem candidata ampliando AUD-004: capacidade global storage → tenant → world → scene → folder (assets/atores) → catálogos organizacionais (categorias/tags) → definição → instância → catálogos de características → asset. Ordenar UUID dentro de cada tipo, adquirir conjunto necessário antes de mutações; revalidar referências; ordem física e conflitos de exclusão/catálogos exigem validação, não bloquear mundo inteiro desnecessariamente. Consultas coerentes, sem locks explícitos indiscriminados.

## REST (30–31)

REST exclusivo nesta entrega, GraphQL/WS adiados. Projeções biblioteca (resumo paginado), ficha (detalhe), engine (estado relevante em lote deduplicado); não persistir cópias de projeções. Decimais JSON como strings; cálculo oficial backend. CRUD e comandos explícitos, não endpoint genérico execute. Prefixo candidato /api/v1/worlds/{worldId}/actors, grupos definitions, instances, categories, folders, tags, attribute-definitions, resource-definitions, marker-definitions. CRUD de definições/instâncias, comandos archive/restore/duplicate e create-definition a partir de instância; PATCH valor absoluto com expected_version, POST resources/{resourceId}/adjust para delta idempotente; POST instances/batch e batch/resources/adjust, batch/markers/apply/remove. Operação incompatível rejeitada integralmente com identificação dos atores incompatíveis. Preservar PATCH editor incremental, estender para atores provisórios/tokens/preferências. Caminhos e DTOs candidatos, inventário e contratos definitivos pendentes.

## Frontend e engine (32–33)

Domínio Actor independente React/Vite/TS Domain-Based + Layered; biblioteca, ficha, catálogos, inspetor; composição pelo estúdio, sem HTTP direto no PixiJS. Estado remoto confirmado canônico por mundo/instância, distinto de formulário, rascunho por aba e runtime gráfico. Atualizar projeções após resposta confirmada, revalidar ao retornar e após conflitos; falhas preservam confirmado; reconciliar IDs provisórios após save. Sem polling contínuo ou sincronização instantânea entre navegadores nesta etapa. Reutilizar comunicação, Design System, componentes e cache existentes; interface-design seletiva.

PixiJS: composição incremental de sprite, nome, borda, barras e condições, atualização seletiva, texturas/containers reutilizados, culling, LOD opcional sem alterar preferências persistidas; overlays não interferem na manipulação. Sem nova engine ou animações permanentes. Zoom thresholds e desempenho ainda não medidos.

## Segurança (34)

Somente mestre autorizado; autorização contextual server-side, isolamento tenant/world, assets compartilhados apenas dentro do tenant, validação de escopo, conteúdo textual renderizado com segurança. Visibilidade não é autorização. Não materializar ACL granular, delegação ou papéis futuros.

## Limites e desempenho (35)

Candidatos revisáveis: 100 instâncias por criação coletiva, 100 atores por ajuste/aplicação/remoção coletiva, 100 atributos, 50 recursos, 50 condições simultâneas, 30 tags por ator, 10 níveis de pasta, 100 registros/página, 50.000 caracteres de anotações. Sem quota acumulada inicial de atores por mundo. Paginação, carga sob demanda, consultas seletivas; não introduzir cache distribuído, particionamento, sharding, filas ou materialized views sem evidência. Benchmark 20/100/500/1000 tokens, perfis minimalista/padrão/detalhado/adaptativo; FPS, frame time, RAM/VRAM quando mensurável, latência, SQL, requisições, payload, abertura e contenção. 60 FPS desktop e 30 FPS equipamento menos potente são metas experimentais.

## Homologação (36)

Incremental por lote e integrada ao final; unitários, integração PostgreSQL, E2E, segurança, precisão, atomicidade, concorrência, regressão 001–006, acessibilidade. Jornadas: 20 instâncias independentes de modelo e reabertura; múltiplos tokens de mesma instância e atualização compartilhada; lote deduplicado e rollback; rascunho/undo/redo/descarte/conflito/reenvio. Evidências por task, critérios cumpridos, sem defeito impeditivo, integrações verificadas, restrições registradas. Sem percentual arbitrário de cobertura. Preservar execução econômica, não executar verificações custosas sem autorização.

## Auditoria (37)

Sem morte automática nem recurso HP obrigatório; X vermelho histórico reservado a apresentação futura, condição manual representa morte. Metadados compartilhados refletem catálogo, não propagação de modelo. Características exclusivas só associáveis ao proprietário, limpeza atômica. Instância arquivada consultável e tokens preservados; sem novas representações ou alterações de estado RPG até restaurar; tokens existentes removíveis/reorganizáveis. Provisórios não compartilhados entre abas. Recibos generalizados sem nova tabela. Planejamento pode prosseguir com homologação parcial da 006; resolver pendências impeditivas antes de integração/homologação dependente (benchmark gráfico, WebGL, integração real, race, auditoria/licenças e critérios conforme checkpoint). Auditoria conceitual, não validação de código.

## Lotes e pendências

1. Fundação; 2. atributos/recursos; 3. biblioteca; 4. ficha; 5. engine; 6. condições; 7. operações coletivas; 8. estabilização. Não necessariamente oito specs independentes.

Pendentes: desenho físico/DDL, constraints e índices definitivos, escopo/retenção dos recibos, ordem de locks validada, contratos completos, composição física de código/cache, distribuição espacial do lote, critérios por task, benchmark e homologação. Preservar escopo excluído da consolidação funcional. Não gerar spec.md, plan.md, tasks, código ou migrations sem autorização específica. Esta consolidação prevalece nos pontos explicitamente alterados sobre referências históricas de dados, frontend, backend e sincronização.

## Emenda conceitual aprovada pela 008 — representação numérica (19/12/2026)

AUD-008-01 e 05 substituem a candidatura histórica NUMERIC(15,4) para atributos numéricos e recursos por domínio inteiro (valores, limites e iniciais); custos e modificadores da 008 também inteiros. Atributos textuais e precisão da geometria não mudam. Conferir migrations, Go, SQL, REST, Zod e formulários reais; bloquear conversão com frações ou valores fora da faixa sem resolução explícita. BIGINT/int64 e strings decimais inteiras no transporte são candidatos, não tipos físicos homologados. A [consolidação técnica 008](./consolidacao-tecnica-008-habilidades-e-dados.md#2-emenda-numérica-da-007--aud-008-01-e-05) prevalece neste ponto; não alterar código ou executar migração por este registro.
