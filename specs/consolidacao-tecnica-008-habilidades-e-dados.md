# Consolidação técnica — 008 Habilidades e dados

**Data:** 19/12/2026.  
**Estado:** consolidação conceitual das 30 discussões e dos refinamentos AUD-008-01–08 aprovados, aprovada para registro no planejamento oficial. Complementa a [consolidação funcional](consolidacao-funcional-008-habilidades-e-dados.md). Não é spec executável, plano de execução, DDL, migração, homologação ou autorização de publicação.

## 1. Fronteiras e composição

Manter Go em monólito modular, Hexagonal + Vertical Slice, Rich Domain Model, composição explícita, Chi, pgx/sqlc e Goose. Contratos públicos pequenos entre módulos, sem acessar repositories internos alheios nem antecipar microsserviços.

| Responsabilidade | Fronteira |
| --- | --- |
| Actor | Características, valores, recursos, políticas de limite, versões, identidade do ator |
| Ability | Modelos, cópias, organização, custos, expressões e referências estáveis |
| Dice | Lexer, parser, AST, validação, avaliação exata e fonte de aleatoriedade |
| Histórico de RPG / Communication | Eventos oficiais, consulta autorizada, revelação e projeções de histórico |
| Scene | Representação gráfica e salvamento editorial de provisórios; não é autoridade dos recursos |
| World, Identity/Tenancy, Asset | Ciclo de vida/escopo, autorização e gestão de assets conforme contratos vigentes |

O caso de uso de aplicação coordena Actor, Ability, Dice e registro histórico numa fronteira transacional explícita. Dice não conhece banco, HTTP, usuário, ator, recursos ou histórico. Recebe expressão compilada, valores resolvidos e uma fonte de aleatoriedade injetada; retorna dados individuais, resultado(s) e erro tipado. O gerador oficial é escolhido no backend, uniforme e sem controle pelo cliente, usando fonte segura já disponível na biblioteca padrão. Injeção determinística em testes. Preparar substituição controlada futura sem implementar flag, sorte ponderada, escolha de resultado, perfis ou mecanismo de manipulação agora.

## 2. Emenda numérica da 007 — AUD-008-01 e 05

Atributos numéricos, valores e limites de recursos, custos, constantes/modificadores e resultados passam a inteiros. Manter atributos textuais, sem alteração geométrica. Aritmética intermediária racional exata; truncar para zero somente no resultado final de cada saída. Não usar ponto flutuante para a avaliação.

Antes de escrever spec executável, inspecionar migrations reais, queries SQL, modelos Go, DTOs, schemas Zod e formulários da 007. Na execução futura, qualquer linha fracionária ou fora da amplitude escolhida deve bloquear a conversão com diagnóstico; resolução explícita do responsável, nunca arredondamento implícito. Cobrir limites, deltas, criação/duplicação, dados históricos e contratos compartilhados.

**Candidato técnico para detalhamento:** BIGINT/int64 com validação de faixa; transportar inteiros potencialmente grandes como strings decimais canônicas, preservando precisão entre PostgreSQL, Go e JavaScript. Se a 007 já utilizar representação decimal textual, avaliar preservação dessa forma no REST, restringindo a gramática a inteiros. Alternativa: faixa segura de JavaScript documentada. Não fixar mudança incompatível antes de conferir os contratos existentes. Em ambas, conferir overflow antes de persistir/somar/subtrair, e não converter inteiros grandes por Number/float64.

## 3. Modelagem lógica candidata

A baseline 007 prevê 50 tabelas candidatas em dez schemas e 28 físicas após a entrega. A 008 propõe substituir as quatro candidatas do schema combat referentes a habilidades por seis candidatas do schema ability; sem materializar combate. O inventário projetado passa a 52 candidatas, ainda em dez schemas se o schema combat vazio for substituído. Nomear e confirmar o inventário em revisão da baseline; não inferir que migrations ou tabelas existam.

| Candidata | Responsabilidade |
| --- | --- |
| ability.abilities | Entidade unificada nos escopos world, definition e instance; origem opcional, metadados, ordem, ativação e ciclo de vida |
| ability.categories | Categorias personalizáveis por mundo, sem semântica mecânica |
| ability.groups | Grupos de um nível por proprietário, sem regra mecânica |
| ability.costs | Recursos referenciados e custos inteiros positivos |
| ability.expressions | Expressões nomeadas e ordenáveis, código fonte canônico e vínculo ao proprietário |
| ability.expression_attributes | Associações estáveis das referências da expressão aos atributos numéricos |
| communication.rpg_events | Uma linha por operação oficial, em substituição à candidata communication.dice_rolls |

