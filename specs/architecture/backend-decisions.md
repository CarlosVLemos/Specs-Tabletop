# Decisões arquiteturais do backend

Data: 2026-12-04. Decisões aprovadas pelo responsável para o planejamento do Aether; não autorizam implementação.

## ADR-001 — Monólito modular

**Estado:** aprovado.

O backend Go será estruturado como monólito modular: uma unidade de implantação, organizada em módulos com responsabilidades e fronteiras explícitas. A escolha favorece simplicidade operacional e separação lógica sem introduzir distribuição prematura. As fronteiras concretas dos módulos continuam sujeitas a refinamento. Microserviços não fazem parte da estrutura inicial.

## ADR-002 — Hexagonal + Vertical Slice

**Estado:** aprovado.

Organizar o código por funcionalidades (Vertical Slice), mantendo comportamentos relacionados próximos uns dos outros. Aplicar princípios de arquitetura hexagonal (Ports and Adapters) para preservar a independência das regras de negócio em relação a transporte, banco e demais tecnologias externas.

Começar simples e evoluir conforme necessidades reais. Exemplo meramente ilustrativo:

```text
actor/
├── movement/
├── resources/
├── repository/
└── domain/
```

Não exigir um compositor próprio, framework arquitetural interno, generics, interfaces para toda dependência, granularidade uniforme ou estrutura rígida de diretórios. Composição explícita por recursos comuns de Go e reutilização de componentes pequenos continuam possibilidades, sem obrigação de criar abstrações antecipadamente.

A organização deve facilitar a compreensão local por humanos e agentes, sem presumir ganhos de produtividade ou tokens não medidos.

## Pendências

Comunicação interna e externa (incluindo Event-Driven), concorrência, domínio e estado, contratos, granularidade de slices, propriedade e implementação de repositories, bibliotecas e detalhes de implantação permanecem em aberto. Não há autorização para implementação, migrations, provisionamento ou novos requisitos de produto.

Histórico e alternativas: [discussão arquitetural](backend-design-discussion.md).
