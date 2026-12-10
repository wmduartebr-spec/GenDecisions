# Veredito de homologação independente, rodada 4: ADR-0001 do GenDecisions

- **Data/hora da investigação:** 2026-11-26, ~20:05 às 20:20 (-03)
- **Homologador:** subagente Claude (Opus 5.5), invocado pela sessão coordenadora. Não escreveu a ADR-0001, nem as correções, nem os derivados.
- **Objeto:** estado atual de `adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md` e dos derivados corrigidos depois da rodada 3 (`docs/design.md`, `docs/specs/gendecisions.md`, `docs/quality.md`, `README.md`, `PRODUCT.md`).
- **Mandato:** confirmar achado a achado da rodada 3 (`docs/despachos/VEREDITO-ADR-0001-0002-2026-11-26-RODADA2.md`), conferir os fatos contra o GenCore0/GenAKLmm reais e procurar achados novos. Não corrijo nada e não julgo o mérito. A ADR-0002 está fora do escopo (já homologada, hash `ceb0cbbf9096`).

## Veredito

| ADR | Veredito | Motivo em uma linha |
|---|---|---|
| **ADR-0001** | **RETER** | A Consequências foi corrigida e o adendo agora registra o gatilho disparado, a audience fechada e a §2.11, e eu conferi esses fatos. Mas a mesma frase falsa continua na seção Fontes (`:189`), embora a rodada 3 a tenha citado por linha. A seção de homologação diz que a R2-A01 foi "corrigida" (`:233-236`). A spec §13 continua dizendo que `DecisaoAssinadaDoPdp` está "em desenvolvimento" e não menciona a audience (`gendecisions.md:179`). |

A correção que falta é mecânica, com 2 a 4 edições pequenas. Não há achado de mérito. Ver "O que precisaria mudar" e o alerta de rodadas no fim.

## Ambiente e âncoras de instante

O GenDecisions **não tem `.git`**. As âncoras são mtime e SHA-256, coletados às 20:15.

| Arquivo (GenDecisions) | mtime | SHA-256 (prefixo) |
|---|---|---|
| `adr/0001-...event-fabric-assincrono.md` (20921 bytes) | 2026-11-26 14:46:02 | `21b3d04c29afda7e` |
| `docs/design.md` | 2026-11-26 14:48:13 | `0419a0f05ea3bd41` |
| `docs/specs/gendecisions.md` | 2026-11-26 14:53:20 | `2cf9095bada09fca` |
| `docs/quality.md` | 2026-11-26 14:55:23 | `4e681579b61cd311` |
| `README.md` | 2026-11-26 14:49:45 | `c3971f39779a5de2` |
| `PRODUCT.md` | 2026-11-26 14:50:07 | `45b2170e33a8669e` |

**Projetos externos conferidos diretamente (não aceitei o que os textos diziam):**

| Artefato | Estado observado em 2026-11-26 ~20:10 |
|---|---|
| `GenCore0` (git), HEAD | `532eb29a` (2026-11-26 20:03) |
| `GenCore0`, tags anotadas | `v0.1.0`→`b46a9cab` (09/11 23:31); `v0.1.1`→`eb907cc7` (16/11 23:09); **`v0.2.0`→`9531748a` (24/11 20:40:38)**; **`v0.3.0`→`5eeb5f2f` (26/11 18:32:27)**. A `v0.3.0` exporta DLP/classificação/egress e não toca `decisao_assinada.py`. Entre `v0.2.0` e `v0.3.0` o diff da ADR-0026 é só a §2.11 (+14 linhas). |
| `GenCore0/docs/adrs/ADR-0026-pdp-em-camadas.md` | `aceito`. §2.1 tem deny-overrides (`:45`), §2.5 é a reconciliação do decisor único (`:89-93`) e §2.11 (`:196-205`, commit `5c283dbe` de 24/11 22:18) diz que **qualquer consumidor** com política de produto ganha "mais um adaptador `PdpPort`" no `PdpEmCamadas` **do próprio hospedeiro**, que só pode restringir. |
| `GenCore0/src/gencore/decisao_assinada.py` | `:38`: `AUDIENCES_DA_DECISAO = frozenset({"gencore1", "genllmgwy"})`. `:122-123` e `:263-264` recusam qualquer audience fora da lista. Igual em `v0.3.0` e em HEAD. |
| `GenCore0/docs/adrs/ADR-0045-...md` | `aceito`. D45-2 (`:24-26`) define a lista fechada `("gencore1","genllmgwy")` "na v1" e recusa o que estiver fora dela. Para incluir outro consumidor, é preciso emendar a ADR. |
| `GenCore0/docs/adrs/ADR-0024-superficie-de-integracao.md` | `aceito`: "**só biblioteca** Python". A ADR-0026 §2.6 item 5 diz que o transporte HTTP/gRPC "é do hospedeiro". |
| GenCore0: busca por `neurosimb\|mce verify\|verify api\|prova simb` em `*.md`/`*.py` | 0 ocorrências |
| GenCore0: busca por `gendecisions` | 0 ocorrências. Nenhum caminho de cobertura para o GenDecisions foi decidido no GenCore0. |
| `GenAKLmm` (`/Users/wduarte/Projetos DEV/GenAKLmm`), HEAD | `2e02ee7` (25/11) |
| `GenAKLmm`: serviço e contratos | `web_server.py` usa `http.server` (`:13`, sem OpenAPI autogerado), na porta 8776. `server.py` usa `FastMCP("genakl")`. O LaunchAgent `com.genakl.web` estava ativo (PID 3258). Há 59 ADRs. A ADR-0054 está `Proposto` (16/11). A ADR-0059 diz que o GenAKLmm hospeda a própria instância do GenCore0. Não há nenhum arquivo `*openapi*`/`*swagger*` e nenhuma ocorrência de "Record API". |