Total físico projetado após 008: 35 (28 previstos na 007 + seis de habilidade + um histórico), somente se o estado real corresponder à projeção. Dice não necessita schema ou tabela de execução. Reutilizar integration.processed_commands, sem uma tabela nova de recibos. Chat, sessões, turnos, iniciativa e Outbox não são materializados.

### Invariantes de dados

- Propriedade exclusiva coerente com o escopo; identidade tenant/world em todas as fronteiras necessárias, FKs compostas quando aplicáveis. Escopo do grupo e categoria compatível com habilidade.
- Custos e expressões subordinados à habilidade; custo único por recurso e posições ordenáveis. Referência de expressão subordinada à expressão. Garantir integridade do vínculo, incluindo alterações concorrentes.
- Modelos de mundo referenciam características compartilhadas compatíveis; ao atribuir, mapear por identidade; não inferir associação pelo texto do nome. Características exclusivas exigem remapeamento explícito na cópia para o novo proprietário. Qualquer mecanismo adicional de placeholders ou promoção de habilidades com referências exclusivas exige decisão posterior.
- Exclusão de característica em uso é restrita (inclusive mudança de tipo incompatível). Asset sob referência ativa não é apagado silenciosamente. Usar mecanismos já existentes de proteção da biblioteca e da 007.
- Cópias de habilidades têm identidade e versão de configuração apropriada; origem é informação de proveniência, não herança. Exclusão da origem preserva cópias e acontecimentos. Grupos excluídos deixam habilidades sem grupo; categorias usadas exigem resolução explícita. Cascata só para dependentes subordinados.
- Histórico preserva snapshot; não exigir FK viva para ator/habilidade excluídos. Referências informativas não autorizam leitura de entidades. Ciclo de vida do mundo continua coordenado segundo 007; retenção após exclusão integral do mundo não é política de arquivo aprovada.

## 4. Parser e semântica — AUD-008-02, 03 e 05

Implementar lexer e parser Pratt próprios em Go, AST tipada e avaliador limitado. Separar compilação/validação (sem RNG) de avaliação (com RNG). Suportar literais inteiros, d e # com faces em literal inteiro positivo (d sem quantidade equivale a 1d; # exige quantidade explícita), parênteses, operações + - * / e sinais unários, referências @. Multiplicação/divisão precedem soma/subtração; associatividade convencional. Não aceitar sintaxe de script, funções arbitrárias, expoentes, acesso de propriedade, comparadores, número decimal ou invocação de código.

