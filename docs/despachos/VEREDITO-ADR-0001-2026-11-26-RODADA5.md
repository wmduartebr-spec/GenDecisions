# Veredito de homologação independente, rodada 5: ADR-0001 do GenDecisions

- **Data/hora da investigação:** 2026-11-26, ~20:30 às 20:45 (-03)
- **Homologador:** subagente Claude (Opus 5.5), invocado pela sessão coordenadora. Não escrevi a ADR-0001, as correções nem os derivados.
- **Objeto:** estado atual de `adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md` e dos derivados corrigidos depois da rodada 4 (`docs/design.md`, `docs/specs/gendecisions.md`, `docs/quality.md`, `README.md`, `PRODUCT.md`).
- **Mandato:** reproduzir a varredura de classe que a ADR diz ter feito; confirmar achado a achado da rodada 4 (`docs/despachos/VEREDITO-ADR-0001-2026-11-26-RODADA4.md`) contra o GenCore0/GenAKLmm reais; procurar achados novos introduzidos pela correção. Não corrijo nada e não julgo mérito. A ADR-0002 está fora do escopo (homologada, `Conteúdo homologado: ceb0cbbf9096`, mtime inalterado 14:46:38).

## Veredito

| ADR | Veredito | Motivo em uma linha |
|---|---|---|
| **ADR-0001** | **RETER** | A classe do R3-A01 (premissa falsa "não existe contrato") está **fechada**: reproduzi o grep e não sobra nenhuma ocorrência. Mas a varredura só cobriu essa classe. A classe do **R3-M02** ("o GenCore0 é quem tem de publicar o contrato que cobre autorização/Verify") não foi varrida. Ela sobrevive em 5 lugares, um deles dentro da própria ADR (`Casos e desfecho`, `:134-137`), que contradiz o novo gatilho da mesma ADR (`:106-109`), e outro em `PRODUCT.md:94-97`, que repete quase literalmente a frase que o R3-M02 apontou. |

A correção que falta é mecânica: 3 a 5 edições curtas e nenhum achado de mérito. Os fatos externos que a ADR afirma conferem todos com o GenCore0 e o GenAKLmm reais.

## Ambiente e âncoras de instante

O GenDecisions **não tem `.git`**. As âncoras são mtime e SHA-256, coletados às 20:31.

| Arquivo (GenDecisions) | mtime | bytes | SHA-256 (prefixo) |
|---|---|---|---|
| `adr/0001-...event-fabric-assincrono.md` | 2026-11-26 20:28:01 | 23362 | `43bc0f955defb514` |
| `adr/0002-...md` (fora do escopo) | 2026-11-26 14:46:38 | 6613 | `7b62c2e94b5a1b79` |
| `docs/design.md` | 2026-11-26 20:21:40 | 15474 | `5ed6d1e640ac53ca` |
| `docs/specs/gendecisions.md` | 2026-11-26 20:27:34 | 28182 | `dec89eca03bf212c` |
| `docs/quality.md` | 2026-11-26 20:22:23 | 3353 | `caf8a718ce2ee0de` |
| `README.md` | 2026-11-26 20:25:41 | 2470 | `8ebc0b487a6f45b4` |
| `PRODUCT.md` | 2026-11-26 20:26:53 | 9750 | `9e1fbb0727fbbc4a` |
| `docs/architecture.md` (não editado) | 2026-11-24 08:42:22 | 10623 | `c9c1ae6dc3408c40` |

**Projetos externos, conferidos diretamente:**

