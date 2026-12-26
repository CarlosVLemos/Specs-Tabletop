# Consolidação funcional — 009 Modo de sessão e experiência de mestragem

**Data:** 25/12/2026.  
**Estado:** recorte conceitual aprovado pelo responsável (três etapas e decisões D01–D14); publicação documental na main autorizada. Não é spec executável, plano de implementação, homologação ou autorização de execução.

## 1. Objetivo e mudança de recorte

Viabilizar a primeira partida experimental conduzida pelo mestre, com preparação, improvisação, apresentação e consulta de RPG confortáveis, preservando o trabalho 001–008. A investigação inicial considerava multiplayer ativo; o responsável decidiu expressamente postergá-lo. A 009 é uma única entrega compartilhada de integridade, experiência e modo sessão, predominantemente frontend, com fundação persistente no Go. A meta de 29/12/2026 inclui deploy e partida experimental, sem reduzir aceite, segurança ou integridade para cumprir a data.

O mestre permanece autoridade narrativa; nenhuma regra específica de RPG é obrigatória. O mundo é persistente, único e independente de partidas. A sessão NÃO duplica cenários, atores, habilidades ou recursos. A primeira entrega não inclui ingresso de jogadores, credenciais temporárias, delegação, comandos de convidados, chat multiplayer, WebSocket nem presença remota. As decisões de produto e arquitetura sobre futuras sessões compartilhadas permanecem válidas como evolução, não como requisito desta entrega.

## 2. Três etapas aprovadas

| Etapa | Escopo |
| --- | --- |
| I — Confiança na ferramenta | Integridade editorial/RPG, correção do resize e ciclo gráfico, estados pendentes, consultas, fronteira de produção, segurança e regressões das auditorias. |
| II — Experiência do mestre | Ferramenta contextual, cursores, régua, navegação, fichas e bibliotecas, painel do mundo, ações rápidas, feedback e decomposições localizadas. |
| III — Modo sessão | Sessões persistidas, apresentação local independente, HUD, consulta/edição operacional, névoa, notas, turnos e histórico por sessão. |

Os problemas P0 que podem causar operações indevidas ou perda de trabalho precedem a ampliação funcional. Ordem de execução e dependências específicas serão estabelecidas nas specs executáveis, posteriormente. Homologar incrementalmente e integrar 008/009 antes da disponibilização.

## 3. Decisões aprovadas D01–D04 — Fundação operacional

### D01 — Ciclo de vida

- Uma sessão ativa por mundo, controlada exclusivamente pelo mestre proprietário autenticado. Possui título, datas de início e encerramento, estado, cenário apresentado e participantes (atores existentes, não contas). Definir cenário inicial ao abrir.
- Iniciar, pausar, retomar e encerrar; uma sessão pausada continua reservando a exclusividade de sessão em andamento. Não há expiração automática ou limite temporal neste recorte. A partida pode ser retomada após sair do modo sessão ou recarregar.
- Manter consulta de sessões anteriores, notas e acontecimentos oficiais; encerrar não reseta posições, recursos, cenário ou cadastros. O mestre pode trabalhar no mundo sem sessão ativa. Regras de edição de metadados/histórico após encerramento e ciclo de vida de arquivamento/exclusão serão detalhadas no contrato.
- Convites, limite de convidados e tempo de acesso pertencem à evolução multiplayer; não criar estruturas antecipadas.

### D02 — Três modos

| Modo | Finalidade | Capacidades |
| --- | --- | --- |
| Estúdio | Preparar o mundo | Edição estrutural completa, camadas, configuração, histórico e salvamento explícito conforme 006–008. |
| Sessão | Conduzir a partida | Manipular personagens e objetos, inserir imagens, redimensionar/rotacionar, ajustar recursos, consultar fichas, habilidades, rolagens, mudar cenário, turnos, névoa e notas; acesso rápido a regras/arquivos. |
| Apresentação | Compartilhar uma janela local | Tabuleiro e informações autorizadas de exibição, sem painéis administrativos, notas privadas, fichas privadas, rolagens secretas ou elementos ocultos. Somente leitura. |

A apresentação abre em janela/aba independente do mesmo navegador/dispositivo, sincronizada localmente, para compartilhamento de tela externo (ex.: Discord). Não é link público, não cria participante remoto e não depende de WebSocket. Mestre escolhe o cenário apresentado; trocar esse cenário não teleporta ou altera automaticamente a localização dos atores. Fechar a janela de apresentação não encerra a sessão. Permitir recarregar e recuperar a visão confirmada. Reutilizar a mesma Aether Engine, não criar outro renderizador nem duplicar o editor. A identidade visual original do Aether deve ser preservada.

