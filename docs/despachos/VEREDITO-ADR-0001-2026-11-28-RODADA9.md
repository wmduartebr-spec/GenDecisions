# Veredito de homologação independente, rodada 9: ADR-0001 do GenDecisions

- **Data/hora da investigação:** relógio do sistema em 2026-11-27, ~01:36 às 01:50 (-03). O nome do arquivo segue o path pedido pela coordenadora (`2026-11-28`); o relógio marca 27/11 (ver R8-B02).
- **Homologador:** subagente Claude (Opus 5.5), invocado pela sessão coordenadora. Não escrevi a ADR-0001, as correções nem os derivados.
- **Objeto:** adendo completo de `adr/0001-...event-fabric-assincrono.md` (`:70-183`), Fontes (`:230-245`), Homologação rasa (`:263-403`), e os derivados: `docs/specs/gendecisions.md` §7, §11 e §13, `docs/architecture.md` §3, `docs/design.md` (campo 11, Passo 9, Anti-padrão 11), `PRODUCT.md` (Out of scope, Constraints, Next delivery). `README.md`, `docs/quality.md` e `AGENTS.md` conferidos por grep.
- **Fora do escopo:** ADR-0002. `lint_adr.py --hash` = `ceb0cbbf9096`, igual ao homologado; mtime 26/11 14:46:38 inalterado.

## Veredito

| ADR | Veredito | Hash de conteúdo (`lint_adr.py --hash`, rodado por mim) |
|---|---|---|
| **ADR-0001** | **RETER** | `0e55035efe85` (bate com o registrado em `:398`) |

**A ADR em si está corrigida.** Os quatro MÉDIO da rodada 8 foram resolvidos dentro de `adr/0001` e em boa parte dos derivados: Casos e desfecho, Fontes, o critério único da §13, o "condição necessária, não suficiente", a spec §7, `architecture.md` §3, o campo 11 e o Anti-padrão 11 do `design.md`, e o Out of scope e o Next delivery do `PRODUCT.md`. Os fatos do GenCore0 conferem de novo, sem mudança desde a R8.

**Dois dos pontos mínimos que a rodada 8 listou nominalmente não foram tocados.** São eles `design.md:128-132` e `PRODUCT.md:134-137`. Os dois continuam afirmando o enquadramento antigo: o caminho (a) como algo ainda a percorrer ou a escolher, e (a)/(b) como alternativas. Mesmo assim, a seção de Homologação rasa (`:385-397`) registra todos como "corrigido" e diz que a varredura de classe não achou nada. O regex registrado é estreito demais para alcançar essas linhas. É o mesmo padrão de R5-M01, em que a alegação de "todos corrigidos" era mais forte do que a evidência.

Há três achados MÉDIO e nenhum ALTO.

## Âncoras de instante

Sem `.git` no GenDecisions. Coletadas às 01:36:14 de 27/11.

| Arquivo | mtime | bytes | SHA-256 (prefixo) | Mudou desde a R8? |
|---|---|---|---|---|
| `adr/0001-...md` | 27/11 01:35:21 | 35893 | `c654c2d3aef493f2` | sim (R8: 32755, `97573c82…`) |
| `adr/0002-...md` | 26/11 14:46:38 | 6613 | `7b62c2e94b5a1b79` | não |
| `docs/specs/gendecisions.md` | 27/11 01:34:20 | 30967 | `d00f5633546a7e30` | sim |
| `docs/architecture.md` | 27/11 01:29:14 | 11041 | `47e72b6dfe3ec88c` | sim |
| `docs/design.md` | 27/11 01:30:18 | 15965 | `9888fd4452b588c8` | sim |
| `PRODUCT.md` | 27/11 01:33:20 | 10896 | `49e4a43f14b99df0` | sim |
| `README.md` | 26/11 20:25:41 | 2470 | `8ebc0b487a6f45b4` | não |
| `docs/quality.md` | 26/11 20:22:23 | 3353 | `caf8a718ce2ee0de` | não |

O mtime da ADR (01:35:21) é posterior ao da spec, do `design.md` e do `PRODUCT.md`. Isso é consistente com a seção de Homologação ter sido escrita por último.

## GenCore0, conferido diretamente (27/11 ~01:40)