| Artefato | Estado observado em 2026-11-26 ~20:35 |
|---|---|
| `GenCore0` HEAD | `532eb29a` (20:03:41), **o mesmo da rodada 4**, e `git log 532eb29a..HEAD` está vazio. O GenCore0 não mudou desde a rodada anterior. |
| `GenCore0` tags | `v0.1.0`→`b46a9cab` (09/11 23:31:15); `v0.1.1`→`eb907cc7` (16/11 23:09:58); `v0.2.0`→`9531748a` (24/11 20:40:38); `v0.3.0`→`5eeb5f2f` (26/11 18:32:27). |
| `decisao_assinada.py` | `:38` `AUDIENCES_DA_DECISAO = frozenset({"gencore1", "genllmgwy"})`; recusa em `:122` e `:263`. |
| `ADR-0045` | `aceito`; `:26`: "lista fechada [...] `("gencore1", "genllmgwy")` na v1. `audience` fora da lista é **recusado**". |
| `ADR-0026` §2.11 | Commit `5c283dbe` (2026-11-24 22:18:04, +14 linhas na ADR-0026). Qualquer consumidor "ganha **mais um adaptador `PdpPort`**, declarado dentro do `PdpEmCamadas` do próprio hospedeiro", e esse adaptador só pode restringir. |
| `ADR-0024` | `aceito`; título "Superfície de integração: só biblioteca"; `:23` "O GenCore entrega só biblioteca Python". |
| Busca `gendecisions` (`*.md`,`*.py`) no GenCore0 | 0 ocorrências |
| Busca `neurosimb\|mce verify\|verify api\|prova simb` no GenCore0 | 0 arquivos |
| `GenAKLmm` HEAD | `2e02ee7` (25/11 16:13), o mesmo da rodada 4. 59 ADRs. `server.py:12` `FastMCP`. LaunchAgent `com.genakl.web` ativo (PID 3258). Nenhum arquivo `*openapi*`/`*swagger*` e nenhuma ocorrência de "record api"/"ask api" em `*.py`/`*.md`. A ADR-0054 está **Proposto** (16/11). A ADR-0059 diz "GenAKLmm hospeda sua própria instância GenCore0" (`:1,10,14`). |

## Verificações mecânicas reproduzidas

```
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_adr.py adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md
  -> OK: sem violações estruturais (o lint não julga semântica nem autentica aprovação)   exit=0
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_adr.py adr/0002-fronteira-persistencia-decisao-aprendizado.md
  -> OK: sem violações estruturais (...)   exit=0
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_spec.py docs/specs/gendecisions.md
  -> OK: sem violações estruturais (...)   exit=0
grep -rn "<[A-Za-zÀ-ú]" docs/ adr/ PRODUCT.md AGENTS.md README.md --exclude-dir=despachos   (exit=0, 1 linha)
  docs/specs/gendecisions.md:116:`<referência real>`" conforme o resultado.
```

O placeholder é o mesmo que aparece desde a rodada 1 (R3-B06). Só a linha mudou: era `:114`, agora é `:116`.

### Varredura de classe, reproduzida (não aceitei a alegação da ADR)

**1. O grep registrado na ADR (`adr/0001:259-260`)**, classe R3-A01 ("único contrato / nenhum contrato / em desenvolvimento / ainda não existe|publicou"):

```
adr/0001:84   narrativa da correção de 24/11 ("a primeira redação ... afirmava")
adr/0001:169  narrativa da correção de 26/11 ("a frase anterior aqui dizia")
adr/0001:193  "o único contrato **HTTP/OpenAPI** já publicado" + narrativa R3-A01
adr/0001:241  narrativa da rodada 4
adr/0001:244  narrativa da rodada 4
adr/0001:259  o próprio comando
docs/design.md:58    "nenhum contrato bilateral" (GenCore1/GenCore2)
docs/design.md:214   "o GenCore0 ainda não publicou contrato que o implemente" (ciclo de Sandbox)
docs/specs/gendecisions.md:77  "execução de código (que ainda não existe)"
exit=0
```

Resultado: **nenhuma linha repete a premissa falsa** de que o GenCore0 ou o GenAKLmm não têm contrato nenhum. Para a classe R3-A01, a varredura fechou.

A descrição que a ADR faz dessa saída (`:263-265`, "só ocorrências narrativas [...] e menções a pendências não relacionadas (GenCore1/GenCore2, código ainda inexistente)") está **incompleta**: `design.md:214` fala do GenCore0 e não se encaixa em nenhuma das duas categorias. Ver R4-B03.

**2. Variações da mesma família.** Busquei também `sem tag`, `a publicar`, `publicar (um|o) contrato`, `contratos reais`, `DecisaoAssinadaDoPdp`, `OpenAPI` e `HTTP`. Todas as menções a `DecisaoAssinadaDoPdp` já trazem `v0.2.0` e a audience fechada (`design.md:36-40`, `spec:181`, `adr:97-109`). "Em desenvolvimento" e "sem tag" só aparecem como narrativa histórica (`adr:88`, `:97`). **Esta família também está fechada.**

