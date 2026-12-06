# ADR-001: Monólito Laravel com Renderização Server-Side em Blade

**Status:** Accepted
**Date:** 2019-04-02
**Relates to:** [ADR-005](./ADR-005-api-rest-v1-com-laravel-sanctum.md)

## Contexto e Problema

No kickoff técnico de 2 de abril de 2019, a equipe fundadora do Horalis (Helena Duarte, Rafael Lima e Juliana Prado) definiu o escopo do MVP para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), com prazo inegociável de três meses para entrada em produção no início de julho de 2019. O escopo inicial envolvia agenda por profissional, bloqueio de horários, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembrete por e-mail e relatório simples de atendimentos.

Com apenas dois desenvolvedores (Rafael e Juliana), o time precisava escolher uma arquitetura e stack que permitissem entregar o MVP dentro do prazo sem introduzir sobrecarga operacional ou curva de aprendizado desnecessária.

## Opções Consideradas

1. **Monólito em PHP com Laravel e templates Blade server-side (sem front-end separado):**
   - Stack já dominada por Rafael e Juliana, com histórico de entregas anteriores.
   - Um único projeto e deploy, adequado a telas compostas majoritariamente por formulários e listagens.
2. **Back-end em Node.js com SPA em React:**
   - Rejeitada porque ninguém do time possuía experiência prática com essa combinação e o prazo de três meses não comportava a curva de aprendizado nem a manutenção de dois projetos separados (API + front-end).

## Decisão

Adotar um **monólito em PHP com Laravel** e renderização server-side em **Blade**, removendo o boilerplate de build de front-end do skeleton inicial do Laravel e utilizando CSS simples (`public/css/painel.css`).

## Consequências

### Consequências Positivas

- Entrega do MVP no prazo combinado (produção em 1º de julho de 2019 para as três clínicas parceiras).
- Baixa complexidade operacional e de desenvolvimento: um único repositório, um único processo de build/deploy e reaproveitamento direto de validações, sessões e rotas web.
- Facilidade de evolução incremental do painel administrativo ao longo dos anos sem necessidade de sincronizar contratos de API para telas internas.

### Consequências Negativas

- Quando surgiu a demanda pelo aplicativo móvel do paciente em 2021, foi necessário criar uma camada de API dedicada dentro do mesmo monólito ([ADR-005](./ADR-005-api-rest-v1-com-laravel-sanctum.md)).
- Interações mais ricas no painel ficam limitadas ao modelo tradicional de requisições server-side e recarregamento de páginas.

## Evidências e Referências

- Ata do kickoff técnico: `contexto/atas/2019-04-02-kickoff-tecnico.md`
- Documentação inicial: `docs/ARQUITETURA.md`
- Commits: `c5c258b` (projeto inicial em Laravel 5.8), `92b00f0` (remoção do front-end do skeleton para uso de Blade puro), `5a498bb` (layout base do painel)
- Arquivos atuais relevantes: `routes/web.php`, `app/Http/Controllers/AgendaController.php`, `config/view.php`
