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

Uma revisão posterior no Codex conferiu a documentação com o código e os rastros, corrigiu as divergências encontradas e repetiu a validação dos diagramas.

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

### Erro 2 — Caminhos e nomes de classes incorretos no HLD e no C4

- **O que a IA escreveu:** O HLD da primeira versão, no commit `fdf6f67`, citava `App\Domain\Agenda\Disponibilidade` e a trait `PertenceAoTenant`. O C3 repetia o nome incorreto da trait.
- **Evidência:** [Disponibilidade.php](./app/Agenda/Disponibilidade.php) declara `App\Agenda\Disponibilidade`, e os modelos usam a trait declarada em [BelongsToTenant.php](./app/Tenancy/BelongsToTenant.php).
- **Correção:** A revisão alinhou os nomes e as responsabilidades no HLD e no C3 ao código.

### Erro 3 — AWS ECS/Fargate atribuído a uma fonte que não o menciona

- **O que a IA escreveu:** O HLD da primeira versão, no commit `fdf6f67`, afirmava que a arquitetura de produção usava ECS/Fargate e atribuía a informação à ADR-006.
- **Evidência:** A [ADR-006](./docs/adrs/ADR-006-migracao-de-vps-para-aws.md) e o [registro de 7 de junho de 2021 no Slack](./contexto/slack/arquitetura.md) sustentam a migração para AWS, RDS e ElastiCache. O [Compose](./docker-compose.yml) descreve o ambiente local.
- **Correção:** O HLD agora registra a infraestrutura sustentada pelos rastros e identifica a topologia do Compose como desenvolvimento.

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