**3. A classe do R3-M02 nunca entrou na varredura.** Essa classe é "atribuir ao GenCore0 (ou a 'donos externos') a publicação do contrato que cobre autorização/Verify", quando a ADR-0024 diz "só biblioteca" e a própria ADR-0001 (`:106-109`) e a spec (`:181`) admitem que o caminho (b) é o **GenDecisions** registrar a própria camada `PdpPort`. Grep:

```
grep -rn -i -E "GenCore0 (ainda não )?publicar|GenCore0 publicar|GenCore0 ainda não publicou|donos? (desses|do GenCore0|de GenCore0)|publicados pelos donos|autorização \(GenCore0\)|contratos de GenCore0|resolvidos pelos donos" \
  adr/0001-*.md docs/design.md docs/specs/gendecisions.md docs/quality.md README.md PRODUCT.md docs/architecture.md AGENTS.md
docs/design.md:128:  ... até o GenCore0 publicar algo que mude isso
docs/design.md:214:  ... porque o GenCore0 ainda não publicou contrato que
docs/specs/gendecisions.md:126: ... cobertura efetiva ainda depende do GenCore0 publicar contrato que implemente essa função ...
docs/specs/gendecisions.md:164: (contratos de GenCore0/GenAKLmm e calibração dos modelos) não forem resolvidos pelos donos externos
README.md:39:  não é certo que os donos do GenCore0 venham a [publicar]   <- correto: ressalva, não atribuição
PRODUCT.md:95-96: autorização (GenCore0) — bloqueio externo, não resolvível por este repositório: são publicados pelos donos desses módulos
```

Há ainda uma ocorrência que o regex não pega porque a frase quebra entre linhas: `adr/0001:136-137`, "enquanto o GenCore0 não publicar contrato que implemente essa função sob qualquer nome". Encontrei lendo o arquivo inteiro.

## Confirmação achado a achado da rodada 4

Legenda: **CORRIGIDO** · **PARCIAL** · **NÃO CORRIGIDO**.

| Achado R4 | Estado | Evidência |
|---|---|---|
| **R3-A01 (ALTO)**: Fontes dizia "único contrato já publicado"; Homologação alegava correção sem verificar | **CORRIGIDO** | `adr/0001:193` agora diz "o único contrato **HTTP/OpenAPI** já publicado", com nota explicando que a redação anterior era falsa desde 19/11 (confere: `v0.1.0` tem tag desde 09/11 23:31). A seção de homologação (`:254-266`) registra o comando, que reproduzi acima. A descrição do resultado tem uma imprecisão de classificação (R4-B03), mas não esconde a premissa falsa. |
| **R3-M01 (MÉDIO)**: spec §13 com `DecisaoAssinadaDoPdp` "em desenvolvimento" | **CORRIGIDO** | `gendecisions.md:181` (era `:179`) traz release `v0.2.0` (24/11), audience `{gencore1, genllmgwy}` (`ADR-0045` D45-2), §2.11 (commit `5c283dbe`, 24/11), owner duplo (arquiteto do GenCore0 **ou** do GenDecisions) e evidência reescrita ("ADR-0045 emendada [...] OU uma camada `PdpPort` do GenDecisions"). Conferi cada fato no GenCore0. |
| **R3-M02 (MÉDIO)**: derivados atribuíam ao GenCore0 a publicação de um contrato HTTP de autorização | **PARCIAL** | As **quatro instâncias citadas** foram corrigidas: `README.md:32-40` ("não é certo que os donos do GenCore0 venham a publicar isso"), `PRODUCT.md:172-177` ("não vai publicar um serviço HTTP de autorização por conta própria"), `quality.md:38-44` e `gendecisions.md:48`, todas alinhadas à pergunta aberta (a)/(b). **A classe continua** em `PRODUCT.md:94-97`, `adr/0001:134-137`, `gendecisions.md:126`, `gendecisions.md:162-165` e `design.md:128,214`. Ver R4-M01. |
| R3-B01: referência a gatilho removido; sem gatilho novo | **PARCIAL** | Gatilho novo explícito em `adr/0001:106-109`, com dois disparadores (a)/(b): **corrigido**. Mas `:94-95` agora diz que o gatilho antigo está "acima, no parágrafo anterior: 'quando o GenCore0 taggear uma release de `DecisaoAssinadaDoPdp`'", e esse texto **não existe** no parágrafo anterior (`:83-91`) nem em nenhum lugar do arquivo. `grep -n taggear` só encontra a própria `:95`. Ver R4-B01. |
| R3-B02: `design.md:36` | **CORRIGIDO** | `design.md:35-40` traz `v0.2.0`, a audience fechada e os dois caminhos (emenda da ADR-0045 ou camada §2.11), "nenhum dos dois está decidido". Confere. |
| R3-B03: `PRODUCT.md` com contagem errada e "veredito não recebido" | **PARCIAL** | `:153` "13 cenários RED": confere (C01-C13 em `spec:93-107`). O "veredito ainda não recebido" saiu. **Mas** `:157-158` diz "4 rodadas de homologação independente já recebidas e **registradas em `docs/despachos/`**", e há 3 pareceres em `docs/despachos/` (24/11, RODADA2, RODADA4). O parecer da rodada 1 (21/11) não está lá nem em outro lugar do repositório (`find -iname '*veredito*'`). Ver R4-B02. |
| R3-B04: "pronta para RED" × "ainda não começou"; `:8` sem ADR-0002 | **CORRIGIDO** | `spec:8` "Origem: DP-001, ADR-0001, ADR-0002". `spec:111-116` explica que o estado do cabeçalho descreve só a lane "Spec" da matriz §11 e que a lane RED ainda não começou. A contradição virou uma distinção explícita, o que é aceitável. |
| R3-B05: `spec:109-110` "contratos reais não existem" | **CORRIGIDO** | `spec:113-115` agora diz "nenhum dos dois publicou contrato no formato que o GenDecisions consome". Resíduo informativo: para o GenCore0, "o formato que o GenDecisions consome" ainda não está decidido (embarcar a biblioteca dispensaria o mock). Não reabro como achado. |
| R3-B06: placeholder `<referência real>` | **NÃO CORRIGIDO** (BAIXO, persistente) | Agora em `spec:116`. Pela letra de `quality.md:16-20` ("fora de blocos de código"), continua sendo violação; é inline code, não bloco. |
| Informativo da R4: `v0.3.0` | **sem mudança** | `adr/0001:196` diz "verificado [...] novamente em 2026-11-26: tags `v0.1.0`/`v0.1.1`/`v0.2.0`" e omite a `v0.3.0` (18:32 de hoje), embora a ADR tenha sido editada às 20:28. A `v0.3.0` não muda `decisao_assinada.py` nem a audience, então não é contradição. Ver R4-B04. |

