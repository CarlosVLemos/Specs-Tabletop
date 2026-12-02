# AGENTS.md — Aether

## Finalidade

Este repositório contém o contrato conceitual e, futuramente, as especificações do Aether. Ele não é um repositório de implementação.

O nome oficial do produto é Aether. Referências históricas a Tabletop designam o mesmo projeto; não renomear repositórios ou identificadores técnicos sem autorização.

## Regras de operação

- Ler primeiro o README, a [constituição](specs/constitution.md) e os documentos das áreas afetadas.
- Distinguir acordos de produto, propostas técnicas, questões abertas e fatos verificados. Não promover hipóteses a decisões aprovadas.
- Não gerar specs formais, planos, tarefas, código, migrations, infraestrutura ou alterações em outros repositórios sem solicitação expressa.
- Não inventar funcionalidades existentes, resultados de testes, métricas ou decisões do responsável.
- Preservar decisões anteriores; quando houver mudança, registrar o motivo e o impacto nos documentos relacionados.
- Respeitar a autoridade narrativa do mestre e a independência de sistemas Homebrew.
- Não incluir segredos, credenciais, dados de sessões reais ou informações pessoais.
- Usar Markdown em português, nomes de arquivos e diretórios em kebab-case e links relativos. Termos técnicos em inglês são aceitáveis.
- Preferir mudanças pequenas e verificáveis; informar arquivos alterados, decisões assumidas e pendências.
- Não executar commits, pushes ou publicações adicionais sem autorização.

## Convenção futura

Uma feature, quando autorizada, poderá ocupar `specs/<area>/<nome-da-feature>/`, com `spec.md` (comportamento e aceite), `plan.md` (decisões técnicas e impacto) e `tasks/` (execução). Não criar esses artefatos apenas porque a convenção existe.

## Referências entre áreas

Ao discutir alterações que cruzem backend, frontend ou infraestrutura, consultar os respectivos documentos, a constituição e a arquitetura. Para dados, consultar também a [baseline de banco](specs/architecture/database/README.md); ela não autoriza migrations ou implementação.
