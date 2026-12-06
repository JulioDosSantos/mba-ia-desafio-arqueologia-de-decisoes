# ADR-007: Armazenamento de Anexos no Amazon S3 com URLs Pré-Assinadas

**Status:** Accepted
**Date:** 2021-08-10
**Depends on:** [ADR-006](./ADR-006-migracao-de-vps-para-aws.md)
**Relates to:** [ADR-008](./ADR-008-sessoes-http-no-redis.md)

## Contexto e Problema

Após a migração para a AWS ([ADR-006](./ADR-006-migracao-de-vps-para-aws.md)), em 9 de agosto de 2021 foi adicionada uma segunda instância da aplicação atrás do balanceador de carga. No dia seguinte (`2021-08-10`), clínicas (como a Clínica Movimento) relataram erro 404 intermitente ao abrir exames e documentos recém-enviados.

A causa raiz era que os anexos ainda eram gravados no disco local do servidor (`storage/app/anexos`): quando o upload caía em uma instância e o download na outra, o arquivo não era encontrado. Como os anexos contêm exames e documentos sensíveis de pacientes, o armazenamento compartilhado também precisava garantir que os arquivos nunca ficassem expostos publicamente.

## Opções Consideradas

1. **Amazon S3 privado com criptografia, IAM role restrita e download via URL pré-assinada (`temporaryUrl`):**
   - Armazenamento de objetos gerenciado, desacoplado das instâncias da aplicação, nativo do ecossistema AWS já adotado.
   - Bucket com bloqueio de acesso público e acesso temporário gerado sob demanda após validação de autenticação/autorização no Laravel.
   - Em desenvolvimento local, emulado via serviço S3 compatível (MinIO) no `docker-compose.yml`.
2. **Sistema de arquivos compartilhado entre instâncias (ex.: Amazon EFS ou NFS):**
   - **Needs Input:** Os registros em `contexto/slack/arquitetura.md` não mencionam se alternativas de filesystem compartilhado (como EFS ou NFS) foram avaliadas antes da decisão imediata pelo S3.

## Decisão

Migrar o armazenamento de anexos de agendamentos do disco local para um **bucket privado no Amazon S3** (com bloqueio de acesso público, criptografia habilitada e role IAM restrita a `put`/`get`), servindo os downloads exclusivamente por meio de **URLs pré-assinadas (`temporaryUrl`)** de curta duração. Criar comando de migração (`anexos:migrar-para-s3`) para transferir os ~41 mil arquivos existentes e configurar serviço S3 local no `docker-compose.yml` para desenvolvimento.

## Consequências

### Consequências Positivas

- Aplicação torna-se stateless em relação a arquivos de usuários, viabilizando múltiplas instâncias atrás do balanceador de carga (em conjunto com [ADR-008](./ADR-008-sessoes-http-no-redis.md)).
- Segurança reforçada para documentos de saúde: arquivos nunca ficam públicos e cada download exige autenticação prévia na aplicação para emissão da URL temporária.
- Durabilidade gerenciada e eliminação do risco de esgotamento de disco nas instâncias web.

### Consequências Negativas

- Dependência direta de um serviço proprietário/compatível com S3 (exigindo serviço local no Docker Compose e `Storage::fake()` nos testes).
- Pequena sobrecarga de latência e custo de requisições/armazenamento no S3 em comparação ao disco local.

## Evidências e Referências

- Discussão no Slack: `contexto/slack/arquitetura.md` (mensagens de 2021-08-10 a 2021-08-19)
- Commits: `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais para o S3), `6ac7756` (ajuste de `content-type` dos anexos), `e1f518b` (testes de anexos com `Storage::fake()`)
- Arquivos atuais relevantes: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`
