# ADR-010: Migração para Schema Único no PostgreSQL com `tenant_id` e Escopo Global

**Status:** Accepted
**Date:** 2022-05-20
**Supersedes:** [ADR-002](./ADR-002-multi-tenancy-por-schema-no-postgresql.md)
**Depends on:** [ADR-009](./ADR-009-criptografia-em-nivel-de-campo-e-hash-cpf.md)
**Amends:** [ADR-005](./ADR-005-api-rest-v1-com-laravel-sanctum.md)

## Contexto e Problema

Em 12 de abril de 2022, o deploy da release 2.14 (que adicionou a coluna `convenio` e um índice em `agendamentos`) travou em produção: o comando `php artisan tenants:migrate` levou cerca de **5h30** para percorrer os 380 schemas sequencialmente, deixando clínicas em estado misto com erros 500 no painel, na API `/api/v1` e na fila de lembretes (`docs/postmortems/2022-04-12-deploy-travado.md`). Com previsão comercial de ultrapassar 600 clínicas até o fim de 2023, o modelo de um schema por clínica ([ADR-002](./ADR-002-multi-tenancy-por-schema-no-postgresql.md)) tornou-se insustentável para deploys.

Na reunião de engenharia de 20 de maio de 2022, com a criptografia em nível de campo solicitada pela DPO ([ADR-009](./ADR-009-criptografia-em-nivel-de-campo-e-hash-cpf.md)) já encaminhada como pré-requisito obrigatório, o time avaliou alternativas para eliminar o crescimento linear do tempo de migration e o estado misto em deploys.

> **Nota sobre divergência entre fontes:** Em `contexto/slack/geral.md` (`2023-10-17`), Helena Duarte mencionou ao montar uma apresentação para o conselho que *"a unificação do banco foi pra economizar no RDS"*, e Thiago Fonseca confirmou que a conta realmente caiu depois da mudança. Entretanto, a ata contemporânea da decisão (`contexto/atas/2022-05-20-reuniao-tenancy.md`) registra explicitamente que a redução de custo no RDS foi apenas um **efeito colateral bem-vindo**, e não o motivo da escolha — inclusive com pedido expresso de Rafael Lima para não vender a mudança internamente como economia, pois o motivo real era resolver o problema estrutural de deploy e migrations. Esta ADR adota a ata de `2022-05-20` como fonte autoritativa da motivação.

## Opções Consideradas

1. **Schema único (`public`) com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant`):**
   - Todas as tabelas de clínica residem no schema único com `tenant_id`.
   - Trait `BelongsToTenant` aplica escopo global (`TenantScope`) em consultas e preenche `tenant_id` na criação; middleware `IdentificarTenant` resolve o tenant da requisição (e na API `/api/v1` pelo dono do token); jobs carregam `tenant_id` no payload.
   - `php artisan migrate` volta a rodar uma única vez, independentemente do número de clínicas.
2. **Manter um schema por clínica com migrations em paralelo por workers:**
   - Descartada porque apenas reduz o tempo (de ~5h30 para ~50 min com 8 processos em teste), sem eliminar o crescimento linear com o número de clínicas, o estado misto durante o deploy nem o risco de sobrecarga no RDS ao criar índices em paralelo.
3. **Um banco de dados por clínica:**
   - Descartada por agravar o problema de migrações e explodir a gestão e o limite de conexões no RDS.
4. **Schema único com Row Level Security (RLS) do PostgreSQL:**
   - Descartada por conflitar com o pool de conexões (risco de vazamento de variável de sessão entre requisições/jobs em conexões reaproveitadas) e pela falta de domínio prático do time em operar RLS em produção.

## Decisão

Substituir o modelo de schema por clínica ([ADR-002](./ADR-002-multi-tenancy-por-schema-no-postgresql.md)) por **schema único (`public`) com coluna `tenant_id`** em todas as tabelas de clínica, isolamento lógico via trait `BelongsToTenant` e `TenantScope`, identificação do tenant pelo middleware `IdentificarTenant` (incluindo resolução pelo dono do token na API `/api/v1`, emendando [ADR-005](./ADR-005-api-rest-v1-com-laravel-sanctum.md)) e propagação de `tenant_id` nos jobs — executando a migração de dados somente após a conclusão da criptografia de campos ([ADR-009](./ADR-009-criptografia-em-nivel-de-campo-e-hash-cpf.md)).

## Consequências

### Consequências Positivas

- Migrations voltam a executar uma única vez (`php artisan migrate`), com tempo independente da quantidade de clínicas e sem estado misto entre clientes durante deploys.
- Eliminação do comando `tenants:migrate` e da complexidade de gerenciar centenas de schemas.
- Efeito colateral positivo: redução de metadados e conexões no PostgreSQL, permitindo reduzir o porte/custo da instância RDS.

### Consequências Negativas

- Perda do isolamento físico por schema: consultas que contornem o Eloquent (`DB::table`, SQL cru ou `withoutGlobalScopes()`) podem vazar dados entre clínicas, exigindo revisão rigorosa e testes automatizados de isolamento (`f61f605`).
- Necessidade de janela de migração planejada e verificação de contagens para copiar os dados de todos os schemas antigos para o schema `public`.

## Evidências e Referências

- Ata da decisão: `contexto/atas/2022-05-20-reuniao-tenancy.md`
- Postmortem motivador: `docs/postmortems/2022-04-12-deploy-travado.md`
- Fonte divergente analisada: `contexto/slack/geral.md` (mensagem de 2023-10-17)
- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema `public` com `tenant_id`), `f60eb60` (comando para copiar dados dos schemas), `f61f605` (testes de isolamento entre clínicas), `827b1b7` (remoção do schema por clínica), `9356b12` (tenant na API identificado pelo dono do token)
- Arquivos atuais relevantes: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`