| Artefato | Estado |
|---|---|
| HEAD | `58fdf617` (27/11 00:58:44), **sem mudança desde a R8**. `532eb29a..HEAD`: `d79bb561`, `97d12c42`, `58fdf617`. `git diff --stat d79bb561 HEAD` só toca `docs/CONFORMIDADE.md`, `docs/INVENTARIO-DESENVOLVIMENTO.md` e `docs/conformidade.json`. |
| `d79bb561` | Existe: `d79bb5612f86a41dbc4efa54194d561617fd9cce`, 00:42:52, toca 4 arquivos (CHANGELOG, ADR-0045, `decisao_assinada.py`, teste). Confere com `adr/0001:136` e `:243`. |
| Tags | `v0.1.0`, `v0.1.1`, `v0.2.0` e `v0.3.0`. `git tag --contains d79bb561` não devolve nada. "Ainda sem tag" confere. |
| `decisao_assinada.py:38` | `AUDIENCES_DA_DECISAO = frozenset({"gencore1", "genllmgwy", "genworkflow", "gendecisions"})`. Confere. |
| `decisao_assinada.py:225` | Docstring de `AssinadorDeDecisao`: "Embrulha e assina um veredito do PDP JÁ TOMADO [...] — nunca decide". A ADR (`:120-121`) e a spec (`:187`) agora marcam isso como **paráfrase**. Fiel. |
| `ADR-0045` | Status `aceito`. `D45-2` em `:24` e `D45-2-bis` em `:30`. `:34` traz "mudança aditiva, mesmo schema, mesma assinatura, mesma autoridade de chave". `:36` traz "quem compõe [...] é o PRÓPRIO consumidor (GenDecisions para `gendecisions`)". `:72` lista frescor, replay, revogação, rotação e recibo de consumo como "pré-condições de código". **As três citações da ADR (`:139-145`) conferem, inclusive os números de linha.** |
| `ADR-0026` §2.11 | `:196`, "qualquer consumidor com política de produto [...] decisão do owner, 24/11". Confere. |
| `ADR-0024` | "só biblioteca" (`:1`, `:11`, `:23`). Confere. |
| Termos V4 | `neurosimb`, `mce verify`, `verify api` e `prova simb` em `src/` e `docs/` só aparecem em `ADR-0045:32`, a origem da `D45-2-bis`, que cita a ADR-0001 do GenDecisions. Nenhum contrato do GenCore0 implementa essa semântica. "Nenhuma ocorrência [...] sob nenhum dos dois" (spec `:185`) é verdadeiro no sentido de contrato. Literalmente, a string aparece numa linha de origem: ver R8-B04. |

## Verificações mecânicas reproduzidas

```
lint_adr.py adr/0001-...md              -> OK  exit=0
lint_adr.py adr/0002-...md              -> OK  exit=0
lint_spec.py docs/specs/gendecisions.md -> OK  exit=0
lint_adr.py --hash adr/0001             -> 0e55035efe85   (= registrado em :398)
lint_adr.py --hash adr/0002             -> ceb0cbbf9096   (= homologado)
grep -rn "<[A-Za-zÀ-ú]" docs/ adr/ PRODUCT.md AGENTS.md README.md --exclude-dir=despachos
  docs/specs/gendecisions.md:116  `<referência real>`   (R3-B06, residual aceito; único)
grep -rn "2026-11-28" adr docs PRODUCT.md README.md --exclude-dir=despachos
  adr/0001:379 "Oitava rodada, 2026-11-28"   (ver R8-B02; a spec já não tem a data futura)
```

### Regex de classe

Escopo de todos: `adr/ docs/ README.md PRODUCT.md AGENTS.md --exclude-dir=despachos --exclude-dir=sources`.