### D03 — Operações e persistência

Estúdio mantém rascunho, aviso de alterações não salvas e save manual incremental. No modo sessão, operações duráveis concluídas são confirmadas automaticamente, não por frame:
- Movimento ao soltar, transformação ao concluir gesto, inclusão/remoção de objeto ou token e imagens quando recursos e referências estiverem prontos.
- Atualização de recursos, habilidades e rolagens oficiais continua imediata conforme 007/008.
- Gesto de névoa e marcação persistível ao concluir; notas com salvamento automático após edição estabilizada.
- Câmera, zoom, seleção, prévias, tamanho de painéis e preferências estritamente locais não alteram documento oficial.
- Estados pendente, confirmado, rejeitado e incerto distinguíveis; recuperar intenção equivalente sem duplicar efeitos; não anunciar persistência antes da resposta oficial. Falha não descarta trabalho nem aplica efeito RPG parcial. Operações conflitantes entre Estúdio e Sessão não podem sobrescrever mudanças confirmadas silenciosamente.

### D04 — Undo/redo

Preservar undo/redo editorial e espacial também no modo sessão, incluindo movimento, transformação, inserção/exclusão, névoa e marcações conforme operação aplicável. Quando o efeito já estiver persistido, desfazer/refazer é nova intenção de alteração do estado atual, autorizada, versionada e reconciliada. Conflito exige resolução explícita; não reverter estado de terceiros por snapshot antigo. Não apagar, reexecutar ou editar acontecimentos RPG, restituir custos, reverter rolagens ou desfazer ajustes oficiais de ficha implicitamente. Mestre pode realizar ajustes RPG independentes.

## 4. Decisões D05–D08 — Experiência e HUD

### D05 — Uma ferramenta principal contextual

Unificar Seleção e Navegação em uma única ferramenta/entrada visual; não exigir alternância constante para movimentar personagem e promover pan. Refinamento pontual de FE-024; preservar as ferramentas especiais de régua manual, desenho, borracha e acrescentar névoa conforme contexto. Reutilizar gerenciador de ferramentas e captura de ponteiro.

| Interação | Comportamento |
| --- | --- |
| Clique sobre objeto | Seleciona; feedback explícito se bloqueado ou indisponível. |
| Arrastar objeto editável | Move; seleção e movimentação no mesmo gesto. |
| Arrastar fundo | Pan da câmera, sem modificar cenário. |
| Clique em fundo | Limpa seleção ou seleciona mapa conforme edição contextual. |
| Duplo clique no token | Abre ficha/resumo contextual, preservando a sessão. |
| Shift + clique / arraste no fundo | Alterna seleção / seleção em caixa. |
| Alças de transformação | Redimensionar/rotacionar; alça de canto proporcional por padrão, opção de modo livre existente. |
| Scroll | Zoom; conservar pinça, toque, cancelamento e foco. |
| Botão central / espaço + arraste | Pan temporário compatível com atalhos existentes. |
| Botão direito | Menu contextual no ponto clicado. |
| Esc | Cancela gesto, posicionamento ou seleção aplicável. |
| Ctrl+S | Salva no contexto quando aplicável; não interceptar indevidamente foco/atalhos nativos. |

Cursores dinâmicos coerentes com prioridade de hit test: fundo navegável, pan ativo, objeto movimentável, objeto bloqueado, alças por direção, rotação, régua/desenho, inserção e destino inválido. Clique sem arraste em alça não modifica o mapa. Snap independente de visibilidade da grade, uniforme entre inserção, movimento e colagem. Seleção administrativa de objetos ocultos pela estrutura não implica seleção interativa gráfica; informar bloqueios. Não duplicar autoridades de ponteiro.

### D06 — Régua automática informativa

Aproveitar a régua existente durante arraste de personagem; ativada por padrão, com alternância rápida. Mostrar em metros a distância direta entre origem e destino efetivo (snap considerado), usando escala existente, sem contabilizar trajetória acumulada ou restringir movimento. Em multisseleção ancorar no elemento arrastado, sem alterar regras de deslocamento. Preferência para objetos decorativos pode ser distinta; manter régua manual. Preservar leitura e evitar sobreposição de nome, recursos, resultado e distância. Controle de orçamento de movimento por metros/turno fica fora da primeira entrega.

### D07 — HUD de participantes independente de conexão

