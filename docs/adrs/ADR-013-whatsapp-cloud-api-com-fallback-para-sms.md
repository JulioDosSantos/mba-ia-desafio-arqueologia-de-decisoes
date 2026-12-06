# ADR-013: WhatsApp Cloud API como Canal Principal de Lembretes com Fallback para SMS

**Status:** Accepted
**Date:** 2023-09-12
**Depends on:** [ADR-003](./ADR-003-lembretes-assincronos-com-redis-e-worker.md)
**Amends:** [ADR-004](./ADR-004-abstracao-de-canais-e-sms-via-twilio.md)

## Contexto e Problema

Embora o envio de SMS via Twilio ([ADR-004](./ADR-004-abstracao-de-canais-e-sms-via-twilio.md)) tenha melhorado a situação em relação ao e-mail, em 2023 o SMS apresentava custo elevado por mensagem e taxa de leitura inferior ao WhatsApp (mantendo as faltas em 18% nas clínicas). Um piloto realizado em julho e agosto de 2023 com 40 clínicas demonstrou que lembretes via WhatsApp reduziram as faltas de **18% para 11%**.

Era necessário promover o WhatsApp a canal principal de lembretes em todas as clínicas, respeitando o opt-in explícito do paciente (`aceita_whatsapp`), garantindo entrega mesmo quando o paciente não tivesse opt-in ou ocorresse falha no envio, e definindo a forma de integração com a plataforma do WhatsApp.

## Opções Consideradas

1. **Integração direta com a WhatsApp Cloud API da Meta + cadeia de fallback para SMS (`CanalComFallback`):**
   - Implementada como mais uma classe concreta de `CanalLembrete` (`WhatsAppCloud`), composta com `SmsTwilio` via `CanalComFallback` sobre a fila assíncrona existente ([ADR-003](./ADR-003-lembretes-assincronos-com-redis-e-worker.md)).
   - Sem intermediários cobrando margem adicional por mensagem ou armazenando dados de pacientes.
   - Requer apenas template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete; caso o paciente não tenha `aceita_whatsapp` marcado ou o envio falhe, o sistema recorre automaticamente ao SMS.
2. **Integração via BSP (Business Solution Provider) intermediário:**
   - Descartada porque os dois BSPs avaliados cobram taxa adicional por mensagem sobre o custo da Meta e introduzem mais um intermediário armazenando dados de pacientes (risco adicional de privacidade/LGPD).
3. **Manter apenas SMS via Twilio:**
   - Descartada pelo custo por mensagem e pela menor eficácia comprovada no piloto (18% de faltas vs. 11% com WhatsApp).

## Decisão

Adotar a **WhatsApp Cloud API da Meta** diretamente (`WhatsAppCloud`) como canal principal de lembretes para pacientes com `aceita_whatsapp` ativo, encapsulada em uma cadeia com **fallback automático para SMS via Twilio** (`CanalComFallback`), emendando a configuração anterior de canal único da [ADR-004](./ADR-004-abstracao-de-canais-e-sms-via-twilio.md). Posteriormente (`5b4aca3`), o canal legado de e-mail foi removido dos lembretes.

## Consequências

### Consequências Positivas

- Redução expressiva da taxa de faltas comprovada no piloto (de 18% para 11%).
- Eliminação de custos de intermediários (BSP) e redução da superfície de exposição de dados de pacientes a terceiros.
- Validação prática da abstração `CanalLembrete` criada em 2020 ([ADR-004](./ADR-004-abstracao-de-canais-e-sms-via-twilio.md)): o novo canal e o fallback foram introduzidos quase sem alterar o job `EnviarLembreteAgendamento`.

### Consequências Negativas

- Necessidade de manter templates aprovados no gerenciador da Meta e gerenciar o consentimento (`aceita_whatsapp`) no painel e no app.
- Manutenção contínua de dois provedores ativos (Meta Cloud API e Twilio) para garantir o fallback.

## Evidências e Referências

- Anúncio e justificativa no Slack: `contexto/slack/geral.md` (mensagens de 2023-09-12)
- Commits: `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in `aceita_whatsapp` no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes de fallback dos canais), `5b4aca3` (remoção do canal de e-mail dos lembretes)
- Arquivos atuais relevantes: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`
