# Horalis — Arqueologia de Decisões e Arquitetura Atual

Documentação arquitetural reconstruída para o SaaS **Horalis** (2019–2025) a partir do histórico completo do Git, do código em `HEAD` e dos rastros preservados em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

> O enunciado original do desafio permanece disponível no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

---

## 1. Ferramentas de IA Utilizadas e Papel de Cada Uma

O trabalho foi conduzido no **Antigravity** (Google DeepMind) em arquitetura multiagente, separando pesquisa, autoria e auditoria independente para evitar viés de autoavaliação:

| Papel / Agente | Ferramenta | Responsabilidade |
| --- | --- | --- |
| **Orquestrador** | Antigravity (sessão principal) | Seleção de escopo, validação cruzada das fontes, resolução de divergências, integração final, execução dos scripts determinísticos de verificação e commits na branch `main`. |
| **Mapeador de Requisitos** | Subagente `research` (somente leitura) | Extração dos critérios de aceite do enunciado e das regras do Módulo 7 (MADR, status/relações, Regra dos 3 Es, HLD e C4-PlantUML). |
| **Arqueólogo de Histórico e Rastros** | Subagente `research` (somente leitura) | Leitura integral dos 163 commits (`2019-04-01` a `2025-11-18`), `contexto/LEIA-ME.md`, atas, e-mails, canais do Slack, `docs/ARQUITETURA.md` e postmortem de 2022. |
| **Inspetor de Arquitetura Atual (`HEAD`)** | Subagente `research` (somente leitura) | Auditoria do código e da infraestrutura vigentes (`docker-compose.yml`, `composer.json`, `routes/`, `app/`, `config/`, `database/migrations/`) e contraste explícito contra o que deixou de existir. |
| **Autores Especialistas** | 2 subagentes `doc-author` em paralelo | Redação isolada de `docs/adrs/` (13 ADRs + índice) e de `docs/HLD.md` + `docs/c4/horalis-c1..c3.puml`. |
| **Auditor de QA Independente** | Subagente `research` (contexto limpo) | Conferência cética independente de cada critério de aceite, evidências Git, fidelidade ao `HEAD` e compilação PlantUML. |

---

## 2. Organização do Trabalho

A investigação e a produção seguiram uma sequência rígida para impedir que documentos obsoletos (como `docs/ARQUITETURA.md` de 2019) contaminassem o retrato atual:

1. **Linha de base e histórico completo:** Clone completo sem `--depth` na branch `main` (commit base `683762f`, 163 commits) e extração do log cronológico reverso (`git log --reverse`).
2. **Investigação paralela em três frentes:**
   - Leitura de `contexto/LEIA-ME.md`, atas, e-mail da DPO, Slack (`#arquitetura` e `#geral`) e `docs/postmortems/2022-04-12-deploy-travado.md`;
   - Mineração de todos os commits para mapear janelas de decisão, hashes e caminhos reais;
   - Inspeção independente do `HEAD` para separar o que existe hoje do que foi removido.
3. **Filtragem pela Regra dos 3 Es (Estrutural, Evidente, Estável):** Classificação das 13 decisões arquiteturais genuínas (`ADR-001` a `ADR-013`) e registro dos 8 candidatos descartados em `docs/adrs/README.md`.
4. **Produção em paralelo com contratos fixos:** Redação das 13 ADRs + índice Mermaid e, simultaneamente, do `docs/HLD.md` e dos diagramas `docs/c4/horalis-c1..c3.puml` já referenciando os nomes finais das ADRs vigentes.
5. **Verificação determinística e QA independente:** Validação automatizada de 100% dos hashes (`git cat-file -e`), caminhos (`git log main --oneline -- <caminho>`), paridade 1:1 entre metadados e Mermaid, compilação `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` e auditoria independente.

---

## 3. Prompts Escritos e Adaptados

### Prompt 1 — Arqueologia do Histórico Git e Rastros (com trava contra invenção)

```text
Leia contexto/LEIA-ME.md, todos os arquivos de contexto/, docs/ARQUITETURA.md e docs/postmortems/.
Inspecione todos os 163 commits do repositório (git log --reverse --stat e git show <hash>).
Classifique cada mudança relevante em:
A) Decisões arquiteturais que SÃO matéria de ADR (1 decisão por ADR, entre 8 e 16):
   - Status em inglês (Proposed, Accepted, Rejected, Deprecated, Superseded);
   - Data exata AAAA-MM-DD coincidindo com um commit ou rastro citado;
   - Hashes de commits reais e caminhos de arquivos sem sufixo de linha;
   - Lacunas sem resposta nas fontes marcadas literalmente como Needs Input;
   - Divergências entre fontes registrando ambas e qual fonte prevalece.
B) Candidatos que NÃO são matéria de ADR, justificados pela Regra dos 3 Es
   (Estrutural, Evidente, Estável) com hash ou rastro.
Regra absoluta: nunca invente motivo, alternativa, hash ou caminho.
```

### Prompt 2 — Auditoria do `HEAD` com Lista Explícita de Exclusões Legadas

