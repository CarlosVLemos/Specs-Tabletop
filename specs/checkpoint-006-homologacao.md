# Checkpoint de homologação — 006 Fundação da Aether Engine

**Referência:** 12/12/2026. **Estado:** implementada, homologação parcial e checkpoint frontend publicado; encerramento integral pendente. Este registro reúne evidências e relatos, não altera contratos ou critérios de aceite.

## Evidências de execução

O checkpoint frontend [`0066580`](https://github.com/CarlosVLemos/Aether-Frontend/commit/0066580), publicado em `origin/dev`, consolida o código, testes e documentação da rodada. A [preparação de homologação](https://github.com/CarlosVLemos/Aether-Frontend/blob/0066580/specs/006-fundacao-do-tabletop/preparacao-homologacao.md) registra as verificações e suas limitações; as [18 tasks do frontend](https://github.com/CarlosVLemos/Aether-Frontend/tree/0066580/specs/006-fundacao-do-tabletop/tasks) conservam critérios e evidências. A skill externa `interface-design` e `skills-lock.json` ficaram fora desse checkpoint.

- Frontend: lint, typecheck e build aprovados; 270 testes em 64 arquivos e dois smoke tests de navegador aprovados. Os 21 erros anteriores de lint no estúdio foram corrigidos. O build gerou aviso de chunks superiores a 500 kB; isso não demonstra causa de lentidão.
- Backend: testes aprovados e integração com PostgreSQL 16 descartável aprovada. Os testes internos de capacidade cobriram 100, 500, 1.000 e 5.000 objetos. São evidências do backend, não benchmark gráfico do frontend. A implementação e histórico específicos estão no [repositório backend](https://github.com/CarlosVLemos/Aether-Backend/tree/0ee5187/specs/006-fundacao-do-tabletop).
- A instrumentação temporária do BUG-001 foi removida; as correções de cancelamento e timeout de transferência e seus testes de regressão foram preservados. A lentidão intermitente de imagens não foi reproduzida nas últimas verificações manuais, sem causa raiz comprovada.
- O responsável aprovou os refinamentos de interface e relatou homologação manual satisfatória na maioria das funcionalidades verificadas. Isso não é aceite integral da funcionalidade.

## Pendências de homologação

- Benchmark gráfico com 100, 500, 1.000 e 5.000 objetos, incluindo assets repetidos e distintos, FPS, frame time e recursos; não há resultado gráfico inferido dos testes do backend.
- Validação experimental do ciclo de vida WebGL, da distinção entre perda intencional no descarte e perda involuntária, e da recuperação.
- Integração real entre frontend, backend, PostgreSQL, Supabase e proxy, incluindo isolamento entre contas.
- Detector de corrida do Go e sua variante de integração: a execução `go test -race` ficou bloqueada pela ausência de `runtime/race` na toolchain local; a variante de integração permanece pendente pelo mesmo impedimento.
- Auditoria final das licenças e avisos do artefato efetivamente distribuído; lacunas remanescentes de cobertura automatizada e auditoria técnica.
- Revisão final dos critérios de aceite das 18 tasks, com evidências correspondentes; não promover pendências a aceite.

O procedimento e as restrições de ambiente estão no checkpoint de implementação. Os resultados acima não autorizam novas funcionalidades, implantação ou encerramento da 006.