Tipo de saída escalar ou vetor de resultados independentes. Uma expressão admite no máximo um nó produtor de vetor (#). d retorna soma escalar. Operadores aplicam-se ao vetor elemento a elemento, respeitando ordem dos operandos; subexpressões escalares são avaliadas uma vez (inclusive d); não criar produto cartesiano, zip implícito ou nova rolagem para cada item. Ex.: com resultados 16,8,12 e d6=5, 3#20+1d6 retorna 21,13,17. Divisão por zero em qualquer saída invalida a avaliação inteira. Não repetir RNG automaticamente após erro de avaliação. Registrar o detalhe de cada lançamento bem-sucedido, sem recalcular para renderização.

Aritmética exata com math/big.Rat é direção aprovada; implementar guardas antes de operações potencialmente grandes para limitar tamanho de numerador/denominador, custo computacional e amplitude da saída. Limitar tokens/AST/aninhamento, número total de lançamentos (não apenas nós), faces, literais e referências. Truncar somente ao final em direção a zero; rejeitar overflow ou orçamento excedido de modo tipado. Validar sintaxe e referências antes de consumir RNG; validação não promete ausência de falha dependente do resultado aleatório.

### Identidade de referências

@ é uma forma amigável de entrada, não a chave no banco. Persistir texto/representação canônica e vínculo estável por ocorrência/referência aos IDs pertinentes; a tabela de vínculos e a expressão devem ser consistentes, editadas na mesma transação. Definir escape/representação para espaços, Unicode e nomes duplicados no contrato executável; seleção explícita desambigua. Renomear atualiza apresentação sem perder a associação. Excluir ou trocar tipo de atributo referenciado exige resolver a dependência; nunca buscar outro pelo nome. Cópia e instanciação remapeiam IDs conforme a 007. O backend resolve valores autorizados correntes no contexto único do ator. Não persistir AST binária como formato obrigatório.

## 5. Histórico e estratégia de crescimento — AUD-008-06 e 07

PostgreSQL: communication.rpg_events com identificador, escopo tenant/world, contexto de cenário opcional, emissor, tipo, created_at e metadados de visibilidade consultáveis/indexáveis. Payload JSONB versionado para o snapshot de uma operação: identidade/nomes históricos, expressões, atributos e valores, lançamentos, resultados, custos e dispensa. Sem uma linha por dado, sem agrupar eventos de períodos em JSON crescente, sem recalcular a partir da ficha atual. Não colocar URL assinada, credenciais ou dados secretos em logs.

Imutabilidade do conteúdo de execução; visibilidade original imutável, visibilidade atual pode passar de secreta a revelada, com responsável e timestamp. A revelação não reexecuta, não substitui resultado e não permite esconder novamente. Autorização e escopo validados nas consultas, detalhes, revelação e replay; nunca filtrar segredo apenas no frontend.

Índices iniciais por tenant/world e ordenação por (created_at,id), paginação por cursor estável e limite; índices adicionais apenas para consultas justificadas e medidas. Não criar GIN indiscriminado no JSONB. Separar histórico RPG de auditoria editorial, recibo idempotente e futuro histórico de chat. Sem exclusão por idade automática.

**Diretriz evolutiva:** monitorar taxa de crescimento, tamanho de payloads/índices, latência e custo de backup/restore; avaliar particionamento temporal, retenção quente/morna/fria e arquivos compactados quando os benchmarks e operação justificarem. Política de retenção futura exige aprovação, inclusive acesso aos dados arquivados e exclusão. Nesta spec não implementar partições, jobs ou serviços de armazenamento adicionais. A estratégia é reutilizável futuramente em chat e sessões sem antecipar suas tabelas.

## 6. Consistência, transação e idempotência — AUD-008-04 e 08

Aplicar SYNC-001–009 e o complemento da 007: Read Committed com proteção adequada, locks pontuais/ordenação consistente, atualizações condicionais, invariantes e revalidação. Coordenar Actor/Ability e histórico com transação sob fronteira explícita; definir ordem de locks compatível com a ordem existente, acrescentando habilidades/catálogos sem dependência circular. Operações de associação, exclusão e alteração de referência participam da mesma disciplina. Não bloquear mundo inteiro nem usar runtime/broker por antecipação.

Fluxo de execução oficial:
1. Autorizar identidade, escopo e intenção. Validar formato, orçamento e fingerprint canônico.
2. Resolver recibo equivalente sob chave idempotente antes de rejeitar por versão desatualizada; verificar novamente a autoridade para devolver resposta. Chave repetida com intenção diferente é conflito.
3. Para nova intenção, obter proteção de concorrência e revalidar estado/versões, contexto persistido, referências, arquivamento, habilitação e custos.
4. Avaliar expressões sobre os valores coerentes de atributos. Falha de qualquer expressão rejeita toda a ativação. Aplicar custos integralmente, ou registrar dispensa explícita.
5. Gravar estado alterado, evento completo e recibo atomica e duravelmente. Única execução concorrente confirmada por chave; qualquer falha antes do commit elimina efeitos.
6. Retornar resultado confirmado após commit. Não publicar resultados temporários como oficiais.

Fingerprint inclui operação, emissor/escopo, contexto, identidade/versão pertinente, expressões ou intenção de ativação, custos dispensados e visibilidade. Reutilizar integration.processed_commands, adequando escopo de ações sem cena conforme 007; não confundir evento com recibo. Preferir recibo mínimo associado ao evento quando disponível, com representação autorizada e sem armazenar segredos desnecessários em duplicidade.

Não repetir a rolagem por resposta perdida, timeout ou retry de transação após avaliação sem uma garantia de que nenhum resultado foi confirmado. Distinguir falha definitiva de estado incerto; cliente conserva command_id enquanto pendente/incerto, reenvia mesma intenção para consultar/reconciliar. A validação de autorização vem antes de expor recibo, inclusive quando habilidade foi excluída ou visibilidade alterada; replay confirmado não deve depender de a configuração originária ainda existir.

**Retenção a detalhar:** recomendação conservadora de não expirar recibos destas operações enquanto o mundo existir, até política explícita. Sem limpeza automática de recibos/eventos nesta entrega; se a retenção for revista, estabelecer janela e comportamento de reenvio/reconciliação para que uma intenção antiga não seja silenciosamente executada de novo. A projeção de armazenamento separa eventos e recibos.

Provisórios: Actor e Ability materializados na mesma transação do save editorial com Scene conforme 007, copiando e remapeando características e habilidades sem órfãos. O estado oficial da instância persistida permanece separado de rascunho/undo; rolagem avulsa sem contexto é operação distinta e não permite associação a provisório.

## 7. REST e fronteiras do frontend

REST como único transporte da 008; seguir router central explícito, autorização contextual, CSRF quando aplicável, erros RFC 9457 com códigos estáveis e paginação existente. Não estabelecer endpoints definitivos na consolidação. Superfícies necessárias: CRUD/ciclo de vida de habilidades, categorias e grupos, atribuição e remapeamento, validação de expressão sem RNG, ativação, rolagem de expressão individual, rolagem avulsa, histórico paginado/detalhes e revelação. Usar casos de uso independentes de transporte para reaproveitamento futuro por WebSocket. Não implementar WebSocket, Pub/Sub, GraphQL ou Outbox nesta entrega.

Contratos devem distinguir erro de sintaxe, limite, tipo/referência ausente, custo insuficiente, conflito de versão/identidade, arquivamento e falha de avaliação, sem vazar existência fora do escopo. Validar em servidor e debouncing/cancelamento no frontend; sem segundo parser oficial TypeScript. Resultado e recursos só são confirmados por resposta oficial.

Reutilizar React/TypeScript, TanStack Query como estado remoto, Zustand para estado local da interface/engine, Axios/fachada existente e validação Zod. Domínios Ability/Dice separados do Actor, composição no estúdio; não duplicar cache de ficha ou resultado. PixiJS apenas apresentação espacial; sem HTTP ou resolução de regras na engine. Overlay efêmero associado ao token contextual, sem alterar scene.version ou o undo/redo. Reconciliar recursos, histórico e versões após sucesso ou replay, sem regredir estado oficial. Sem polling permanente, cache concorrente ou dependência nova sem justificativa.

## 8. Limites e benchmarks — candidatos, não contrato fechado

Backend configura e valida limites. Valores iniciais para medir, não números homologados:

| Limite | Candidato |
| --- | ---: |
| Comprimento de expressão | 2.048 caracteres |
| Lançamentos por expressão | 1.000 |
| Faces por dado | 1.000.000 |
| Profundidade de aninhamento | 32 |
| Nós AST | 512 |
| Referências por expressão | 50 |
| Expressões por habilidade | 20 |
| Custos por habilidade | 20 |
| Lançamentos totais por ativação | 2.000 |
| Grupos por proprietário | 50 |
| Nome | 150 caracteres |
| Descrição | 20.000 caracteres |
| Página histórica | 100 eventos |
| Overlays visíveis simultaneamente | 10 |

Definir unidade de comprimento (runes/bytes) e limite de corpo/payload adicional, orçamento de aritmética racional, amplitude de literais/intermediários/final e limites agregados antes de expor a API. Não permitir ultrapassar orçamento total combinando expressões individuais válidas. Limites não são cotas de campanha; não inventar limite global de atores/habilidades/histórico. Configuração inicial validada no bootstrap; refinar com evidência.

Benchmarks a planejar: parser e avaliação simples/complexa/no limite; operação com múltiplas expressões/custos; concorrência sobre mesmos recursos e atores independentes; ingestão e paginação em histórico crescente, inclusive milhões de eventos em fixture sintética quando autorizado; tamanho de payload, índices e backup; estabilidade de overlays em zoom/pan. Medir latência, alocações e memória, throughput, contenção e crescimento. Não criar otimização preventivamente, nem estabelecer SLA sem medição.

## 9. Validação e sequência recomendada

Testes escritos durante implementação: lexer/parser/tabela de casos/fuzz Go nativo, prioridades, entradas inválidas, overflow, orçamento, cálculo racional, vetor e escalar, gerador determinístico injetado e faixas válidas; não usar testes estatísticos frágeis como prova de aleatoriedade. Testes de integração PostgreSQL: isolamento tenant/world, cópia, remapeamento, ciclos de vida, bloqueio de referências, custos múltiplos, rollback, retry concorrente, resposta perdida, conflito, revelação, histórico após exclusão, provisórios/editor e emenda numérica. Frontend: contratos, estados pendentes, erros/replay, autocomplete @, visibilidade, overlays, regressão 006/007. Regressão 001–007 e integração real após sincronização.

Sequência de blocos, não tasks formais:
1. Conferência da 007 e emenda numérica, antes da integração 008.
2. Dice independente, gramática e testes.
3. Ability, organização, domínio e persistência.
4. Associação aos atores, referências estáveis e materialização provisória.
5. Fundação histórica e recibos, visibilidade e consulta.
6. Casos de uso oficiais, atomicidade, REST e integração.
7. Frontend: configuração, ficha, estúdio, histórico e overlays.
8. Estabilização, benchmarks e homologação.

Dice e domínio Ability podem avançar independentemente nos aspectos que não dependam da emenda; contratos frontend podem ser escritos em paralelo sem habilitar fluxo de produção antes de backend disponível. Seguir manual de execução econômica: agente escreve testes; responsável executa testes, migrations, builds, Docker e homologação, salvo autorização expressa específica. Nenhuma métrica ou teste foi executado nesta consolidação.

## 10. Rastreabilidade da auditoria aprovada

| Achado | Incorporação |
| --- | --- |
| AUD-008-01 — Inteiros na 007 | seção 2; emenda isolada, sem conversão silenciosa |
| AUD-008-02 — # com modificador aleatório | seção 4; escalar avaliado uma vez, vetor único |
| AUD-008-03 — Referências estáveis | seções 3–4; IDs e remapeamento explícito |
| AUD-008-04 — Consumo/erro atômico | seção 6; custo, evento e recibo na transação |
| AUD-008-05 — Segurança matemática | seções 2, 4 e 8; racional limitado e resultado inteiro |
| AUD-008-06 — Crescimento do histórico | seções 5–6 e 8; cursor, estratégia evolutiva, recibos |
| AUD-008-07 — Revelação | seção 5; conteúdo imutável, transição registrada |
| AUD-008-08 — Estado editorial | seções 6–7; persistência prévia e overlay não editorial |

## 11. Pendências para formalização

Conferir estado real da 007 nas branches de trabalho, migrations, contratos públicos, convenções de rotas, recibos, ordem de locks e tipos; registrar emenda numérica autorizada, formato de inteiro/intervalo, escape de @ e nomes duplicados, constraints e índices físicos, payload versionado, política final de retenção, código de erros e valores de orçamento. Os detalhes propostos (ex.: custo único por recurso, representação BIGINT e strings, limites, forma de vínculo e retenção conservadora) são refinamentos de construção/candidatos, não exigências retrospectivamente atribuídas à baseline. Encaminhar mudanças de requisito ou arquitetura ao responsável.

A publicação autorizada em 19/12/2026 registra as consolidações e os complementos pertinentes (baseline, backend, frontend, SYNC e emenda conceitual 007), preservando histórico. A emenda executável e a verificação do estado real da implementação ainda dependem de etapa própria. A escrita de spec.md/plan.md/tasks nos dois repositórios de implementação é etapa separada, sujeita à solicitação expressa e confrontação com os recortes vigentes.

## Fontes consultadas

- [Constituição](constitution.md), [AGENTS](../AGENTS.md), [README](../README.md).
- [Consolidação funcional 007](consolidacao-funcional-007-atores.md) (blob aad7970d9f9e9cccecd4e5119924fa479b8a4744) e [técnica 007](consolidacao-tecnica-007-atores.md) (blob e2ae50eab08bb670443281465be726fda7ca8d4c).
- [Baseline](architecture/database/README.md), [SYNC](architecture/sync-decisions.md), [Backend](backend/README.md), [Frontend](frontend/README.md), main consultada em 19/12/2026.
- Discussões 01–30 e aprovação dos oito refinamentos nesta conversa. Guia de criação de specs e manual de execução v1.1 fornecidos como fontes do projeto. As decisões da conversa não estão presentes nos blobs citados; não atribuir aprovação retroativa a eles.

## Complemento aprovado — auditoria cruzada backend/frontend

Os dez refinamentos [X01–X10](auditoria-cruzada-008-habilidades-e-dados.md) prevalecem nos pontos expressamente refinados. Contratos OpenAPI são antecipados à task 001 Go; confirmação real permanece na 011. A categoria de habilidade tem FK opcional. Arbitragem por chave antecede RNG; proteção de referências inclui valor na ficha, não só catálogo. A emenda física BIGINT/string inteira é a direção aprovada, condicionada a preflight e rollout coordenados; limites e benchmarks continuam candidatos. A projeção leve de lista não substitui o payload versionado imutável. Integração provisória é gate separado da operação de persistidos. Não se autoriza implementação neste registro.
