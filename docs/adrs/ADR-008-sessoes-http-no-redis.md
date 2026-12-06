# ADR-008: Armazenamento de Sessões HTTP no Redis

**Status:** Accepted
**Date:** 2021-08-10
**Depends on:** [ADR-003](./ADR-003-lembretes-assincronos-com-redis-e-worker.md), [ADR-006](./ADR-006-migracao-de-vps-para-aws.md)
**Relates to:** [ADR-007](./ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)

## Contexto e Problema

No mesmo incidente de 10 de agosto de 2021 causado pela ativação da segunda instância da aplicação atrás do balanceador de carga na AWS ([ADR-006](./ADR-006-migracao-de-vps-para-aws.md)), usuários do painel Blade passaram a ser deslogados aleatoriamente durante o uso.

A causa raiz era que o driver de sessão continuava configurado em arquivo local (`storage/framework/sessions`): ao alternar requisições entre as duas instâncias, a segunda instância não encontrava o arquivo de sessão criado pela primeira.

## Opções Consideradas

1. **Driver de sessão `redis` reutilizando o Redis/ElastiCache já existente:**
   - O Redis já estava em operação na infraestrutura para as filas assíncronas ([ADR-003](./ADR-003-lembretes-assincronos-com-redis-e-worker.md)) e gerenciado via ElastiCache na AWS ([ADR-006](./ADR-006-migracao-de-vps-para-aws.md)).
   - Alteração de baixa complexidade (`SESSION_DRIVER=redis`), com baixa latência e sem sobrecarregar o PostgreSQL.
2. **Sticky sessions no balanceador de carga ou driver `database` no PostgreSQL:**
   - **Needs Input:** Os registros em `contexto/slack/arquitetura.md` não documentam se alternativas como sticky sessions no load balancer ou armazenamento de sessões no PostgreSQL (`SESSION_DRIVER=database`) foram formalmente avaliadas antes de optar diretamente pelo Redis.

## Decisão

Configurar o armazenamento de **sessões HTTP no Redis** (`SESSION_DRIVER=redis`), reutilizando a instância de Redis/ElastiCache já provisionada para o sistema, removendo o estado de sessão do disco local das instâncias web.

## Consequências

### Consequências Positivas

- Eliminação dos logouts aleatórios em ambiente com múltiplas instâncias atrás do balanceador de carga.
- Implementação imediata e sem custo adicional de infraestrutura, aproveitando o ElastiCache já existente.
- Em conjunto com [ADR-007](./ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md), concluiu a transição da camada web para um modelo stateless.

### Consequências Negativas

- O Redis/ElastiCache passa a ser dependência crítica também para a autenticação do painel web (uma indisponibilidade ou reinício sem persistência derruba sessões ativas).
- Compartilhamento do mesmo serviço Redis entre filas de lembretes e sessões exige atenção ao dimensionamento de memória e políticas de expiração.

## Evidências e Referências

- Discussão no Slack: `contexto/slack/arquitetura.md` (mensagens de 2021-08-10 a 2021-08-18)
- Commit: `4e96d46` (sessões no Redis)
- Arquivos atuais relevantes: `config/session.php`, `config/database.php`