## Verificações mecânicas reproduzidas

```
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_adr.py adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md
  -> OK: sem violações estruturais (o lint não julga semântica nem autentica aprovação)   exit=0
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_spec.py docs/specs/gendecisions.md
  -> OK: sem violações estruturais (o lint não julga semântica nem autentica aprovação)   exit=0
grep -rn "<[A-Za-zÀ-ú]" docs/ adr/ PRODUCT.md AGENTS.md README.md --exclude-dir=despachos   (exit=0, 1 linha)
  docs/specs/gendecisions.md:114:ref: `<referência real>`" conforme o resultado.
```

Avaliação do grep: com `--exclude-dir=despachos` (a R2-B07 foi corrigida em `quality.md:16-20`), sobra uma única ocorrência, `gendecisions.md:114`. Ela vem desde a rodada 1 e está em inline code, não em bloco de código. Pela letra do critério ("fora de blocos de código"), ainda é violação **BAIXA**. O texto descreve o que escrever no futuro e não é um placeholder esquecido, mas o critério não faz essa distinção.

## Confirmação achado a achado da rodada 3

Legenda: **CORRIGIDO** · **PARCIAL** · **NÃO CORRIGIDO**.

| Achado R3 | Estado | Evidência |
|---|---|---|
| **R2-A01 (ALTO)**: Consequências repetia "nenhum contrato de GenCore0 ou GenAKLmm existe ainda" | **PARCIAL, com resíduo ALTO** | **Consequências: corrigida.** `adr/0001:163-171` não repete mais a frase. O texto novo confere com o que encontrei: o PDP `PdpEmCamadas` foi publicado como biblioteca e a ADR-0026 está `aceito`; o GenAKLmm tem API web e MCP rodando; não existe OpenAPI/"Record API" nem um Verify/autorização HTTP do GenCore0. **Fontes: não corrigida.** `adr/0001:189` continua dizendo "`openapi-v1-baseline.json` [...] verificado em 2026-11-19 como **o único contrato já publicado dos três módulos de dependência**". A rodada 3 citou essa linha nominalmente (`RODADA2.md:98` e `:152`). A frase era falsa já em 19/11, porque o `v0.1.0` do GenCore0 tem tag desde 09/11 com PDP público. Ela também contradiz `:167` do mesmo arquivo. Ver R3-A01. **Derivados:** `design.md:36` continua sem ajuste (R3-B02). |
| **R2-A02 (ALTO)**: o gatilho já tinha disparado; audience fechada não registrada | **CORRIGIDO na ADR. PARCIAL nos derivados (resíduo MÉDIO)** | `adr/0001:93-105` registra que o gatilho disparou, a hora da tag `v0.2.0` (24/11 20:40:38, conferida), a audience `{gencore1, genllmgwy}` com a necessidade de emendar a `ADR-0045` (conferido em `decisao_assinada.py:38` e ADR-0045 D45-2) e a §2.11 com commit e hora (conferidos). Registra também uma conclusão honesta: "a cobertura decidida pelo owner continua sem contrato real que a sustente". A paráfrase da §2.11 ("qualquer consumidor acrescente sua própria camada `PdpPort` dentro do `PdpEmCamadas`") é fiel a `ADR-0026:200`. Fontes `:192` foi atualizada. **Resíduo:** `gendecisions.md:179`, que a rodada 3 também citou nominalmente (`RODADA2.md:108`), continua com "`DecisaoAssinadaDoPdp`, **em desenvolvimento**". O artefato tem release `v0.2.0` desde 24/11, e a linha não diz que o GenDecisions está fora da audience. Ver R3-M01. Resíduo menor em R3-B01. |
| R2-B02 (BAIXO): caminho errado da ADR-0026 | **CORRIGIDO** | `adr/0001:86` e `:192` usam `docs/adrs/ADR-0026-pdp-em-camadas.md`. Uma busca por `adr/0026` em todo o repositório (sem `despachos/` e `sources/`) dá 0 ocorrências. A citação "§2.5, deny-overrides" (`:86-87`) continua igual à de `INTEGRACAO.md:880`, que a rodada 3 aceitou. |
| R2-B06 (BAIXO): "pronta para RED" × "draft" | **NÃO CORRIGIDO** | A palavra "draft" saiu, mas a contradição continua. `gendecisions.md:4` diz "**Versão/estado:** pronta para RED", e `gendecisions.md:111-114` diz "a transição para 'pronta para RED' exige rodar cada um contra uma implementação real", ou seja, que a spec ainda não está nesse estado. O cabeçalho `:8` ("Origem: DP-001, ADR-0001") também continua sem a ADR-0002. Não é inconsistência nova, mas a correção pedida não aconteceu. A ADR não alega ter corrigido este item (`:236` só cita a ADR-0026), mas o pedido desta rodada o tratava como resolvido. |
| R2-B07 (BAIXO): critério do grep impossível de atingir | **CORRIGIDO** | `quality.md:16-20` agora exclui `docs/despachos/` e justifica a exclusão. |
| R2-M01 (MÉDIO): derivados com a premissa falsa | **CORRIGIDO no fato principal, com resíduos** | `gendecisions.md:48-49`, `design.md:120-124`, `quality.md:38-44`, `README.md:11-15`, `PRODUCT.md:164-167` agora distinguem "PDP como biblioteca / serviço web+MCP existe" de "contrato HTTP/OpenAPI nomeado não existe", e isso confere com o que encontrei. Resíduos: `design.md:36` (R3-B02) e a moldura "HTTP" (R3-M02, achado novo introduzido pela propagação). |
| R2-M02 (MÉDIO, processo): sem varredura da classe | **NÃO CUMPRIDO** | Um `grep -n "único contrato"` teria encontrado `adr/0001:189`, e um `grep -n "DecisaoAssinadaDoPdp"` teria encontrado `gendecisions.md:179`. A rodada 3 citou as duas linhas. Pela terceira vez, o mesmo padrão: a instância é corrigida e a classe fica. |

