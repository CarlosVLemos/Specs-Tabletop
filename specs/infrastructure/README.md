# Infraestrutura — visão inicial

**Estado:** decisões de armazenamento e implantação Docker do frontend registradas; demais hipóteses técnicas em discussão. Nenhum ambiente foi provisionado por este contrato.

## Direção proposta

| Componente | Hipótese inicial |
|---|---|
| Aplicação | Frontend React + Vite e backend Go |
| Banco | PostgreSQL self-hosted na VPS, compartilhado com isolamento lógico por tenant |
| Comunicação | HTTPS para API e WebSocket seguro para tempo real |
| Recursos | Supabase Storage Free inicialmente, buckets privados e possibilidade de migração |
| Desenvolvimento | Docker Compose como opção de ambiente reproduzível |
| Processamento | Um backend modular inicialmente, sem broker obrigatório |

As decisões [FE-002 e FE-003](../frontend/README.md), aprovadas em 2026-12-05, estabelecem React + Vite, TypeScript, SPA modular estática e implantação do frontend em container Docker na VPS, sem necessidade de runtime Node.js permanente. O servidor de arquivos, produto e configuração do proxy, fallback de rotas, configuração de build e orquestração permanecem em aberto. Não há autorização para criar containers ou provisionar infraestrutura.

A decisão [FE-007](../frontend/README.md#fe-007--api-client-layer-fachada-e-fronteira-pública) aprova reverse proxy como entrada pública HTTPS/WSS e rede privada Docker para backend e PostgreSQL, sem publicar diretamente suas portas na internet. Encaminhar somente as interfaces necessárias e manter operações exclusivamente internas fora da exposição pública. O navegador poderá observar as requisições públicas; autorização continua responsabilidade do backend. Não exigir BFF adicional inicialmente. Nginx é candidato; configuração de redes, TLS, sessões, CORS, rate limiting e limites GraphQL segue por detalhar; SEC-007 a SEC-010 definem os controles iniciais da aplicação. Nenhuma infraestrutura foi provisionada.

Começar simples. Não assumir necessidade de Redis, Kafka, RabbitMQ, Kubernetes ou microsserviços antes de evidência de escala ou disponibilidade. O provedor inicial de arquivos está definido; regiões, domínio, capacidade operacional e demais serviços específicos não estão definidos.

## Preocupações operacionais

- Separar dados e acesso entre tenants, inclusive recursos visuais e sessões. Conforme SEC-005 e SEC-006, isolamento inicial em Go, contexto limitado por operação/transação e privilégio mínimo na persistência; separar credenciais de runtime e administração/migrations. RLS e mecanismos específicos de contexto transacional do pool para suas políticas são evolução posterior, não requisito inicial. Ver [decisões de segurança](../architecture/security-decisions.md).
- Autenticar conexões e controlar acesso temporário de convidados sem conta (uma hora por padrão, prorrogável pelo mestre; dez convidados por padrão); revogação de permissão deve refletir nas conexões ativas.
- Proteger segredos e arquivos privados; não enviar conteúdo oculto ao jogador. SEC-007 a SEC-010 aprovam CSP, proteção CSRF, limites locais no Go e proxy, limites GraphQL/WebSocket e URLs assinadas de curta duração. Rate limiting distribuído e WAF são evoluções, não requisitos iniciais. Definir configurações e limites antes de exposição da superfície correspondente.
- Considerar reconexão, recuperação de estado após falha, ordenação de eventos e prevenção de ações duplicadas.
- Diferenciar dados duráveis de presença efêmera; detalhamento de backup e restauração foi adiado; não há estratégia aprovada.
- Evitar transmitir cada frame ou partícula: sincronizar configurações, posições e acontecimentos necessários; renderizar localmente.
- Avaliar observabilidade, limites de upload, armazenamento, disponibilidade e custo antes de definir ambiente de produção.

## Pendências

Modelo de implantação, CI/CD, ambientes, gestão de segredos, evolução do armazenamento, retenção, backups, métricas, capacidade por sessão, latência aceitável e escalabilidade horizontal. Não há manifests, pipelines, provisionamento ou plano operacional nesta etapa.

## Referência de arquitetura de dados

Consultar a [baseline de banco 0.1](../architecture/database/README.md) para isolamento lógico, armazenamento de assets e consistência; nenhuma topologia, fornecedor ou provisionamento é autorizado por ela.

## Decisão de armazenamento e capacidade

Consultar [storage.md](storage.md) para a decisão Supabase Storage Free, projeções de arquivos, PostgreSQL e egress, cache e alternativas de expansão. Nenhum provisionamento autorizado.