Mestre seleciona manualmente instâncias persistidas participantes (PJ/NPC conforme sua escolha), reordena e remove do HUD sem excluir atores; associação por sessão, independente de cenário apresentado. Mostrar retrato, barras, condições e marcadores; clicar abre ficha, ações rápidas e habilidades favoritas autorizadas do próprio contexto. Localizar/centralizar token no cenário atual; indicar ausência ou outros cenários sem teleportar. Permitir ocultar/recolher HUD; configuração e estado persistem. Não confundir todas as instâncias visíveis no mapa com integrantes do grupo. Ao atingir zero no recurso configurado como vida, retrato fica em cinza com X vermelho; não bloquear automaticamente movimento ou habilidades. Não impor regra de morte, dano ou cura.

### D08 — Recursos Homebrew

Vida e energia são vínculos explícitos a características/recurso configuráveis, não busca por nome nem atributos obrigatórios. Configuração padrão do mundo, com personalização por personagem quando necessária. Sem recurso associado ou limites adequados, representar ausência honestamente; não criar valores fictícios, dividir por zero ou modificar ficha para atender HUD. Ajustes rápidos de recurso reutilizam condições, limites, versões e comandos oficiais da 007; os valores propostos (-1, -5, +1, +5) são atalhos visualizáveis, não regra obrigatória de jogo. Configuração de cores conforme acordos anteriores.

## 5. Decisões D09–D12 — Ferramentas da partida

### D09 — Névoa manual

Estado persistente por cenário, independente da sessão; mestre pode restaurar totalmente ocultação e revelar tudo. Ativar/desativar, pincel circular de tamanho ajustável, região retangular, revelar e reocultar, limpar/restaurar e controle da opacidade na visão administrativa. A apresentação deve ocultar as regiões cobertas, sem mostrar o conteúdo por transparência ou interação. Névoa e visibilidade dos objetos são controles distintos. Preservar zoom, pan, escala, coordenadas e undo/redo. Sem line of sight, luz dinâmica, obstáculos, raycasting, visão por personagem ou revelação automática. Não vender máscara visual como proteção criptográfica de pixels; ver SEC-010 e consolidação técnica.

### D10 — Notas

Notas da campanha ligadas ao mundo; notas da sessão ligadas à partida, identificada por título/data. Texto simples, edição dedicada no painel direito da sessão e bloco de notas rápidas no mundo. Autosave com debounce, indicador de estado de salvamento, consulta anterior e edição das notas após encerramento conforme autorização. Preservar rascunho em falha/saída insegura. Sem HTML arbitrário, editor rich text, documentos aninhados, IA ou referências automáticas. Notas privadas nunca integram apresentação.

### D11 — Organizador manual de turnos

Mestre define/reordena atores (participantes e NPCs relevantes), inicia/encerra organização e avança conforme controle manual; visualizar rodada e ator atual; persistir ordem, rodada, posição e estado para retomada. A referência visual aprovada é a barra vertical de retratos empilhados de Black Clover Mobile (imagem fornecida pelo responsável), com leitura sequencial e posição atual destacada, próximos atores distinguíveis e indicador de ordem/rodada. Adotar uma interpretação visual própria do Aether: identidade Old School MMORPG, retratos provenientes dos atores do mundo, marcadores e bordas próprios, legibilidade em diferentes tamanhos e lista rolável se necessário. Não copiar personagens, elementos gráficos, layout pixel a pixel, cores proprietárias ou mecânica da referência. A barra pode ser recolhida; controles do mestre acessíveis por teclado/botões, não depender de arraste. Nada de iniciativa automática, bloqueio automático de ações, regras de mobilidade, duração de efeitos ou jogador encerrando turno neste recorte sem convidados. O contrato deve definir efeitos de remover/reordenar ator atual e avanço ao fim da lista, sem perda de estado.

### D12 — Histórico

Reutilizar communication.rpg_events da 008; contexto de sessão opcional em ações oficiais quando aplicável. Histórico geral por mundo preservado, filtro por sessão, lista leve paginada e detalhe sob demanda. Operações sem sessão continuam válidas. Manter conteúdo histórico imutável, revelação autorizada, segredo, resultado original e recibo. Não criar um segundo histórico RPG nem exigir associação retroativa de acontecimentos antigos. Apresentação exibe somente resultados públicos/revelados autorizados e nunca os secretos; não usar filtro apenas de CSS.

## 6. Experiência de gerenciamento aprovada na discussão das três etapas