**Contagem dos itens que o pedido desta rodada mandava confirmar:**
- os 2 ALTO **não** estão totalmente corrigidos: R2-A01 tem resíduo ALTO na ADR, e R2-A02 está corrigido na ADR com resíduo MÉDIO na spec;
- dos BAIXO citados, o caminho da ADR-0026 e o critério do grep foram corrigidos, e a contradição "pronta para RED" não foi.

## Achados novos ou remanescentes

### ALTO

**R3-A01: resíduo da R2-A01. Fontes mantém a premissa falsa, e a seção de homologação diz que ela foi corrigida.**
- `adr/0001:189` diz "verificado em 2026-11-19 como o único contrato já publicado dos três módulos de dependência".
  - É falso na data declarada: GenCore0 `v0.1.0` (09/11) e `v0.1.1` (16/11) já tinham tag, com `PdpPort`/`PdpEmCamadas` públicos.
  - Contradiz `adr/0001:84-87` e `:166-167` no mesmo arquivo.
- `adr/0001:232-236` diz "(**R2-A01**, corrigido nesta revisão)". É de novo a alegação de correção sem verificação que a rodada 3 apontou em `:213-217`. `agent-execution-discipline.md` regra 3 e `AGENTS.md` ("verificar o arquivo") proíbem isso.
- Classifico como ALTO, a mesma gravidade que a rodada 3 deu a esta classe (a linha estava dentro da R2-A01), porque um leitor sai dela com a mesma premissa falsa. A correção é uma linha: qualificar como "único contrato HTTP/OpenAPI".

### MÉDIO

