# High-Level Design (HLD) — Horalis

> **Escopo deste documento:** Este HLD descreve exclusivamente o estado atual (`HEAD`) da plataforma **Horalis**, um SaaS multi-tenant de gestão de agenda para clínicas médicas e odontológicas. As decisões arquiteturais vigentes que fundamentam este desenho estão registradas nas ADRs linkadas ao longo do texto.

---

## 1. Objetivo técnico

A **Horalis** é uma plataforma SaaS multi-tenant construída para gerenciar a operação de agendamento de clínicas de pequeno e médio porte, atendendo dois públicos principais:

- **Equipe da Clínica (recepção, profissionais e gestores):** utiliza o painel web server-side para consultar a grade de horários, criar e alterar status de agendamentos, cadastrar pacientes, gerenciar profissionais, anexar exames/receitas e acompanhar a lista de espera.
- **Pacientes:** interagem com a clínica por meio de um aplicativo mobile externo que consome a API REST `/api/v1` para consultar horários disponíveis, criar agendamentos e cancelar consultas próprias, além de receberem lembretes automáticos via WhatsApp (com fallback para SMS).

Do ponto de vista técnico, a arquitetura atual prioriza:

- Simplicidade operacional com um monólito modular em **Laravel 10 / PHP 8.2** ([ADR-001](./adrs/ADR-001-monolito-laravel-com-blade-server-side.md));
- Isolamento lógico de tenants em um **schema único (`public`)** no PostgreSQL 16 via `tenant_id` e `TenantScope` ([ADR-010](./adrs/ADR-010-migracao-para-schema-unico-com-tenant-id.md));
- Execução assíncrona de notificações com **Redis** e workers dedicados ([ADR-003](./adrs/ADR-003-lembretes-assincronos-com-redis-e-worker.md), [ADR-004](./adrs/ADR-004-abstracao-de-canais-e-sms-via-twilio.md), [ADR-013](./adrs/ADR-013-whatsapp-cloud-api-com-fallback-para-sms.md));
- Armazenamento desacoplado de anexos no **Amazon S3** com URLs pré-assinadas ([ADR-007](./adrs/ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)) e sessões HTTP centralizadas no **Redis** ([ADR-008](./adrs/ADR-008-sessoes-http-no-redis.md)) para suportar escala horizontal na **AWS** ([ADR-006](./adrs/ADR-006-migracao-de-vps-para-aws.md));
- Proteção de dados pessoais sensíveis (LGPD) por criptografia em nível de campo e busca por hash HMAC-SHA256 ([ADR-009](./adrs/ADR-009-criptografia-em-nivel-de-campo-e-hash-cpf.md)).

---

## 2. Arquitetura geral

A aplicação opera como um **monólito modular Laravel 10 (PHP 8.2)**. O Docker Compose descreve o ambiente de desenvolvimento. A [ADR-006](./adrs/ADR-006-migracao-de-vps-para-aws.md) registra a migração para a AWS com balanceador de carga, RDS e ElastiCache. Três processos compartilham a mesma base de código:

1. **Aplicação Web/API (`app` — PHP-FPM atrás do `nginx`):** serve o painel web em Blade ([ADR-001](./adrs/ADR-001-monolito-laravel-com-blade-server-side.md)) e a API REST `/api/v1` autenticada por Sanctum ([ADR-005](./adrs/ADR-005-api-rest-v1-com-laravel-sanctum.md)).
2. **Worker de Filas (`worker`):** executa `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`, consumindo jobs assíncronos de envio de lembretes ([ADR-003](./adrs/ADR-003-lembretes-assincronos-com-redis-e-worker.md)).
3. **Agendador (`scheduler`):** executa `php artisan schedule:work`, disparando periodicamente o comando `lembretes:enfileirar` a cada 10 minutos com proteção `withoutOverlapping()`.

Os serviços de dados e integrações que sustentam o monólito são:

