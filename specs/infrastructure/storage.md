# Armazenamento — decisão inicial e projeções

Data: 2026-12-02. Decisão de infraestrutura para validação interna, não autorização de provisionamento.

## INF-001 — Provedor inicial

Adotar Supabase Storage no plano Free para imagens e assets. Manter PostgreSQL self-hosted na VPS, independente do banco e da autenticação do Supabase. Backend Go permanece responsável pela autorização e regras de negócio. A expansão para plano pago ou migração para armazenamento de objetos em Docker na VPS será decidida conforme consumo real, custo e operação. Não contratar plano pago nesta etapa.

Usar buckets privados e chaves de objetos independentes do fornecedor em asset.assets.storage_key; não persistir URLs assinadas como identificação dos arquivos. Uma abstração de armazenamento no backend deve permitir a troca de provedor sem remodelar entidades. A migração exige copiar e validar os objetos e suas referências, ajustar configuração e preservar autorização. SEC-010 aprova inicialmente URLs assinadas de curta duração emitidas após autorização pelo Go, com download direto; validade, cache, número de buckets, retenção e quotas internas ainda não fechados. URLs emitidas podem permanecer utilizáveis até expiração e bytes entregues não são recuperáveis por revogação. Entrega intermediada por Go e mapas segmentados/recortados são evoluções. Restringir uploads iniciais a PNG/JPEG/WebP com validação de formato real, dimensões, tamanho, processamento, escopo e quota; não aceitar HTML, SVG arbitrário ou executáveis inicialmente. Ver [decisões de segurança](../architecture/security-decisions.md#sec-010--segurança-de-assets-uploads-e-visibilidade).

Referências: [infraestrutura](README.md), [dicionário de dados](../architecture/database/data-dictionary.md), [backend](../backend/README.md), [frontend](../frontend/README.md), [multi-tenancy](../architecture/database/multi-tenancy.md).

## Capacidade comercial consultada

Conforme [preços oficiais](https://supabase.com/pricing), [Storage pricing](https://supabase.com/docs/guides/storage/pricing) e [egress](https://supabase.com/docs/guides/platform/manage-your-usage/egress), consultados em 2026-12-02:

| Plano | Arquivos incluídos | Egress não cacheado/mês | Egress cacheado na CDN/mês |
|---|---:|---:|---:|
| Free | 1 GB | 5 GB | 5 GB |
| Pro | 100 GB | 250 GB | 250 GB |

Pro anunciado a partir de US$ 25/mês; não é contratação nem estimativa de fatura. Franquias de egress independentes e compartilhadas conforme regras da organização; verificar condições e limites novamente antes de ampliar. Projetos Free podem ser pausados após uma semana de inatividade. A capacidade do banco Supabase não é relevante para o banco principal do Tabletop.

## INF-002 — Projeção de assets

Observação informal do responsável: um mapa baixado tinha 129 KB; outros, aproximadamente 256–460 KB. Não é amostra estatística nem medição do sistema. Adotar 300 KB como média de trabalho inicial para mapas desse perfil; mapas maiores continuam possíveis.

Hipóteses ilustrativas para os demais recursos: token 150 KB, objeto 200 KB, ícone 50 KB. Unidades decimais (1 GB = 1000 MB).

| Cenário | Mapas | Tokens | Objetos | Ícones | Total |
|---|---:|---:|---:|---:|---:|
| Teste inicial | 50 | 200 | 300 | 100 | 110 MB |
| Biblioteca ampliada | 100 | 1000 | 1000 | 1000 | 430 MB |
| Biblioteca grande | 500 | 2000 | 2000 | 2000 | 950 MB |

Totais excluem thumbnails adicionais, retratos separados, versões antigas, máscaras de névoa, backups e outros arquivos. Reservar folga; 950 MB não é meta operacional para o Free. A 300 KB por mapa, 1000 mapas isolados ocupam 300 MB; 3000 ocupam 900 MB. Reutilizar o mesmo asset entre cenas e instâncias não duplica o arquivo físico.

## INF-003 — Projeção do PostgreSQL na VPS

As 33 tabelas candidatas não implicam volume elevado. Dados estruturados e metadados permanecem no PostgreSQL; imagens ficam no bucket.

| Categoria | Registros hipotéticos | Volume estimado |
|---|---:|---:|
| Mundos | 100 | 0,5 MB |
| Cenários | 5000 | 10 MB |
| Objetos | 100000 | 100 MB |
| Instâncias de atores | 20000 | 20 MB |
| Recursos de atores | 100000 | 20 MB |
| Habilidades | 10000 | 10 MB |
| Mensagens e rolagens | 500000 | 250 MB |
| Total parcial | 735100 | 410,5 MB |

Ordem de grandeza discutida: abaixo de 100 MB de dados relacionais em uso inicial leve é plausível, mas não garantido. Para o cenário ampliado acima, estimativa indicativa de 600 MB a 1,2 GB incluindo índices e overhead; excluir WAL, backups, logs externos e espaço de manutenção. Demais tabelas, tamanho dos textos, JSONB, índices, retenção e bloat podem alterar significativamente o resultado. Nenhum benchmark ou medição de banco foi realizado.

## INF-004 — Tráfego e cache

Armazenamento e transferência são métricas diferentes. Seis participantes carregando vinte mapas de 300 KB pela primeira vez representam 36 MB de transferência de mapas por encontro; dez encontros equivalentes, 360 MB sem cache. A 80% de acertos no cache local, 7,2 MB por encontro em média (72 MB em dez); esta taxa é apenas hipótese, não garantida. Assets adicionais e outras requisições aumentam o consumo.

Cache HTTP privado no navegador pode evitar nova transferência quando a resposta ainda é válida. Cache de CDN não equivale ao cache local: entrega pela CDN ainda conta na franquia de egress cacheado. URLs assinadas renovadas podem diminuir os acertos; balancear cache, expiração e revogação. Não pré-carregar conteúdo oculto ou não autorizado.

WebSocket transmite referências, comandos e atualizações de estado, não imagens ou partículas. Persistir posição confirmada, não cada evento de movimento do cursor. Não requer Service Worker, Redis ou broker adicional como condição inicial.

## Acompanhamento

Monitorar bytes armazenados, egress por categoria, volume de assets, crescimento do banco (incluindo índices), WAL, logs, backups e disco livre da VPS. Reavaliar expansão antes de saturar quotas ou disco. Limites de upload, alertas e estratégia de backup são pendências; nenhum limite interno foi aprovado neste documento.


## INF-005 — Capa e documentos de mundo (2026-12-05)

Aprovado para 003. Expandir INF-001/SEC-010 conforme SEC-016: capa única opcional substituível, apenas identificação visual; documentos privados de referência (PDF/TXT/PNG/JPEG/WebP), dez por mundo por padrão configurável, capa não conta. Sem quota total por mundo nesta etapa; limites individuais técnicos e capacidade global devem ser definidos antes de habilitar uploads, não assumir 25 MB ou 100 MB como aprovados. Supabase Storage privado, PostgreSQL metadados, adaptador por contrato, URLs assinadas curtas e download direto; sem Supabase Auth. PDF por leitor nativo em nova aba/download, sem PDF.js obrigatório. Não provisionar serviço nem contratar plano.

PostgreSQL e bucket não compartilham transação: reservar asset/associação pending e vaga atomicamente, enviar objeto fora da transação, confirmar ready após validação e verificação de escopo/estado; falhas compensadas e rastreadas. Estados pending/ready/failed/deleting; somente ready acessível; limpeza idempotente e reconciliação limitada recuperável após reinício usando registros persistentes, sem broker/Outbox obrigatório. Substituir capa somente após nova pronta; preservar anterior em falha. Exclusão lógica de acesso precede limpeza física, com registro durável e retries limitados; não remover arquivo com referência ativa. Monitorar bytes e capacidade sem inventar franquia interna. Testar falhas em ambos os lados, concorrência, objetos órfãos e links expirados.


## INF-006 — Biblioteca reutilizável (2026-12-06)

Aprovado para 004. Reutilizar bucket privado e adaptador, validação e ciclo pending/ready/failed/deleting de INF-005, sem duplicar infraestrutura. Upload individual por request multipart; seleção múltipla coordenada pelo cliente com concorrência limitada e resultado por arquivo, sem atomicidade de lote. Não substituir bytes/chave de asset existente; novo upload cria novo ID e chave; renomear, mover e categorizar alteram somente metadados. Não deduplicar automaticamente por hash. Arquivar preserva arquivo e referências, excluir apenas sem referências e com cleanup durável; excluir mundo preserva galeria. Sem quota acumulada/comercial aprovada, limites técnicos individuais, dimensões, concorrência, capacidade global e TTL definidos antes de habilitação. Reusar entrega privada assinada e cache efêmero autorizado; sem thumbnails persistentes, processamento avançado ou serviço novo obrigatório nesta entrega. Avaliar consumo de bytes e egress.


## INF-007 — Revisão operacional de armazenamento (2026-12-06)

Aprovada para publicação documental, não implementação. Resolve AUD-001/002/003/004/009/012/015 em conjunto com DB-027, SEC-020 e SYNC-008. Supabase privado Free, sem contratação, quota comercial ou nova tabela. Valores iniciais candidatos, configuráveis e sujeitos à validação real antes de habilitar:

| Parâmetro | Candidato |
|---|---|
| Capa PNG/JPEG/WebP | 5 MiB |
| Galeria e documento imagem PNG/JPEG/WebP | 10 MiB |
| PDF | 10 MiB |
| TXT | 1 MiB |
| Imagem: eixo / total | 8192 px / 32.000.000 pixels |
| Documentos por mundo | 10 configuráveis, capa excluída |
| Uploads simultâneos | 2 por usuário, 4 no processo |
| URL assinada | 15 min |
| Regra textual | 50.000 pontos de código Unicode |
| Capacidade global de arquivos | alerta 700.000.000 bytes; bloquear reserva que ultrapasse 800.000.000 bytes |

MiB = 1.048.576 bytes; capacidade global decimal. Orçamento inclui bytes ready, pending e failed/deleting cujo objeto possa existir; não liberar até confirmar ausência física e ausência de escrita tardia. Contabilizar também objetos externos/órfãos por reconciliação, bloquear novas reservas se medição inconclusiva puder exceder capacidade. Capacidade operacional global, não quota comercial individual. Alertar antes de saturar egress separadamente; não presumir franquias atuais sem rever provedor na implementação. Validar cabeçalhos/dimensões/pixels antes de decodificar, multiplicação segura, orçamento de memória agregado, spool limitado, formato real, custo e timeout; 4 uploads não implicam permitir quatro decodificações máximas em paralelo. Limites de corpo multipart incluem overhead limitado, alinhar proxy, Go e UI; não rejeitar arquivo válido por overhead normal. Configuração validada uma vez, valores compartilhados/documentados e revisados por medição, não hardcodes divergentes. Limites e TTL não homologados.

Upload individual usa Idempotency-Key UUID por intenção, registro persistente no próprio asset e fingerprint conforme SYNC-008. Consulta autorizada da tentativa por ID; galeria GET /api/v1/assets/uploads/{uploadId}; capa/documento GET /api/v1/worlds/{worldId}/uploads/{uploadId} (refinamento para recuperação contextual, sem acesso à galeria). Não deduplicar conteúdo entre intenções. Retenção candidata de recibo mínimo 7 dias após limpeza física, sem objeto, sem URL, sem chave reaproveitável; manter registro ativo enquanto arquivo existir. Para evitar prometer idempotência ilimitada, clientes não repetem tentativa fora da janela ou com resultado antigo desconhecido; consultar antes de novo upload, ação explícita para nova intenção. Estados pending/ready/failed/deleting e resultado removed após limpeza; removed é estado de consulta derivado do tombstone, não estado de arquivo disponível. Não reexecutar mesma chave durante retenção, inclusive falha; retry conhecido exige nova chave. Preservar isolamento de purpose e mundo; detalhes em SYNC-008.

Validar antecipadamente PixiJS com URLs assinadas reais em bucket de teste autorizado, CORS, textura, expiração/renovação, reutilização, troca de cena e descarte; limites de textura do dispositivo, fallback recuperável sem perda de rascunho. Sem teste/provisionamento agora.
