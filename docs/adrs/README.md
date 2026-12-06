# Índice de ADRs — Horalis

Este diretório reúne os **Architecture Decision Records (ADRs)** reconstruídos a partir da arqueologia do repositório Git, da documentação histórica (`docs/ARQUITETURA.md`, `docs/postmortems/`) e dos registros preservados em `contexto/` (atas, e-mails e canais do Slack).

## Tabela de Decisões

| Número | Título | Status | Data |
|--------|--------|--------|------|
| ADR-001 | [Monólito Laravel com Renderização Server-Side em Blade](./ADR-001-monolito-laravel-com-blade-server-side.md) | Accepted | 2019-04-02 |
| ADR-002 | [Multi-Tenancy por Schema no PostgreSQL](./ADR-002-multi-tenancy-por-schema-no-postgresql.md) | Superseded | 2019-04-02 |
| ADR-003 | [Lembretes Assíncronos com Filas no Redis e Worker Dedicado](./ADR-003-lembretes-assincronos-com-redis-e-worker.md) | Accepted | 2020-02-12 |
| ADR-004 | [Abstração de Canais de Lembrete e Envio de SMS via Twilio](./ADR-004-abstracao-de-canais-e-sms-via-twilio.md) | Accepted | 2020-03-10 |
| ADR-005 | [API REST v1 no Monólito com Autenticação via Laravel Sanctum](./ADR-005-api-rest-v1-com-laravel-sanctum.md) | Accepted | 2021-02-17 |
| ADR-006 | [Migração de Infraestrutura de VPS Única para AWS](./ADR-006-migracao-de-vps-para-aws.md) | Accepted | 2021-06-07 |
| ADR-007 | [Armazenamento de Anexos no Amazon S3 com URLs Pré-Assinadas](./ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md) | Accepted | 2021-08-10 |
| ADR-008 | [Armazenamento de Sessões HTTP no Redis](./ADR-008-sessoes-http-no-redis.md) | Accepted | 2021-08-10 |
| ADR-009 | [Criptografia em Nível de Campo (CPF e Notas Clínicas) e Hash HMAC-SHA256 para Busca](./ADR-009-criptografia-em-nivel-de-campo-e-hash-cpf.md) | Accepted | 2022-05-03 |
| ADR-010 | [Migração para Schema Único no PostgreSQL com `tenant_id` e Escopo Global](./ADR-010-migracao-para-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 |
| ADR-011 | [Eventos de Domínio para Reações à Mudança de Status de Agendamento](./ADR-011-eventos-de-dominio-para-mudanca-de-status.md) | Accepted | 2022-10-04 |
| ADR-012 | [Busca Full-Text de Pacientes com Laravel Scout e Meilisearch](./ADR-012-busca-full-text-com-scout-e-meilisearch.md) | Rejected | 2023-06-06 |
| ADR-013 | [WhatsApp Cloud API como Canal Principal de Lembretes com Fallback para SMS](./ADR-013-whatsapp-cloud-api-com-fallback-para-sms.md) | Accepted | 2023-09-12 |

## Linha do Tempo e Relações entre Decisões

```mermaid
flowchart TD
    ADR001["ADR-001 (2019-04-02)<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002 (2019-04-02)<br/>Multi-tenancy por Schema<br/>[Superseded]"]
    ADR003["ADR-003 (2020-02-12)<br/>Lembretes Assíncronos Redis + Worker"]
    ADR004["ADR-004 (2020-03-10)<br/>CanalLembrete + SMS Twilio"]
    ADR005["ADR-005 (2021-02-17)<br/>API REST v1 + Sanctum"]
    ADR006["ADR-006 (2021-06-07)<br/>Migração VPS para AWS"]
    ADR007["ADR-007 (2021-08-10)<br/>Anexos no S3 com URLs Pré-assinadas"]
    ADR008["ADR-008 (2021-08-10)<br/>Sessões HTTP no Redis"]
    ADR009["ADR-009 (2022-05-03)<br/>Criptografia de Campos + Hash CPF"]
    ADR010["ADR-010 (2022-05-20)<br/>Schema Único com tenant_id"]
    ADR011["ADR-011 (2022-10-04)<br/>Eventos de Domínio de Status"]
    ADR012["ADR-012 (2023-06-06)<br/>Scout + Meilisearch<br/>[Rejected]"]
    ADR013["ADR-013 (2023-09-12)<br/>WhatsApp Cloud API + Fallback SMS"]

    ADR005 <-->|relates to| ADR001
    ADR010 -->|supersedes| ADR002
    ADR004 -->|depends on| ADR003
    ADR013 -->|amends| ADR004
    ADR010 -->|amends| ADR005
    ADR007 -->|depends on| ADR006
    ADR008 -->|depends on| ADR003
    ADR008 -->|depends on| ADR006
    ADR007 <-->|relates to| ADR008
    ADR010 -->|depends on| ADR009
    ADR011 -->|relates to| ADR001
    ADR012 -->|relates to| ADR010
    ADR013 -->|depends on| ADR003
```

## Candidatos Avaliados que Não Pedem ADR

Para separar decisões arquiteturais de mudanças rotineiras, cada candidato foi avaliado pela **Regra dos 3 Es** (**Estrutural**, **Evidente**, **Estável**). Os 8 itens abaixo foram descartados por não atenderem aos critérios:

1. **Troca do formatador `php-cs-fixer` pelo Laravel Pint (`d179407`, `97ab0bf`, `contexto/slack/geral.md` em 2023-01-10):**
   - *Justificativa (3 Es):* Não é **Estrutural**. Trata-se de convenção de estilo e ferramenta de formatação de código, sem impacto na arquitetura, nos contratos ou no comportamento em runtime.
2. **Hotfix de fuso horário nos lembretes (`81c9949`, `contexto/slack/geral.md` em 2022-11-08):**
   - *Justificativa (3 Es):* Não é **Estrutural**. Foi a correção pontual de um bug (comparação usando `now()` em UTC do PostgreSQL em vez do fuso horário da clínica), não uma escolha arquitetural entre alternativas estruturantes.
3. **Ajuste de `timeout`, `tries` e `backoff` dos jobs de lembrete (`83763e2`, `contexto/slack/arquitetura.md` em 2024-03-12):**
   - *Justificativa (3 Es):* Não é **Estrutural** nem **Estável**. É calibração operacional de parâmetros de fila dentro da arquitetura já decidida na ADR-003, facilmente ajustável conforme o comportamento dos provedores.
4. **Upgrades rotineiros de versão de Laravel, PHP e PostgreSQL (`5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `c83bd4a`):**
   - *Justificativa (3 Es):* Não são **Estruturais**. Manutenção evolutiva de ciclo de vida da mesma stack (Laravel 5.8 → 10, PHP 7.4 → 8.2, PostgreSQL 13 → 16) sem mudança de arquitetura ou paradigma.
5. **Refatoração interna extraindo `App\Agenda\Disponibilidade` (`e3b2252`, `a09664a`, `8cd4f7d`):**
   - *Justificativa (3 Es):* Não é **Estrutural**. Refatoração local de organização de código para reutilizar o cálculo de horários livres entre painel web e API, sem alterar fronteiras de sistema ou integrações.
6. **Funcionalidades de negócio sem impacto estrutural (`e28ebbc` link de teleconsulta, `bc6e413` campo de convênio no agendamento, `7af58ab` lista de espera):**
   - *Justificativa (3 Es):* Não são **Estruturais**. Adição de campos e fluxos funcionais que seguem integralmente a arquitetura existente (monólito, schema único, eventos de domínio).
7. **Planos especulativos em `docs/ARQUITETURA.md` (API GraphQL e microsserviço de agenda em 2020):**
   - *Justificativa (3 Es):* Não são **Evidentes** nem **Estáveis**. Eram intenções futuras registradas em julho de 2019 que nunca foram implementadas nem decididas em produção (o app adotou REST na ADR-005 e a agenda permaneceu no monólito).
8. **Ajustes de DX e ambiente local no Docker Compose (`eff7ee9` entrypoint aguardando Postgres/migrations, `989d7cc` tags fixas de imagem):**
   - *Justificativa (3 Es):* Não são **Estruturais**. Melhorias de ergonomia de desenvolvimento local (DX) e reprodutibilidade de contêineres de dev, sem impacto na arquitetura de produção.