- **PostgreSQL 16 (RDS em produção):** banco relacional único no schema `public`, com todas as entidades operacionais particionadas logicamente por `tenant_id` ([ADR-010](./adrs/ADR-010-migracao-para-schema-unico-com-tenant-id.md)).
- **Redis 7 (ElastiCache em produção):** armazena sessões HTTP (`SESSION_DRIVER=redis`, [ADR-008](./adrs/ADR-008-sessoes-http-no-redis.md)), filas de jobs (`QUEUE_CONNECTION=redis`, [ADR-003](./adrs/ADR-003-lembretes-assincronos-com-redis-e-worker.md)) e cache/locks do agendador.
- **Armazenamento de anexos:** o Amazon S3 mantém os arquivos clínicos em um bucket privado. Em desenvolvimento, o serviço `s3` do Compose usa Adobe S3Mock na porta 9090. A aplicação gera URLs pré-assinadas para ambos os ambientes ([ADR-007](./adrs/ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)).
- **Integrações externas:** Meta WhatsApp Cloud API (canal primário), Twilio SMS API (canal de fallback, [ADR-004](./adrs/ADR-004-abstracao-de-canais-e-sms-via-twilio.md), [ADR-013](./adrs/ADR-013-whatsapp-cloud-api-com-fallback-para-sms.md)) e Sentry (monitoramento de exceções). A configuração local padrão registra lembretes em log e vem com o DSN do Sentry vazio.

Os diagramas C4 correspondentes estão disponíveis em:
- Contexto (C1): [`docs/c4/horalis-c1.puml`](./c4/horalis-c1.puml)
- Containers (C2): [`docs/c4/horalis-c2.puml`](./c4/horalis-c2.puml)
- Componentes da Aplicação Laravel (C3): [`docs/c4/horalis-c3.puml`](./c4/horalis-c3.puml)

---

## 3. Componentes

Dentro do container principal da aplicação Laravel (`app`), a lógica é organizada nos seguintes componentes internos:

| Componente | Responsabilidade principal | Principais classes / artefatos |
| :--- | :--- | :--- |
| **Painel Web (Blade Controllers)** | Renderização server-side do painel operacional da clínica (login, agenda, agendamentos, pacientes, anexos, profissionais e lista de espera). | `LoginController`, `AgendaController`, `AgendamentoController`, `PacienteController`, `AnexoController`, `ProfissionalController`, `ListaEsperaController` |
| **API REST v1 (Controllers + Resources)** | Exposição de endpoints JSON versionados sob `/api/v1` para o aplicativo mobile do paciente, com autenticação via tokens Sanctum. | `Api\V1\AuthController`, `Api\V1\HorarioController`, `Api\V1\AgendamentoController`, `AgendamentoResource` |
| **Middleware e Multi-Tenancy** | Resolução do tenant ativo pela identidade autenticada, propagação do contexto e filtragem de consultas Eloquent por `tenant_id`. | `IdentificarTenant` (middleware `tenant`), `TenantContext`, `TenantScope`, trait `BelongsToTenant` |
| **Domínio de Agenda** | Cálculo de horários livres considerando grade semanal, bloqueios, feriados e agendamentos existentes. | `App\Agenda\Disponibilidade`, `config/feriados.php` |
| **Gestão de Anexos** | Upload de arquivos clínicos para o Amazon S3 (ou `s3mock` local) com chaves particionadas por tenant e geração de URLs pré-assinadas com validade temporária. | `ArmazenamentoAnexos`, `AnexoController` |
| **Criptografia LGPD** | Criptografia transparente em repouso para campos sensíveis (`cpf` e `notas_clinicas`) via casts `encrypted` do Eloquent e geração de índice cego determinístico (`cpf_hash`) com HMAC-SHA256. | `HashCpf`, casts `encrypted` em `Paciente` e `Agendamento` |
| **Eventos e Listeners de Domínio** | Registro da transição de status em log e atualização das entradas elegíveis da lista de espera em cancelamentos. | `AgendamentoStatusAlterado`, `RegistrarMudancaDeStatus`, `AvisarListaEspera` ([ADR-011](./adrs/ADR-011-eventos-de-dominio-para-mudanca-de-status.md)) |

O `scheduler` roda `EnfileirarLembretes`. O `worker` executa `EnviarLembreteAgendamento` e usa `CanalComFallback`, `WhatsAppCloud` e `SmsTwilio` para selecionar e acionar o canal de entrega.

---

## 4. Fluxo de requisição

### 4.1. Painel Web (Equipe da Clínica)

