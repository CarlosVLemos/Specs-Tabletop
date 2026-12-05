# Infraestrutura — visão inicial

**Estado:** decisões de armazenamento, implantação Docker do frontend e contratos de segurança da aplicação registrados. Direções operacionais SEC-011 a SEC-013 parcialmente aprovadas, pendentes de levantamento da VPS existente. O responsável informa que algumas configurações de acesso à VPS já foram realizadas; não foram verificadas neste projeto. Nenhum ambiente foi provisionado ou alterado por este contrato.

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

A decisão [FE-007](../frontend/README.md#fe-007--api-client-layer-fachada-e-fronteira-pública) aprova reverse proxy como entrada pública HTTPS/WSS e rede privada Docker para backend e PostgreSQL, sem publicar diretamente suas portas na internet. Encaminhar somente as interfaces necessárias e manter operações exclusivamente internas fora da exposição pública. O navegador poderá observar as requisições públicas; autorização continua responsabilidade do backend. Não exigir BFF adicional inicialmente. Nginx é candidato; configuração de redes, TLS, sessões, CORS, rate limiting e limites GraphQL segue por detalhar; SEC-007 a SEC-010 definem os controles iniciais da aplicação. Nenhuma infraestrutura foi provisionada por este contrato; configuração existente não verificada.

Começar simples. Não assumir necessidade de Redis, Kafka, RabbitMQ, Kubernetes ou microsserviços antes de evidência de escala ou disponibilidade. O provedor inicial de arquivos está definido; regiões, domínio, capacidade operacional e demais serviços específicos não estão definidos.

## Preocupações operacionais

- Separar dados e acesso entre tenants, inclusive recursos visuais e sessões. Conforme SEC-005 e SEC-006, isolamento inicial em Go, contexto limitado por operação/transação e privilégio mínimo na persistência; separar credenciais de runtime e administração/migrations. RLS e mecanismos específicos de contexto transacional do pool para suas políticas são evolução posterior, não requisito inicial. Ver [decisões de segurança](../architecture/security-decisions.md).
- Autenticar conexões e controlar acesso temporário de convidados sem conta (uma hora por padrão, prorrogável pelo mestre; dez convidados por padrão); revogação de permissão deve refletir nas conexões ativas.
- Proteger segredos e arquivos privados; não enviar conteúdo oculto ao jogador. SEC-007 a SEC-010 aprovam CSP, proteção CSRF, limites locais no Go e proxy, limites GraphQL/WebSocket e URLs assinadas de curta duração. Rate limiting distribuído e WAF são evoluções, não requisitos iniciais. Definir configurações e limites antes de exposição da superfície correspondente.
- Considerar reconexão, recuperação de estado após falha, ordenação de eventos e prevenção de ações duplicadas.
- Diferenciar dados duráveis de presença efêmera; detalhamento de backup e restauração foi adiado; não há estratégia aprovada.
- Evitar transmitir cada frame ou partícula: sincronizar configurações, posições e acontecimentos necessários; renderizar localmente.
- Avaliar observabilidade, limites de upload, armazenamento, disponibilidade e custo antes de definir ambiente de produção.

## Contratos de segurança e situação operacional — 2026-12-05

[SEC-011 a SEC-013](../architecture/security-decisions.md#sec-011--segmentação-de-redes-exposição-mínima-e-comunicação-segura) aprovam os contratos da aplicação: HTTPS/WSS na fronteira pública, banco/backend sem publicação direta, configuração por ambiente, segredos protegidos no runtime, privilégio mínimo, dependências controladas e requisitos de segurança antes de exposição pública. Não vincular código a detalhes físicos da VPS.

A topologia candidata de duas redes Docker (web e dados), firewall/SSH, hardening do host, containers, TLS, gestão operacional de segredos, backups e monitoramento tem aprovação parcial, não configuração definitiva. O responsável informará o estado da VPS posteriormente. Distinguir controles comprovadamente existentes, propostas ainda não aplicadas, lacunas e evoluções. Não presumir SSH por chave, firewall, redes, certificados ou backups já configurados apenas pelo relato genérico. Não alterar o ambiente sem autorização específica.

Primeira implantação: reconciliar medidas propostas com ambiente existente. Antes de disponibilização pública: verificar exposição efetiva, segurança, recuperação testada e riscos residuais. Evolução: VPN, rootless, segredos centralizados, TLS interno, replicação/alta disponibilidade e eventual experimentação com Kubernetes. Kubernetes não é requisito inicial nem migração aprovada. O levantamento operacional não bloqueia a conclusão do planejamento de segurança da aplicação.

## Pendências

Modelo de implantação, CI/CD, ambientes, gestão de segredos, evolução do armazenamento, retenção, backups, métricas, capacidade por sessão, latência aceitável e escalabilidade horizontal. Não há manifests, pipelines, provisionamento ou plano operacional nesta etapa.

## Referência de arquitetura de dados

Consultar a [baseline de banco 0.1](../architecture/database/README.md) para isolamento lógico, armazenamento de assets e consistência; nenhuma topologia, fornecedor ou provisionamento é autorizado por ela.

## Decisão de armazenamento e capacidade

Consultar [storage.md](storage.md) para a decisão Supabase Storage Free, projeções de arquivos, PostgreSQL e egress, cache e alternativas de expansão. Nenhum provisionamento autorizado.
