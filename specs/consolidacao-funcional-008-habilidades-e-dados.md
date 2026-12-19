# Consolidação funcional — 008 Habilidades e dados

**Data:** 19/12/2026.  
**Estado:** consolidação das 30 discussões e dos oito refinamentos conceituais aprovados pelo responsável, aprovada para registro no planejamento oficial. Não é spec executável, DDL, autorização de implementação ou publicação. Complementada pela [consolidação técnica](consolidacao-tecnica-008-habilidades-e-dados.md).

## 1. Objetivo e fronteira

Permitir que o mestre cadastre habilidades reutilizáveis ou exclusivas, as associe aos atores, configure custos e expressões, realize rolagens avulsas ou vinculadas e consulte o histórico oficial. O Aether automatiza cálculo e consumo configurado, não as regras do RPG. Nenhum atributo, recurso, categoria ou habilidade mecânica é obrigatório. O mestre interpreta resultados, condições narrativas e consequências.

Nesta entrega, apenas o mestre opera funcionalidades oficiais; o controle delegado a jogadores, sessões e compartilhamento em tempo real permanecem futuros. Os casos de uso não devem pressupor uma sessão RPG existente.

## 2. Biblioteca, propriedade e organização

- **Modelo de mundo:** habilidade reutilizável, cadastrada na biblioteca do mundo. Não é diretamente ativável.
- **Habilidade de definição:** cópia associada a um ator-modelo ou criada exclusivamente nele. Serve como configuração para futuras instâncias.
- **Habilidade de instância:** cópia independente, ou habilidade exclusiva criada diretamente na instância. É a entidade utilizável nas ações oficiais.
- Atribuir a partir da biblioteca cria cópia com identidade própria e origem rastreável. Instanciar a definição copia suas habilidades e remapeia as referências para as características da instância. Não há herança dinâmica nem propagação automática.
- Nome obrigatório; descrição livre; ícone opcional nativo ou da biblioteca de assets; categoria opcional, grupo opcional, ordem e favorito para organização. Reutilizar a galeria, sem upload ou armazenamento próprio do módulo.
- Categorias iniciais Ativa, Passiva e Narrativa, personalizáveis por mundo. São títulos de cadastro, não classes de regra. A habilitação de ativação é configuração independente da categoria; nenhuma categoria tem consequências implícitas.
- Grupos personalizados de um nível organizam as habilidades por proprietário, sem comportamento mecânico; não criar árvore, regras de precedência ou efeitos por grupo. Permitir busca, filtros, ordenação e conteúdo sem grupo.
- Edição, duplicação, arquivamento e restauração preservam independência. Modelo arquivado não admite novas atribuições; cópias anteriores não mudam. Excluir um modelo não exclui cópias; a origem pode ficar ausente. Arquivar habilidade atribuída impede seu uso oficial, sem alterar histórico. Excluir habilidade não exclui acontecimentos anteriores. Excluir grupo move conteúdo para sem grupo; excluir categoria usada exige reclassificação explícita para outra categoria ou sem categoria.

## 3. Custos, ativação e características

Uma habilidade pode ter zero ou mais custos, cada qual associado a um recurso identificável no contexto do ator. Custos são inteiros positivos; ausência de custo é representada por nenhuma cobrança, não por valor negativo. Custos não regeneram recursos. Evitar múltiplas cobranças ambíguas do mesmo recurso: representar um custo total por recurso.

A associação permite ao mestre ajustar referências incompatíveis. A interface apresenta referências resolvidas, ausentes e incompatíveis. Ações explícitas permitem adicionar característica necessária, substituir referência por característica compatível, alterar/remover requisito ou cancelar. Não criar nem associar características silenciosamente com base no nome. Se a resolução de referências ou a atribuição falhar, nenhuma parte da operação é persistida. Edições de definição ou instância preservam sua independência.

- Política rígida: a ativação só é aceita se todos os custos puderem ser descontados integralmente respeitando os limites. Não aproveitar a política de saturação/clamp do ajuste manual para pagar parcialmente.
- Política flexível: permitir extrapolação quando configurada no recurso, com aviso. Sem limite significa não criar um limite artificial de RPG; limites técnicos de representação continuam aplicáveis.
- O mestre pode dispensar explicitamente o conjunto de custos de uma ativação, sem alterar a configuração da habilidade. Registrar a dispensa no histórico.
- Aplicar custos uma única vez por ativação, não por expressão, dado ou token. Verificar todos os custos e referências antes de confirmar.
- Atribuições, tipo e exclusão das características referenciadas devem respeitar a integridade da 007; alterar nomes não quebra referências estáveis.