1. O navegador da equipe envia a requisição ao `nginx`. No Compose o acesso é HTTP pela porta 8080. O balanceador de carga de produção está documentado na [ADR-006](./adrs/ADR-006-migracao-de-vps-para-aws.md).
2. O `nginx` encaminha requisições PHP via FastCGI (`:9000`) ao container `app` (PHP-FPM).
3. O Laravel recupera a sessão HTTP do **Redis** ([ADR-008](./adrs/ADR-008-sessoes-http-no-redis.md)) e autentica o usuário (`User`).
4. O middleware `tenant` (`IdentificarTenant`) resolve o `tenant_id` do usuário autenticado e o registra no `TenantContext`.
5. O controller Blade aciona os models Eloquent (automaticamente filtrados pelo `TenantScope` com `WHERE tenant_id = ?`) e serviços de domínio (`Disponibilidade`, `ArmazenamentoAnexos`, `HashCpf`).
6. Ao alterar o status de um agendamento (`PATCH /agendamentos/{id}/status`), o controller dispara o evento `AgendamentoStatusAlterado` ([ADR-011](./adrs/ADR-011-eventos-de-dominio-para-mudanca-de-status.md)), executando os listeners `RegistrarMudancaDeStatus` e `AvisarListaEspera`.
7. Para anexos, o upload grava o objeto no **Amazon S3** e o download (`GET /anexos/{id}`) redireciona o navegador para uma URL pré-assinada temporária ([ADR-007](./adrs/ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)).
8. O Laravel renderiza a view Blade e retorna HTML ao cliente.

### 4.2. API REST v1 (Aplicativo Mobile do Paciente)

1. O aplicativo mobile envia `POST /api/v1/auth/token` com `email`, `senha` e o slug `clinica`. O campo `dispositivo` é opcional. Após validar as credenciais do paciente naquela clínica, a API emite um bearer token pelo **Laravel Sanctum** ([ADR-005](./adrs/ADR-005-api-rest-v1-com-laravel-sanctum.md)).
2. Nas requisições subsequentes (`/api/v1/horarios`, `/api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}`), o middleware `auth:sanctum` valida o token na tabela `personal_access_tokens`.
3. O middleware `tenant` (`IdentificarTenant`) identifica o `tenant_id` associado ao paciente autenticado e ativa o `TenantContext`.
4. Na criação de agendamento, a operação usa uma transação e trava o registro do profissional (`lockForUpdate`) antes de verificar a disponibilidade. O campo opcional `reagendar_de` permite criar um novo agendamento e cancelar o anterior na mesma transação.
5. No cancelamento (`DELETE /api/v1/agendamentos/{id}`), a API responde `204` sem corpo. A transição para cancelado dispara `AgendamentoStatusAlterado`.
6. As respostas de listagem e criação usam `AgendamentoResource` para serializar agendamentos em JSON.

### 4.3. Fluxo Assíncrono de Lembretes

1. A cada 10 minutos, o container `scheduler` executa `php artisan lembretes:enfileirar` (`withoutOverlapping()`).
2. O comando consulta os agendamentos elegíveis por clínica no PostgreSQL, verifica a chave de deduplicação no cache e despacha `EnviarLembreteAgendamento` para a fila `notificacoes` no **Redis** ([ADR-003](./adrs/ADR-003-lembretes-assincronos-com-redis-e-worker.md)).
3. O container `worker` localiza o agendamento pelo ID, carrega os dados associados e confirma que ele está ativo e ainda sem `lembrete_enviado_em` antes de acionar `CanalComFallback` ([ADR-004](./adrs/ADR-004-abstracao-de-canais-e-sms-via-twilio.md), [ADR-013](./adrs/ADR-013-whatsapp-cloud-api-com-fallback-para-sms.md)).
4. Nos drivers externos, `WhatsAppCloud` tenta entregar pela **Meta WhatsApp Cloud API** quando o paciente tem telefone e aceita WhatsApp. Se o canal for inelegível ou falhar, `CanalComFallback` tenta `SmsTwilio` para pacientes com telefone. Os drivers locais padrão registram a entrega em log.
5. Após envio bem-sucedido, o campo `lembrete_enviado_em` é persistido no PostgreSQL; falhas persistentes após 3 tentativas são registradas em `failed_jobs`.

---

## 5. Modelo de dados