## Achados novos ou remanescentes

### ALTO

Nenhum.

### MÉDIO

**R4-M01: resíduo da classe R3-M02, que a varredura não cobriu. Cinco pontos continuam dizendo que a cobertura de autorização/Verify depende de o GenCore0 (ou de "donos externos") publicar um contrato.** Isso contradiz a ADR-0024 do GenCore0 ("só biblioteca"), o novo gatilho da própria ADR-0001 e a spec §13.

- **`adr/0001:134-137` (dentro da ADR sob homologação), `Casos e desfecho`:** "não há chamada separada a um 'Verify' distinto enquanto o **GenCore0 não publicar contrato** que implemente essa função sob qualquer nome".
  - Contradiz `adr/0001:106-109`, onde o disparador (b) é "o **GenDecisions** mesmo registrar uma camada `PdpPort` própria sob a `ADR-0026` §2.11". Por §2.11 (conferido), essa camada é um adaptador do **consumidor**, declarado no `PdpEmCamadas` do próprio hospedeiro. Não é algo que o GenCore0 publica.
  - Um leitor que pare em `Casos e desfecho` sai achando que a única saída é esperar o GenCore0.
- **`PRODUCT.md:94-97` (Out of scope):** "Contratos OpenAPI formais de [...] **autorização (GenCore0)** — **bloqueio externo, não resolvível por este repositório**: são publicados pelos donos desses módulos, não pelo GenDecisions".
  - É quase a frase literal que o R3-M02 apontou em `PRODUCT.md:164-166`.
  - Contradiz `PRODUCT.md:172-177`, no **mesmo arquivo**, editado nesta rodada: "o GenCore0 [...] não vai publicar um serviço HTTP de autorização por conta própria".
  - O arquivo foi corrigido na linha citada, e a mesma afirmação continuou 75 linhas acima.
