# ADR-004: Abstração de Canais de Lembrete e Envio de SMS via Twilio

**Status:** Accepted
**Date:** 2020-03-10
**Depends on:** [ADR-003](./ADR-003-lembretes-assincronos-com-redis-e-worker.md)
**Amended by:** [ADR-013](./ADR-013-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto e Problema

Em março de 2020, seis clínicas relataram que os pacientes não estavam lendo os lembretes enviados por e-mail; na Odonto Vila Mariana, a taxa de faltas subiu para 22% em fevereiro. As clínicas passaram a demandar lembretes via SMS e, no futuro, via WhatsApp.

Como o envio já estava desacoplado em jobs assíncronos ([ADR-003](./ADR-003-lembretes-assincronos-com-redis-e-worker.md)), o time precisava introduzir o canal de SMS sem acoplar o job de lembretes a um único provedor, preparando o sistema para futuros canais como o WhatsApp.

## Opções Consideradas

1. **Criar interface `CanalLembrete` e implementar envio de SMS via Twilio:**
   - Desacopla o job `EnviarLembreteAgendamento` do provedor concreto.
   - O Twilio oferece API simples e suporte a números brasileiros, permitindo entrega rápida.
   - Facilita a adição futura de novos canais (como WhatsApp) e de um canal de log para desenvolvimento.
2. **Manter apenas e-mail com ajustes de texto e múltiplos horários (24h e 2h antes):**
   - Descartada porque o problema raiz era que os pacientes simplesmente não abriam o e-mail, independentemente do horário de envio.
3. **Integrar WhatsApp oficial imediatamente:**
   - Descartada naquele momento devido à burocracia e ao tempo de aprovação exigidos pela plataforma oficial em 2020.

## Decisão

Definir o contrato `App\Lembretes\CanalLembrete` com o método `enviar($paciente, $mensagem)` e implementar o canal de **SMS via Twilio** (`SmsTwilio`), mantendo inicialmente a seleção do canal ativo configurada globalmente via variáveis de ambiente (`config/lembretes.php`).

## Consequências

### Consequências Positivas

- Redução da dependência de um canal ineficaz (e-mail) com entrega rápida de SMS em produção.
- Extensibilidade comprovada: a interface `CanalLembrete` permitiu adicionar o canal de log em desenvolvimento (`8e6ba6a`) e, em 2023, introduzir o WhatsApp Cloud API com fallback para SMS quase sem alterar o job ([ADR-013](./ADR-013-whatsapp-cloud-api-com-fallback-para-sms.md)).
- Testabilidade isolada dos canais de envio.

### Consequências Negativas

- Custo variável por mensagem enviada via Twilio, crescente conforme o volume de agendamentos.
- Dependência de um provedor externo (Twilio), sujeito a instabilidades e timeouts de rede.

## Evidências e Referências

- Discussão no Slack: `contexto/slack/arquitetura.md` (mensagens de 2020-03-10 a 2020-03-16)
- Commits: `850b301` (interface `CanalLembrete`), `8aad430` (canal de SMS via Twilio), `ecca671` (configuração dos lembretes no `.env`), `8e6ba6a` (canal `log` para desenvolvimento)
- Arquivos atuais relevantes: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`