Todas as tabelas residem no **schema único `public`** do PostgreSQL 16 ([ADR-010](./adrs/ADR-010-migracao-para-schema-unico-com-tenant-id.md)). O isolamento lógico entre clínicas é garantido pela coluna `tenant_id` nas tabelas de domínio, com chave estrangeira para `tenants(id)` e filtragem automática via `TenantScope`.

### Tabelas globais / infraestrutura

| Tabela | Propósito | Observações |
| :--- | :--- | :--- |
| `tenants` | Cadastro das clínicas (tenants) | Contém `id`, nome, slug e metadados da clínica (sem coluna de schema). |
| `users` | Usuários da equipe da clínica | Associados a `tenant_id`; possuem coluna `papel` (perfil/função). |
| `password_resets` | Tokens de recuperação de senha | Tabela padrão do Laravel. |
| `personal_access_tokens` | Tokens de API do Laravel Sanctum | Inclui coluna `expires_at` (embora atualmente não preenchida na emissão). |
| `failed_jobs` | Registro de jobs que falharam após todas as retentativas | Inclui `uuid` para rastreamento de falhas no worker. |

### Tabelas operacionais da clínica (com `tenant_id`)

| Tabela | Propósito | Campos sensíveis / destaques |
| :--- | :--- | :--- |
| `profissionais` | Profissionais de saúde da clínica | `tenant_id`, nome, especialidade e dados cadastrais. |
| `servicos` | Procedimentos/consultas oferecidos e duração | `tenant_id`, nome, duração em minutos. |
| `disponibilidades` | Grade semanal de atendimento por profissional | `tenant_id`, `profissional_id`, dia da semana, hora início/fim. |
| `bloqueios` | Férias, folgas e bloqueios pontuais de agenda | `tenant_id`, `profissional_id`, data início e `data_fim`. |
| `pacientes` | Cadastro de pacientes da clínica | `tenant_id`, **`cpf` (criptografado, tipo `text`)**, **`cpf_hash` (HMAC-SHA256 indexado para busca exata)**, `senha` (acesso à API), `aceita_whatsapp` ([ADR-009](./adrs/ADR-009-criptografia-em-nivel-de-campo-e-hash-cpf.md)). |
| `agendamentos` | Consultas agendadas | `tenant_id`, `profissional_id`, `paciente_id`, `servico_id`, início/fim, `status`, **`notas_clinicas` (criptografado)**, `lembrete_enviado_em`, `link_teleconsulta`, `convenio`. |
| `anexos` | Metadados dos arquivos clínicos armazenados no S3 | `tenant_id`, `agendamento_id`, caminho/chave no bucket S3, nome original, tipo MIME ([ADR-007](./adrs/ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)). |
| `lista_espera` | Fila de pacientes aguardando encaixe/vaga | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `avisado_em`. |

---

## 6. Interfaces públicas

### 6.1. Rotas Web (`routes/web.php`)

