# Aether — Refinamento aprovado da fundação do tabletop (006 Frontend)

**Data:** 10/12/2026. **Estado:** decisões aprovadas nas discussões 01–11; consolidação documental autorizada pelo responsável. Não autoriza implementação, instalação, testes custosos, alteração do backend ou implantação. Complementa FE-021–023 e FE-004–016; prevalece somente nos pontos expressamente refinados. Preserva a constituição, os contratos Go, segurança, isolamento e decisões anteriores não modificadas.

## 1. Inventário funcional (discussão 01)

- Editor privado do mestre, mapa existente opcional, grade quadrada e escala configuráveis, camadas content, objetos image, seleção individual/múltipla/caixa, movimento livre ou snap opcional, transformação individual, régua e histórico local. Preservar os critérios da 006 e a proteção editorial FE-023.
- Câmera livre além das bordas do mapa, sem clamp espacial; reenquadramento explícito. Não confundir liberdade da câmera com limites técnicos de coordenadas persistidas.
- Hierarquia de camadas expansível com seus objetos, inclusive ocultos. Bloqueio e visibilidade respeitados; conteúdo visível bloqueado pode ser inspecionado/copiar, mas não editado até desbloqueio permitido. Criar, renomear, reordenar, mostrar/ocultar, bloquear/desbloquear, opacidade, excluir somente camada vazia e preservar pelo menos uma.
- Ordenação dentro da camada: trazer para frente, avançar uma posição, recuar uma posição, enviar para trás. Transferência entre camadas é distinta; camada de origem/destino bloqueada impede transferência. Ordem determinística sort_order ASC, id ASC; maior ordem desenhada acima. Respeitar [DB-030](https://github.com/CarlosVLemos/Specs-Tabletop/blob/f313d9d56bba672592978eaa7f08fa34d311bac5/specs/architecture/database/decisions.md#db-030--refinamentos-de-implementação-do-editor-006-2026-12-10): int32 não negativo, espaçamento inicial 1024, empates por UUID, rebalanceamento explícito no mesmo lote quando necessário, nunca renumeração silenciosa no Go.
- Duplicação direta: UUID novo, mesmo asset ativo/ready autorizado, sem upload nem alteração do clipboard; destino válido e desbloqueado. Proporção preservada no resize por padrão, com alternativa explícita livre. Alças individuais e inspetor, não transformação avançada de grupo.
- Régua automática durante movimento, além da manual, em metros euclidianos da origem ao ponto atual, compartilhando geometria 005; opção de ativar/desativar. Não limita movimento, não aplica regras de RPG.
- Ação explícita de ajustar dimensões do tabuleiro às dimensões naturais validadas da imagem de fundo, sujeita aos limites de cena. Alteração estrutural via scene.update e histórico; não redimensionar silenciosamente cenário/grade/objetos ao trocar a imagem. Preservar contain/cover/stretch e transformação FE-022.
- Desenhos livres e formas geométricas temporárias: lápis, linha, seta, retângulo, círculo e cone; configuração flutuante de cor/espessura e remoção por borracha/limpeza das marcações. São locais ao frontend e à aba, em coordenadas do mundo; não são layers/objects, não integram documento estrutural, uploads, dirty ou PATCH, nem banco/storage. Permanecem ao alternar abas e são limpos ao fechar a aba ou encerrar escopo. Compartilhamento futuro apenas na spec de multiplayer; não implementar protocolo agora. Preservar image-first: não virar editor de criação de mapas do zero.
- Sem movimentação pelas setas; adiar alinhamento/distribuição, agrupamentos persistidos, transformações avançadas múltiplas, flips, texto, animações, pincel de objetos, docking dinâmico e 3D. Limpeza integral de objetos persistentes não aprovada. Atores, combate, portas, névoa, clima, iluminação, apresentação a jogadores, multiplayer e histórico publicado seguem fora da 006.

## 2. Reaproveitamento e bibliotecas (discussão 02)

| Candidato | Direção aprovada |
|---|---|
| PixiJS | Renderizador direto, único, WebGL inicial |
| Pixi Viewport | Primeira opção de câmera, condicionado à prova de compatibilidade e gestos; câmera simples própria se incompatível |
| NexusVTT | Adaptar mecanismos isoláveis de gestos, prévia, confirmação/cancelamento e agrupamento por frame, não segundo controlador de câmera |
| Tableloom | Adaptar helpers geométricos faltantes; técnica de retenção por ID; preservar geometria e limites Aether |
| PlanarAlly | Referência para registro/ativação de ferramentas, sem Vue/global window |
| Konva, Excalidraw | Referência sob demanda para alças/geometria; sem segundo renderizador ou incorporação prioritária |
| Radix, shadcn/ui, Lucide | Primitivas de menus/contextos/popovers e componentes seletivos; design system próprio; Lucide já presente |
| dnd kit | Candidato para drag da galeria/painéis; não para arraste de sprites no canvas |
| Perfect Freehand | Adiado; Pixi Graphics para marcações simples |
| Atlas VTT, Three.js Editor, MapTool | Referência de técnicas e arquitetura; não incorporar código AGPL/GPL nesta etapa |

Fontes fixadas no levantamento oficial: [engine-research](https://github.com/CarlosVLemos/Specs-Tabletop/blob/f313d9d56bba672592978eaa7f08fa34d311bac5/specs/frontend/engine-research.md) e [engine-composition-proposal](https://github.com/CarlosVLemos/Specs-Tabletop/blob/f313d9d56bba672592978eaa7f08fa34d311bac5/specs/frontend/engine-composition-proposal.md). Tableloom `6081380f1c38f3192e4a8cf2d524b5e85214579a` (`apps/web/src/grid.ts`, `scene-selection.ts`, `scene-graphics.ts`); NexusVTT `9aa8fe6d8e60cd47260b5a378ef7f965b6c05858` (`apps/vtt/src/utils/cameraGestureEngine.ts`, `apps/vtt/src/hooks/useTransientDrag.ts`); PlanarAlly `8fdf8f6d8a300325193a94f53aea4ab911e97b21` (`client/src/game/tools/tools.ts`). Não copiar limites espaciais do Tableloom; Nexus usa SVG e estado de câmera próprio, listeners não filtram todos os pointerId; adaptar e corrigir, não portar runtime. Protótipo próprio [86361ab](https://github.com/CarlosVLemos/Tabletop-Frontend/tree/86361ab2f6e3fa54124f0e71941d5f9265f1fd8c) como referência de régua/ajuste de tabuleiro e regressão, sem portar DOM por célula/Vue.

Na incorporação: verificar licença e compatibilidade da revisão/trecho e assets, registrar URL, commit/versão, arquivo, data e adaptação; preservar avisos exigidos imediatamente. Não copiar código de licença desconhecida. Auditoria aprofundada de procedência, licenças, avisos, créditos e transitivas após construção, antes de testes novos e distribuição. Não há código externo incorporado por esta consolidação. Instalações/downloads/testes reais exigem autorização própria; versões exatas ainda pendentes.

## 3. Estúdio e identidade visual (discussão 03)

Uma composição híbrida de Estúdio Dockável (sem docking dinâmico): menu superior e salvamento, abas de cenários, barra vertical de ferramentas, explorador de cenários e hierarquia de camadas/objetos à esquerda, viewport central, inspetor contextual à direita, bandeja inferior de galeria expansível, status/zoom/coordenadas embaixo. Painéis fixos recolhíveis/redimensionáveis e restauração de layout. Galeria escolhida pelo responsável na parte inferior, não como aba do explorador. Não manter menu administrativo global ocupando espaço permanente. Mobile com painéis sob demanda e mesmos recursos acessíveis, sem apenas reduzir desktop; dimensões e breakpoints concretos serão refinados na implementação. Reusar tokens.css, theme.css, global.css e shared/ui; preservar paleta escura, bronze/dourado, títulos serifados e controles system-ui; reduzir ornamentação no editor. Recolher painéis para compartilhamento de tela externo não é modo seguro de apresentação a jogadores.

## 4. Menus e ações (discussão 04)

| Menu | Ações da 006 |
|---|---|
| Arquivo | Abrir cenário, salvar, fechar aba, voltar ao mundo (dirty guard) |
| Editar | Desfazer/refazer contextuais, copiar, colar objetos explicitamente, duplicar, selecionar tudo, excluir seleção |
| Exibir | Ajustar câmera ao cenário, restaurar zoom, mostrar/recolher explorador/camadas/inspetor/galeria, régua durante movimento, restaurar layout |
| Inserir | Objeto da galeria, importar imagem, criar camada |
| Cenário | Dimensões, ajustar às dimensões da imagem, alterar fundo, ajuste do mapa, configurar grade |
| Ajuda | Atalhos e controles |

Contextos: objeto (copiar, duplicar, ordenação, mover para camada, alterar imagem, ocultar/mostrar, bloquear/desbloquear, excluir); camada (renomear, ordenação, visibilidade, bloqueio, excluir vazia); tabuleiro vazio (colar objetos, inserir da galeria, importar, ajustar câmera, limpar marcações); asset (inserir como objeto, usar como fundo, visualizar/detalhes); aba (salvar, configurações, fechar). Submenus de ordenação e transferência; mostrar indisponibilidade com motivo, não funcionalidades futuras fictícias. Menu/contexto/atalho/inspetor/painel chamam o mesmo catálogo de ações tipadas com disponibilidade e execução, sem duplicar regras. Revalidar no momento da execução; controle local não substitui autoridade Go. Ações pontuais são distintas de ferramentas com ciclo de gesto. Radix/Lucide; acesso alternativo explícito por teclado/toque, respeitar foco/modal. Painel flutuante de desenho e borracha separado do documento estrutural.

## 5. Controles (discussão 05)

Ferramentas principais: Seleção (V), Câmera (H), Régua (R), Desenho (P), Borracha (E). Seleção incorpora movimentação/resize/rotação individual; Shift+clique alterna seleção, arrastar área vazia seleciona por caixa. Botão esquerdo opera ferramenta ativa; direito menu contextual; roda zoom sob cursor; botão central pressionado ou Espaço+arraste esquerdo navega temporariamente e retorna à ferramenta anterior. F reenquadra; Esc cancela gesto antes de limpar seleção. Ctrl+Z/Y e Ctrl+Shift+Z (refazer), Ctrl+C/V, Ctrl+D duplicar, Ctrl+A selecionar tudo, Delete excluir, Ctrl+S salvar. Interceptar atalhos do browser somente no contexto apropriado; não capturar input/textarea/contenteditable, modal ou comportamento nativo textual. Sem setas para movimentar ou atalhos numéricos legados.

Precedência: interface React/foco → gesto capturado (um ponteiro proprietário) → navegação temporária → alças quando seleção ativa → ferramenta ativa → comportamento padrão. Transição controlada para pinça cancela prévia de edição antes de navegar; captura e filtro de pointerId, amostra final, cancelamento Escape/pointercancel/lostcapture/troca ferramenta/aba/unmount; eventos tardios não confirmam gestos antigos. Um dedo opera ferramenta, dois pan/pinça, toque prolongado menu se não houver gesto ativo, alternativa botão explícito. Pan/zoom/seleção não entram em histórico; confirmar edição única por gesto.

## 6. Galeria e importação (discussão 06)

Bandeja inferior recolhida/compacta/expandida, altura ajustável com viewport utilizável; pesquisa por nome, filtros, pastas/subpastas, breadcrumbs e paginação da 004; preservar rótulos vigentes (Mapas, Personagens e criaturas, Objetos, Ícones, Sem categoria) e semântica de busca por categoria global explicitada. Não confundir categoria token com ator implementado. Administração completa, renomeação/organização/arquivo/restauração/exclusão permanecem na biblioteca 004; acesso Gerenciar biblioteca com proteção de saída. Adaptar navegação por callbacks sem sair do editor ao abrir pasta; reutilizar assetApi, assetQueries, libraryFilters, useLibrary, LibraryCollection, FolderTree, ResourceImage, AssetUploads, activityQueue, imageAccess conforme responsabilidade; não duplicar API, cache ou galeria.

Inserção via drag da galeria (dnd kit candidato) ou ação explícita no centro do viewport; converter drop tela→mundo pela câmera atual. Maior lado inicial equivalente a uma célula, proporção natural preservada e precisão/limites Go respeitados. Qualquer categoria de imagem autorizada gallery ativa/ready pode ser objeto ou fundo; referência arquivada existente legível, não criar nova referência arquivada. Novo UUID por instância. Fundo usa scene.update, sem alterar dimensões automaticamente. Destino desbloqueado; snap conforme configuração. Upload pela galeria adiciona arquivos sem inserir automaticamente; arquivo solto no tabuleiro (um por intenção inicialmente) e Ctrl+V binário PNG/JPEG/WebP inserem prévia pendente, reaproveitam 004, nome seguro/categoria object inicial, raiz ou destino escolhido. Input de arquivo alternativo. Sem URL/HTML/SVG remoto. Respeitar FE-023 dispatcher de clipboard e nonce opaco; imagem binária tem precedência mesmo inválida, sem fallback para cópia antiga; ação Colar objetos explícita usa cópia em memória. Duplicação direta não altera clipboard.

Upload confirmado associa asset_id apenas à aba/objeto/intenção ainda vigentes; pendência bloqueia save estrutural da aba, estado removível, retry de falha conhecida deliberado com nova chave, resultado incerto exige consulta de receipt 004 e não permite retransmissão automática; 404 não comprova ausência de efeito. Não recriar objeto removido nem cancelar servidor por promessa. Upload confirmado continua na biblioteca após undo/descarte. Limpar object URLs, escopos e callbacks obsoletos. Sem novos endpoints/storage/DDL.

## 7. Motor gráfico (discussão 07)

PixiJS direto/WebGL, sem @pixi/react, segundo renderizador ou WebGPU inicial. Uma aplicação Pixi compartilhada entre abas; um viewport ativo. Composição inferior→superior: espaço externo, fundo (clip somente da imagem), grade, camadas/objetos na ordem lógica, marcações locais, overlays de seleção/alças/régua. UI React fora do canvas. Grade por Pixi Graphics, linhas da região visível, origem/espaçamento fixos e células parciais, sem DOM por célula. Alças com tamanho visual estável na tela. Nós retidos por ID; criar/atualizar/remover pontualmente, compartilhar texturas por asset/variante/escopo. Renderização sob demanda com invalidação agrupada por frame, não ticker contínuo sem necessidade; carregar textura/resize/alteração visual invalida. Pixi Viewport candidato validado com pan livre, wheel sob ponteiro, pinch, sem inércia/bounce/clamp espacial/rotação; limites técnicos de zoom e fit explícito. Validar capacidade WebGL e fallback recuperável, sem perder rascunho. Não modificar arquivo original.

## 8. Arquitetura física (discussão 08)

Preservar Domain-Based + Layered e módulo interno `src/modules/tabletop/`, mantendo os arquivos já existentes. Mapa indicativo, não criar arquivos vazios; composição explícita/injeção por construtor/parâmetro sem framework de DI.

```text
src/modules/tabletop/
  core/           document.ts, session.ts, history.ts, changeTracker.ts (existentes)
                  geometry.ts, selection.ts, operations.ts, ordering.ts, annotations.ts
  application/    editorController.ts, editorActions.ts, editorQueries.ts,
                  editorSave.ts, editorClipboard.ts, assetInsertion.ts, editorProjection.ts
    tools/        toolRegistry.ts, toolManager.ts, toolTypes.ts, selectionTool.ts,
                  cameraTool.ts, rulerTool.ts, drawingTool.ts, eraserTool.ts
  infrastructure/ editorMapper.ts (existente), editorApi.ts
    browser/      pointerInput.ts, keyboardInput.ts, clipboardInput.ts, fileDrop.ts
    pixi/         pixiRuntime.ts, pixiCamera.ts, sceneRenderer.ts, gridRenderer.ts,
                  objectRenderer.ts, annotationRenderer.ts, overlayRenderer.ts,
                  textureManager.ts, renderScheduler.ts
  presentation/   TabletopStudio.tsx, EditorProvider.tsx, EditorStatusBar.tsx, studio.css
    hooks/        useEditorState.ts, useEditorActions.ts
    menus/        EditorMenubar.tsx, EditorContextMenu.tsx
    toolbar/      EditorToolbar.tsx, DrawingOptions.tsx
    panels/       SceneExplorer.tsx, LayersPanel.tsx, InspectorPanel.tsx, GalleryTray.tsx
    viewport/     EditorViewport.tsx
    tabs/         SceneTabs.tsx
```

Núcleo TS puro sem React, Zustand, Pixi, DOM, Axios; reusar `scene/core/spatial.ts`. Application coordena operações/portas estreitas; hooks Query/React, se usados, são fronteira reativa, não dependência do núcleo/controladores puros. Infrastructure implementa integrações; Presentation observa e envia ações, não regras de domínio. Composição explícita monta adaptadores, sem circularidade ou shared dependendo de módulos. Auth/World/Scene/Asset mantêm suas responsabilidades. Expandir `src/app/api/index.ts` com `api.tabletop`, centralizar descritores em `src/shared/api/endpoints/tabletop.ts` e índice, usar fachada, Axios, CSRF, DTOs Zod, version string int64, proxy e cache existentes. Rota protegida /worlds/:worldId/scenes/:sceneId/editor, entrada a partir de 005, manter provedores e escopo de sessão; modo arquivado leitura. Não alterar regras gerais do frontend.

## 9. Estado e comunicação (discussão 09)

Editor Session é fonte do estado lógico local (base, draft, histórico estrutural, seleção, câmera e marcações por aba; dados não persistentes separados do documento estrutural). Tool Manager é dono de gestos/prévias e ferramenta ativa; React/Zustand seletivo para UI (painéis, diálogos, filtros, preferências); TanStack Query remoto confirmado; Pixi projeção derivada e recursos gráficos. Chamadas diretas tipadas + subscriptions seletivas; sem Event Bus global, RxJS ou cópia integral no Zustand. React via useSyncExternalStore/snapshots de referência estável e notificações seletivas; sem rerender integral a cada pointermove. `session.current()`/`setPreview()` atuais clonam documentos e `isDirty()` calcula diff: evitar caminhos de alto custo durante gestos; prévias incrementais por entidade/delta, sem clonar documento todo, validar e confirmar uma vez no final. Não remover garantias de integridade. Cada aba mesmo mundo preserva base/rascunho/seleção/câmera/marcações/históricos e estado save; cancelar gesto ao alternar, uma projeção ativa, identidade de aba/escopo/intenção para callbacks tardios; limpar no logout/troca de mundo/conta. Refetch Query não sobrescreve rascunho; conflito sem auto-merge. Dirty guard ao fechar/sair/refresh, sem persistência privada no navegador.

Histórico de marcações separado, local e limitado; Ctrl+Z/Y/Shift+Z em Desenho/Borracha operam marcações, outras ferramentas histórico estrutural; menu informa contexto e operação; save estrutural não limpa marcações/histórico delas. Histórico estrutural agrupa uma entrada por gesto/ação composta e reinicia após save confirmado/reconciliado; respeitar FE-023 e restauração de inversas. Marcações nunca no Change Tracker. Preparar separação para eventos transitórios futuros sem WebSocket ou protocolo distribuído nesta entrega.

## 10. Desempenho e recursos (discussão 10)

Cargas experimentais 100/500/1000 objetos; 5000 como estresse/limite candidato do contrato, não garantia gráfica ou quota comercial. Buscar 60 FPS desktop e 30 FPS dispositivo menos potente durante interações (metas, não resultados medidos). Medir frame time/distribuição, consumo em repouso, memória, contadores de texturas/consumidores, alternância de abas e descarte, muitos assets distintos vs instâncias repetidas, arraste/zoom/pinça, traço prolongado, expiração/renovação assinada, context loss e recuperação. Registrar hardware/browser/viewport/DPR, fixture e cenário reproduzíveis; DevTools/React Profiler e contadores internos sob demanda. Desktop Ryzen 7 5700X/RX 9060 XT e notebook i5-1235U são referências candidatas, sem evidência gráfica obtida.

Cache de textura limitado com ownership explícito, compartilhar por asset/variante/escopo (não URL), liberar referência ao excluir/alternar, descartar elegíveis sem destruir recursos ainda usados, limpar tudo ao sair do escopo. Não depender exclusivamente de GC automático; não reter indefinidamente. Verificar capacidades/max texture size e CORS/URLs assinadas; fallback recuperável, redução local de resolução é candidato quando necessário, preservar dimensões lógicas e informar usuário; sem alterar arquivo original. DPR efetivo inicialmente até 2, opção de qualidade reduzida, sem mudar coordenadas. Culling nativo somente se medição indicar ganho; adiar RBush, workers, WASM, shaders, atlas dinâmico, tiles e pooling generalizado sem evidência. Limitar crescimento de pontos/históricos temporários, agrupar amostras; números de orçamento/cache/zoom/traço ainda a medir, não inventar quotas. Sem diff, clone integral, recriação de árvore ou requests a cada pointermove.

## 11. Execução (discussão 11)

Manter as 18 tasks existentes, seus estados, critérios e evidências. Blocos: 01 (001–004) fundação lógica/API/sessão; 02 (005–006) Pixi/câmera; 03 (007) estúdio; 04 (008) interação; 05 (009–011) edição; 06 (012–013) histórico/clipboard; 07 (014) importação; 08 (015–016) persistência; 09 (017–018) desempenho/fechamento. 014 e 015–016 independentes após requisitos, convergem em 017/018. Não iniciar tarefas paralelas conflitantes; bloco delimita contexto, não nova spec. Checkpoint funcional com evidência ao final de cada bloco; disponibilizar apenas ações reais, não botões fictícios de features futuras. Codex pode decidir detalhes não materiais, reporta divergências e solicita decisão em alterações de requisito/arquitetura. Manter execução econômica e autorizações específicas para custos.

Ordem de qualidade: preparação documental → construção completa (preservar/executar testes existentes autorizados, verificações básicas e protótipos essenciais, não escrever novas suítes) → auditoria técnica → auditoria aprofundada de código externo → correção dos achados → escrita de novos testes → homologação autorizada. Controles obrigatórios de segurança/licença/ciclo de vida aplicados desde a incorporação, não adiados. Critérios de aceite não reduzidos; marcar somente com evidência. Testes unitários, componentes, integração Go/PostgreSQL/Supabase real, navegador desktop/toque, duas contas, regressão 001–005, perdas de resposta/replay/conflito, recursos e limites do proxy. Não homologar por mocks/inspeção. Backend 006 encerrado em desenvolvimento com restrições externas pendentes; não reabrir sem divergência comprovada e decisão específica. Nenhuma nova tabela/rota/migration nesta revisão.

## Pendências e precedência

- Compatibilidade de versões PixiJS/viewport e dnd kit, limites gráficos, CORS/storage, DPR reduzido e orçamentos/limites concretos dependem de experimentos autorizados.
- A dimensão inicial baseada em célula deve usar geometria válida mesmo se grade visualmente oculta; quantização e valores extremos devem respeitar limites Go, sem deformar silenciosamente. Detalhes de arredondamento/limites, duração visual da régua após soltar, estilo preciso das marcações, medidas de painel e breakpoints são refinamentos a validar, não novos requisitos congelados.
- Preservar a política de upload da 004 e contratos 005/006; limites técnicos agregados/proxy e homologação real ainda pendentes. O Go mantém autoridade; locked/visibility não substituem segurança. Save versionado, command_id e receipt/replay seguem FE-023/SYNC-009; não incluir anotações ou câmera.
- Ação de configurações da aba deve respeitar fronteira da 005 e dirty guard; alterar nome/hierarquia/ciclo de vida continua na administração, não no PATCH editor. Nenhuma exclusão integral de objetos, drag externo em massa ou novos recursos futuros autorizados.
- Evidência documental consultada: frontend dev `6d772f91a85bf0309ac5693c05bf0b82410358db`, planejamento main `f313d9d56bba672592978eaa7f08fa34d311bac5`, backend dev documentado `c8ba9115845a1dcb38fe5040c6dabb100459845f`. Tarefas 001,002,004,012,015 têm progresso parcial; 003 pendente com mapper inicial; demais pendentes. Nenhuma evidência de implementação/benchmark/teste criada por este documento.
