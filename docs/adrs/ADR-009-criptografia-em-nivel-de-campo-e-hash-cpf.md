# ADR-009: Criptografia em Nível de Campo (CPF e Notas Clínicas) e Hash HMAC-SHA256 para Busca

**Status:** Accepted
**Date:** 2022-05-03

## Contexto e Problema

Após o incidente de deploy travado de 12/04/2022 (`docs/postmortems/2022-04-12-deploy-travado.md`), a equipe técnica passou a avaliar a unificação dos schemas de clínicas em um único schema no PostgreSQL. Em consulta formal sobre os impactos na LGPD, a Encarregada de Dados (DPO) externa Paula Mendes respondeu em 3 de maio de 2022 definindo condições obrigatórias para qualquer unificação futura:

1. Embora a unificação não seja proibida pela LGPD, ela remove a separação física entre clínicas; portanto, `cpf` e `notas_clinicas` (dados sensíveis de saúde) precisam ser gravados já criptografados pela aplicação, campo a campo.
2. A criptografia em repouso do disco do RDS não é suficiente, pois protege apenas contra roubo de disco/backup, não contra consultas SQL indevidas ou acesso direto ao banco.
3. A recepção precisa continuar buscando pacientes por CPF, o que não é possível diretamente sobre texto cifrado não determinístico.
4. A criptografia em nível de campo e a conversão de todos os dados existentes precisavam estar em produção **antes** de iniciar a migração estrutural do banco.

## Opções Consideradas

1. **Cast `encrypted` do Laravel para `cpf` e `notas_clinicas` + coluna `cpf_hash` (HMAC-SHA256 com chave própria) para busca:**
   - Criptografa e descriptografa de forma transparente na camada de aplicação usando a chave da aplicação fora do banco.
   - Permite busca exata por CPF comparando o HMAC-SHA256 determinístico, sem expor o número em texto claro nem permitir reversão a partir do hash.
   - Atende integralmente às quatro recomendações da DPO.
2. **Confiar apenas na criptografia em repouso do Amazon RDS:**
   - Descartada pela DPO por não proteger contra acesso direto ao banco ou consultas mal escritas que vazem registros entre clínicas.
3. **Unificar o banco primeiro e criptografar os campos posteriormente:**
   - Descartada explicitamente pela DPO para evitar janela de exposição de dados sensíveis unificados em texto claro.

## Decisão

Implementar **criptografia em nível de campo** no model `Paciente` usando o cast `encrypted` do Laravel para os atributos `cpf` e `notas_clinicas`, acompanhada de uma coluna `cpf_hash` calculada via **HMAC-SHA256** com chave secreta própria (serviço `App\Criptografia\HashCpf`) para suportar buscas por CPF. Criar comando dedicado (`CriptografarDadosPacientes`) para converter todos os registros legados antes da migração de multi-tenancy ([ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md)).

## Consequências

### Consequências Positivas

- Dados sensíveis (`cpf` e `notas_clinicas`) ficam ilegíveis em consultas diretas ao PostgreSQL, backups ou vazamentos de leitura SQL sem acesso às chaves da aplicação.
- Preservação da busca rápida e indexável por CPF na recepção via `cpf_hash`.
- Cumprimento do pré-requisito formal da DPO que destravou a unificação do modelo de multi-tenancy ([ADR-010](./ADR-010-migracao-para-schema-unico-com-tenant-id.md)).

### Consequências Negativas

- Gestão crítica de chaves: a perda ou rotação mal planejada da chave de criptografia (`APP_KEY`) ou da chave de HMAC inviabiliza a leitura dos dados e a busca por CPF.
- Impossibilidade de realizar buscas parciais (`LIKE`) diretamente sobre `cpf` ou `notas_clinicas` no banco de dados.

## Evidências e Referências

- Orientação formal da DPO: `contexto/emails/2022-05-03-dpo-criptografia.md`
- Confirmação como pré-requisito da unificação: `contexto/atas/2022-05-20-reuniao-tenancy.md`
- Commits: `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes de criptografia e busca por CPF)
- Arquivos atuais relevantes: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Console/Commands/CriptografarDadosPacientes.php`
