# ADR-003: Lembretes Assíncronos com Filas no Redis e Worker Dedicado

**Status:** Accepted
**Date:** 2020-02-12

## Contexto e Problema

No MVP de 2019, o envio de lembretes de consulta era feito de forma síncrona pelo comando `lembretes:enviar`, disparado via cron a cada 10 minutos. Em fevereiro de 2020, com o crescimento da base de clínicas, o comando passou a levar cerca de 14 minutos nos horários de pico devido à lentidão do SMTP da VPS. Como o cron disparava uma nova execução a cada 10 minutos, duas execuções se sobrepunham e enviavam lembretes duplicados (duas ou três vezes) para os mesmos pacientes, gerando reclamações de clientes como a Clínica Movimento.

Apenas adicionar `withoutOverlapping` no agendador evitaria a duplicação, mas faria execuções subsequentes serem puladas, atrasando os lembretes. Era necessário desacoplar a seleção dos agendamentos do envio efetivo das mensagens.

## Opções Consideradas

1. **Fila no Redis com contêiner `worker` dedicado:**
   - Leve para rodar em contêiner próprio na VPS, sem sobrecarregar o PostgreSQL.
   - Suporte nativo no Laravel, permitindo fila dedicada (`notificacoes`) e controle de duplicação com lock em cache.
2. **Driver `database` do Laravel (tabela `jobs` no PostgreSQL):**
   - Descartada porque o polling contínuo e os locks na tabela `jobs` aumentariam a carga sobre o PostgreSQL, que já operava no limite na VPS à tarde, além de introduzir a dúvida sobre em qual schema a tabela residiria.
3. **Amazon SQS:**
   - Descartada porque o Horalis ainda operava em uma VPS e a equipe não quis abrir conta na AWS apenas para hospedar filas.

## Decisão

Adotar processamento **assíncrono com Redis e worker dedicado** para o envio de lembretes:

- Renomear o comando agendado para `lembretes:enfileirar` (com `withoutOverlapping`), responsável apenas por consultar os agendamentos elegíveis e despachar jobs.
- Criar o job `EnviarLembreteAgendamento` processado na fila dedicada `notificacoes` por um contêiner `worker` supervisionado.
- Adicionar trava de deduplicação (lock) para impedir o enfileiramento duplicado do mesmo lembrete e tabela `failed_jobs` para rastreamento de falhas.

## Consequências

### Consequências Positivas

- O tempo de execução do comando agendado caiu de ~14 minutos para ~3 segundos, eliminando a sobreposição e os envios duplicados.
- Base estrutural reutilizada posteriormente para novos canais de notificação ([ADR-004](./ADR-004-abstracao-de-canais-e-sms-via-twilio.md), [ADR-013](./ADR-013-whatsapp-cloud-api-com-fallback-para-sms.md)) e para armazenamento de sessões HTTP no Redis ([ADR-008](./ADR-008-sessoes-http-no-redis.md)).
- Maior resiliência a instabilidades de provedores externos, com retentativas e registro em `failed_jobs`.

### Consequências Negativas

- Introdução de dois novos componentes operacionais para monitorar e manter (Redis e processo worker).
- Necessidade de gerenciar timeouts, retentativas e backoff entre worker, job e `retry_after` do Redis para evitar reenvios em caso de lentidão de provedores externos.

## Evidências e Referências

- Discussão no Slack: `contexto/slack/arquitetura.md` (mensagens de 2020-02-11 a 2020-02-18)
- Commits: `e4cf1d5` (Redis e worker no `docker-compose.yml`), `2fb26b9` (job `EnviarLembreteAgendamento`), `d79772d` (`lembretes:enviar` passa a `lembretes:enfileirar`), `6252025` (tabela de `failed_jobs`), `8142e75` (trava contra lembrete duplicado na fila)
- Arquivos atuais relevantes: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php`