| Método | Rota | Middleware | Controlador / Ação | Finalidade |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health` | — | Closure | Health check HTTP (`{"status": "ok"}`). |
| `GET` | `/login` | `guest` | `LoginController@create` | Exibe formulário de autenticação. |
| `POST` | `/login` | `guest` | `LoginController@store` | Autentica usuário e cria sessão no Redis. |
| `POST` | `/logout` | `auth` | `LoginController@destroy` | Encerra a sessão do usuário. |
| `GET` | `/` | `auth`, `tenant` | Redirect → `/agenda` | Redireciona para a agenda principal. |
| `GET` | `/agenda` | `auth`, `tenant` | `AgendaController@index` | Exibe a grade de agendamentos da clínica. |
| `GET` | `/agendamentos/novo` | `auth`, `tenant` | `AgendamentoController@create` | Formulário de novo agendamento. |
| `POST` | `/agendamentos` | `auth`, `tenant` | `AgendamentoController@store` | Cria novo agendamento pelo painel web. |
| `PATCH` | `/agendamentos/{id}/status` | `auth`, `tenant` | `AgendamentoController@updateStatus` | Altera status e dispara `AgendamentoStatusAlterado`. |
| `POST` | `/agendamentos/{id}/anexos` | `auth`, `tenant` | `AnexoController@store` | Faz upload de anexo para o Amazon S3. |
| `GET` | `/anexos/{id}` | `auth`, `tenant` | `AnexoController@show` | Redireciona para URL pré-assinada no S3. |
| `GET` | `/pacientes` | `auth`, `tenant` | `PacienteController@index` | Lista pacientes do tenant. |
| `GET` | `/pacientes/busca` | `auth`, `tenant` | `PacienteController@busca` | Busca pacientes (incluindo busca exata por `cpf_hash`). |
| `GET` | `/pacientes/{id}` | `auth`, `tenant` | `PacienteController@show` | Exibe ficha do paciente. |
| `POST` | `/pacientes` | `auth`, `tenant` | `PacienteController@store` | Cadastra novo paciente com `cpf` criptografado e `cpf_hash`. |
| `GET` | `/profissionais` | `auth`, `tenant` | `ProfissionalController@index` | Lista profissionais da clínica. |
| `GET` | `/lista-espera` | `auth`, `tenant` | `ListaEsperaController@index` | Lista pacientes na fila de espera. |

### 6.2. Rotas da API REST v1 (`routes/api.php`, prefixo `/api/v1`)

| Método | Rota | Middleware | Controlador / Ação | Finalidade |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/token` | — | `Api\V1\AuthController@store` | Autentica paciente e emite bearer token Sanctum. |
| `GET` | `/api/v1/horarios` | `auth:sanctum`, `tenant` | `Api\V1\HorarioController@index` | Consulta horários livres de um profissional/serviço. |
| `GET` | `/api/v1/agendamentos` | `auth:sanctum`, `tenant` | `Api\V1\AgendamentoController@index` | Lista agendamentos do paciente autenticado. |
| `POST` | `/api/v1/agendamentos` | `auth:sanctum`, `tenant` | `Api\V1\AgendamentoController@store` | Cria um agendamento e cancela o anterior quando recebe `reagendar_de`. |
| `DELETE` | `/api/v1/agendamentos/{id}` | `auth:sanctum`, `tenant` | `Api\V1\AgendamentoController@destroy` | Cancela agendamento do paciente autenticado. |

---

## 7. Escalabilidade

A arquitetura atual foi desenhada para **escala horizontal stateless** na camada de aplicação ([ADR-006](./adrs/ADR-006-migracao-de-vps-para-aws.md)):

- **Aplicação Web/API stateless:** manter as sessões HTTP no **Redis** ([ADR-008](./adrs/ADR-008-sessoes-http-no-redis.md)) e os anexos no **Amazon S3** ([ADR-007](./adrs/ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)) permite escalar réplicas atrás do balanceador, sem afinidade de sessão.
- **Escala independente de workers:** o processamento de lembretes é isolado no container `worker` ([ADR-003](./adrs/ADR-003-lembretes-assincronos-com-redis-e-worker.md)), podendo ter sua contagem de réplicas ajustada conforme o volume da fila `notificacoes` no Redis sem impactar a latência das requisições HTTP.
- **Scheduler e deduplicação:** `withoutOverlapping()` com o cache Redis evita sobreposição de execuções. O comando usa `Cache::add()` com uma chave por agendamento, válida por uma hora, para evitar despachos repetidos nesse intervalo.
- **Banco de dados multi-tenant em schema único:** a consolidação no schema `public` com `tenant_id` ([ADR-010](./adrs/ADR-010-migracao-para-schema-unico-com-tenant-id.md)) eliminou o gargalo de migrations por clínica e a explosão de metadados/catálogos do PostgreSQL, viabilizando o crescimento do número de clínicas com um único ciclo de migrations e pooling de conexões eficiente.

---

## 8. Segurança

- **Autenticação separada por canal:**
  - Painel web usa autenticação de sessão baseada em cookies HTTP-only armazenada no Redis (`auth`).
  - API `/api/v1` usa bearer tokens emitidos pelo Laravel Sanctum (`auth:sanctum`, [ADR-005](./adrs/ADR-005-api-rest-v1-com-laravel-sanctum.md)).
