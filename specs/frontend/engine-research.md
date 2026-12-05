# Aether — Referências para a engine do tabletop

**Data:** 2026-12-05  
**Estado:** referência de pesquisa aprovada. Renderizador, dependências e estratégias de integração em avaliação.

## Objetivo

Construir o núcleo do tabletop com os contratos do Aether e aproveitar soluções abertas para capacidades específicas. As opções incluem usar uma biblioteca especializada, adaptar um trecho com licença compatível ou estudar uma implementação para orientar uma solução própria. A separação entre núcleo TypeScript, renderização e interface React segue [FE-004](README.md#fe-004--domain-based--layered).

A pesquisa parte de um mapa importado com grade, câmera superior com zoom e deslocamento, ferramentas de edição do mestre e névoa coletiva. O backend Go mantém a autoridade sobre ações compartilhadas e entrega a cada participante apenas os dados que ele pode receber. A máscara gráfica representa a névoa na tela.

## Referências de tabletop

| Projeto | O que investigar | Integração candidata |
| --- | --- | --- |
| [Tableloom](https://github.com/daeken/Tableloom) | Núcleo, ferramentas, camadas e undo/redo. Começar pela separação do core e verificar como os comandos entram no histórico. | Estudo de arquitetura e avaliação de trechos isolados. |
| [PlanarAlly](https://github.com/Kruptein/PlanarAlly) | Névoa, máscaras, iluminação e visibilidade com obstáculos. | Referência para geometria e apresentação da névoa. |
| [MapTool](https://github.com/RPTools/maptool) | Bloqueio de visão, régua e ferramentas de edição. | Referência de comportamento e algoritmos. |
| [Atlas VTT](https://github.com/atlas-vtt/atlas-vtt) | Integração PixiJS, divisão entre renderização de tokens e névoa e ciclo de vida de assets. | Estudo arquitetural. Licença AGPL indicada no levantamento inicial, a conferir na revisão estudada. |
| [NexusVTT](https://github.com/joelmale/nexusVTT) | Editor de cenários e integração de ferramentas gráficas com React. | Referência de interação e organização de componentes. |

## Capacidades reutilizáveis

| Capacidade | Referência | Fronteira no Aether |
| --- | --- | --- |
| Zoom, pan e gestos | [Pixi Viewport](https://github.com/pixijs-userland/pixi-viewport) | Adaptador de viewport, condicionado à adoção de PixiJS. |
| Seleção e transformação | [Excalidraw](https://github.com/excalidraw/excalidraw) e [Three.js Editor](https://threejs.org/editor/) | Estudar seleção múltipla, alças e inspetor. Comandos continuam expressos em coordenadas lógicas. |
| Busca espacial | [RBush](https://github.com/mourner/rbush) | Consultar objetos candidatos sob o ponteiro ou dentro de uma seleção. Avaliar conforme a escala observada. |
| Operações de névoa | [Polygon Clipping](https://github.com/mfogel/polygon-clipping) | União e diferença de polígonos caso a representação escolhida seja poligonal. |
| Visibilidade por obstáculos | [Red Blob Games](https://www.redblobgames.com/articles/visibility/) | Referência de geometria. Visão individual permanece fora dos acordos atuais de névoa coletiva. |
| Partículas e efeitos | [Three.quarks](https://github.com/Alchemist0823/three.quarks) | Efeitos locais, condicionado à adoção de Three.js no renderizador que os exibe. |
| Animação de roladas | [Dice Box](https://github.com/3d-dice/dice-box) | Investigar se a animação consegue representar o resultado oficial do Go. |
| Expressões de dados | [Diegesis SDK](https://github.com/diegesisvtt/diegesis-sdk) | Referência para sintaxe e avaliação. Verificar aderência às regras homebrew e à execução oficial no backend. |

## Como comparar Three.js e PixiJS

Usar a mesma cena e a mesma sequência de operações nos dois protótipos quando o estudo avançar. Carregar mapa e grade, testar seleção, arraste, zoom sob o ponteiro, revelação de névoa e um efeito animado. Conferir precisão após zoom e deslocamento, interação por toque, estabilidade do tempo de quadro, consumo com a cena parada e complexidade para integrar e manter cada ferramenta. A entrada imersiva em 3D segue como [ideia de evolução](../ideas.md) e pode ser avaliada independentemente do tabuleiro.

Começar pelo Tableloom para estudar ferramentas e histórico, e pelo PlanarAlly e Atlas VTT para mapear alternativas de névoa. Com isso, identificar quais capacidades dependem do renderizador e quais podem ser reaproveitadas nas duas opções.

## Registro para aprofundamento

O levantamento anterior foi preliminar. Para cada candidato aprofundado, registrar capacidade, URL e commit ou versão, arquivos relevantes, licença do código e dos assets, dependências transitivas, modo de reaproveitamento, custo de integração, evidência em protótipo e decisão. MIT, BSD e Apache-2.0 são pontos de partida para avaliação, preservando os avisos exigidos. Revisar as obrigações de copyleft e eventuais condições de uso em rede nas versões consideradas. Para código sem licença identificada, obter autorização antes de copiar.

Permanecem pendentes a inspeção dos arquivos por revisão, a validação das licenças para as partes selecionadas e os resultados comparativos de integração e desempenho.