- **R4** (`único contrato|nenhum contrato|em desenvolvimento|ainda não (existe|publicou)`): `adr/0001:84, :215, :239, :289, :292, :307, :316, :395`, `design.md:59` (GenCore1/2) e `gendecisions.md:77` (código inexistente). Tudo é narrativa, Fonte qualificada como HTTP/OpenAPI ou pendência não relacionada. **Fechada.**
- **R5/R6** (`GenCore0 (ainda não |não )?publica|donos? (desses|do GenCore0|externos)|autorização \(GenCore0\)|contratos de GenCore0`): `adr/0001:345, :352`, `README.md:39` ("não é certo que os donos [...] venham a") e `PRODUCT.md:99` ("**não** é bloqueio externo"). Narrativa ou negação explícita. **Fechada.**
- **R8, literal registrado na ADR** (`nenhum dos dois (caminhos|mecanismos)|já pode,? tecnicamente|um ou outro`): só `adr/0001:383` e `:397`, a narrativa da própria seção. **A alegação de `:396-397` é literalmente verdadeira.**
- **R8, regex ampliado da própria rodada 8** (`:104` do parecer R8: `gencore1, ?genllmgwy|não está nela|nenhum dos dois (existe|está)|for percorrido|ser percorrido`, mais `um dos dois caminhos|ainda não foi escolhido|ADR-0045 dele, ou`). **Não está limpo:**
  - `design.md:129`: "até um dos dois caminhos abertos ser percorrido";
  - `PRODUCT.md:137`: "ainda não foi escolhido";
  - `gendecisions.md:166`: "emenda da ADR-0045 dele, ou camada `PdpPort` própria";
  - `adr/0001:99`, `:103-104` e `:130`: narrativa datada de 26/11 e frase de dissenso. Essas três são aceitáveis.

**Conclusão:** o regex que a coordenadora registrou (`nenhum dos dois (caminhos|mecanismos)`, ...) é mais estreito do que o critério 3 da rodada 8 pedia ("varrer a classe [...] registrar a saída do grep usado"). O regex da própria R8 (`ser percorrido`) teria encontrado `design.md:129`.

## Conferência dos achados da rodada 8

| Achado R8 | Estado | Evidência (linha atual) |
|---|---|---|
| **R7-M01**, Casos e desfecho (`adr/0001`) | **Corrigido** | `:176-183`: (a) implementado em 27/11, "resolve só a representação [...] não prova que as restrições simbólicas [...] são avaliadas"; (b) "continua não implementado"; "nenhum código de integração [...] para nenhum dos dois". Sem "enquanto". |
| **R7-M01**, mesma estrutura em `design.md:128-131` (citada no achado) | **NÃO corrigido** | `design.md:128-132`: "O Passo 9 continua descrito [...] **até um dos dois caminhos abertos ser percorrido**: o GenCore0 emendar a `ADR-0045` [...], **ou** o GenDecisions registrar sua própria camada `PdpPort` [...] — ver §13 para o estado verificado em **2026-11-26**". Ver R8-M01. |
| **R7-M02**, Fontes | **Corrigido** | `:242` acrescenta a verificação de 2026-11-27, `v0.3.0` e `D45-2-bis`. `:243` traz o commit `d79bb561` com hora, a transição da audience e o HEAD `58fdf617` "sem tocar `decisao_assinada.py`". `:244` traz a consulta de 27/11 ao Revisor e às sessões GenCore0/1/2. |
| **R7-M03**, `gendecisions.md:126` (§7) | **Corrigido** | Diz (a) implementado, "condição necessária, não suficiente", (b) não implementado, nenhum código. |
| **R7-M03**, `gendecisions.md:183` (§13) | **Corrigido** | O item foi reescrito em `:184-189`, com estado datado de 27/11, Reconciliação e "Critério de fechamento único (substitui qualquer versão anterior deste item)". O "Evidência necessária: ... OU ..." saiu. |
| **R7-M03**, `architecture.md:38` | **Corrigido** | Diz "audience [...] já foi ampliada [...] condição necessária, não suficiente [...] matriz [...] e código real [...] nenhum dos dois existente". |
| **R7-M03**, `design.md:36-39` (campo 11) | **Corrigido** | `:31-40`. |
| **R7-M03**, `design.md:217` (Anti-padrão 11) | **Corrigido** | `:213-218`. |
| **R7-M03**, `PRODUCT.md:136-137` | **NÃO corrigido** | `PRODUCT.md:134-137`: "o do GenCore0 existe como biblioteca Python (`ADR-0026`), mas o caminho de consumo pelo GenDecisions (**emenda de `ADR-0045` ou camada `PdpPort` própria**) **ainda não foi escolhido**". Ver R8-M02. |
| **R7-M03**, `PRODUCT.md:185-188` | **Corrigido** | `:185-191`: "audience [...] já inclui `gendecisions` [...] falta construir a matriz [...] e o código real [...] (ou, como alternativa/complemento, uma camada `PdpPort`)". |
| **R7-M04**, "já pode, tecnicamente, obter" | **Corrigido** | `:141-145`: "condição necessária, não suficiente [...] quem compõe e assina a decisão continua sendo o próprio consumidor (`D45-2-bis`, `ADR-0045:36`)", com `ADR-0045:72` citado. Confere com o GenCore0. Ver R8-B03 sobre um detalhe. |
| R7-B01, citação entre aspas | Corrigido | `adr/0001:120` e `gendecisions.md:187` marcam "paráfrase, não citação literal". |
| R7-B02, nota de Reabertura | Corrigido | `:374-377` sem o gatilho removido e sem hash. O hash vigente fica só em `:398`, e confere. |
| R7-B03, "que" faltando | Corrigido | `:118-119`, "o GenCore0 confirmou que isso é o mecanismo certo". |
| R7-B04, data futura na spec | Corrigido na spec | Não há `2026-11-28` na spec. A mesma classe reaparece na ADR: ver R8-B02. |
| R7-B05, gatilho original não marcado | Corrigido | `:107-108`: "Gatilho de revisão original (já disparado em 2026-11-27 — ver 'Atualização' abaixo, substituído por um gatilho novo lá)". |