```text
Audite exclusivamente o estado atual (HEAD) de docker-compose.yml, composer.json,
config/*.php, routes/*.php, app/ e database/migrations/.
Mapeie os containers ativos, protocolos entre containers, sistemas externos reais,
componentes internos da aplicação Laravel e riscos observáveis no código atual.
Produza uma tabela "O que EXISTE hoje no HEAD vs. O que DEIXOU DE EXISTIR" comparando
com docs/ARQUITETURA.md (2019), para garantir que nenhum mecanismo removido (schema por
clínica, MailHog/SMTP, disco local para anexos, sessão em arquivo, GraphQL, Meilisearch)
vaze para o HLD ou para os diagramas C4.
```

---

## 4. Erros Concretos da IA Detectados e Corrigidos

### Erro 1 — Proposta de ADR para refatoração interna (`App\Agenda\Disponibilidade`)
- **O que a IA fez:** Na primeira passagem arqueológica, o subagente propôs criar uma `ADR-014` para a extração do serviço `App\Agenda\Disponibilidade`.
- **Evidência que denunciou o erro:** O histórico Git mostra que se tratou de uma refatoração interna para eliminar duplicação entre controllers (`e3b2252` — `refactor: extrai disponibilidade da agenda para um serviço`, `a09664a`, `8cd4f7d`), sem alteração de fronteira arquitetural, contrato externo ou infraestrutura, e sem nenhum rastro de discussão arquitetural em `contexto/`. Pela Regra dos 3 Es do Módulo 7, refatorações internas sem mudança estrutural não devem virar ADR.
- **Correção feita:** A proposta de `ADR-014` foi removida do conjunto de ADRs (mantendo 13 ADRs puramente arquiteturais) e movida para a seção de candidatos descartados em [docs/adrs/README.md](./docs/adrs/README.md) com a justificativa pelos 3 Es.

### Erro 2 — Formato incompatível nos templates padrão de geração de ADR
- **O que a IA/templates do curso fariam sem adaptação:** Os prompts de referência do plugin `adrs-management` traduzem status (`Aceita`, `Substituída`) e `Needs Input` para português, adotam datas `DD-MM-AAAA` e omitem hashes de commit nas referências.
- **Evidência que denunciou o erro:** O cruzamento com os critérios de aceite do desafio exigia status literais em inglês (`Accepted`, `Superseded`, `Rejected`), datas `AAAA-MM-DD`, marcador literal `Needs Input`, termos de relação em inglês (`supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, `relates to`) e validação mecânica de cada hash via `git cat-file -e`.
- **Correção feita:** Os prompts dos subagentes autores foram adaptados para fixar metadados em inglês, datas ISO verificadas contra commits/rastros e caminhos limpos sem sufixo `:linha`, garantindo 100% de aprovação na auditoria automatizada.

### Erro 3 — Divergência de narrativa sobre a motivação da unificação do banco (`ADR-010`)
- **O que poderia induzir erro:** Uma leitura superficial do Slack `#geral` (`contexto/slack/geral.md`, `2023-10-17`) traz a afirmação de Helena Duarte de que *"a unificação do banco foi pra economizar no RDS"*.
- **Evidência que denunciou o erro:** A ata contemporânea da decisão (`contexto/atas/2022-05-20-reuniao-tenancy.md`) e o postmortem (`docs/postmortems/2022-04-12-deploy-travado.md`) provam que o motivo real foi o travamento de 5h30 nas migrations em 380 schemas e o estado misto em deploy, registrando explicitamente que a redução de custo no RDS foi apenas um efeito colateral.
- **Correção feita:** A divergência foi documentada explicitamente na [ADR-010](./docs/adrs/ADR-010-migracao-para-schema-unico-com-tenant-id.md), adotando a ata de `2022-05-20` como fonte primária.

---

## 5. Mapa da Entrega e Ordem Sugerida de Leitura

Recomenda-se ler a documentação na ordem abaixo para compreender primeiro a evolução histórica e, em seguida, o retrato atual:

1. **[docs/adrs/README.md](./docs/adrs/README.md)** — Porta de entrada das decisões: tabela cronológica (`ADR-001` a `ADR-013`), grafo Mermaid de relações e os 8 candidatos avaliados e descartados pela Regra dos 3 Es.
2. **[docs/adrs/](./docs/adrs/)** — As 13 ADRs individuais (`ADR-001` a `ADR-013`), com ciclo de vida completo, evidências verificáveis (hashes, arquivos e rastros), marcações `Needs Input` e registro de divergências.
3. **[docs/HLD.md](./docs/HLD.md)** — High Level Design do estado atual (`HEAD`) da Horalis, cobrindo as 10 seções arquiteturais, links para todas as ADRs vigentes e riscos observados no código.
4. **[docs/c4/](./docs/c4/)** — Diagramas C4 em PlantUML do estado atual (`HEAD`), compilados com `plantuml -checkonly`:
   - [horalis-c1.puml](./docs/c4/horalis-c1.puml) — Nível 1: Contexto do Sistema
   - [horalis-c2.puml](./docs/c4/horalis-c2.puml) — Nível 2: Containers (com tecnologias e protocolos)
   - [horalis-c3.puml](./docs/c4/horalis-c3.puml) — Nível 3: Componentes da Aplicação Laravel
