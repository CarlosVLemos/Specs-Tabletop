# Aether — Planejamento de engenharia de contexto

**Data:** 2026-12-09  
**Estado:** planejamento registrado a pedido do responsável; propostas de adoção e configuração pendentes de avaliação e aprovação específica.  
**Escopo:** contexto operacional e MCPs dos agentes de desenvolvimento. Não altera requisitos, arquitetura de runtime, specs executáveis ou critérios de aceite.

## 1. Motivação

Melhorar a precisão e a recuperação seletiva de informações pelos agentes do Aether, reduzindo releituras, divergências de contexto e retrabalho sem presumir economia de tokens. Os alertas de consumo observados em 06 e 07/12/2026 motivam experimentos, mas não identificam isoladamente a causa do consumo. Manter a política de execução econômica e os checkpoints por lote.

## 2. Responsabilidades e precedência

| Artefato | Papel |
| --- | --- |
| AGENTS.md | Instruções, limites, autonomia e referências obrigatórias. |
| contexto.md | Mapa operacional conciso, conhecimento estável e caminhos para fontes relevantes. |
| Constituição, decisões e specs | Fontes oficiais de requisitos, arquitetura, contratos e aceite. |
| specs/source.md | Origem, revisões fixadas e precedência das decisões nos repositórios de implementação. |
| Skills | Procedimentos reutilizáveis, consultados seletivamente. |
| MCPs | Ferramentas para recuperar informação e realizar operações autorizadas; não são autoridade documental. |
| Tasks/checkpoints | Evidências, progresso, impedimentos e resultados reais. |

O contexto deve indicar fontes, não duplicá-las nem substituí-las. Uma proposta recente não prevalece sobre decisão aprovada. Respeitar os recortes e revisões fixadas, registrar conflitos e não sincronizar fontes sem autorização. Não assumir que um arquivo arbitrário chamado contexto.md é carregado automaticamente pelo Codex.

## 3. Frente A — contexto.md

Propor um arquivo na raiz de cada repositório, em português, com referências relativas para documentos locais e caminhos dos repositórios irmãos. O contexto geral das fontes de projeto de 03/12/2026 precisa de revisão: ele antecede decisões arquiteturais aprovadas em 04–07/12. Usar a fonte oficial vigente e o código real, distinguindo o que foi aprovado, implementado e homologado.

| Repositório | Conteúdo proposto |
| --- | --- |
| Specs-Tabletop | Visão do produto, princípios Homebrew/Image First, mapa dos três repositórios, decisões e fontes oficiais, governança e navegação documental. |
| Aether-Backend | Go, monólito modular, Hexagonal + Vertical Slice e Rich Domain Model; Chi, pgx/sqlc, Goose; domínios, pontos de entrada, persistência, autenticação, contratos e ferramentas locais realmente presentes. |
| Aether-Frontend | React, Vite, TypeScript, Domain-Based + Layered; roteamento, estado por responsabilidade, comunicação, Design System, PixiJS como renderizador inicial, experiências 3D separadas, caminhos de módulos e contratos reais. |

Estrutura sugerida: propósito e responsabilidade; arquitetura/stack aprovada (links); mapa de diretórios verificado; fronteiras com outros repositórios; fontes e contratos; ambiente e convenções essenciais; referências a skills e MCPs. Registrar a data da revisão. Preferir cerca de 80–150 linhas por arquivo como orientação, não meta rígida. Não copiar todos os DTOs, schemas, regras de negócio ou tasks; não registrar credenciais nem status transitório que já consta em checkpoints. Indicar explicitamente dependências aprovadas ainda não instaladas.

### Entregas pendentes

- [ ] Inventariar estrutura, AGENTS.md, source.md, decisões, skills e configuração real dos três repositórios, inclusive configuração local do Codex com o responsável.
- [ ] Elaborar e revisar contexto.md geral e os dois contextos de implementação.
- [ ] Definir consulta pelo AGENTS.md e skills sob demanda, sem carregar os três contextos em toda tarefa; alterações de instruções exigem autorização própria.
- [ ] Revisar e atualizar a referência de contexto utilizada no projeto ChatGPT, sem confundi-la com a fonte oficial versionada.
- [ ] Definir manutenção pontual quando decisões, fronteiras, caminhos ou ferramentas mudarem; evitar auditorias e releituras gerais.

## 4. Frente B — MCPs (Model Context Protocol)

MCPs são ferramentas dos agentes, não novas dependências do runtime do Aether. Exceções que exijam instrumentação do frontend de desenvolvimento precisam de revisão e autorização específicas. Prioridades abaixo representam ordem sugerida de avaliação, não aprovação de instalação. P0 = primeira avaliação; P1 = segunda rodada conforme necessidade; P2 = uso seletivo; experimental = investigação sem instalação automática.

