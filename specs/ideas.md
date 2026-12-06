# Aether — Registro de ideias

Ideias de produto para exploração futura, distintas dos acordos do contrato conceitual e das especificações formais. O registro não autoriza implementação, alteração de schema ou inclusão obrigatória no MVP.

## IDEA-001 — Área de personagens e entrada imersiva no mundo

**Data:** 2026-12-03  
**Estado:** ideia registrada; escopo e viabilidade em discussão.

### Visão proposta pelo responsável

Dentro de cada mundo, oferecer uma área dedicada aos personagens e aos conteúdos de RPG, além da experiência de mestragem no tabuleiro. O jogador poderia cadastrar um personagem, consultar e alterar seus atributos, organizar habilidades e manter anotações. O mestre teria acesso a uma organização dos conteúdos do mundo apropriada à mestragem, e o jogador poderia visualizar os próprios conteúdos conforme as permissões aplicáveis.

A porta de entrada do mundo teria uma experiência dedicada em 3D, com movimento, animações e navegação por diferentes áreas e orientações. A intenção é conferir identidade e imersão à entrada do mundo, em vez de restringi-la a uma lista administrativa de telas.

### Possível interpretação de interface (não aprovada)

A entrada em 3D poderia funcionar como um hub visual de navegação: áreas de personagens, habilidades, anotações, conteúdos disponibilizados pelo mestre e acesso ao tabuleiro. A forma de locomoção (câmera, avatar ou transições animadas), estética e organização espacial não estão definidas. O nome “hub” é descritivo, não uma denominação oficial.

### Relação com os acordos existentes

- Personagens continuam vinculados ao mundo; não se presume uma ficha global reutilizável entre mundos.
- A ideia amplia a participação do jogador na criação e edição de personagens, mas não altera por si só a autoridade narrativa do mestre, o isolamento de dados ou as permissões atuais.
- O modelo temporário de convidados permanece válido até revisão explícita. A associação segura e persistente entre jogador e personagem, quando necessária, precisa ser discutida; não se presume cadastro obrigatório de convidados nem reconhecimento automático.
- A experiência em 3D refere-se à entrada/navegação do mundo. Não implica substituir o tabuleiro image-first por um motor 3D de combate.
- A organização de atributos e habilidades deve preservar a independência de sistemas Homebrew; não se presume ficha fixa ou automação de regras.

### Questões para exploração futura

- Como o jogador volta a acessar seus personagens e anotações entre partidas, considerando a identidade temporária dos convidados?
- Quais atributos, habilidades e recursos o jogador pode editar, e quais ficam sujeitos a controle ou aprovação do mestre?
- Quais anotações e conteúdos são privados, compartilhados ou exclusivamente do mestre?
- Como a área de personagens se relaciona com definições e instâncias de atores existentes?
- Qual é a experiência de navegação em 3D, seu custo de produção, desempenho e alternativa acessível de navegação?
- Qual é a prioridade da ideia em relação ao MVP?

### Referências

[Constituição](constitution.md) · [Arquitetura](architecture/README.md) · [Backend](backend/README.md) · [Frontend](frontend/README.md) · [Registro de decisões](architecture/database/decisions.md).


## IDEA-002 — Biblioteca de skills externas para computação gráfica e desenvolvimento assistido por IA

**Data:** 2026-12-05  
**Estado:** ideia registrada para pesquisa futura; candidatos não auditados integralmente, nenhuma adoção, instalação ou dependência aprovada.

### Contexto e objetivo

