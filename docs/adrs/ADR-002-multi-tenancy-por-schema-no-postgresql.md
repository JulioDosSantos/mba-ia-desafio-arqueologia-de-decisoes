# ADR-002: Multi-Tenancy por Schema no PostgreSQL

**Status:** Superseded
**Date:** 2019-04-02
**Superseded by:** [ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md)

## Contexto e Problema

O Horalis armazena dados de saúde de pacientes, classificados pela LGPD como dados pessoais sensíveis. Durante o kickoff técnico de 2 de abril de 2019, Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio) de que os dados de cada clínica deveriam ficar isolados uns dos outros da forma mais forte viável, de modo que um erro de programação não expusesse pacientes de uma clínica para outra.

Era necessário definir o modelo de multi-tenancy no PostgreSQL que garantisse esse isolamento desde o MVP.

## Opções Consideradas

1. **Um schema por clínica no PostgreSQL (`clinica_<slug>`):**
   - O schema `public` guarda apenas tabelas compartilhadas (`tenants` e `users`).
   - Cada clínica recebe seu próprio schema com todas as tabelas operacionais (profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos).
   - Um middleware ajusta o `search_path` da conexão para `clinica_<slug>, public` a cada requisição, e as migrations de clínica ficam isoladas em `database/migrations/tenant`.
2. **Banco único (schema único) com coluna `clinica_id` em cada tabela:**
   - Descartada no momento do MVP pelo risco de vazamento de dados entre clínicas caso uma consulta esquecesse o filtro pela coluna de clínica.

## Decisão

Adotar o modelo de **multi-tenancy por schema no PostgreSQL** (`clinica_<slug>`), com middleware `DefinirSchemaTenant` alterando o `search_path`, migrations separadas em `database/migrations/tenant` e comandos Artisan dedicados (`tenants:migrate` e `tenants:criar`).

## Consequências

### Consequências Positivas

- Isolamento físico das tabelas por clínica no banco de dados: uma consulta sem filtro explícito não consegue enxergar registros de outra clínica.
- Atendimento direto à recomendação jurídica inicial para conformidade com a LGPD no lançamento do MVP.

### Consequências Negativas

- O tempo de execução das migrations cresce linearmente com o número de clínicas, pois `tenants:migrate` precisa percorrer todos os schemas sequencialmente.
- Durante deploys com alterações de schema, o sistema entra em estado misto (parte das clínicas já migrada e parte no schema antigo), gerando erros 500. Esse problema culminou no incidente de 12/04/2022 (5h30 de indisponibilidade parcial com 380 schemas), levando à substituição desta decisão pela [ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md).
- Maior consumo de metadados e conexões no PostgreSQL à medida que a base de clientes cresceu.

## Evidências e Referências

- Ata do kickoff técnico: `contexto/atas/2019-04-02-kickoff-tecnico.md`
- Documentação inicial: `docs/ARQUITETURA.md`
- Postmortem que motivou a substituição: `docs/postmortems/2022-04-12-deploy-travado.md`
- Commits: `7a4da6a` (schema por clínica, migrations separadas e `search_path` no middleware), `797ec44` (comando `tenants:migrate`), `47031f4` (comando `tenants:criar`), `827b1b7` (remoção do schema por clínica em junho de 2022)
- Arquivos atuais relacionados ao modelo atual de tenants: `app/Models/Tenant.php`, `config/database.php`
