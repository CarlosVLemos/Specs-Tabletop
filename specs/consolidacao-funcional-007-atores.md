# Consolidação funcional — 007 Gerenciamento de atores

**Referência:** 12/12/2026. As quinze discussões funcionais abaixo foram aprovadas pelo responsável. Sua consolidação não constitui spec executável, plano de execução, modelagem física ou autorização para implementação. A revisão técnica e a validação dos conflitos históricos permanecem pendentes.

## Decisões funcionais aprovadas

### 01 — Escopo

Introduzir atores como entidades de RPG independentes de suas representações gráficas, preservando Homebrew First e a autoridade narrativa do mestre.

### 02 — Definições, instâncias e tokens

Definições são reutilizáveis; instâncias têm identidade e estado independentes; tokens são representações gráficas das instâncias. Uma instância pode ter múltiplos tokens. Alterações de definições afetam somente novas instâncias; propagação explícita e controlada para instâncias existentes é evolução futura.

### 03 — Classificação

Modelo unificado de ator, com categorias iniciais Personagem, NPC e Monstro e categorias personalizadas por mundo. Classificação independe de permissões de controle; a categoria pode ser alterada sem recriar o ator.

### 04 — Atributos e recursos

Biblioteca compartilhada de atributos e recursos por mundo, com características exclusivas de atores e associação seletiva. Nenhum atributo ou recurso é obrigatório; campanhas inteiramente narrativas são suportadas. Vida, Mana, Aura, Fé, Corrupção, Resistência Física e Resistência Espiritual são exemplos livres, não características obrigatórias ou sistemas predefinidos.

### 05 — Tipos e configurações

Atributos numéricos e textuais; recursos numéricos. Nome, descrição e valores iniciais configuráveis; mínimos e máximos opcionais e cores personalizáveis para recursos. Sem fórmulas, regeneração ou consequências mecânicas automáticas. Booleanos e listas de opções são possibilidades futuras.

### 06 — Criação e posicionamento

Biblioteca de atores vinculada ao mundo; definições e instâncias independem dos cenários. Arrastar definição cria nova instância e representação; arrastar instância cria outra representação da mesma entidade. Posição e transformação são independentes por token; atributos e recursos são compartilhados pelos tokens da mesma instância. Atores podem ser cadastrados sem posicionamento; excluir token não exclui ator.

### 07 — Ficha e inspetor

Ficha completa acessível na administração do mundo e sem abandonar o estúdio; inspetor contextual para gerenciamento rápido e edição de atributos e recursos. Nome e categoria obrigatórios; descrição, anotações, retrato e imagem do token opcionais. Retrato e imagem do token são configuráveis independentemente. Reutilizar biblioteca de assets e componentes de interface. Sem editor personalizável de layouts de fichas.

### 08 — Representação visual

Exibição padrão de token e nome; recursos inicialmente ocultos. Configuração global por cenário e individual por token, com herança ou exceções e seleção dos recursos apresentados. Cores herdadas dos recursos; recurso sem máximo é apresentado numericamente. Borda opcional e personalizável; preservar formato original da imagem e transformações compatíveis com a engine. Exibição visual não equivale a autorização de acesso.

### 09 — Ciclo de vida

Arquivar e restaurar definições e instâncias; definições arquivadas não criam novas instâncias. Exclusão definitiva de definição somente sem instâncias vinculadas; de instância somente sem tokens vinculados. Excluir cenários preserva atores; exclusão de tokens independe do ciclo dos atores. Morte narrativa independe de arquivamento e exclusão. Duplicar definição cria modelo independente; duplicar instância cria ator com cópia do estado corrente; duplicar token mantém vínculo com a instância. Evitar exclusões destrutivas em cascata.

### 10 — Condições e marcadores

Biblioteca de condições personalizadas por mundo, com nome, descrição, ícone e cor configuráveis. Mestre aplica e remove manualmente; contadores e observações opcionais. Condições pertencem à instância, não ao token; múltiplas condições simultâneas persistem entre partidas. Apresentação visual configurável individual e globalmente. Sem duração automática, dano periódico, bloqueio de ações ou alteração automática de atributos; condições como Morto não impõem consequências mecânicas automáticas.

### 11 — Persistência e histórico

Alterações editoriais do cenário têm salvamento manual. Estado dos atores persiste ao confirmar alterações; alterações rápidas de recursos e condições persistem imediatamente. Undo/redo editorial é independente do estado dos atores. Exigir feedback explícito de falhas, consistência transacional e idempotência nas operações pertinentes. Histórico detalhado de alterações dos atores é futuro. A criação de instâncias por arraste deve preservar consistência com o salvamento editorial e evitar atores órfãos involuntários; o mecanismo concreto de integração transacional permanece em discussão.

### 12 — Personalização e evolução