## Pergunta 6: consistência do critério único de fechamento (§13)

- **spec §13 `:189`:** a pendência fecha com matriz V4 → contrato real → evidência **e** código real no GenDecisions. "Nenhum dos dois existe nesta data."
- **`adr/0001:148-151`:** a matriz "continua não feita". O "Novo gatilho de revisão" é "quando essa matriz existir, **ou** quando o GenDecisions tiver código real". É um gatilho de **revisão**, não de fechamento, e por isso o "ou" não contradiz o "e" da §13. A ADR não repete o critério de fechamento e remete à Reconciliação. Não há duplicação conflitante.
- **`architecture.md:38`:** "matriz [...] e [...] código real [...], nenhum dos dois existente". Consistente.
- **`design.md:38-40`:** "código real de integração e evidência de que essas restrições são de fato avaliadas". Consistente em substância, só não nomeia a matriz.
- **`PRODUCT.md:103-105` e `:187-189`:** "falta ainda a matriz [...] e código real de integração". Consistente.
- **`gendecisions.md:163-167` (§11)** e **`design.md:128-132`**: ainda descrevem o desbloqueio como "emenda da ADR-0045 **ou** camada `PdpPort`", que é o critério antigo de "um ou outro". **Contradizem o critério único** (R8-M01 e R8-M03).

## Achados

### ALTO

Nenhum.

### MÉDIO

**R8-M01: `design.md:128-132` não foi corrigido. É um ponto mínimo nominal do critério 3 da R8 e também está citado em R7-M01.**

- Texto atual: "O Passo 9 continua descrito apenas como 'chama o Record API do GenAKLmm, síncrono' até um dos dois caminhos abertos ser percorrido: o GenCore0 emendar a `ADR-0045` (audience de `DecisaoAssinadaDoPdp`), ou o GenDecisions registrar sua própria camada `PdpPort` (`ADR-0026` §2.11) — ver `docs/specs/gendecisions.md` §13 para o estado verificado em 2026-11-26."
- O texto tem os mesmos três defeitos que R7-M01 apontou em Casos e desfecho:
  - a condição "até [...] ser percorrido" já se cumpriu em 27/11. Lido ao pé da letra, o Passo 9 deveria ter mudado;
  - o enquadramento "um ou outro" contradiz a Reconciliação e o critério único da §13;
  - a referência de data, 2026-11-26, aponta para um estado da §13 que não existe mais, porque o item agora é "verificado em 2026-11-27".
- Esse mesmo arquivo foi editado nesta revisão, às 01:30:18, no campo 11 e no Anti-padrão 11. Este parágrafo, que fica entre os dois, ficou de fora.

**R8-M02: `PRODUCT.md:134-137` não foi corrigido. É um ponto mínimo nominal do critério 3 da R8.**