**R3-M01: resíduo da R2-A02 na spec. `gendecisions.md:179` está desatualizada sobre `DecisaoAssinadaDoPdp`.**
- A linha diz "`DecisaoAssinadaDoPdp`, em desenvolvimento" e apresenta o artefato como candidato a cobrir o Verify, sem dizer que a audience é fechada em `{gencore1, genllmgwy}`. A ADR-0001 já registra isso em `:96-98`.
- A mesma linha também não cita a §2.11 da ADR-0026 nem a `v0.2.0` com tag.
- A spec é onde a pendência tem owner e critério de evidência. Com o estado desatualizado, a pendência pede a evidência errada: a spec manda esperar um "contrato de PDP publicado", que já existe, quando o que de fato depende do GenCore0 é emendar a ADR-0045 ou decidir pela camada §2.11.

**R3-M02 (novo, introduzido pela propagação desta rodada): os derivados dão como decidido que o GenCore0 publicará um contrato de autorização HTTP/OpenAPI. Isso contradiz a ADR-0024 do GenCore0 e a própria spec.**
- Dizem isso:
  - `README.md:32-34`: "Contratos OpenAPI [...] de autorização (GenCore0) [...] bloqueio externo, publicado pelos donos desses módulos";
  - `PRODUCT.md:164-166`: "**Donos de GenCore0** [...] publicar contrato de autorização [...] no formato que o GenDecisions consome (HTTP/OpenAPI)";
  - `quality.md:42`: "no formato e nome que o GenDecisions precisa (autorização HTTP [...])";
  - `gendecisions.md:48`: "a publicar nesse formato".
- Fatos:
  - a `ADR-0024` do GenCore0 (`aceito`) diz "**só biblioteca**";
  - a `ADR-0026` §2.6 item 5 diz que o transporte HTTP/gRPC "é do hospedeiro";
  - a `ADR-0059` do GenAKLmm mostra o padrão "cada produto hospeda sua instância".
- Pelo contrato publicado, então, os donos do GenCore0 não vão publicar um contrato de autorização HTTP. Atribuir essa pendência a eles é um bloqueio que pode nunca se resolver.
- Contradição interna: a própria spec (`gendecisions.md:179`, parágrafo "Achado adicional de 2026-11-26") diz que a escolha entre (a) embarcar a biblioteca `gencore` e (b) criar um serviço HTTP próprio "ainda não [foi] decidida". README, PRODUCT, quality e spec:48 apresentam (b) como premissa.
- Não julgo qual opção é melhor, porque isso é mérito. O que aponto é que os documentos dão como decidido algo que a spec declara aberto e atribuem a pendência a um dono que, pelo contrato dele, não a assume.

### BAIXO

- **R3-B01: referência a um gatilho que não existe mais.** `adr/0001:93-94` diz "o gatilho de revisão **abaixo** já disparou". A redação original do gatilho ("quando o GenCore0 taggear uma release de `DecisaoAssinadaDoPdp`...") foi removida. O único "gatilho" que sobra abaixo (`:177`) trata da emissão pelo GenAKLmm, outro assunto. O texto também não define uma condição de revisão nova para a cobertura do Verify depois que a antiga disparou. A pendência ficou só na spec §13. Sugestão: "o gatilho de revisão da redação de 24/11" e uma condição nova, explícita.
- **R3-B02 (resíduo da R2-M01): `design.md:36`.** O texto continua: "a 'prova' em si só existirá de verdade quando o GenCore0 publicar um contrato que a produza", sem dizer que `DecisaoAssinadaDoPdp` (uma decisão do PDP assinada e verificável) já existe, e fora da audience do GenDecisions. A rodada 3 já tinha citado esta linha. `design.md:210` ("ainda não publicou contrato que o implemente", sobre o ciclo de Sandbox) é defensável.
- **R3-B03: `PRODUCT.md` desatualizado num arquivo editado nesta rodada.**
  - `:153` diz "11 cenários RED", mas a spec tem 13 (C12 e C13; `gendecisions.md:109`).
  - `:157-158` diz "homologação independente despachada [...] em 2026-11-21, veredito ainda não recebido nesta sessão", mas já existem três pareceres em `docs/despachos/`.