Instâncias evoluem independentemente das definições: nome, categoria, descrição, imagens, atributos, recursos e limites podem mudar, preservando vínculo de origem. É possível criar definições reutilizáveis a partir de instâncias; condições temporárias e valores consumidos não são copiados automaticamente como estado inicial. Sem progressão automática ou sistemas obrigatórios de níveis e classes.

### 13 — Operações coletivas

Criação coletiva de instâncias independentes, com numeração automática de nomes editáveis; ajuste coletivo de recursos, aplicação e remoção coletiva de condições e configuração visual coletiva. Reutilizar seleção múltipla da engine, deduplicar por identidade de instância nas alterações de estado e fornecer feedback claro de falhas e consistência. Limites quantitativos, distribuição espacial e política transacional concreta permanecem em discussão.

### 14 — Limites e validações

Mínimos e máximos opcionais são rígidos por padrão quando configurados; limites flexíveis admitem exceder referências com aviso e recursos podem não ter limites narrativos. Validação técnica é obrigatória no backend; atingir limites não gera consequência automática. Precisão numérica e rejeição ou ajuste concreto de valores dependem de detalhamento técnico.

### 15 — Organização da biblioteca

Pastas hierárquicas, categorias e tags personalizadas, pesquisa, filtros, ordenação e favoritos; listagens distintas de definições e instâncias e consulta dos atores presentes no cenário. Reutilizar padrões da biblioteca de assets, preservando independência dos domínios.

## Fora do escopo da 007

Habilidades e rolagens de dados; combate e turnos; multiplayer e delegação de personagens; fórmulas e efeitos automáticos; histórico detalhado de atores; propagação de definições para instâncias existentes; editor de layouts de fichas; compartilhamento de atores entre mundos; importação de fichas externas; marketplace; hub imersivo em 3D. Essas fronteiras não eliminam decisões históricas para evoluções posteriores.

## Organização preliminar — proposta, não plano executável

1. Fundação do domínio de atores.
2. Atributos e recursos.
3. Biblioteca de atores.
4. Ficha de personagem.
5. Integração com a Aether Engine.
6. Condições e marcadores.
7. Operações coletivas.
8. Estabilização e homologação.

## Divergências e alinhamentos com a baseline histórica

A [baseline lógica 0.2](architecture/database/README.md) já distingue definições, instâncias e múltiplas representações, e a [SYNC-001](architecture/sync-decisions.md#sync-001--persistência-imediata-de-ações-oficiais-e-salvamento-manual-de-rascunhos) distingue persistência oficial e rascunho. A revisão da 007 deve preservar esses acordos e detalhar sua integração sem antecipar solução.

A baseline prevê atributos em JSONB copiados e normalização como evolução ([dicionário actor](architecture/database/data-dictionary.md#actor)); a biblioteca compartilhada de atributos, associação seletiva e características exclusivas exigem revisar a suficiência dessa modelagem, sem decidir estrutura agora. O dicionário descreve recursos vinculados a definições globais e marcadores por instância: recursos exclusivos e biblioteca de condições por mundo exigem revisão de cardinalidade e integridade. A indicação histórica específica de HP zero no dicionário contrasta com a nova configuração visual de recursos inicialmente ocultos e com a ausência de consequência automática; seu tratamento de apresentação deve ser discutido sem alterar a baseline nesta rodada. Categorias, tags, favoritos, imagens independentes, limites flexíveis e ciclo de vida também exigem confronto com a modelagem existente. A semântica histórica de movimento/localização de múltiplas representações e o mecanismo de transação entre instância e rascunho exigem detalhamento, respeitando as transformações independentes aprovadas acima.

## Pendências de planejamento

Permanecem pendentes revisão da baseline, modelagem lógica e física, arquitetura e fronteiras do backend, contratos de comunicação, arquitetura do frontend, integração com a engine, segurança, concorrência e consistência, critérios de aceite e estratégia de testes, além da elaboração de specs executáveis, plans e tasks. Nenhuma dessas decisões é tomada aqui.

## Emenda conceitual aprovada pela 008 — valores inteiros (19/12/2026)

A [consolidação funcional 008](./consolidacao-funcional-008-habilidades-e-dados.md#7-evolução-numérica-da-007) evolui exclusivamente a representação numérica de atributos e recursos: valores iniciais/correntes, mínimos e máximos são inteiros; atributos textuais permanecem disponíveis. Não se aplica a grandezas espaciais. A [consolidação técnica 008](./consolidacao-tecnica-008-habilidades-e-dados.md#2-emenda-numérica-da-007--aud-008-01-e-05) exige conferência dos contratos reais, resolução explícita de valores fracionários existentes e proíbe arredondamento silencioso. A implementação da emenda e a escolha de faixa/transporte ainda serão especificadas. Todo o restante da 007 permanece preservado.
