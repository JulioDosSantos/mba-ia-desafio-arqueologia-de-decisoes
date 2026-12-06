# ADR-012: Busca Full-Text de Pacientes com Laravel Scout e Meilisearch

**Status:** Rejected
**Date:** 2023-06-06
**Relates to:** [ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md)

## Contexto e Problema

Em maio de 2023, clínicas maiores relataram dificuldade na busca de pacientes pelo nome quando a recepção digitava com erros de ortografia ou sem acentos (ex.: `"Joao Sauza"` para encontrar `"João Souza"`). Para avaliar se um motor de busca dedicado resolveria o problema sem custo operacional excessivo, Marcos Teixeira e Thiago Fonseca propuseram uma prova de conceito (PoC) de duas semanas utilizando Laravel Scout e Meilisearch, mantendo o escopo isolado por clínica no modelo de schema único ([ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md)).

Durante o período de teste, em 24 de maio de 2023, o contêiner do Meilisearch reiniciou de madrugada e perdeu atualizações de índice, fazendo com que pacientes recém-cadastrados do Instituto Ortopédico Serra Azul não aparecessem na busca até reindexação manual.

## Opções Consideradas

1. **Adotar Laravel Scout + Meilisearch como serviço adicional de busca full-text:**
   - Oferece tolerância a erros de digitação e acentuação.
   - Requer operar mais um serviço em produção (gerenciamento de índices, sincronização, reindexação após falhas, backups e alertas).
2. **Manter a busca diretamente no PostgreSQL (revertendo a PoC):**
   - Elimina um componente de infraestrutura adicional e os riscos de dessincronização entre o banco relacional e o índice de busca.
   - Suficiente para o volume atual (maior clínica com ~30 mil pacientes), com margem para aprimorar filtros no próprio PostgreSQL caso necessário.

## Decisão

**Rejeitar** a adoção de Laravel Scout com Meilisearch após a PoC de duas semanas e **reverter completamente** a integração (commits `a9de541`, `307e564` e `c99efbb`), desligando o contêiner do Meilisearch e mantendo a busca de pacientes diretamente no PostgreSQL.

## Consequências

### Consequências Positivas

- Evita adicionar complexidade operacional (mais um serviço para monitorar, fazer backup e reindexar) para um ganho marginal no volume atual de dados.
- Elimina o risco de inconsistência/dessincronização entre cadastros recém-criados no PostgreSQL e resultados da busca na recepção.

### Consequências Negativas

- A busca de pacientes continua sem tolerância nativa a erros de digitação mais complexos típica de motores dedicados, dependendo de eventuais melhorias futuras no próprio PostgreSQL (como `unaccent` ou `pg_trgm`).

## Evidências e Referências

- Discussão da PoC e decisão de descarte no Slack: `contexto/slack/geral.md` (mensagens de 2023-05-09, 2023-05-18, 2023-05-24, 2023-06-06 e 2023-06-07)
- Commits da PoC e reversão: `a08461f` (PoC com Scout), `0494bd3` (Meilisearch no compose), `8629f57` (indexação de pacientes), `a9de541` (revert indexação), `307e564` (revert Meilisearch no compose), `c99efbb` (revert Scout)
- Arquivos atuais relevantes: `app/Http/Controllers/PacienteController.php`, `app/Models/Paciente.php`, `docker-compose.yml`
