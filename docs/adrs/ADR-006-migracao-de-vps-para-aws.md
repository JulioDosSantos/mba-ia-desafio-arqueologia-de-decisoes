# ADR-006: Migração de Infraestrutura de VPS Única para AWS

**Status:** Accepted
**Date:** 2021-06-07

## Contexto e Problema

Desde o MVP de 2019, o Horalis rodava em uma única VPS gerenciada manualmente (Nginx, PHP-FPM, PostgreSQL, Redis, worker e cron no mesmo servidor, com deploy via `scripts/deploy.sh`). Com o crescimento da base de clínicas e o lançamento do aplicativo do paciente, a operação em servidor único apresentava sinais de saturação (disco atingindo 85% em maio de 2020 e PostgreSQL sobrecarregado em horários de pico).

Em junho de 2021, a infraestrutura de produção foi migrada da VPS para a AWS, separando serviços gerenciados (RDS para PostgreSQL e ElastiCache para Redis), instâncias da aplicação atrás de load balancer, worker e scheduler em contêiner próprio.

> **Needs Input:** Os registros disponíveis em `contexto/` e no histórico Git registram a conclusão da migração em `2021-06-07` e os ajustes técnicos associados (load balancer, remoção do script de deploy da VPS, scheduler em contêiner próprio e rota de health check), mas não documentam formalmente o motivo executivo detalhado da escolha pela AWS nem as alternativas de provedores de nuvem avaliadas antes da migração.

## Opções Consideradas

1. **Migração para AWS com serviços gerenciados (RDS, ElastiCache, load balancer, aplicação, worker e scheduler separados):**
   - Elimina o ponto único de falha da VPS e descarrega a administração manual de PostgreSQL e Redis para serviços gerenciados.
   - Prepara a aplicação para escalar horizontalmente atrás de um balanceador de carga.
2. **Manter operação em VPS (ou migrar para outros provedores de nuvem):**
   - **Needs Input:** Não há registro documental sobre se outros provedores (como GCP, Azure ou DigitalOcean) ou o escalonamento vertical da VPS foram formalmente avaliados e descartados.

## Decisão

Migrar a infraestrutura de produção da VPS única para a **AWS**, utilizando **Amazon RDS (PostgreSQL)**, **Amazon ElastiCache (Redis)**, instâncias da aplicação Laravel atrás de **load balancer** (com `TrustProxies` e rota de health check), contêiner dedicado para o **worker** e contêiner próprio para o **scheduler**, removendo o script legado `scripts/deploy.sh`.

## Consequências

### Consequências Positivas

- Remoção do gargalo e do ponto único de falha da VPS única, habilitando serviços gerenciados (RDS e ElastiCache) e escalonamento horizontal da aplicação.
- Viabilizou diretamente decisões subsequentes baseadas em serviços AWS e múltiplas instâncias, como anexos no Amazon S3 ([ADR-007](./ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)) e sessões HTTP no Redis ([ADR-008](./ADR-008-sessoes-http-no-redis.md)).
- Separação clara entre execução web, worker de filas e scheduler.

### Consequências Negativas

- Maior complexidade de infraestrutura e necessidade de dedicação especializada (entrada de Thiago Fonseca para cuidar de infra).
- Exigiu adaptação rápida da aplicação para o modelo stateless ao adicionar uma segunda instância atrás do balanceador (expondo o acoplamento de anexos e sessões ao disco local em agosto de 2021).

## Evidências e Referências

- Registro no Slack: `contexto/slack/arquitetura.md` (mensagem de Rafael Lima em 2021-06-07 confirmando término da migração para AWS)
- Contexto de infraestrutura confirmado no postmortem: `docs/postmortems/2022-04-12-deploy-travado.md`
- Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remoção do `scripts/deploy.sh` da VPS), `d93c79b` (scheduler em contêiner próprio), `3f8c39d` (rota de health check)
- Arquivos atuais relevantes: `app/Http/Middleware/TrustProxies.php`, `routes/web.php`, `docker-compose.yml`
