# Constituição — Aether

**Versão:** 0.1 — contrato conceitual inicial  
**Estado:** em discussão; não é uma especificação executável.

## Visão

Aether é uma plataforma de mestragem visual de RPG em tempo real. O mestre importa mapas existentes, configura um tabuleiro, adiciona elementos e organiza mundos; durante a partida, apresenta cenários, improvisa e delega controle aos participantes.

## Identidade do produto

**Nome oficial: Aether.** Decisão registrada em 2026-12-02. O nome anterior, Tabletop, permanece como referência histórica e categoria do produto, não como marca oficial. Identidade visual, logotipo e domínio permanecem em aberto.

## Acordos de produto

1. **Autoridade narrativa:** o mestre interpreta as regras, decide consequências, dano, cura, validade de ataques e efeitos. A aplicação organiza estado e automatiza operações objetivas, não substitui o mestre.
2. **Homebrew first:** nenhuma dependência obrigatória de D&D ou de um sistema específico. Recursos, marcadores, regras textuais e habilidades são flexíveis.
3. **Image-first:** importar imagem, definir dimensões, grade e escala e usar o tabuleiro imediatamente. Não construir editor de mapas do zero.
4. **Construção ao vivo:** criar e modificar cenários, objetos, personagens, efeitos e conexões enquanto a sessão acontece, sem sair da partida.
5. **Sessões temporárias:** o mestre controla a apresentação, ingresso, retirada, atribuição e revogação de controle. Participação pode variar de espectador a jogador ativo.
6. **Navegação não linear:** componentes do cenário podem acionar transições, como hiperlinks/botões de ação do PowerPoint. O mestre conduz a troca de cenário.
7. **Isolamento multi-tenant:** mestres compartilham infraestrutura de dados, mas não os dados privados uns dos outros. Acesso temporário não confere acesso administrativo ao mundo.
8. **Simplicidade:** adicionar capacidades somente quando elas melhorarem a experiência; não exigir cadastro completo de regras para iniciar uma sessão.

## Limites iniciais

Não são objetivos atuais: desenho de mapas do zero, tile editor completo, física, colisão obrigatória, pathfinding, simulação de combate, automação de efeitos narrativos, linguagem de scripts arbitrários, multiplayer massivo ou marketplace.

Movimento limitado por distância é opcional. Habilidades podem automatizar custo e rolagem, mas não interpretar resultados automaticamente. Marcadores representam condições sem exigir duração por turno ou regras complexas. Fenômenos ambientais pertencem ao cenário.

## Direção técnica em discussão

Go para backend; Vue/TypeScript, Pinia e Vuetify como base existente do frontend; monólito modular, comunicação orientada a eventos, REST e WebSocket; PostgreSQL compartilhado com isolamento lógico, self-hosted na VPS; Supabase Storage Free como provedor inicial exclusivo de arquivos, conforme [decisão de armazenamento](infrastructure/storage.md). Docker Compose é uma proposta inicial, não uma obrigação de implantação.

A escolha inicial de armazenamento não aprova outras versões, bibliotecas, protocolos detalhados, fornecedores ou topologias.

## Segurança e qualidade

O servidor deve verificar tenant, sessão, permissões e autoridade sobre entidades. Informações ocultas do mestre não devem ser entregues indevidamente aos clientes. Estado oficial não pode depender da confiança no navegador. Preferir evolução incremental, validação de dados, testes de operações críticas, recuperação de sessão e proteção de credenciais.

## Questões abertas

Persistência de consequências entre partidas, relação mundo/campanha, política de retomada de recursos e posições, limites de escala, identidade visual final, motor de renderização, modelagem definitiva de dados e infraestrutura de produção.
