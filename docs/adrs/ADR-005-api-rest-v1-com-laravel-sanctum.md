# ADR-005: API REST v1 no Monólito com Autenticação via Laravel Sanctum

**Status:** Accepted
**Date:** 2021-02-17
**Relates to:** [ADR-001](./ADR-001-monolito-laravel-com-blade-server-side.md)
**Amended by:** [ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md)

## Contexto e Problema

Em fevereiro de 2021, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do aplicativo móvel do paciente (ver horários livres, marcar consulta, listar agendamentos e cancelar). Até então, o Horalis era servido integralmente por telas Blade server-side ([ADR-001](./ADR-001-monolito-laravel-com-blade-server-side.md)).

Era necessário expor uma API para o aplicativo móvel definindo estilo arquitetural, estratégia de versionamento (considerando que aplicativos em lojas não podem forçar atualização imediata dos usuários) e mecanismo de autenticação revogável por dispositivo.

> **Nota sobre divergência entre fontes:** O documento `docs/ARQUITETURA.md` (atualizado em julho de 2019) mencionava em "Próximos passos" a intenção futura de criar um app em React Native consumindo uma **API GraphQL**. Entretanto, o histórico real de decisão em `contexto/slack/arquitetura.md` (2021-02-17) e o código efetivamente implementado demonstram que essa ideia especulativa de 2019 nunca foi adotada: a equipe decidiu explicitamente por uma **API REST versionada em `/api/v1`**. Esta ADR adota o rastro de 2021 e o código em produção como fonte de verdade.

## Opções Consideradas

1. **API REST no mesmo monólito, versionada na URL (`/api/v1`) com Laravel Sanctum:**
   - Reutiliza o domínio, os models e a infraestrutura do monólito em `routes/api.php`.
   - Versionamento na URL facilita roteamento, leitura de logs e configuração da base URL no app.
   - Laravel Sanctum é pacote oficial do ecossistema, gera tokens opacos persistidos em banco (`personal_access_tokens`) e permite revogação imediata por dispositivo apenas removendo o registro.
2. **Versionamento via header HTTP:**
   - Descartada por ser menos visível nos logs e mais trabalhosa para rotear em comparação ao prefixo `/api/v1`.
3. **Autenticação JWT stateless (`tymon/jwt-auth`):**
   - Descartada pela dificuldade de revogação imediata (ex.: paciente perde o celular ou clínica bloqueia o acesso), o que exigiria manter blacklist em cache ou refresh tokens, reinventando sessões sobre JWT, além de adicionar dependência de terceiros.

## Decisão

Construir uma **API REST versionada na URL (`/api/v1`)** dentro do próprio monólito Laravel (`routes/api.php`), utilizando **Laravel Sanctum** com um token opaco por dispositivo para autenticação de pacientes.

*(Nota de evolução: originalmente em 2021, a tabela `personal_access_tokens` residia no schema de cada clínica e o app enviava o header `X-Clinica`; após a unificação do banco em 2022, essa identificação passou a ser feita pelo dono do token, conforme [ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md).)*

## Consequências

### Consequências Positivas

- Entrega rápida da API reutilizando regras de negócio e estrutura do monólito, sem criar um novo serviço para operar.
- Revogação simples e imediata de tokens por dispositivo sem necessidade de blacklist distribuída.
- Estabilidade de contrato preservada ao longo dos anos (em agosto de 2023 o app 3.0 continuava operando sobre `/api/v1` sem necessidade de `/api/v2`).

### Consequências Negativas

- Necessidade de manter retrocompatibilidade estrita nos payloads da `/api/v1` enquanto versões antigas do app permanecerem instaladas.
- Cada requisição autenticada na API realiza consulta à tabela `personal_access_tokens` para validação do token.

## Evidências e Referências

- Discussão no Slack: `contexto/slack/arquitetura.md` (mensagens de 2021-02-17 a 2021-03-24 e 2023-08-01)
- Documento divergente (plano especulativo anterior): `docs/ARQUITETURA.md`
- Commits: `4381c6b` (instalação do Sanctum), `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `9356b12` (ajuste de identificação de tenant pelo dono do token após ADR-010)
- Arquivos atuais relevantes: `routes/api.php`, `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`