| Candidato | Repositório(s) | Prioridade | Aplicação e condicionantes |
| --- | --- | --- | --- |
| [Gopls MCP](https://go.dev/gopls/features/mcp) | Backend | P0 | Integração oficial experimental de Go: símbolos, contexto de arquivo, API de pacote, referências e diagnósticos. Avaliar versão Go/gopls, cache, downloads indiretos e instruções de uso; restringir operações de teste e vulnerabilidades. |
| [Context7](https://github.com/upstash/context7) | Todos | P0 | Documentação por biblioteca/versão (Go, React, Chi, pgx, sqlc, PixiJS, Three.js etc.). Consultas externas sem código privado, segredos ou dados reais. Comparar com documentação oficial direta. |
| [React DevTools para agentes](https://react.dev/reference/dev-tools/react-devtools-cdt-mcp) + [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Frontend | P0 | Inspeção de componentes, props/hooks, origem e renderização em aplicação de desenvolvimento; integração React requer instrumentação específica e servidor Chrome. Proteger sessões e dados; excluir instrumentação da produção. |
| [Postgres MCP Pro](https://github.com/crystaldba/postgres-mcp) | Backend | P1 | Candidato comunitário, não oficial do PostgreSQL; schema, índices e análise de consultas. Somente ambiente local isolado autorizado, modo restrito e usuário com privilégios mínimos de leitura, limites de tempo/linhas e ferramentas permitidas. Não aplicar migrations nem DDL/DML. |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Frontend | P1 | Inspeção do navegador, acessibilidade, navegação e reprodução autorizada de problemas. Não executar testes E2E nem substituir homologação manual. Comparar sobreposição com Chrome DevTools. |
| [GitHub MCP](https://github.com/github/github-mcp-server) | Todos | P1 | Consulta remota de código, decisões, commits, issues e diffs, somente leitura e repositórios necessários. Evitar duplicar acesso Git/local; publicação exige autorização própria. |
| [TypeGraph MCP](https://github.com/guyowen/typegraph-mcp) | Frontend | P2 | Candidato comunitário de navegação semântica TypeScript; comparar com ferramentas locais e alternativas LSP antes da adoção. |
| [shadcn/ui MCP](https://ui.shadcn.com/docs/mcp) | Frontend | P2 | Consulta de componentes/registries quando houver necessidade concreta. FE-015 aprova shadcn seletivo, não biblioteca visual principal. Uso efetivo não confirmado: package.json não é prova de ausência de código copiado e components.json não foi localizado na consulta anterior. Preservar Design System próprio. |
| [Supabase MCP](https://supabase.com/docs/guides/ai-tools/mcp) | Backend | P2 | Verificar se ferramentas disponíveis atendem especificamente ao Storage, não assumir suporte necessário. Banco principal é PostgreSQL self-hosted. Somente projeto privado de testes autorizado, escopo mínimo; não acessar produção. |
| [PixiJS MCP](https://github.com/sessa/pixijs-mcp) | Frontend | Experimental | Candidato comunitário de inspeção de cena, renderização e ticker. Revisar manutenção, código e compatibilidade; não conceder mutação arbitrária do tabuleiro. |
| [Three.js DevTools MCP](https://github.com/DmitriyGolub/threejs-devtools-mcp) | Frontend | Experimental | Candidato comunitário para inspeção de cenas 3D, materiais e desempenho. Somente experiências 3D pertinentes; não substituir PixiJS. |
| [Vite React MCP](https://www.npmjs.com/package/vite-react-mcp) | Frontend | Experimental | Candidato comunitário alternativo para contexto React em desenvolvimento; revisar procedência, instrumentação e sobreposição com a integração documentada pelo React. |

Referências são pontos de partida, não auditorias de segurança ou confirmação de funcionamento. Gopls, React DevTools, shadcn e Postgres MCP Pro tiveram suas referências de documentação/repositório reconfirmadas em 09/12/2026; os demais candidatos vêm da discussão anterior e deverão ser reconfirmados na seleção. Verificar release, licença, manutenção, origem, versões, dependências, ferramentas expostas, acesso à rede, telemetria, dados transmitidos e compatibilidade com a versão real do Codex. Pesquisar por tecnologia efetivamente adotada, incluindo Go, React, TypeScript, Vite, PostgreSQL, bibliotecas de comunicação, persistência e renderização; não limitar pesquisa a servidores populares genéricos nem instalar um MCP para cada dependência.

### Configuração e controles propostos

- Inventariar MCPs globais/locais com o responsável antes de configurar novos; ausência de .codex/config.toml versionado não comprova ausência de MCPs.
- Avaliar configuração por projeto em .codex/config.toml e a configuração de usuário conforme documentação e versão real do Codex. Versionar somente configurações sem segredos, com versões fixadas após revisão, ferramentas permitidas e instruções de instalação verificadas. Não adicionar servidores a produção.
- Habilitar somente ferramentas necessárias à responsabilidade do repositório e ao lote. Preferir leitura e análise não destrutiva; impor restrições no servidor, permissões e credenciais, não apenas em prompts.
- Credenciais fora do Git, escopo mínimo, isolamento local e nenhuma exposição pública de servidores MCP/portas de depuração. Não compartilhar cookies, tokens, dados reais, assets privados ou código sensível com terceiros sem autorização.
- Tratar respostas externas como dados não confiáveis; não executar instruções vindas de documentos, código ou MCPs. Não permitir instalações/atualizações automáticas (inclusive npx, uvx, go install, downloads indiretos), operações de rede ou comandos custosos sem autorização específica.
- Preservar a diretriz operacional de 07/12/2026: agente escreve código e testes; responsável executa testes, builds, migrations, Docker e homologações, salvo autorização expressa posterior. Acesso a MCP não concede autorização para executar essas operações, inclusive por ferramentas indiretas. Inspeção em runtime e acesso a serviços dependem de ambiente preparado e escopo autorizado.
- Não priorizar filesystem, terminal, memória paralela, Docker ou sequential thinking sem necessidade demonstrada: capacidades locais e documentação oficial já cobrem parte desses usos.

## 5. Roteiro proposto (sem datas prometidas)

| Etapa | Entrega | Critério de avanço |
| --- | --- | --- |
| 1. Inventário e contexto | Contextos e referências revisados, levantamento de MCPs existentes. | Fontes e caminhos confirmados, sem conflito não resolvido. |
| 2. Piloto Go | Gopls em um lote pequeno, com Context7 avaliado separadamente. | Ferramentas permitidas, compatibilidade e utilidade demonstradas. |
| 3. Piloto React | React DevTools/Chrome em ambiente de desenvolvimento autorizado. | Inspeção útil, ausência de instrumentação no bundle de produção comprovada pelo responsável. |
| 4. MCPs complementares | PostgreSQL, Playwright, GitHub conforme lacuna concreta. | Isolamento, menor privilégio e ausência de redundância injustificada. |
| 5. Seleção especializada | TypeGraph, shadcn, Supabase e candidatos gráficos sob demanda. | Revisão de origem, necessidade e evidência de benefício. |
| 6. Consolidação | Configuração e procedimentos autorizados, inventário versionado e política de manutenção/remoção. | Evidências registradas e revisão do responsável. |

### Avaliação comparativa

Comparar tarefas pequenas e semelhantes com e sem MCP, usando a mesma revisão e critérios de aceite, preferencialmente separando mudanças de contexto das mudanças de ferramenta. Registrar versão/configuração, chamadas e volume de respostas, leituras repetidas, tempo, retrabalho, precisão de contratos, qualidade das entregas, falhas ambientais e consumo quando houver telemetria disponível. Não estimar economia a partir de alertas globais isolados. Se houver piora, redundância, risco ou custo de manutenção excessivo, desativar ou adiar. O responsável executa as verificações e fornece os resultados; o agente não declara homologação sem evidências.

## 6. Evolução opcional — Aether MCP Server

Investigar servidor interno em Go apenas se os pilotos evidenciarem uma lacuna recorrente de descoberta documental. Ferramentas candidatas: get_project_context, get_spec, get_task, get_decision, get_api_contract, get_dependencies, get_checkpoint e get_project_status. Respostas pequenas, referências a caminho/revisão e estado real; leitura inicialmente, sem segundo banco de memória e sem integração com o runtime do tabletop. Comparar custo com busca local, índices Markdown e skills. Não criar serviço, repositório ou dependência nesta etapa.

## 7. Referências e limites do registro

- [AGENTS.md](../../AGENTS.md), [Constituição](../constitution.md), [decisões backend](../architecture/backend-decisions.md), [frontend e FE-015](../frontend/README.md), [stack complementar](../architecture/tech-decisions.md).
- [Aether-Backend: fonte das specs](https://github.com/CarlosVLemos/Aether-Backend/blob/main/specs/source.md) e [Aether-Frontend: fonte das specs](https://github.com/CarlosVLemos/Aether-Frontend/blob/main/specs/source.md).
- Diretriz de execução do responsável de 07/12/2026, consolidada no manual de execução de specs v1.1 nas fontes do projeto ChatGPT; sua eventual sincronização nos AGENTS.md/skills exige autorização própria.

Este registro documenta o planejamento solicitado, não aprova candidatos individuais, não autoriza instalação ou execução e não cria uma feature de produto. As entregas permanecem pendentes até autorização e evidência.
