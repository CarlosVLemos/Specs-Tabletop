# Checkpoint 009 — MVP v1.0 do Aether

**Referência:** 29/12/2026. **Estado:** baseline estável publicada, implementação e validação técnica concluídas, homologação funcional e visual local aprovada pelo responsável; aceite integral da Spec 009 em aberto. Deploy e smoke test em produção pendentes.

Este checkpoint complementa as [decisões funcionais](consolidacao-funcional-009-modo-sessao.md) e [técnicas](consolidacao-tecnica-009-modo-sessao.md) de 25/12. Não reescreve decisões históricas, critérios de aceite ou contratos executáveis. As specs e tasks nos repositórios de implementação preservam a rastreabilidade detalhada.

## Baseline e documentação publicada

| Repositório | Baseline de código (tag `v1.0.0-mvp`) | Consolidação documental posterior na main |
| --- | --- | --- |
| Aether-Backend | [ba036766859a8cf2b60601487d524e2ac797b06a](https://github.com/CarlosVLemos/Aether-Backend/commit/ba036766859a8cf2b60601487d524e2ac797b06a) | [1a27a1dac50256cdfdd36f2459fdd24c09f96bf1](https://github.com/CarlosVLemos/Aether-Backend/commit/1a27a1dac50256cdfdd36f2459fdd24c09f96bf1) |
| Aether-Frontend | [15227b1f6489abdac2185534924914f2e1dbb6c4](https://github.com/CarlosVLemos/Aether-Frontend/commit/15227b1f6489abdac2185534924914f2e1dbb6c4) | [c9e3dccf1b50c753a339136d646182f382bd40b3](https://github.com/CarlosVLemos/Aether-Frontend/commit/c9e3dccf1b50c753a339136d646182f382bd40b3) |

As tags anotadas foram verificadas diretamente no GitHub e apontam para os commits homologados. Na publicação da baseline, main e dev coincidiam em cada repositório. A comparação posterior da main com a baseline identificou um commit exclusivamente Markdown por repositório (13 arquivos backend, 21 frontend), sem alteração de código ou testes. As tags permanecem referências da versão homologada.

## Evidências de validação local

| Área | Comando | Resultado informado pelo responsável |
| --- | --- | --- |
| Backend | `go vet ./...` | Aprovado |
| Backend | `go test -count=1 ./...` | Aprovado |
| Backend | `go test -tags=integration -count=1 ./tests/integration/...` | Aprovado, 32,751 s |
| Backend | `go build ./...` | Aprovado |
| Frontend | `npm run typecheck` e `npm run lint` | Aprovados |
| Frontend | `npm test` | 854/854 testes, 155/155 arquivos, 19,27 s; sem falhas ou exceções não tratadas reportadas |
| Frontend | `npm run build` | Aprovado; Vite 8.4.1, 3177 módulos, 492 ms |
| Ambos | `git diff --check` | Aprovado na rodada de validação |

A rodada final do frontend resolveu as 23 falhas e oito exceções anteriores. O aviso de chunks superiores a 500 kB (PixiJS e Three.js) não bloqueou o build. Tempos de testes e build não constituem benchmarks de execução. Não houve reexecução de testes neste checkpoint central.

## Recorte entregue

Conforme os registros finais de implementação: ciclo de sessão do mestre, início pelo Estúdio, estado espacial compartilhado com o cenário, névoa e marcações, seleção e régua, autosave por gesto concluído, compensação versionada de operações espaciais, HUD, turnos, notas, histórico RPG contextual e apresentação local somente leitura. A interface integra fichas, bibliotecas, habilidades e rolagens, ferramentas flutuantes, painéis retráteis e preferências locais de aparência.

Refinamentos da implementação registrados nas fontes executáveis:

- **C03:** HUD dinâmico com recursos e atributos numéricos, configuração por mundo e substituição individual, herança, ordem, visibilidade, rótulos e cores; valores oficiais e compatibilidade legada. Ver [guia C03](https://github.com/CarlosVLemos/Aether-Backend/blob/1a27a1dac50256cdfdd36f2459fdd24c09f96bf1/specs/009-modo-sessao/c03-frontend.md).
- **C05:** seleção direta do ator atual na ordem oficial, preservando rodada e ordem, com versionamento e idempotência. Organizador visual com retratos em losangos, conexão à esquerda e reordenação.
- **Persistência:** Estúdio mantém save manual; Sessão confirma gestos concluídos. A pilha de undo/redo espacial do cliente é mantida em memória por cenário, sem garantia de sobreviver a F5; recibos e histórico RPG oficiais permanecem duráveis.
- **Apresentação:** janela local do mestre, não acesso público ou identidade de convidado. Névoa visual não garante sigilo dos pixels entregues. Multiplayer ativo, convites, delegação remota, chat multiplayer e WebSocket continuam fora deste MVP.

## Estado e limites do aceite

A homologação funcional e visual local foi aprovada pelo responsável, mas não comprova individualmente todos os CA e REG. As tasks finais permanecem abertas para as evidências obrigatórias restantes:

- [Backend Task 009](https://github.com/CarlosVLemos/Aether-Backend/blob/1a27a1dac50256cdfdd36f2459fdd24c09f96bf1/specs/009-modo-sessao/tasks/009-estabilizacao-e-homologacao-integrada.md): matriz de aceite específica, concorrência e race, consultas e perfil de custos, benchmarks de HUD/snapshots/névoa, paridade de proxy, registro do gate 008 e jornada integrada.
- [Frontend Task 018](https://github.com/CarlosVLemos/Aether-Frontend/blob/c9e3dccf1b50c753a339136d646182f382bd40b3/specs/009-modo-sessao/tasks/018-estabilizacao-benchmarks-e-homologacao.md): tasks 001–017 com trabalhos concluídos; faltam medições gráficas e de escala, área útil por resolução, relatório E2E completo, regressões por cenário, confidencialidade em duas janelas e comprovação conjunta 008/009.
- Implantação: conferir backup, migrations e grants do ambiente, HTTPS, Nginx e fronteira pública, deploy coordenado e smoke test. A integração PostgreSQL descartável aprovada não comprova migrations em produção.
- Partida experimental completa e registro de evidências de aceite ainda pendentes. A meta original de 29/12 incluía deploy e partida; nesta data está comprovada a publicação da baseline, não a realização dessas etapas.

Não há autorização neste checkpoint para novas funcionalidades, Spec 010, mudança de critérios, alterações de código ou execução de implantação. O próximo passo é preparar a implantação da baseline e coletar as evidências restantes sem declarar antecipadamente o encerramento integral.