- **`gendecisions.md:126` (§7, Decisões derivadas):** "cobertura efetiva ainda depende do **GenCore0 publicar contrato** que implemente essa função". Contradiz `gendecisions.md:181` (§13), que dá como owner "arquiteto do GenCore0 [...] **ou** arquiteto do GenDecisions (para registrar uma camada `PdpPort` própria)".
- **`gendecisions.md:162-165` (§11):** "Nenhuma outra lane avança enquanto os blocos [...] (contratos de GenCore0/GenAKLmm [...]) não forem resolvidos **pelos donos externos**". Mesma contradição com §13:181: o caminho (b) é resolvível pelo próprio GenDecisions.
- **`design.md:128` e `design.md:214`:** "até o GenCore0 publicar algo que mude isso"; "porque o GenCore0 ainda não publicou contrato que o implemente". A rodada 4 aceitou a `:214` como defensável quando a avaliou isolada. Com o gatilho (b) agora escrito na ADR, as duas linhas ficam incoerentes com `design.md:38-40`, no mesmo arquivo, que já cita os dois caminhos. Isoladas seriam BAIXO; entram aqui porque são a mesma classe.

Gravidade: MÉDIO, a mesma do R3-M02, que a rodada 4 listou como condição para HOMOLOGAR (item 4). Não é premissa factual falsa sobre o estado do GenCore0, porque esses fatos estão corretos em todo o repositório. É atribuição errada de quem desbloqueia, e ela contradiz o texto corrigido no mesmo arquivo. Pesa mais por estar **dentro da ADR** (`:134-137`) e porque a seção de homologação (`:254`) afirma "todos os achados acima corrigidos, desta vez por varredura de classe". A varredura existiu, mas o regex cobriu só a classe do R3-A01.

### BAIXO

- **R4-B01 (novo, introduzido por esta correção):** `adr/0001:94-95` diz "o gatilho de revisão da redação de 24/11 (**acima, no parágrafo anterior**: 'quando o GenCore0 taggear uma release de `DecisaoAssinadaDoPdp`')". O parágrafo anterior (`:83-91`) não contém essa frase, e ela não existe em nenhuma outra linha do arquivo (`grep -n taggear` → só `:95`). É um ponteiro para um texto removido em revisão anterior. Sugestão: "a redação de 24/11, já substituída, dizia: '...'".
- **R4-B02 (resíduo de R3-B03):** `PRODUCT.md:157-158` diz "4 rodadas [...] registradas em `docs/despachos/`", mas há 3 pareceres nessa pasta. O da rodada 1 (21/11) não existe no repositório.
- **R4-B03 (novo):** `adr/0001:263-265` classifica todas as saídas do grep de classe como "narrativas" ou "pendências não relacionadas (GenCore1/GenCore2, código ainda inexistente)". `design.md:214` é sobre o GenCore0 e não cabe em nenhuma das duas categorias. A evidência registrada descreve a saída com menos precisão do que a saída real.
- **R4-B04 (informativo da R4 mantido):** `adr/0001:196` lista as tags até `v0.2.0` como "verificado [...] novamente em 2026-11-26", mas a ADR foi editada às 20:28 e a `v0.3.0` existe desde as 18:32. Não muda nenhuma conclusão.
- **R4-B05 (pré-existente, não citado antes):** `PRODUCT.md:126-128` ("os contratos ainda precisam ser verificados nos repositórios desses módulos") e `:135-136` ("Contratos de GenAKLmm e GenLLMGwy ainda a verificar") estão desatualizados: a verificação foi feita em 26/11 e está registrada em `spec §13` e `PRODUCT.md:167-171`. Não é a premissa falsa, só um estado desatualizado.
- **R3-B06 (persistente):** placeholder em `gendecisions.md:116`.

### Afirmações novas conferidas e confirmadas (sem achado)

- `adr/0001:97-109`, a hora da tag `v0.2.0` (24/11 20:40:38), a audience, a ADR-0045 D45-2 e a §2.11 com commit e hora (`5c283dbe`, 24/11 22:18:04) conferem.
- `gendecisions.md:181`: `gencore.montar(...)` devolve o `Nucleo` (`INTEGRACAO.md:48`), o PDP é chamado por `PdpPort.decidir` (`INTEGRACAO.md:36`) e a ADR-0059 do GenAKLmm hospeda a própria instância (`0059:1,10,14`). Tudo confere.
- `quality.md:38-44` e `README.md:9-17,32-40` estão coerentes com a ADR-0024 e com a pergunta (a)/(b). Também conferem.
- "Nenhum caminho decidido nem implementado nesta data" (`adr/0001:102-104`) é coerente com zero ocorrências de "gendecisions" no GenCore0 (HEAD `532eb29a`).

