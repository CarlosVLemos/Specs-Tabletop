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

## Resultados da inspeção estática

| Candidato e evidência | Reaproveitamento proposto | Limite observado |
| --- | --- | --- |
| [Tableloom — grade](https://github.com/daeken/Tableloom/blob/HEAD/packages/core/src/scene-grid.ts) e [histórico](https://github.com/daeken/Tableloom/blob/HEAD/packages/core/src/scene-history.ts) | Usar origem, espaçamento e visibilidade como referência para a grade. Considerar versão esperada para alterações concorrentes. Manter a escala em metros independente da opção de limitar movimento. | O arquivo de histórico descreve o contrato de undo/redo. A reversão e a persistência exigem estudo dos fluxos correspondentes. |
| [Three.js Editor — History.js](https://github.com/mrdoob/three.js/blob/dev/editor/js/History.js) e [Excalidraw — history.ts](https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/history.ts) | Agrupar um arraste em uma entrada do histórico. Usar os deltas inversos do Excalidraw como referência para tratar um undo compartilhado como nova operação validada contra o estado atual. | O alcance do histórico está aberto. Se houver undo após publicação, desfazer a posição de um token deve preservar ajustes posteriores de HP. |
| [PlanarAlly — arquitetura](https://github.com/Kruptein/PlanarAlly/blob/HEAD/ARCHITECTURE.md) e [ferramentas](https://www.planarally.io/docs/tools-overview/) | Estudar alinhamento do mapa à grade e desenho da névoa em camada própria. Para revelação manual, avaliar união e diferença de áreas com [Polygon Clipping](https://github.com/mfogel/polygon-clipping). | A triangulação documentada atende visibilidade e iluminação por obstáculos. A névoa acordada no Aether é coletiva. Tokens privados exigem filtragem no Go e pixels secretos continuam acessíveis se a imagem integral for entregue. |
| [Atlas VTT — manifesto 0.22.1](https://github.com/atlas-vtt/atlas-vtt/blob/HEAD/package.json) e [licença](https://github.com/atlas-vtt/atlas-vtt/blob/HEAD/LICENSE) | Estudar a convivência de PixiJS e Three.js e considerar [Pixi Viewport](https://github.com/pixijs-userland/pixi-viewport) para pan, zoom e pinça. O manifesto também declara clipper2-ts, Zustand e zundo. | O manifesto confirma dependências, mas deixa em aberto o papel exato de Three.js e clipper2-ts em cada módulo. Usar o Atlas como referência nesta etapa. Sua licença é AGPL-3.0-only. |
| [Dice Box Three.js](https://github.com/3d-dice/dice-box-threejs#predetermined-outcomes) | Avaliar o pacote MIT como camada visual independente. A API documenta faces predeterminadas, permitindo animar o resultado oficial do Go somente para os destinatários autorizados. | Validar os tipos de dados necessários, o carregamento de assets e a compatibilidade das dependências. A renderização do tabuleiro pode usar outro motor. |
| [Diegesis SDK](https://github.com/diegesisvtt/diegesis-sdk) | Usar a separação entre expressão, avaliação e resultado detalhado para orientar contratos Homebrew. A avaliação oficial pertence ao Go. | O motor TypeScript completo de fichas, efeitos e rolagens amplia o escopo inicial. |
| [Scene Importer](https://github.com/Eppinguin/scene-importer) e [Owlbear Rodeo Dynamic Fog](https://github.com/owlbear-rodeo/dynamic-fog) | Estudar a importação de metadados UVTT/DD2VTT e Foundry junto à imagem como evolução do fluxo de mapas. | Paredes importadas representam geometria. Uma porta que leva a outro cenário tem vínculo próprio no Aether. Scene Importer é GPL-3.0 e serve de referência para o fluxo. |
| [MapTool](https://github.com/RPTools/maptool) e [NexusVTT](https://github.com/joelmale/nexusVTT/tree/HEAD/apps/vtt) | Consultar MapTool para régua, visibilidade e propriedades de tokens, e NexusVTT para interações específicas do editor React. | MapTool usa Java e AGPL-3.0. O aplicativo MIT do NexusVTT integra contratos e serviços do próprio monorepo. A inspeção se concentrou nas referências públicas e manifestos. |

[RBush](https://github.com/mourner/rbush) fica condicionado a evidência de custo na seleção espacial. [Honeycomb](https://github.com/flauwekeul/honeycomb) faz sentido se grade hexagonal entrar no escopo. [Three.quarks](https://github.com/Alchemist0823/three.quarks) deve ser avaliado com um efeito concreto no componente que usar Three.js. [Red Blob Games](https://www.redblobgames.com/articles/visibility/) permanece como referência para visibilidade por obstáculos.

### Hipótese a validar

PixiJS parte como candidato ao tabuleiro pelo reaproveitamento da câmera 2D. Three.js é candidato a efeitos integrados e a experiências 3D separadas, como a entrada no mundo e a animação de dados. A comparação proposta acima deve usar a mesma cena com grade deslocada, arraste, undo, revelação parcial de uma sala e chuva. Incluir toque em celular e acompanhar precisão de seleção, tempo de quadro, consumo em repouso e esforço de integração.

A pesquisa foi estática. Foram consultados contratos de grade e histórico, implementações de undo/redo, arquiteturas, manifestos e documentação. A execução dos candidatos, a inspeção linha a linha dos renderizadores de névoa, a revisão das licenças de código e assets selecionados e a fixação de revisões para eventual integração seguem pendentes.
