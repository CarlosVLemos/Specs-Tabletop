# Frontend — visão inicial

**Estado:** direção visual e funcional acordada em alto nível; sem especificações de componentes ou plano de refatoração.

## Experiência central

Importar uma imagem, definir largura e altura, configurar a grade e iniciar a edição ou apresentação sem etapas desnecessárias. O mapa é o elemento central. Não construir editor de tiles ou desenho de mapas do zero.

O mestre pode editar o cenário enquanto uma sessão está ativa, inclusive abrir outro cenário, preparar conteúdo e decidir quando apresentá-lo. O jogador recebe uma interface proporcional às permissões concedidas.

## Identidade visual

Referência escolhida: conceito 8 — Estúdio Dockável, inspirado em editores profissionais. Preservar a organização lateral e reduzir a poluição visual. A direção estética é escura, com superfícies contínuas, hierarquia clara e destaque discreto. Violeta, medidas e demais tokens são propostas, não decisões finais.

```text
┌───────────────────────────────────────────────────────────┐
│ Menu global / mundo / ações / estado da sessão             │
├─────┬─────────────┬─────────────────────┬─────────────────┤
│Tools│ Explorador  │ Abas de cenários    │ Inspetor        │
│     │ Cenas       │                     │ contextual      │
│     │ Assets      │      Tabuleiro      │                 │
│     │ Atores      │                     │                 │
│     │ Camadas     │                     │                 │
├─────┴─────────────┴─────────────────────┴─────────────────┤
│ Status / dimensões / coordenadas / zoom                    │
└───────────────────────────────────────────────────────────┘
```

Explorador, ferramentas, camadas, inspetor, status e abas constituem a organização de referência. Chat, turnos, dados e participantes podem ocupar painéis conforme o contexto. Painéis recolhíveis/redimensionáveis e preferências são propostas naturais; docking livre e registro dinâmico não estão aprovados para a primeira entrega.

## Capacidades da interface

- Configurar mapa, grade, dimensões, escala, cor, espessura e opacidade.
- Inserir e mover tokens, objetos, marcadores e zonas; vincular objetos a outros cenários.
- Gerenciar recursos/HP, descrição de habilidades, custos, rolagens e condições simples.
- Aplicar névoa coletiva, compartilhada por todos os jogadores, revelação e efeitos visuais de cenário (chuva, fogo, gelo, vento etc.); detalhamento de efeitos durante o desenvolvimento.
- Alternar entre cenários abertos, sem confundir edição local, apresentação pública e localização dos personagens.
- Mostrar chat público, dados, participantes e autoridade delegada; histórico híbrido persistente, sem mensagens privadas entre jogadores. Rolagens secretas do mestre não aparecem na interface dos jogadores.
- Organizador opcional de turnos: barra lateral compacta com retratos dos atores, inspirada visualmente na barra de mobilidade de Black Clover Mobile, sem importar a mecânica de mobilidade. Mostrar ator atual e próximos; mestre organiza/avança a ordem, jogador pode encerrar o próprio turno. Arraste e animações são propostas, não requisitos aprovados.
- Salvar manualmente alterações de edição do cenário e alertar ao tentar sair com alterações não salvas. Ctrl+Z/Ctrl+Y para operações aplicáveis do mestre; alcance e duração do histórico ainda abertos.
- Permitir ao mestre utilizar o mundo sozinho ou disponibilizar link temporário; ingresso de convidados apenas com nome.
- Permitir que o mestre prepare conteúdo sem revelar informações privadas. A interface não substitui autorização do backend.

## Base existente e direção técnica

O levantamento anterior do frontend (DISCOVERY-001) registrou Vue 3, TypeScript, Pinia, Vuetify, Vite e renderização híbrida DOM/CSS/SVG/Canvas 2D. O tabuleiro atual é image-first com grade configurável. O levantamento foi estático; não comprova todos os comportamentos em navegador.

Manter a stack atual como direção inicial. Separar documento, interação, viewport e workspace; unificar coordenadas e comandos. O layout deve poder mudar sem alterar posições lógicas nem perder o estado do mapa. A renderização de partículas, animações e câmera deve ser local, sincronizando somente os dados necessários.

O levantamento anterior encontrou erros de tipagem, inconsistências de zoom/arraste/medição, camadas incompletas, exportação parcial e ausência de testes identificados. Esses pontos são contexto para futura validação, não uma ordem de execução nem garantia de que permanecem inalterados.

## Pendências

Motor gráfico final, design tokens, organização exata de painéis, resolução mínima, acessibilidade, componentes e stores definitivos, estratégia de testes, persistência local e comportamento de reconexão. Nenhuma implementação foi autorizada.

## Referência de dados e integração

A [baseline de banco 0.1](../architecture/database/README.md) separa assets, objetos espaciais, definições reutilizáveis e instâncias de atores. O token é uma representação visual de uma instância; o mestre pode escolher a quantidade a inserir a partir de um modelo. A cor opcional dos recursos serve apenas à apresentação. A estrutura do banco não define diretamente os contratos de API.

## Entrega de recursos visuais

Utilizar cache HTTP privado quando autorizado e carregar assets conforme necessidade. WebSocket sincroniza estado e referências, não imagens. Ver [decisão de armazenamento e projeção de tráfego](../infrastructure/storage.md); estratégia final de URLs e cache permanece em discussão.
