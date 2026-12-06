# ADR-011: Eventos de Domínio para Reações à Mudança de Status de Agendamento

**Status:** Accepted
**Date:** 2022-10-04
**Relates to:** [ADR-001](./ADR-001-monolito-laravel-com-blade-server-side.md)

## Contexto e Problema

No monólito Laravel ([ADR-001](./ADR-001-monolito-laravel-com-blade-server-side.md)), mudanças de status de um agendamento (como confirmação, cancelamento, falta ou realização) podem ocorrer a partir de múltiplos pontos de entrada (painel web Blade e API `/api/v1`) e precisam disparar efeitos colaterais distintos — inicialmente o registro em log de auditoria e, posteriormente, o aviso à lista de espera em caso de cancelamento.

Em outubro de 2022, a equipe introduziu o evento de domínio `AgendamentoStatusAlterado` e listeners registrados no `EventServiceProvider` para desacoplar essas reações dos controllers e models.

> **Needs Input:** Não há registro em `contexto/` (atas, e-mails ou Slack) documentando a discussão formal que motivou a introdução de eventos de domínio em `2022-10-04` nem as alternativas arquiteturais consideradas na época. As informações desta ADR foram reconstruídas a partir do histórico Git e do código-fonte atual.

## Opções Consideradas

1. **Eventos de domínio e listeners nativos do Laravel (`AgendamentoStatusAlterado` + `EventServiceProvider`):**
   - Desacopla a transição de status dos efeitos colaterais subsequentes (log de auditoria, aviso à lista de espera).
   - Permite adicionar novos comportamentos reativos sem modificar os fluxos de alteração de status nos controllers.
2. **Chamadas diretas nos controllers/serviços ou Eloquent Observers:**
   - **Needs Input:** Não há rastro documental confirmando se chamadas diretas ou Eloquent Observers foram formalmente avaliados e descartados antes da adoção de eventos de domínio.

## Decisão

Adotar o padrão de **eventos de domínio internos do Laravel** para mudanças de status de agendamento, disparando `App\Events\AgendamentoStatusAlterado` e registrando listeners dedicados em `App\Providers\EventServiceProvider` (como `RegistrarMudancaDeStatus` e, posteriormente, `AvisarListaEspera`).

## Consequências

### Consequências Positivas

- Desacoplamento entre a lógica de transição de status e os efeitos colaterais, evitando crescimento desordenado dos controllers web e da API.
- Extensibilidade comprovada: em novembro de 2023 (`3f24942`), a marcação das entradas da lista de espera em cancelamentos foi acoplada via novo listener (`AvisarListaEspera`) sem alterar os pontos que alteram o status.

### Consequências Negativas

- Fluxo de execução menos explícito à primeira leitura (indireção via `EventServiceProvider`), exigindo atenção ao depurar efeitos colaterais.
- Listeners síncronos ainda executam no mesmo ciclo de requisição caso não sejam enfileirados explicitamente.

## Evidências e Referências

- Commits: `8aad4ed` (evento `AgendamentoStatusAlterado`), `9c5c3ab` (listener `RegistrarMudancaDeStatus`), `3f24942` (listener `AvisarListaEspera` em cancelamentos)
- Arquivos atuais relevantes: `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`, `app/Providers/EventServiceProvider.php`