- **Isolamento Multi-Tenant:** `IdentificarTenant` define o `TenantContext` pela identidade autenticada. Quando o contexto está ativo, o `TenantScope` aplica o filtro `tenant_id` nas consultas Eloquent dos modelos com a trait `BelongsToTenant` ([ADR-010](./adrs/ADR-010-migracao-para-schema-unico-com-tenant-id.md)).
- **Proteção de Dados Pessoais (LGPD):**
  - `pacientes.cpf` e `agendamentos.notas_clinicas` são criptografados em repouso na camada da aplicação via casts `encrypted` do Laravel ([ADR-009](./adrs/ADR-009-criptografia-em-nivel-de-campo-e-hash-cpf.md)).
  - Buscas exatas por CPF utilizam `pacientes.cpf_hash` calculado com HMAC-SHA256 (`HashCpf`), evitando expor o CPF em texto plano no banco ou em índices.
- **Acesso seguro a anexos:** o bucket S3 permanece privado; o acesso aos arquivos ocorre exclusivamente via URLs pré-assinadas temporárias geradas pelo `ArmazenamentoAnexos` após validação de autenticação e posse pelo tenant ([ADR-007](./adrs/ADR-007-anexos-no-amazon-s3-com-urls-pre-assinadas.md)).
- **Proteção de formulários web:** rotas web contam com proteção CSRF nativa do Laravel e validação de entrada nos controllers.

---

## 9. Observabilidade

- **Rastreamento de erros:** `app/Exceptions/Handler.php` registra a captura de exceções não tratadas pelo SDK do **Sentry** (`sentry/sentry-laravel`). O envio depende do DSN do ambiente.
- **Logs estruturados / de aplicação:** eventos relevantes — incluindo transições de status de agendamento via listener `RegistrarMudancaDeStatus` ([ADR-011](./adrs/ADR-011-eventos-de-dominio-para-mudanca-de-status.md)), falhas de entrega de lembretes e acionamento de fallback WhatsApp → SMS — são registrados no log da aplicação (stdout/stderr dos containers).
- **Health check:** o endpoint `GET /health` retorna HTTP `200` com `{"status": "ok"}` para sondas de disponibilidade do balanceador de carga e orquestrador de containers.
- **Auditoria de filas:** falhas definitivas de jobs de notificação ficam persistidas na tabela `failed_jobs` do PostgreSQL para inspeção e reprocessamento.

---

## 10. Riscos

Os principais riscos técnicos e dívidas arquiteturais observados diretamente no código atual (`HEAD`) são:

1. **Ausência de RBAC / Policies de autorização:** embora a tabela `users` possua a coluna `papel`, não há `Policies`, `Gates` ou middlewares de autorização que restrinjam ações por perfil. Qualquer usuário autenticado de uma clínica pode acessar todas as funcionalidades do painel daquele tenant.
2. **Race condition no agendamento pelo painel web:** diferentemente da API v1, o método `AgendamentoController::store` do painel web não utiliza trava pessimista (`lockForUpdate`) dentro de transação ao validar conflito de horário, abrindo margem para agendamento duplo em acessos simultâneos.
3. **Tokens Sanctum sem expiração configurada:** apesar de a tabela `personal_access_tokens` possuir a coluna `expires_at`, a emissão de tokens na API v1 não define prazo de expiração (`config/sanctum.php` sem TTL obrigatório), aumentando a janela de exposição em caso de vazamento de token.
4. **Isolamento multi-tenant dependente exclusivamente da camada de aplicação:** a segurança do isolamento no schema `public` depende do uso correto do `TenantScope` e do `TenantContext` ([ADR-010](./adrs/ADR-010-migracao-para-schema-unico-com-tenant-id.md)). Consultas raw (`DB::select`/`DB::table`) ou usos inadvertidos de `withoutGlobalScopes()` sem filtro manual de `tenant_id` podem causar vazamento de dados entre clínicas (não há Row-Level Security no PostgreSQL).
5. **Feriados móveis congelados em 2019–2020:** `Disponibilidade` lê as datas móveis de `config/feriados.php`, que cobre apenas 2019 e 2020 e pode liberar horários indevidamente em feriados móveis posteriores.
6. **Marcação de aviso sem entrega:** ao cancelar um agendamento, `AvisarListaEspera` preenche `avisado_em` para as entradas elegíveis e registra a ação em log. O listener usa essa marcação mesmo sem enviar mensagem ao paciente.
7. **Endpoint `/health` raso:** a rota `GET /health` retorna `{"status": "ok"}` de forma estática sem verificar conectividade real com PostgreSQL, Redis ou S3, podendo mascarar falhas de dependências críticas para o balanceador de carga.