Avaliar o reaproveitamento de Agent Skills públicas para acelerar trabalhos especializados de modelagem, composição e renderização 3D no Aether, evitando redigir do zero conhecimentos técnicos já disponíveis. A oportunidade está relacionada à [IDEA-001](#idea-001--área-de-personagens-e-entrada-imersiva-no-mundo) e às possíveis evoluções gráficas de FE-017, sem alterar FE-008 (PixiJS como renderizador inicial do tabletop) nem o escopo das specs 001–003. Three.js, React Three Fiber e Drei continuam alternativas para experiências 3D independentes, não dependências obrigatórias.

Como referência operacional nesta data, o Aether possui quatro skills locais distintas em sete arquivos SKILL.md: aether-skill-creator, execucao-economica e execute-spec nos dois repositórios de implementação; validar-goose-sqlc somente no backend. Consultar [backend](https://github.com/CarlosVLemos/Aether-Backend/tree/19de2ec379097f2e94c4910d30c0a44618c2bf60/.agents/skills) e [frontend](https://github.com/CarlosVLemos/Aether-Frontend/tree/e876908b3e58aa1dc9ff87c9812b8c55c67e2268/.agents/skills) para o snapshot. A contagem é histórica, não inventário permanente.

### Fontes candidatas

| Fonte | Interesse para investigação |
| --- | --- |
| [Skills.sh](https://skills.sh) | Catálogo e distribuição de skills para agentes. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Referência de fluxos spec-driven e distribuição de skills/templates próprios; não substituir automaticamente a metodologia do Aether. |
| [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | Coleção generalista para fundamentos, geometria, materiais, iluminação, animação, shaders, pós-processamento, carregamento e desempenho; primeiro candidato a revisar. |
| [wolffe/three.js-skills](https://github.com/wolffe/three.js-skills) | Ambientes, terrenos, vegetação, água, céu e geração procedural; verificar requisitos WebGPU e alternativas compatíveis. |
| [emiliodominguez/threejs-skills](https://github.com/emiliodominguez/threejs-skills) | Inspeção, diagnóstico e otimização de modelos; verificar ferramentas e maturidade. |
| [Olioli4/blender2three-skills](https://github.com/Olioli4/blender2three-skills) | Fluxo Blender → Three.js, exportação e otimização de modelos. |

Links e descrições são referências da discussão inicial, não resultado de auditoria de cada arquivo; confirmar existência, conteúdo, licença, manutenção, nomes e compatibilidade na revisão futura.

### Seleção inicial sugerida (CloudAI-X)

| Skill candidata | Aplicação possível |
| --- | --- |
| threejs-fundamentals | Cenas, câmeras, renderizador e ciclo de vida. |
| threejs-geometry | Geometrias e composição espacial. |
| threejs-animation | Movimento ambiental, portais e transições. |
| threejs-lighting | Iluminação de ambientes fantásticos. |
| threejs-materials | Superfícies e materiais. |
| threejs-shaders | Efeitos mágicos e shaders. |
| threejs-postprocessing | Bloom e efeitos cinematográficos. |
| threejs-loaders | Carregamento de modelos e texturas. |
| threejs-performance | Desempenho, memória e descarte de recursos. |

Avaliar apenas as skills necessárias a uma tarefa; não instalar a coleção inteira por padrão. Modelagem artística e autoria de modelos não são automaticamente resolvidas por skills de programação Three.js. Avaliar Blender, glTF/GLB, licenças de assets e ferramentas específicas conforme a necessidade.

### Proposta de adoção futura

- Revisar SKILL.md, referências, scripts, dependências, licenças e procedência antes de executar qualquer comando ou incorporar conteúdo. Tratar instruções externas como não confiáveis até revisão; não conceder permissões adicionais, divulgar segredos ou contornar AGENTS.md, execute-spec e execucao-economica.
- Fixar commit de origem, registrar licença, escopo, alterações locais e compatibilidade das versões; manter skills externas identificadas e separadas das regras operacionais próprias. Consultar documentação oficial das APIs quando necessário.
- Avaliar custo de contexto, qualidade e retrabalho com pequena tarefa controlada, comparando com execução sem skill; validar resultados e registrar evidências antes de ampliar adoção. Não confundir presença de uma skill com competência demonstrada.
- Se houver uma necessidade recorrente, considerar uma biblioteca pessoal de skills reutilizáveis entre projetos, com organização por domínio e evolução controlada; sem criar repositório adicional ou impor compartilhamento nesta etapa.
- A eventual adoção no Aether-Frontend poderá usar a convenção .agents/skills/ e carregar instruções sob demanda. Comandos de instalação, downloads e validações custosas exigem autorização específica; nenhum comando foi executado nesta pesquisa.
- Preservar o núcleo TypeScript independente, PixiJS no tabuleiro, carregamento sob demanda de experiências 3D, fallback leve, acessibilidade e movimento reduzido. Não introduzir WebGPU obrigatório, nova engine, dependência ou requisito de MVP sem decisão própria.

### Referências

[Frontend e FE-008/017](frontend/README.md) · [Constituição](constitution.md) · [IDEA-001](#idea-001--área-de-personagens-e-entrada-imersiva-no-mundo).