## O que precisaria mudar

Isto é critério, não correção.

**ADR-0001 → HOMOLOGAR:**
1. `adr/0001:134-137`: alinhar `Casos e desfecho` ao gatilho `:106-109`. A cobertura do Verify depende de (a) o GenCore0 emendar a ADR-0045 **ou** (b) o GenDecisions registrar a própria camada `PdpPort` (§2.11), não de o GenCore0 "publicar contrato".
2. `PRODUCT.md:94-97`: tirar "autorização (GenCore0)" da lista de bloqueios externos publicados pelos donos, ou reescrever em coerência com `PRODUCT.md:172-177`.
3. `gendecisions.md:126` e `:162-165`: mesma correção, em coerência com §13:181.
4. `design.md:128` e `:214`: mesma correção, em coerência com `design.md:38-40`.
5. Antes de reenviar, varrer **as duas classes**, não só uma, e registrar a saída. Sugestão de regex adicional para a classe do R3-M02: `grep -rn -i -E "GenCore0 (ainda não |não )?publica|donos? (desses|do GenCore0|externos)|autorização \(GenCore0\)|contratos de GenCore0" adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources`, mais uma leitura de `Casos e desfecho`, porque frases quebradas entre linhas escapam do grep.

Os BAIXO (R4-B01 a R4-B05, R3-B06) não bloqueiam. O R4-B01 é uma linha.

## Alerta de rodadas (`homologacao-limite-de-rodadas.md`)

Esta é a **rodada 5 sem HOMOLOGAR**. Pela regra 1, a sessão coordenadora **não deve enviar a rodada 6 sem perguntar ao usuário**.

Insumos para a revisão de causa raiz (regra 2), classificando os achados desta rodada:

| Achado | (a) caminho | (b) origem | (c) classe |
|---|---|---|---|
| R4-M01 (5 pontos) | texto normativo | **já existia**: `PRODUCT.md:94-97`, `spec:126`, `spec:162-165` e `adr:134-137` são anteriores à rodada 4, e `design:214` foi aceita isolada na R4 | R3-M02 |
| R4-B01 | narrativa de correção | **veio da correção desta rodada** | ponteiro para texto removido (mesma classe do R3-B01) |
| R4-B02 | estado do processo | parcialmente da correção (a frase nova é imprecisa) | R3-B03 |
| R4-B03 | evidência de verificação | **veio da correção desta rodada** | alegação de verificação mais forte que a saída real (parente do R3-A01 "corrigido sem verificar") |
| R4-B04, R4-B05 | estado desatualizado | já existia | alvo em movimento / desatualização |

Leitura:
- **Houve progresso real.** A classe do R3-A01 está fechada, e é a primeira vez que um ALTO desta linha some de verdade, verificado por varredura reproduzível.
- **O padrão "instância, não classe" se repetiu num nível acima.** A varredura de classe foi aplicada a **uma** classe (R3-A01) e não à outra (R3-M02), embora o parecer da rodada 4 listasse as duas.
- **Invariante sugerido (regra 3):** "todo texto que nomeie quem desbloqueia a cobertura de autorização/Verify do GenDecisions cita os dois caminhos (a) emenda da ADR-0045 pelo GenCore0 e (b) camada `PdpPort` própria do GenDecisions pela §2.11, e nunca atribui o desbloqueio só ao GenCore0". Verificável por grep mais leitura das seções `Casos e desfecho` e §7 da spec.

## Limites deste parecer

- **Mérito:** não avalio se (a) ou (b) é o caminho certo, se uma camada §2.11 cobriria o Verify da V4, nem se o GenDecisions deve embarcar a biblioteca.
- **Testemunhos não reconferidos:** a decisão do owner de 24/11 e o teor das mensagens do Revisor (`c2bc99f4`/`2e527dea`) continuam como testemunho; a existência delas foi confirmada na rodada 3.
- **Busca textual:** grep em `*.md`/`*.py` e leitura integral dos 6 arquivos em escopo. Uma frase da mesma classe com vocabulário diferente pode ter escapado. `docs/architecture.md:38` ("ainda sem contrato publicado que implemente essa função") não está no escopo desta rodada, não atribui dono e não foi tratada como achado.
- **Sem `.git` no GenDecisions:** mtimes e hashes acima são a única âncora.
- **Lint:** passou nas três execuções e, como ele mesmo declara, não atesta semântica.