- **R3-B04 (R2-B06 não corrigido):** ver a tabela acima (`gendecisions.md:4` × `:111-114`; `:8` sem ADR-0002).
- **R3-B05: `gendecisions.md:109-110`** diz "enquanto os contratos reais não existem". Pelo próprio texto corrigido, o contrato real do PDP existe; o que não existe é o contrato no formato que o GenDecisions consome. Ambiguidade residual da mesma classe.
- **R3-B06 (persistente desde a rodada 1):** `gendecisions.md:114` aparece no grep de placeholder (ver acima).
- **Informativo: alvo em movimento.** O GenCore0 taggeou `v0.3.0` às 18:32 de hoje, depois da edição da ADR (14:46). `adr/0001:192` ("tags `v0.1.0`/`v0.1.1`/`v0.2.0`") estava correta quando foi escrita. A `v0.3.0` não muda `decisao_assinada.py` nem a audience, mas põe a §2.11 dentro de uma release com tag. Não é achado; é âncora para a próxima rodada.

### Afirmações novas conferidas e confirmadas (sem achado)

- O GenAKLmm é um "serviço multitenant real [...] API web própria (`web_server.py`, porta 8776, `http.server` sem OpenAPI autogerado), servidor MCP (29 ferramentas), Postgres/Qdrant/Neo4j e 59 ADRs", e a ADR-0054 está `Proposto` em 16/11 na direção inversa (`gendecisions.md:179`). Conferi: README do GenAKLmm, `web_server.py:13`, `server.py:96`, `ls adr | wc -l` = 59 e cabeçalho da ADR-0054. Um detalhe: "produção interna" é caracterização; a evidência é o LaunchAgent `com.genakl.web` ativo nesta máquina.
- A ADR-0059 do GenAKLmm diz que ele "hospeda sua própria instância GenCore0". Conferi: `0059:1,10,14`.
- `adr/0001:101-103`: "nenhum dos dois caminhos [...] está decidido nem implementado nesta data". Coerente com zero ocorrências de "gendecisions" no GenCore0.

## O que precisaria mudar

Isto é critério, não correção.

**ADR-0001 → HOMOLOGAR:**
1. `adr/0001:189`: qualificar como "único contrato **HTTP/OpenAPI** publicado", ou anotar que a afirmação foi superada.
2. `adr/0001:232-236`: só dizer "corrigido" depois de verificar todo o repositório, com o comando registrado. Por exemplo: `grep -rn -i -E "único contrato|nenhum contrato|em desenvolvimento|ainda não (existe|publicou)" adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources`.
3. `gendecisions.md:179`: `DecisaoAssinadaDoPdp` com release em `v0.2.0` e audience fechada (emenda da ADR-0045 necessária), ADR-0026 §2.11 como caminho alternativo, e evidência necessária reescrita com base nisso.
4. R3-M02: alinhar `README.md:32-34`, `PRODUCT.md:164-166`, `quality.md:42` e `gendecisions.md:48` à pergunta aberta (a)/(b) da spec §13. Não atribuir aos donos do GenCore0 a publicação de um contrato HTTP que a ADR-0024 deles exclui.

Os BAIXO (R3-B01 a R3-B06) não bloqueiam.

## Alerta de rodadas (`homologacao-limite-de-rodadas.md`)

Esta é a **rodada 4** sem HOMOLOGAR. Se a próxima também não homologar, a regra 1 exige parar e perguntar ao usuário antes da rodada 6. Causa raiz desta rodada (regra 2):
- **R3-A01, R3-M01, R3-B02 e R3-B04** já existiam e foram citados por linha na rodada 3. São da **mesma classe** ("estado do GenCore0 descrito de forma falsa ou desatualizada") e ficaram porque a correção foi aplicada à instância, não à classe. É a R2-M02 de novo.
- **R3-M02 e R3-B01** vieram do **código da correção desta rodada**.
- Recomendação de processo: antes de reenviar, rodar o grep de classe do item 2 acima, registrar a saída na própria seção de homologação da ADR e fazer uma revisão cruzada com outro agente (regra 6).

## Limites deste parecer

- **Mérito:** não avalio se o `PdpEmCamadas`, uma camada §2.11 ou uma `DecisaoAssinadaDoPdp` com audience ampliada cobriria o Verify da V4, nem se o GenDecisions deve embarcar a biblioteca ou ter um serviço HTTP.
- **Testemunhos não reconferidos nesta rodada:** a decisão do owner de 24/11 e o conteúdo das mensagens do Revisor (`c2bc99f4`/`2e527dea`). A rodada 3 confirmou que as mensagens existem; o teor delas continua sendo testemunho.
- **Busca textual:** feita em `*.md`/`*.py` do GenCore0 e por nome de arquivo no GenAKLmm. Uma capacidade equivalente pode existir com outro nome.
- **Sem `.git` no GenDecisions:** mtimes e hashes acima são a única âncora.
- **Lint:** passou nas duas execuções e, como ele mesmo declara, não atesta semântica.
