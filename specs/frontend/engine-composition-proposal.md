# Aether — Proposta final de composição da engine

**Estado:** referência técnica consolidada; fronteiras aprovadas em [FE-008 a FE-012](README.md#fe-008--pixijs-como-renderizador-inicial-do-tabletop) em 2026-12-05. A análise foi estática, incluindo código e testes existentes. Desempenho e integração aguardam validação experimental. Os contratos e estruturas abaixo são candidatos, não especificações congeladas. O histórico restrito a alterações não salvas e a névoa retangular são limites do primeiro incremento, não regras definitivas do produto. As decisões registradas no README prevalecem.

A recomendação é começar com **PixiJS no tabuleiro e um núcleo TypeScript independente**, mantendo um único adaptador gráfico no primeiro corte. Three.js é alternativa para o tabuleiro se um efeito que dependa de profundidade justificar a troca ou se Pixi falhar em um critério essencial por limitação do renderizador. Uma experiência 3D independente pode carregar Three sob demanda quando entrar no escopo. A [pesquisa da engine](engine-research.md) reúne as evidências. As fronteiras respeitam as [decisões do frontend](README.md) e [os ADRs do backend](../architecture/backend-decisions.md).

## Composição e direção das dependências

```mermaid
flowchart TD
    U["React e input"] --> M["Sessão do editor"]
    M --> T["Ferramenta ativa"]
    T --> P["Prévia local"]
    T --> A["Operação de aplicação"]
    A --> D["Rascunho e histórico"]
    A --> G["Fachada da API e Go"]
    G --> C["Estado autorizado"]
    D --> V["Projeção da cena"]
    C --> V
    P --> V
    V --> R["Adaptador PixiJS"]
```

- **Núcleo TypeScript.** Documento lógico, coordenadas, geometria, grade e alterações reversíveis. Tipos do documento independem de React, Zustand e objetos gráficos.
- **Aplicação.** Sessão por editor, seleção, ferramenta ativa, prévia, histórico e coordenação com a fachada da API. React monta o tabuleiro e observa estado necessário à interface. O ponteiro e as partículas podem atualizar o adaptador por quadro.
- **Adaptador gráfico.** Recebe projeção com IDs, transformações e referências de assets. Mantém viewport, contêineres, sprites, máscaras, recursos e invalidação.
- **Go.** Autoriza e persiste o estado compartilhado. Valida tenant, sessão, cenário, ator delegado e permissões a cada operação. Filtra o estado e os assets entregues a cada visão.

Estrutura candidata no domínio tabletop: `domain/` para cenário, geometria e edições, `application/` para sessão, ferramentas, histórico e projeção, `infrastructure/` para input, API e renderização Pixi, e `presentation/` para tabuleiro, toolbar e inspetor.

## Ferramentas e input

Registro explícito de factories e um gerenciador por viewport. O gerenciador ativa e desativa ferramentas, mantém um gesto capturado e libera a captura ao concluir ou cancelar. Ações instantâneas como duplicar podem compartilhar a operação de aplicação entre botão e atalho. Uma forma nova pode compartilhar o ciclo de desenho e fornecer sua geometria. Ferramentas externas entram por adaptação explícita de uma função, um controlador ou um complemento gráfico.

```ts
type Point = Readonly<{ x: number; y: number }>;
type Sample = Readonly<{
  pointerId: number;
  device: "mouse" | "pen" | "touch";
  screen: Point;
  world: Point;
  modifiers: Readonly<{ shift: boolean; alt: boolean }>;
}>;
type CancelReason =
  | "escape" | "pointer-lost" | "camera-gesture"
  | "tool-change" | "scene-change" | "dispose";

interface ToolContext {
  hitTest(at: Sample): readonly Hit[];
  setPreview(preview: ToolPreview | null): void;
  dispatch(intent: EditorIntent): void;
}
interface Gesture {
  update(at: Sample): void;
  finish(at: Sample): void;
  cancel(reason: CancelReason): void;
}
interface Tool {
  activate?(context: ToolContext): void;
  deactivate?(): void;
  begin(at: Sample, context: ToolContext): Gesture | null;
}
```

`Hit`, `ToolPreview` e `EditorIntent` são uniões tipadas das primeiras ferramentas. O input normaliza mouse, caneta e toque, filtra pelo ponteiro capturado e converte com a câmera atual. A amostra de soltura vale mesmo com um quadro de prévia pendente. Escape, cancelamento, perda de captura, troca de ferramenta ou cenário e desmontagem limpam a prévia. O segundo dedo pode cancelar a edição em andamento e iniciar pinça. Atalhos respeitam foco e campos de texto.

| Ferramenta | Entrada e saída |
| --- | --- |
| Seleção | Consulta acertos autorizados. Clique seleciona, modificador altera a seleção e arraste no fundo desenha caixa. O arraste de um alvo movível gera prévia e uma intenção ao concluir. |
| Régua | Captura âncora e mede com a escala do cenário. Pode consumir o gesto sobre o token. A primeira régua produz apenas resultado local. |
| Névoa | Ferramenta do mestre. Compartilha geometria retangular entre revelar e cobrir, mostra prévia e emite uma edição ao terminar. |

A precedência depende da ferramenta ativa. Alças podem receber clique antes de tokens em seleção. A régua e a névoa podem consumir o gesto antes do arraste. Chuva é transparente ao input. O registro e os testes desse comportamento são o ponto de extensão inicial. As referências são PlanarAlly para registro e ciclo, MapTool para estratégias, Atlas para precedência, NexusVTT para prévia e Excalidraw para ações instantâneas. Os links fixados em commit estão na [pesquisa](engine-research.md#inventário-e-composição-de-ferramentas).

## Espaço, câmera e composição gráfica

Tela usa pixels CSS relativos ao viewport. Mundo usa unidades contínuas. Grade deriva índices a partir de origem e espaçamento. A escala em metros é propriedade do cenário. Zoom e densidade de pixels afetam projeção e buffer, respectivamente. A câmera é local por participante. Começar com ajuste manual de origem e espaçamento sobre a imagem, snap por âncora e distância direta em metros. Movimentação múltipla usa um delta comum para preservar posições relativas. Começar com hit test linear por caixa ou forma e desempate explícito. Alças preservam tamanho em tela e convertem o arraste em transformação no mundo.

A ordem de desenho é independente da prioridade de clique e da visibilidade autorizada. A composição candidata é imagem e grade, preenchimentos de salas e zonas, objetos interativos, tokens e marcadores, efeitos ancorados, névoa coletiva, clima decorativo e sobreposições de edição. HUD, inspetor e menus ficam na interface React. Um efeito associado a conteúdo oculto acompanha a política desse conteúdo. Portas de transição emitem intenção de navegação. A máscara de névoa representa cobertura. O Go controla quais registros, eventos e referências são entregues, inclusive após reconexão. A proteção de pixels privados depende da política de entrega do próprio mapa.

Começar com revelar/cobrir retângulos em mundo e máscara derivada. Geometria poligonal, formas com buracos e clipping entram por necessidade. Se cobertura for usada em autorização, sua semântica oficial precisa existir no Go.

O adaptador indexa nós por ID e mantém texturas compartilhadas por asset e variante, respeitando o escopo de acesso. Liberar referências ao remover consumidores. Na troca de cenário, cancelar gesto, efeitos e listeners, liberar recursos e invalidar cargas antigas para impedir anexação tardia. O rascunho é associado ao cenário lógico. Alterações de câmera, prévia, cena, assets ou tamanho invalidam o próximo quadro. Efeitos ativos sustentam quadros enquanto necessário.

| Efeito | Técnica candidata |
| --- | --- |
| Chuva e neve | Partículas locais delimitadas ao viewport. Usar chuva como referência experimental com PixiJS v8 ParticleContainer. |
| Fogo e fumaça | Sprites animados ou partículas ancoradas, com texturas compartilhadas. |
| Neblina | Overlay decorativo de atualização lenta. Shader fica condicionado ao resultado visual. |
| Luz e sombra | Luz localizada decorativa, se necessária. Visão individual, paredes e sombras dinâmicas ficam para evolução. |
| Habilidades | Evento autorizado inicia animação local com parâmetros visuais. O Go resolve o efeito oficial. |

## Comandos, histórico e reconciliação

Capturar estado inicial no começo do gesto. Prévia altera a projeção local. Cancelamento descarta a prévia. Conclusão de edição aplica uma operação tipada ao rascunho. Guardar sua inversa ou valores anteriores e agrupar vários alvos em uma entrada. Undo/redo inicial é por cenário e cobre edições ainda não salvas. Nova edição após undo limpa redo. Salvar envia a versão esperada e aplica a mudança atomicamente no Go. A confirmação avança a base do rascunho. Apresentar é operação independente, permitindo editar outro cenário durante a sessão.

Para o movimento ao vivo, enviar intenção com ID de operação e condição de concorrência apropriada ao alvo. Rejeição remove a prévia pendente. Em atualizações remotas compatíveis, avançar a base. Em conflito, preservar o rascunho e apresentar o conflito. Lacunas de revisão ou reconexão pedem snapshot autorizado e reconciliação das operações pendentes. Mudar posição não deve regravar HP. Undo publicado permanece em avaliação. Se adotado, exige nova autorização, conflito por dado afetado, persistência atômica e retry idempotente.

## Matriz final

Revisões e links de código das fontes abaixo constam na [matriz da pesquisa](engine-research.md#capacidade-licença-e-custo). As licenças listadas referem-se ao código. Assets e dependências transitivas precisam de revisão específica.

| Prioridade | Peça, versão ou revisão | Estratégia, licença, dependência e limite |
| --- | --- | --- |
| Inicial | PlanarAlly `8fdf8f6`, `toolMap` e `activateTool` | Reproduzir técnica de registro. MIT, TS/Vue. Registro próprio elimina dependência do runtime original. |
| Inicial | NexusVTT `9aa8fe6`, `FogGestureEngine` e `TransientDragEngine` | Adaptar trechos isoláveis. MIT, TS/React/SVG. Substituir câmera e filtrar eventos por ponteiro. |
| Inicial | Tableloom `6081380`, `snapAnchor`, `dragDelta`, `hitDrawing`, `objectsInBox` e `RetainedGraphics` | Adaptar helpers MIT após revisão e reproduzir retenção por ID. TS, tipos próprios e Pixi para os gráficos. Escala em metros e semântica da grade ficam internas. |
| Inicial | Atlas `a0eb5c2`, `MAP_POINTER_ROWS`, `TextureCache`, `RenderScheduler` e `fogCoverage` | Referência para despacho, cache e invalidação. AGPL-3.0-only, TS/Pixi. Reproduzir a técnica com política própria. O scheduler original depende de detalhes do Pixi. |
| Inicial | Pixi Viewport `7828ff1`, Viewport e PluginManager | Incorporar se wheel, pinça e arraste passarem. MIT, TS/PixiJS. Fixar versões compatíveis e testar precedência com edição. |
| Inicial | Three Editor `c65560b`, `History.execute` e Excalidraw `597a2c8`, `HistoryDelta` | Reproduzir agrupamento e inversas. MIT, JS/TS, modelos editoriais próprios. O Aether agrupa pelo ciclo do gesto. |
| Durante | Konva `8d36683`, Transformer e Tiled `e165dd4`, ObjectSelectionTool | Reproduzir técnica de alças em tela. Konva MIT/TS/Canvas e Tiled GPL/C++/Qt. Outra árvore gráfica elevaria o custo de coordenadas e input. |
| Durante | Polygon Clipping `82b0ac2` e RBush `e597127` | Incorporar somente se clipping ou busca espacial se justificarem. MIT/JS. Validar precisão e buracos no primeiro, custo de atualização e teste fino no segundo. |
| Durante | PixiJS v8 ParticleContainer | Usar capacidade MIT do renderizador para medir partículas. Verificar propriedades dinâmicas, frame time e repouso. |
| Evolução | Tableloom `6081380`, SceneHistoryStore e testes em sessão | Referência para undo publicado. MIT, TS/SQLite. Adaptar transação, versões e autorização no Go. |
| Evolução | MapTool `5f69317`, VisibilityProblem e Dynamic Fog `55e22b7`, DoorActor | Postergar. AGPL e GPLv3, com Java2D ou CanvasKit/SDK. Técnicas só entram se visão por obstáculos fizer parte do produto. |

## Escolha do renderizador

| Opção | Ganho e custo | Parecer |
| --- | --- | --- |
| PixiJS | Sprites, máscaras, contêineres e câmera especializada. Atlas e Tableloom reduzem o trabalho de descoberta. Alças, gestos e política de recursos ainda exigem engenharia. | Inicial. PixiJS e Pixi Viewport têm código MIT. Validar celular, texturas e custo de efeitos. |
| Three.js | Hierarquia, ortográfica, raycast, gizmos e profundidade. Exige resolver plano de interação, empilhamento e transparência no recorte 2D. | Alternativa se profundidade passar a ser requisito ou se o primeiro adaptador falhar por limitação do renderizador. Código MIT. |
| PixiJS e Three independente | Preserva a composição 2D e permite entrada ou dados 3D quando houver uma entrega concreta. Dois conjuntos de dependências e recursos. | Evolução sob demanda. Medir impacto se as duas superfícies precisarem coexistir. |

## Encerramento da exploração

| Momento | Escolha, alternativa e condição de validação |
| --- | --- |
| Decidir antes | Adotar Pixi inicialmente, com cena lógica independente. O volume de referências 2D justifica a escolha. Three é alternativa reversível. Validar alinhamento, zoom, seleção, pinça e máscara numa cena representativa. |
| Decidir antes | Usar registro explícito e captura por viewport. PlanarAlly, Nexus e Atlas demonstram as peças. Um sistema generalizado de plugins fica para demanda concreta. Testar alça, token e névoa em sobreposição e segundo toque. |
| Decidir antes | Fixar rascunho por cenário, prévia local, estado oficial no Go e apresentação explícita. Começar com undo local. Tableloom evidencia o custo do histórico compartilhado. Testar agrupamento, cancelamento, conflito no save e edição em outra aba. |
| Validar durante | Retângulos com máscara derivada antes de clipping. Testar ocultar/revelar, reconexão, entrega autorizada de assets e ausência de cobertura da cena anterior. |
| Validar durante | Medir hits, texturas, troca de cena, atividade em repouso e chuva em desktop e celular. Validar rejeição do Go, retry e mudanças independentes de posição e HP. Só adicionar cache sofisticado, índice ou upload parcial se a medição justificar. |
| Postergar | 3D integrado, sombras por paredes, undo publicado e plugins externos. Cada item depende de um caso de produto que justifique sua complexidade. |

Primeira fatia: mapa, grade calibrável, câmera e seleção. Seguem régua, arraste e undo local. Depois névoa coletiva e confirmação autorizada. Um efeito de chuva serve para medir renderização e descarte. A proposta permite começar após aprovação dessas fronteiras. A pesquisa não produziu benchmarks.


## Complemento aprovado para 006 (2026-12-06)

FE-021/SYNC-007 definem primeiro editor funcional: camadas/objetos gráficos, mapa/grade, câmera, seleção, transformações, régua, clipboard, abas e save manual incremental. Change Tracker deriva diferenças base→rascunho sem confundir com History; GET snapshot, PATCH lote tipado, command_id e versão, Go transacional. Pixi único adaptador, não instalar Three.js, GraphQL ou WebSocket. Névoa e clima da sequência experimental original ficam para recortes posteriores; não reduzem escopo do produto. Reusar geometria 005, referências fixadas e protótipo próprio conforme pesquisa, revisar licenças e testes. Sem benchmark executado.


## Complemento FE-022 — Transformação única do mapa

Núcleo geométrico TS puro compartilhado 005/006: resolveBackgroundTransform(sceneSize,imageSize,fit). Para dimensões positivas W,H e iw,ih (dimensões naturais validadas, orientação visual consistente), contain usa s=min(W/iw,H/ih), cover usa max, stretch sx=W/iw e sy=H/ih. Largura/altura projetadas iw*sx, ih*sy, deslocamentos (W-largura)/2 e (H-altura)/2. Alinhamento central, origem lógica superior esquerda; clip de imagem no retângulo do cenário, sem recorte físico do arquivo. Contain padrão, espaço excedente vazio; cover recorta visualmente, stretch deforma explicitamente. Mostrar seleção e prévia antes de salvar, sem mudança silenciosa. Grade, coordenadas de objetos, câmera e escala em metros independentes. Usar floats derivados sem arredondar persistência; rejeitar dimensões inválidas, fallback sem alterar configuração. SVG/Canvas e Pixi aplicam mesma transformação; teste de equivalência com paisagem/retrato/quadrado, sem mapa, troca de imagem, resize, zoom/DPR e todos os modos.


## Complemento FE-023 — Simplificação de interação

locked permanece booleano persistido de layer/object, proteção editorial local, não autorização nem precondição de mutação REST do owner. Selecionar, inspecionar e copiar permitido para conteúdo visível bloqueado; edição, transformação, exclusão, inserção/transferência em camada bloqueada impedidas na interação normal até desbloqueio explícito no rascunho. Desbloquear objeto exige camada desbloqueada; desbloquear camada permitido. Histórico aplica inversas de edições anteriormente autorizadas no contexto local, restaurando estado completo sem exigir novo desbloqueio manual; validar invariantes estruturais. Go aceita diferenças consolidadas independentemente de locked anterior, preservando autoridade, versão, escopo, integridade, arquivo e atomicidade. Remover LAYER_LOCKED/OBJECT_LOCKED do contrato 006, não confundir com locks transacionais ou permissões futuras de jogador.

Clipboard Dispatcher único para eventos reais de copy/paste no editor, respeitar foco textual/modal e gestos. Dados lógicos copiados ficam somente em memória por sessão/mundo, com nonce opaco aleatório por cópia; tentar escrever somente marcador em MIME personalizado no evento copy, sem IDs de entidades, URLs ou conteúdo privado. Não exigir permissão de leitura/escrita em background; sem fallback de texto comum contendo marcador. No paste, foco textual mantém comportamento nativo; imagem binária presente tem precedência sobre marcador, inclusive se inválida (rejeitar sem colar objeto antigo); aceitar somente PNG/JPEG/WebP validados e fluxo 004. Sem imagem, marcador exato da cópia atual e escopo vigente permite colar objetos; marcador ausente/desconhecido, texto, URL, HTML ou formato não suportado não insere nada. Não interpretar texto/HTML, não buscar URL remota. Se navegador não preservar marcador, ação explícita Colar objetos usa cópia interna atual; alternativa acessível de importar imagem por input. Não guardar cópia em storage, limpar ao trocar mundo/conta/logout; marcador não é credencial nem autorização. Revalidar assets/destino e permissões; IDs novos, posições relativas preservadas. Testar precedência, fallback, clipboard externo posterior, formato inválido, foco, escopo e navegadores suportados.

Change Tracker deriva diff tipado determinístico base→rascunho; colapsar repetidos e criar+excluir, incluir locked somente se valor final divergir, sem emitir desbloqueio/rebloqueio intermediário. Ordem continua necessária para referências: criar layers antes de objetos, mover/remover objetos antes de layer.delete, IDs novos estritos, sem operação após delete, pelo menos uma layer final, sem cascata. Testar apply(base,batch)=draft normalizado, inclusive objeto inicialmente/finalmente bloqueado com posição alterada e camada bloqueada com conteúdo alterado. History separado; nenhum documento completo, histórico ou bytes no PATCH. Reaplicação após conflito respeita proteção editorial atual e exige decisão explícita, não auto-merge. Save mantém versão, command_id, receipt, congelamento em incerteza e reconciliação.

Tarefas frontend 006: 014 mantém 007,010,012,013 e upload 004 habilitado; 015 depende 002,009–012; 016 depende 003,004,012,015. 014 e 015–016 são ramos independentes; 017/018 convergem. Núcleo/save reconhecem estado provisório de objeto sem asset confirmado e impedem salvar enquanto existir pendência no rascunho, testável com fixtures sem bucket. Não desabilitar esse guard; integração real clipboard/storage obrigatória para aceite final. Validar contrato do Go independentemente do upload quando possível.