## 4. Expressões e rolagens

A habilidade aceita zero ou mais expressões nomeadas, em ordem escolhida pelo mestre. Seus nomes (Ataque, Dano, Cura etc.) não conferem comportamento automático. A habilidade pode ser puramente narrativa; quando sua ativação estiver habilitada, é possível registrá-la mesmo sem expressões.

| Operação | Custos | Histórico |
| --- | --- | --- |
| Ativar habilidade habilitada de instância persistida | Todos, uma vez, salvo dispensa explícita | Um evento |
| Rolar uma expressão individual de habilidade | Nenhum; não constitui nova ativação | Um evento |
| Rolar expressão avulsa | Nenhum | Um evento |
| Validar expressão | Nenhum; não lança dados | Nenhum |

Uma expressão avulsa pode ser independente de ator, ou associada a uma instância persistida. Uma expressão individual não aplica efeitos e não repete custos já consumidos. Arquivamento impede uso oficial da habilidade; rolagem avulsa independente continua disponível. Habilitar/desabilitar ativação completa é configuração distinta da organização por categorias.

### Sintaxe de produto

| Expressão | Significado |
| --- | --- |
| `d100`, `1d100` | Um dado de cem faces |
| `2d100` | Soma de dois dados |
| `2#100` | Dois resultados independentes de d100 |
| `1d100 + 10` | Modificador constante |
| `1d100 + @força` | Valor corrente do atributo numérico |
| `3#20 + @força` | Mesmo modificador para cada resultado independente |
| `3#20 + 1d6` | Um d6 compartilhado, somado a cada resultado |
| `3#20 + 2#100` | Rejeitada; sem regra implícita de emparelhamento |
| `(5 / 2) * 2` | Resultado 5; truncamento só ao final |

Operações aritméticas: soma, subtração, multiplicação, divisão, parênteses e sinal unário. Dados de faces positivas genéricas. Entradas numéricas inteiras; sem números decimais. Resultados oficiais inteiros, truncados em direção a zero somente no final, separadamente para cada resultado independente. Divisão por zero rejeita a operação, inclusive se surgir aleatoriamente; não persistir efeitos parciais nem repetir silenciosamente a rolagem.

A sintaxe amigável oficial de atributo usa @. A interface permite buscar atributos numéricos pelo nome, com acentos e espaços, distinguindo nomes duplicados. Internamente, o vínculo é estável e independe de renomeações. Atributos textuais continuam disponíveis para fichas, mas não são operandos numéricos.

Uma operação possui no máximo um contexto de ator. Mestre seleciona o token ativo ou a instância persistida apropriada; tokens diferentes de uma instância representam o mesmo estado. O seletor de @ exibe o contexto e os atributos autorizados. Futuramente o jogador poderá usar o ator delegado; não implementar referência arbitrária a outros atores.

## 5. Histórico, autoridade e privacidade

O resultado retornado pelo backend após commit é a fonte oficial. Uma tentativa que falha não consome recursos nem cria resultado oficial. Reenvio da mesma intenção confirmada recupera o resultado original, sem lançar novamente ou descontar novamente.

Registrar no mundo: tipo de operação, emissor, data, contexto de cenário quando houver, identidade e nome histórico do ator/habilidade/expressão, expressão original, valores dos atributos utilizados, dados individuais, resultados finais, custos previstos e efetivamente aplicados, dispensa e visibilidade. Um evento por operação, contendo todas as expressões de uma ativação.

O histórico não depende de a habilidade/ator ainda existir. Alterar o cadastro não altera o acontecimento. O histórico de RPG é distinto do histórico editorial, do estado atual da ficha e dos recibos técnicos.

O mestre escolhe rolagem pública (compartilhável com participantes autorizados quando existirem) ou secreta (restrita ao mestre autorizado). Pública não significa acesso pela internet. Pode revelar uma rolagem secreta posteriormente, preservando o resultado e a visibilidade inicial; registrar autor e momento da revelação. Não permitir reocultação pelo mecanismo de revelação. Não expor segredos em consultas, logs, overlays ou respostas de replay não autorizadas.

Consultar histórico paginado em ordem estável, com detalhes sob demanda. Não remover automaticamente acontecimentos por idade ou quantidade nesta entrega.

## 6. Experiência no frontend

### Administração e ficha