- Texto atual (Constraints and technical decisions): "o do GenCore0 existe como biblioteca Python (`ADR-0026`), mas o caminho de consumo pelo GenDecisions (emenda de `ADR-0045` ou camada `PdpPort` própria) ainda não foi escolhido (ver seção 13 da spec)."
- A emenda de `ADR-0045` já foi feita (`d79bb561`). "Ainda não foi escolhido" entre emenda **ou** camada é o enquadramento de alternativas que a Reconciliação declara impreciso.
- O mesmo arquivo, em `:101-105` e `:185-191`, já diz o contrário ("já foi ampliada"). O `PRODUCT.md` fica internamente contraditório.
- Detalhe menor na mesma linha: "biblioteca Python (`ADR-0026`)". A ADR que declara "só biblioteca" é a `ADR-0024`; a `ADR-0026` é o `PdpEmCamadas`. Isso é defensável como referência ao contrato, mas é a mesma confusão que R5-B01 apontou nesse arquivo.

**R8-M03: o registro da correção na Homologação rasa alega mais do que foi feito, e a classe tem uma terceira ocorrência não varrida.**

- `adr/0001:384-385` lista `docs/design.md` e `PRODUCT.md` entre os pontos corrigidos. `:394-397` diz que o grep novo "não encontra nenhuma ocorrência fora desta própria narrativa". O grep registrado é literalmente limpo, mas não cobre a classe que a R8 definiu. O regex sugerido pela própria R8 (`for percorrido|ser percorrido`, `" OU "`) teria pego `design.md:129`.
- Terceira ocorrência da mesma classe, que a R8 não citou nominalmente: `gendecisions.md:163-167` (§11): "o caminho de consumo do PDP do GenCore0 (emenda da ADR-0045 dele, ou camada `PdpPort` própria registrada pelo GenDecisions) depende também deste repositório". A emenda já foi feita, e o "ou" contradiz o critério único da §13 do mesmo arquivo.
- É o padrão de R5-M01: "todos os pontos [...] corrigidos" sem que o fosse. O que piora aqui é que a R8 listou os pontos pelo número de linha.

### BAIXO

- **R8-B01: `PRODUCT.md:166-173` afirma que as duas ADRs estão "homologadas no conteúdo nesta data", depois de "7 rodadas".** A ADR-0001 foi reaberta, teve RETER na R8, e ela própria registra "Conteúdo homologado: pendente" (`:401`). O texto era verdadeiro quando foi escrito, mas não é datado, e hoje afirma uma homologação que não existe. É a mesma classe de R3-B03 e R6-B03 (contagem e estado de rodadas desatualizados no `PRODUCT.md`). Fica em BAIXO, e não em MÉDIO, porque a seção "Next delivery" é um inventário do que foi entregue e a ADR em si é inequívoca. Ainda assim, merece correção junto com R8-M02.
- **R8-B02: "Oitava rodada, 2026-11-28" (`adr/0001:379`).** A R8 rodou em 27/11 (relógio do sistema, registrado no próprio parecer R8 `:3`). Só o nome do arquivo usa `28`. É a mesma classe do R7-B04, que foi corrigido na spec e reintroduzido na ADR. A sugestão é "2026-11-27 (arquivo nomeado `-28`)". Este parecer tem o mesmo descompasso no nome do arquivo, por instrução da coordenadora.
- **R8-B03: `adr/0001:143-144`, "código real que chame o PDP, monte o payload e use `VerificadorDeDecisao`".** Pela `D45-2-bis` (`ADR-0045:36`), quem compõe e assina usa `AssinadorDeDecisao` (`decisao_assinada.py:224`). `VerificadorDeDecisao` (`:327`) é do lado de quem verifica, o executor fora do processo. Se o GenDecisions compõe, ele usa o Assinador. Se ele também verifica decisões de outros, usa o Verificador. A frase cita só o Verificador logo depois de dizer que o GenDecisions "compõe e assina". É uma imprecisão de redação: não muda a conclusão de "condição necessária, não suficiente".
- **R8-B04: "Nenhuma ocorrência de 'neurosimbólico'/'verify api'/'prova simbólica' existe no GenCore0" (`gendecisions.md:185`).** Desde `d79bb561`, a `ADR-0045:32` contém "MCE Verify"/Motor Neurosimbólico, mas só citando a ADR-0001 do GenDecisions como origem do pedido. O sentido, "nenhum contrato com essa semântica", continua correto. A afirmação literal deixou de ser exata, e a busca por string usada desde a R1 agora devolve 1 ocorrência. Sugestão: "nenhum contrato [...]; a única ocorrência é a citação de origem em `ADR-0045:32`".
- **R8-B05: "(ver Reconciliação abaixo)" em `adr/0001:182`.** A Reconciliação está acima (`:113`), no adendo. Casos e desfecho vem depois.
- **R8-B06: legibilidade sem histórico.** Ver a pergunta 8 abaixo.
- **Residuais aceitos, sem mudança:** R3-B06 (`gendecisions.md:116`) e R5-B02.