- **Visão geral do mundo:** painel operacional para iniciar/retomar sessão ou último cenário; 3–5 recentes como referência de interface, atalhos a atores/habilidades/regras/arquivos e notas de campanha; favoritos e contadores com dados existentes, sem criar consultas redundantes. Contagens agregadas e localização de todas as instâncias somente se justificado por necessidade e contrato.
- **Navegação:** paleta Ctrl+K simplificada, escopada ao mundo atual, usando navegação e consultas canônicas, não motor global de busca. Consultar regras e arquivos no Estúdio/Sessão por painel ou aba independente sem desmontar o cenário. Preservar atalhos e foco.
- **Fichas:** URL representa kind, actor, tab e filtros relevantes via parâmetros, deep link validado por escopo, recarregamento e múltiplas abas; não carregar rascunho, segredo, credencial ou dado privado na URL. Guardas de navegação coordenam edições das seções. Consulta e criação de tokens sem sair do contexto; miniaturas, enquadramento, ator persistido/provisório inequívocos.
- **Dock:** resumo compacto da última rolagem oficial disponível no inspetor em vez de impor split vertical nesta entrega; separar visualmente configuração editorial de identidade/atributos/recursos/condições/habilidades. Preservar estado e intenções ao alternar ou recolher. Localizar tokens do cenário, centralizar câmera, ajustes rápidos de recursos e habilidade favorita em contexto autorizado. Visibilidade de apresentação como ação explícita do mestre. Split vertical detalhado fica refinamento opcional.
- **Definições/instâncias:** relação clara na UI; reutilizar operações de criação/duplicação/distribuição, clonagem numerada para inserção coletiva se compatível com as regras vigentes; não inferir geração de várias instâncias ao copiar token persistido. Contagem de instâncias e respectivos cenários a avaliar, não criar endpoint por antecipação.
- **Feedback e salvamento:** substituir confirmações nativas recorrentes por Dialog/ConfirmAction e mensagens contextuais, com foco seguro; não eliminar alertas acessíveis role=alert ou proteção nativa beforeunload necessária. Apenas alterações/intenções reais justificam aviso; não avisar por câmera, layout, seleção ou preferência visual equivalente à base. Padronizar Ctrl+S onde aplicável. Conservar rascunho em memória ao alternar seção, ou confirmação explícita para descartá-lo.

## 7. Decisões D13–D14 — Integridade e qualidade

D13: coordenar proteção e persistência de fichas por seções, inclusive edições em atributos/recursos e intenções RPG. Preservar rascunho na navegação interna ou exigir confirmação de descarte; evitar storage persistente indiscriminado de dados privados. A identidade da intenção e o estado incerto permanecem preservados conforme 008. Corrigir falsos positivos de dirty por equivalência semântica; preservar avisos necessários de saída.

D14: corrigir bugs e violações de contrato comprovados por inspeção, reduzir trabalho redundante comprovado, investigar impactos/hipóteses antes de otimizações sistêmicas. Priorizar segurança, consistência, desempenho perceptível e reuso. Decompor incrementalmente responsabilidades coesas; não impor limite artificial de linhas, duplicar abstrações, reescrever engine, trocar stack ou adicionar dependências sem justificativa. A [consolidação técnica](consolidacao-tecnica-009-modo-sessao.md) registra as duas auditorias e a trilha de validação.

## 8. Fora do recorte e critérios para primeira partida

Fora: multiplayer remoto, convites, delegação, chat, presença, contas de jogador, sincronização distribuída, GraphQL, combate automatizado, movimento obrigatório por metros, fog dinâmica/iluminação, editor colaborativo, nova engine, reescrita integral, áudio e reproduções de interfaces/arte de jogos existentes.

Jornada a verificar na futura homologação: preparar mundo, iniciar/retomar sessão, selecionar participantes e cenário, mover/transformar/adicionar personagens e imagens, consultar ficha, regras e arquivos, rolar/ativar e ajustar recursos, registrar notas, organizar turnos, revelar/ocultar mapa, apresentar janela local sem informação privada, recuperar sessão após F5, encerrar sem perder estado. Corrigir regressões e validar 008 conjunta, inclusive gate e produção. Nenhum resultado dinâmico é declarado por esta consolidação.

## Referências

- [Constituição](constitution.md), [frontend](frontend/README.md), [backend](backend/README.md), [sincronização](architecture/sync-decisions.md), [segurança](architecture/security-decisions.md).
- [006 e checkpoint](checkpoint-006-homologacao.md), [007 funcional](consolidacao-funcional-007-atores.md), [007 técnica](consolidacao-tecnica-007-atores.md), [008 funcional](consolidacao-funcional-008-habilidades-e-dados.md), [008 técnica](consolidacao-tecnica-008-habilidades-e-dados.md), [auditoria cruzada 008](auditoria-cruzada-008-habilidades-e-dados.md).
- Decisões da discussão de abertura 009 em 25/12/2026, três etapas, D01–D14 aprovadas; referência visual de turnos fornecida pelo responsável. As estimativas são preliminares, não SLA ou autorização de execução.