- Biblioteca de habilidades na administração do mundo, com ações de cadastro, organização e atribuição. Usar componentes e design system existentes.
- Editor de habilidades: informações principais, custos repetíveis, expressões nomeadas e organização. Seletor de recurso/atributo compatível, validação pelo backend e feedback nos campos.
- Ficha de definição ou instância: lista agrupada de habilidades, cartão compacto com ícone, nome, descrição expansível, custos e expressões. Configuração e leitura distintas da ativação.

### Estúdio

- Painel lateral contextual com inspetor e rolagens/histórico; não obrigar o mestre a sair do tabletop.
- Seleção de token/ator, entrada de expressão avulsa com autocomplete @, seletor de visibilidade e confirmação quando houver dispensa de custo. Não criar chat completo nesta entrega.
- Acionar habilidade diretamente no contexto da ficha/inspetor; acionar expressão individual sem novo consumo de recursos.
- Exibir estado pendente, falhas e resultados confirmados. Resultado detalhado permanece consultável no histórico.
- Resultado visual próximo/acima do token de origem, em projeção de tela, temporário e discreto, sem bloquear interação. Se houver múltiplas representações do ator, usar o token contextual; não duplicar a mesma ação nem apresentar resultado secreto a destinatários indevidos. Sem token aplicável, apresentar no painel.
- Preservar biblioteca inferior retrátil, câmera, zoom, pan, seleção e ferramentas da engine; não introduzir motor 3D de dados.

### Editor e estado oficial

Atores provisórios admitem edição e validação da configuração, mas não ativação ou rolagem oficialmente associada. A materialização de ator e suas habilidades integra o salvamento editorial consistente da 007. Descartar rascunho não cria registros. Atores persistidos usam estado oficial, não valores de uma prévia editorial. Undo/redo do editor não reverte resultado de RPG, restitui custos nem elimina eventos; o mestre pode realizar ajustes oficiais independentes.

## 7. Evolução numérica da 007

A decisão explícita sobre inteiros substitui a candidatura NUMERIC(15,4) para atributos numéricos e recursos: valores iniciais, correntes, mínimos, máximos, custos e modificadores passam a ser inteiros. Atributos textuais continuam existindo. Não altera coordenadas, escala, rotação, grade ou demais grandezas geométricas da engine.

A emenda deve ser registrada e validada antes de depender dela na 008. Valores fracionários existentes não podem ser arredondados silenciosamente. O formato de transporte e a amplitude técnica serão detalhados na emenda.

## 8. Fora de escopo

Sistema de combate, efeitos automáticos, aplicação de dano/cura, bloqueios por turno, iniciativa, macros ou scripts, referências entre vários atores, aleatoriedade adaptativa, chat completo, sessão/controle delegado de jogador, WebSocket, sincronização em tempo real, motor 3D, particionamento/arquivamento automático, Event Sourcing. Preparar fronteiras reutilizáveis não significa implementar essas evoluções.

## 9. Validação funcional esperada

Demonstrar independência das cópias; personalização sem consequência mecânica; ativação sem custo/sem dados e com múltiplas expressões e custos; rejeição atômica por insuficiência ou erro de cálculo; dispensa auditável; rolagem individual gratuita; remapeamento explícito; renomeação estável; truncamento final; replay sem repetição; privacidade e revelação; histórico após exclusão; separação editorial/provisório; integração visual sem estado oficial duplicado. Testes e critérios numerados pertencem às futuras specs executáveis.

## Fontes e precedência

- [Constituição](constitution.md), [consolidação funcional 007](consolidacao-funcional-007-atores.md), [consolidação técnica 007](consolidacao-tecnica-007-atores.md).
- [Backend](backend/README.md), [Frontend](frontend/README.md), [SYNC](architecture/sync-decisions.md).
- Discussões 01–30 da 008 e aprovação dos refinamentos AUD-008-01–08 nesta conversa, em 19/12/2026. Os agrupamentos acima consolidam temas; não pretendem reproduzir uma transcrição literal.
- Somente os pontos expressamente evoluídos substituem contratos anteriores. As fontes remotas consultadas são referências de planejamento, não evidências da implementação atual.

## Complemento aprovado — auditoria cruzada

Aplicar [X04–X08 e X10](auditoria-cruzada-008-habilidades-e-dados.md): categoria opcional sem padrão implícito; cópia de grupos por proprietário; remoção de valor referenciado bloqueada; distinção de ausência, lista vazia e lista personalizada no save provisório; recuperação da mesma intenção sem duplicar efeitos. A lista de acontecimentos apresenta resumo leve, com detalhe sob demanda (X09). Nenhuma implementação autorizada.