## Pergunta 8: um leitor sem histórico entende o estado atual?

**Parcialmente.** Lidos em ordem, os parágrafos do adendo fazem sentido:

- decisão do owner (`:70`);
- Correção 24/11 (`:83`);
- Correção 26/11 (`:93`);
- Reconciliação 27/11 (`:113`);
- Atualização 27/11 (`:135`).

As camadas não se contradizem. O gatilho original está marcado como disparado, e a Atualização diz explicitamente o que fecha e o que não fecha.

O problema é de custo. Para saber "o que vale hoje", o leitor atravessa cinco parágrafos datados, e dois deles (`:99-107`) estão no presente do indicativo com fatos já superados: "só aceita os consumidores `{gencore1, genllmgwy}` — o GenDecisions **não pode usá-la**". O que salva é a data no cabeçalho do parágrafo e o bullet final de Casos e desfecho (`:176-183`), que funciona como síntese do estado vigente.

A sugestão já feita em R6, R7 e R8 continua válida e não bloqueia: abrir o adendo com 3 ou 4 linhas de "Estado vigente em 27/11", com (a) feito, (b) não feito, Verify sem evidência, critério de fechamento da §13 e dissenso mantido, e deixar o resto como histórico.

## Critério para HOMOLOGAR na rodada 10

1. Reescrever `design.md:128-132` no mesmo padrão de Casos e desfecho, sem "até [...] ser percorrido" e sem "ou", com remissão à §13 de 27/11.
2. Reescrever `PRODUCT.md:134-137` (Constraints): emenda feita, condição necessária, critério de fechamento da §13.
3. Reescrever `gendecisions.md:163-167` (§11) no mesmo sentido.
4. Corrigir o registro da Homologação rasa (`:384-397`) para refletir o que foi de fato varrido, e registrar a saída de um regex que cubra a classe inteira. Mínimo: `ser percorrido|for percorrido|um dos dois caminhos|ainda não foi escolhido|ADR-0045( dele)?,? ou|emenda (de|da) .ADR-0045. ou`.
5. Os BAIXO não bloqueiam. R8-B01 e R8-B02 são fatos datados incorretos e merecem correção no mesmo passe.

## Alerta de rodadas (`homologacao-limite-de-rodadas.md`)

Esta é a 9ª rodada da ADR-0001 e a 2ª desde a reabertura. Classificação pela regra 2:

- **Os 3 MÉDIO são remanescentes da correção da R8, e não defeitos novos.** Dois deles foram listados nominalmente na R8 e ficaram de fora. O terceiro é da mesma classe, num ponto que a R8 não nomeou.
- R8-B02 foi **reintroduzido pela correção**: a data errada saiu da spec e entrou na ADR.
- R8-B01, R8-B03, R8-B04 e R8-B05 são independentes ou preexistentes.

O padrão de R2→R5 e de R7→R8 se repete: a correção é feita por lista de pontos, e a evidência de varredura é um regex mais estreito do que a classe. **Invariante sugerido (regra 3):** a evidência de varredura registrada na ADR deve ser a **união** dos regex sugeridos pelos pareceres anteriores, e não um regex reescrito. Antes de pedir a rodada 10, um grep por `ADR-0045` e `PdpPort` em todo `docs/` e `PRODUCT.md`, com cada linha lida, fecha a classe por enumeração. São só 10 linhas hoje (listadas acima, na seção de regex).

## Limites deste parecer

- **Mérito:** não avalio se o PDP do GenCore0 cobre o Verify da V4, nem se A+B é necessário.
- **Testemunhos não reconferidos:** o teor das consultas de 27/11 ao Revisor e às sessões GenCore0, GenCore1 e GenCore2 (`adr/0001:244`). O conteúdo atribuído ao GenCore0 está corroborado pela `D45-2-bis`.
- **GenAKLmm, GenLLMGwy e GenCore2:** não reconferidos. Os itens da §13 sobre eles estão fora do mandato.
- **Sem `.git` no GenDecisions:** não há diff byte a byte contra a versão da R8. As mudanças foram identificadas por mtime e hash e pela leitura das seções.
- **Lint:** passa e não atesta semântica.
