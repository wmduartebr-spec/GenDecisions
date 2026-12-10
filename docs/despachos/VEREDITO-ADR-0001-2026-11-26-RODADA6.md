# Veredito de homologação independente, rodada 6: ADR-0001 do GenDecisions

- **Data/hora da investigação:** 2026-11-26, ~21:10 às 21:25 (-03)
- **Homologador:** subagente Claude (Opus 5.5), invocado pela sessão coordenadora. Não escrevi a ADR-0001, as correções nem os derivados.
- **Objeto:** estado atual de `adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md` e dos derivados (`docs/design.md`, `docs/specs/gendecisions.md`, `PRODUCT.md`, `README.md`, `docs/quality.md`), depois da correção pós-rodada 5.
- **Mandato:** reproduzir os dois regex de classe; confirmar achado a achado da rodada 5 (`VEREDITO-ADR-0001-2026-11-26-RODADA5.md`); reconferir os fatos no GenCore0 real; procurar achados novos; ler a ADR-0001 de ponta a ponta como documento autônomo. Não corrijo nada e não julgo mérito (embarcar a biblioteca × serviço HTTP; caminho (a) × (b)). A ADR-0002 está fora do escopo (`Conteúdo homologado: ceb0cbbf9096`, mtime 14:46:38, inalterado).
- **Contexto:** 6ª rodada. O usuário autorizou explicitamente a rodada 6 depois do alerta da rodada 5 (`homologacao-limite-de-rodadas.md`). Isso não alterou o critério aplicado aqui.

## Veredito

| ADR | Veredito | Motivo em uma linha |
|---|---|---|
| **ADR-0001** | **RETER** | Quatro dos cinco pontos do R4-M01 foram corrigidos e conferem. O quinto, `docs/specs/gendecisions.md` §11 (`:162-165`, "não forem resolvidos **pelos donos externos**"), **não foi tocado**: a ADR transcreveu o achado da rodada 5 como "§7 e §13" em vez de "§7 e §11" (`adr/0001:276`), e o regex novo da coordenadora tem uma janela de 40 caracteres que não alcança a frase. Mesmo assim, a seção de homologação afirma que "todos os pontos citados pela rodada 5" foram corrigidos (`adr/0001:290-292`). |

A correção que falta é de uma frase na spec, mais o ajuste do registro na ADR. Os fatos externos conferem todos com o GenCore0 real, que não mudou desde a rodada 5. A leitura de ponta a ponta não encontrou contradição de substância dentro da ADR.

## Ambiente e âncoras de instante

O GenDecisions **não tem `.git`**. Âncoras coletadas às 21:11:30:

| Arquivo (GenDecisions) | mtime | bytes | SHA-256 (prefixo) | Mudou desde a R5? |
|---|---|---|---|---|
| `adr/0001-...event-fabric-assincrono.md` | 2026-11-26 21:05:14 | 25610 | `68b522422f8e0fc1` | sim |
| `adr/0002-...md` (fora do escopo) | 2026-11-26 14:46:38 | 6613 | `7b62c2e94b5a1b79` | não |
| `docs/design.md` | 2026-11-26 21:00:38 | 15762 | `8bd2b9efc32974f2` | sim |
| `docs/specs/gendecisions.md` | 2026-11-26 21:00:56 | 28321 | `61c6d31d65294e51` | sim |
| `PRODUCT.md` | 2026-11-26 21:03:06 | 10525 | `e6ba66e8665b14a0` | sim |
| `README.md` | 2026-11-26 20:25:41 | 2470 | `8ebc0b487a6f45b4` | não |
| `docs/quality.md` | 2026-11-26 20:22:23 | 3353 | `caf8a718ce2ee0de` | não |
| `docs/architecture.md` (não editado) | 2026-11-24 08:42:22 | 10623 | `c9c1ae6dc3408c40` | não |

**GenCore0, conferido diretamente (terceira vez nesta auditoria):**

| Artefato | Estado em 2026-11-26 ~21:15 |
|---|---|
| HEAD | `532eb29a` (20:03:41). `git log 532eb29a..HEAD` vazio: **não mudou desde as rodadas 4 e 5**. |
| Tags anotadas (data do tagger) | `v0.1.0` 09/11 23:31:15; `v0.1.1` 16/11 23:09:58; `v0.2.0` 24/11 20:40:38; `v0.3.0` 26/11 18:32:27. Observação: a data do *commit* apontado difere (ex.: `v0.3.0` aponta para commit de 25/11 16:14); as datas que a ADR cita são as do tagger, e conferem. |
| `v0.2.0..v0.3.0` | em `decisao_assinada.py`, `ADR-0026` e `ADR-0045`, só muda a `ADR-0026` (+14 linhas, a §2.11). `5c283dbe` (24/11 22:18:04) está em `v0.3.0` e **não** está em `v0.2.0`. |
| `src/gencore/decisao_assinada.py` | `:38` `AUDIENCES_DA_DECISAO = frozenset({"gencore1", "genllmgwy"})`; recusa em `:122-123` e `:263`. |
| `ADR-0045` | `aceito`; D45-2 (`:24-28`) "lista fechada [...] `("gencore1", "genllmgwy")` na v1", fora da lista é recusado; ampliar é "emenda aditiva". |
| `ADR-0026` §2.11 | `:196-206`: qualquer consumidor "ganha **mais um adaptador `PdpPort`**, declarado dentro do `PdpEmCamadas` do próprio hospedeiro", que só pode restringir. |
| `ADR-0024` | `aceito`; título "Superfície de integração: só biblioteca"; `:23`. A `ADR-0026` remete a ela (`:105`, "`ADR-0024`: só biblioteca"). |
| busca `gendecisions` (`*.md`,`*.py`) | 0 arquivos |
| busca `neurosimb\|mce verify\|verify api\|prova simb` | 0 arquivos |

Todas as afirmações factuais da ADR-0001 sobre o GenCore0 (`:98-110`, `:199`) conferem, incluindo a `v0.3.0` agora citada.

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

O placeholder é o mesmo R3-B06 de sempre, ainda em `:116`.

### Varredura de classe, reproduzida (não aceitei a alegação)

**Regex 1, da rodada 4** (classe "nenhum contrato existe"):

```
grep -rn -i -E "único contrato|nenhum contrato|em desenvolvimento|ainda não (existe|publicou)" \
  adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources
adr/0001:84, :172, :196, :244, :247, :262, :271   narrativa de correção ou o próprio comando
docs/specs/gendecisions.md:77                      "execução de código (que ainda não existe)"
docs/design.md:58                                  "nenhum contrato bilateral" (GenCore1/GenCore2)
exit=0
```

Avaliação: **classe fechada**. Nenhuma linha repete a premissa falsa. A `design.md:214`, que motivou o R4-B03, não aparece mais, porque foi reescrita.

**Regex 2, o novo da coordenadora** (`adr/0001:286`):

```
grep -rn -i -E "GenCore0.{0,40}(publicar|public|dono|externo)|publicar.{0,40}GenCore0|dono.{0,10}GenCore0|bloqueio externo.{0,80}GenCore0|autoriza[çc][ãa]o \(GenCore0\)" \
  adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources
adr/0001:84, :177, :250, :273, :286, :290   narrativa, o próprio comando, ou :177 (Consequências: "nem um
                                             'Verify'/'autorização' do GenCore0 sob esse formato", constatação correta)
docs/specs/gendecisions.md:114             "nenhum dos dois publicou contrato no formato que o GenDecisions consome"
                                             (resíduo informativo já aceito na R5, R3-B05)
docs/specs/gendecisions.md:181             §13, apresenta os dois caminhos e o owner duplo: correto
README.md:39                               "não é certo que os donos do GenCore0 venham a publicar isso": ressalva, correto
PRODUCT.md:99                              "Para autorização (GenCore0): **não** é bloqueio externo no mesmo sentido": correto
exit=0
```

Avaliação: nenhum resultado repete o erro. **Mas o regex é estreito**: a janela de 40 caracteres entre "GenCore0" e "dono/externo" deixa passar `gendecisions.md:164`.

**Regex 3, o que a rodada 5 sugeriu** (`RODADA5.md:163`), que a coordenadora não registrou ter rodado:

```
grep -rn -i -E "GenCore0 (ainda não |não )?publica|donos? (desses|do GenCore0|externos)|autorização \(GenCore0\)|contratos de GenCore0" \
  adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources
adr/0001:290                 narrativa
docs/specs/gendecisions.md:164   "(contratos de GenCore0/GenAKLmm e calibração dos modelos) não forem resolvidos pelos donos externos"   <- REPETIÇÃO
PRODUCT.md:99                correto (ver acima)
README.md:39                 correto (ver acima)
exit=0
```

O regex original da rodada 5 (`RODADA5.md:86`) também encontra `gendecisions.md:164`, pelo termo `resolvidos pelos donos`.

**Leitura das seções onde frases quebradas escapam do grep** (`Casos e desfecho` da ADR, §7 e §11 da spec, Passo 9 e Anti-padrão 11 do design, Out of scope/Constraints/Next delivery do PRODUCT): a única repetição é a `gendecisions.md:162-165`.

## Confirmação achado a achado da rodada 5

Legenda: **CORRIGIDO** · **PARCIAL** · **NÃO CORRIGIDO**.

### R4-M01, os cinco pontos

| Ponto (R5) | Estado | Linha atual |
|---|---|---|
| 1. `adr/0001` `Casos e desfecho` (era `:134-137`) | **CORRIGIDO** | `:135-140`: "não há chamada separada a um 'Verify' distinto enquanto nenhum dos dois caminhos abertos (a: GenCore0 emendar a `ADR-0045` [...]; b: GenDecisions registrar sua própria camada `PdpPort` sob a `ADR-0026` §2.11) for percorrido". Alinhado ao gatilho `:107-110`. Ver ressalva de redação em R5-B04. |
| 2. `PRODUCT.md` Out of scope (era `:94-97`) | **CORRIGIDO** | `:94-98` agora lista como bloqueio externo só o Ask/Record API do GenAKLmm. `:99-105`: autorização "**não** é bloqueio externo no mesmo sentido [...] é escopo deste repositório e do GenCore0, conjuntamente". Coerente com `:182-187`. Ver R5-B01 (citação errada da ADR introduzida nesta frase). |
| 3a. `gendecisions.md` §7 (era `:126`) | **CORRIGIDO** | `:126`: "cobertura efetiva ainda depende de um dos dois caminhos abertos ser percorrido — GenCore0 emendar a `ADR-0045` [...] ou GenDecisions registrar camada `PdpPort` própria". Coerente com §13 `:181`. |
| 3b. `gendecisions.md` **§11** (era `:162-165`) | **NÃO CORRIGIDO** | `:162-165`, **texto idêntico ao da R5**: "Nenhuma outra lane avança enquanto os blocos de 2026-11-21 (contratos de GenCore0/GenAKLmm e calibração dos modelos) não forem resolvidos **pelos donos externos** — ver seção 13." Ver R5-M01. |
| 4. `design.md` Passo 9 (era `:128`) e Anti-padrão 11 (era `:214`) | **CORRIGIDO** | `:127-131` ("até um dos dois caminhos abertos ser percorrido: o GenCore0 emendar a `ADR-0045` [...] ou o GenDecisions registrar sua própria camada `PdpPort`") e `:216-218` ("nenhum dos dois caminhos abertos [...] foi percorrido"). Coerentes com `:35-40`. |

Observação: o pedido desta rodada e a própria ADR (`:276`) descrevem o ponto 3 como "`gendecisions.md` §7 e **§13**". A rodada 5 escreveu `gendecisions.md:126` e `:162-165` (§7 e **§11**), e a seção §11 tem o título "Rastreabilidade e evidência" (`:150`). O §13 (`:181`) era a referência correta, não o alvo. A transcrição errada explica por que a §11 ficou de fora.

### BAIXO da rodada 5

| Achado | Estado | Evidência |
|---|---|---|
| **R4-B01** (ponteiro "acima, no parágrafo anterior" para texto removido) | **CORRIGIDO** | `adr/0001:93-97` agora diz que a redação de 24/11 "continha um gatilho de revisão (\"quando o GenCore0 taggear [...]\") que **já disparou** [...] e por isso essa redação já foi substituída pela atual, sem manter o texto do gatilho antigo". Não aponta mais para um texto inexistente. |
| **R4-B02** (contagem de pareceres) | **CORRIGIDO** | `PRODUCT.md:166-170`: "5 rodadas [...] a 1ª, de 2026-11-21, registrada só no corpo da ADR-0001; as 4 seguintes com parecer em `docs/despachos/`". Antes deste parecer havia exatamente 4 arquivos de veredito na pasta (24/11, RODADA2, RODADA4, RODADA5). |
| **R4-B03** (descrição da varredura mais forte que a saída) | **CORRIGIDO por efeito** | O texto `adr/0001:266-268` não foi editado, mas a única saída que ele não descrevia (`design.md:214`) saiu do resultado do regex 1. Com o estado atual, a descrição ("narrativas" + "pendências não relacionadas, GenCore1/GenCore2, código ainda inexistente") bate com a saída real. |
| **R4-B04** (`v0.3.0` não citada) | **CORRIGIDO** | `adr/0001:199` cita `v0.3.0` "(2026-11-26 18:32:27, DLP/classificação/egress — não altera `decisao_assinada.py` nem a audience)". Conferido: data do tagger e diff `v0.2.0..v0.3.0`. |
| **R4-B05** ("contratos ainda a verificar") | **PARCIAL** | A ocorrência em Constraints (era `:126-128`) foi reescrita (`:132-137`) e confere. **A segunda, citada pela R5 em `:135-136`, continua** em `PRODUCT.md:144-145`: "Contratos de GenAKLmm e GenLLMGwy ainda a verificar nos respectivos repositórios." A verificação já foi feita e está registrada em `:133-137` do mesmo arquivo e em `spec §13`. |
| **R3-B06** (placeholder `<referência real>`) | **NÃO CORRIGIDO** (persistente, BAIXO) | `gendecisions.md:116`. |

## Achados novos ou remanescentes

### ALTO

Nenhum.

### MÉDIO

**R5-M01: o quinto ponto do R4-M01 continua (`gendecisions.md:162-165`), e a ADR registra que todos foram corrigidos.**

- `docs/specs/gendecisions.md:162-165` (§11) diz que nenhuma outra lane avança enquanto os "contratos de GenCore0/GenAKLmm [...] não forem resolvidos **pelos donos externos**".
  - Contradiz `gendecisions.md:181` (§13, no mesmo arquivo), cujo owner é "arquiteto do GenCore0 [...] **ou** arquiteto do GenDecisions (para registrar uma camada `PdpPort` própria)".
  - Contradiz `PRODUCT.md:99-105`, que diz expressamente que autorização "**não** é bloqueio externo no mesmo sentido [...] é escopo deste repositório e do GenCore0, conjuntamente".
  - É a mesma frase que a rodada 5 citou por linha (`RODADA5.md:106`, `:133` e critério 3 em `:161`).
- `adr/0001:276` registra o achado da rodada 5 como "`gendecisions.md` §7 e **§13**", e não "§7 e **§11**". Esse registro está errado e explica a omissão.
- `adr/0001:290-292` afirma: "Nenhum resultado restante afirma que o GenCore0 publicará um serviço HTTP; **todos os pontos citados pela rodada 5** agora apresentam os dois caminhos abertos". A primeira metade é verdadeira para o regex que a coordenadora rodou. A segunda é falsa, e a ADR não registrou a saída do regex sugerido pela rodada 5, que teria mostrado `:164`.
- **Gravidade:** MÉDIO, a mesma do R4-M01 e do R3-M02. Não é premissa falsa sobre o estado do GenCore0. É uma atribuição errada de quem desbloqueia, numa linha da spec que governa o avanço das lanes, contradizendo a §13 e o PRODUCT. Não subo para ALTO: o fato externo está certo em todo o repositório, e a frase da §11 é genérica ("contratos de GenCore0/GenAKLmm"). Também não desço para BAIXO: a rodada 5 pôs este ponto como condição explícita de HOMOLOGAR, e a ADR afirma que ele foi cumprido. É a quarta vez nesta cadeia que a seção de homologação da ADR declara corrigido algo que não foi conferido contra o critério do parecer.

### BAIXO

- **R5-B01 (novo, introduzido por esta correção):** `PRODUCT.md:100-101` diz "o GenCore0 é biblioteca Python por desenho (**`ADR-0026` dele**, \"só biblioteca\")". "Só biblioteca" é a `ADR-0024` (título e `:23`). A própria `ADR-0026:105` remete a ela ("`ADR-0024`: só biblioteca"). O mesmo arquivo cita certo em `:186` ("`ADR-0024`"), e `README.md:13` e `quality.md:41` também. A citação está errada, mas o fato não.
- **R5-B02 (resíduo do R4-B05):** `PRODUCT.md:144-145`, "Contratos de GenAKLmm e GenLLMGwy ainda a verificar". Ver tabela acima.
- **R5-B03 (informativo, pré-existente, leitura de ponta a ponta):** a numeração das rodadas não é uniforme dentro da ADR. `adr/0001:93-94` chama o parecer `RODADA2.md` de "rodada 2", que é como o próprio arquivo se intitula. `adr/0001:236` chama o mesmo arquivo de "**Terceira** rodada", contando a de 21/11, que não tem arquivo. Os arquivos `RODADA4`/`RODADA5` seguem a segunda contagem. Quem chega sem o histórico vê dois números para o mesmo parecer.
- **R5-B04 (leitura de ponta a ponta, redação):** `adr/0001:135-140` ("não há chamada separada a um 'Verify' distinto **enquanto** nenhum dos dois caminhos [...] for percorrido") sugere que, percorrido um caminho, passaria a haver uma chamada separada. Os dois caminhos ficam dentro do PDP: (a) é `DecisaoAssinadaDoPdp`, e (b) é uma camada do `PdpEmCamadas`. O bullet também não diz que hoje a cobertura não é efetiva; quem diz isso é `:105-106`. A substância está em outro trecho da ADR, então não é contradição, mas o bullet sozinho induz a uma leitura diferente da pretendida.
- **R3-B06 (persistente):** placeholder em `gendecisions.md:116`.

### Afirmações novas conferidas e confirmadas (sem achado)

- `adr/0001:93-110`: o gatilho antigo é descrito como substituído; as datas da `v0.2.0` e de `5c283dbe`, a audience, a D45-2 e a §2.11 conferem.
- `adr/0001:199`: as quatro tags com hora do tagger, e a `v0.3.0` não altera `decisao_assinada.py` nem a audience. Confere.
- `design.md:35-40`, `:118-131`, `:213-218`; `PRODUCT.md:132-137`, `:166-170`, `:182-187`; `gendecisions.md:126`: todos apresentam os dois caminhos e não atribuem o desbloqueio só ao GenCore0. Isso cumpre o invariante sugerido na R5, salvo `gendecisions.md:162-165`.

## Leitura de ponta a ponta da ADR-0001 (primeira nesta cadeia)

Li o arquivo inteiro (`:1-297`) como quem não conhece as rodadas.

- **Coerência de substância: sem contradição interna.** Contexto → Decisão (itens 1-4) → adendo do owner (24/11) → correções datadas → Casos e desfecho → Alternativas → Consequências → Fontes formam uma linha consistente:
  - o GenDecisions depende de forma síncrona de GenCore0, GenAKLmm e GenLLMGwy e nunca toca o Event Fabric;
  - o GenAKLmm emite pelo outbox dele;
  - o Verify da V4 é tratado pelo owner como escopo do GenCore0, contra o parecer do Revisor, e hoje não tem cobertura real;
  - há dois caminhos abertos e um gatilho de revisão explícito.
- O estado do GenCore0 aparece descrito da mesma forma em `:84-91`, `:98-110`, `:173-178`, `:196` e `:199`, e não há mais frase que contradiga outra.
- Status e pendências também são coerentes entre si: `Status: Proposta`, `Aprovação do owner: pendente`, `Parecer externo: pendente`, `Veredito: PENDENTE`, e a nota de versão `:9-11` deixa claro que o adendo do owner não aprova os itens 1-4.
- **Legibilidade: há custo.**
  - Cerca de 40% do arquivo (`:83-110` e `:218-297`) é histórico de correções e de rodadas.
  - O adendo de 24/11 chega ao leitor em três camadas (adendo original → correção 24/11 → correção 26/11 com o gatilho novo). Para saber o estado vigente, é preciso ler até `:105-110`.
  - Na seção de homologação, "pós-rodada 4: todos os achados acima corrigidos" (`:257`) vem seguido de "Quinta rodada: RETER" (`:270`). Lido em ordem cronológica isso é coerente, mas é ruído.
  - Nada disso é inexatidão, e por isso não entra como achado. Fica como observação: uma síntese curta do estado vigente do adendo, logo depois da Decisão, ajudaria.
- Os dois pontos de leitura que viraram achado são o R5-B03 (numeração das rodadas) e o R5-B04 (o "enquanto" de Casos e desfecho).

## O que precisaria mudar

Isto é critério, não correção.

**ADR-0001 → HOMOLOGAR:**
1. `docs/specs/gendecisions.md:162-165`: deixar de atribuir aos "donos externos" o desbloqueio de GenCore0. Os contratos do GenAKLmm e a calibração continuam externos; para o GenCore0, citar os dois caminhos da §13 (ou só remeter à §13 sem dizer quem resolve).
2. `adr/0001:276`: corrigir o registro do R4-M01 para "§7 e §11". `adr/0001:290-292`: registrar a saída do regex sugerido pela rodada 5 (ou de outro equivalente sem janela de distância) e só dizer "todos os pontos" depois de conferir a lista do parecer ponto a ponto.

Os BAIXO (R5-B01 a R5-B04, R3-B06) não bloqueiam. O R5-B01 e o R5-B02 são uma linha cada.

Se só os itens 1 e 2 mudarem, a próxima verificação pode ser estreita: reler `gendecisions.md:162-165` e `adr/0001:270-297`, rodar de novo os três regex acima e conferir os hashes dos demais arquivos contra a tabela deste parecer.

## Alerta de rodadas e causa raiz (`homologacao-limite-de-rodadas.md`)

Esta é a **6ª rodada sem HOMOLOGAR**. O usuário já foi consultado depois da 5ª.

Classificação (regra 2):

| Achado | (a) caminho | (b) origem | (c) classe |
|---|---|---|---|
| R5-M01 | texto normativo da spec + registro na ADR | **já existia** (citado por linha na R5). Ficou por **erro de transcrição** do parecer (§11→§13) e por um regex com janela estreita | R3-M02 / R4-M01 |
| R5-B01 | citação | **veio da correção desta rodada** | citação de ADR errada |
| R5-B02 | estado desatualizado | já existia (citado na R5) | R4-B05 |
| R5-B03, R5-B04 | redação | já existiam | legibilidade |

Leitura:
- **Houve progresso real e mensurável.**
  - A classe "nenhum contrato existe" continua fechada.
  - A classe "GenCore0 é quem publica" caiu de cinco pontos para um.
  - Não há ALTO.
  - Os fatos externos conferem pela terceira rodada seguida.
- **O ponto que falhou não foi o desenho do regex em si, e sim a entrada da correção.** A lista de alvos foi copiada do parecer com um número de seção errado. O regex próprio da coordenadora não podia achar a frase. O regex que o parecer entregou pronto teria achado, mas não foi rodado.
- **Invariante de processo sugerido:** antes de declarar "todos os pontos corrigidos", rodar **literalmente** os comandos de verificação do parecer anterior, além dos próprios, e conferir **cada linha citada** no parecer (por número de linha, não por resumo), registrando o resultado na ADR.

## Limites deste parecer

- **Mérito:** não avalio se (a) ou (b) é o caminho certo, se uma camada §2.11 cobriria o Verify da V4, se uma camada (b) exige que o GenDecisions hospede o `PdpEmCamadas`, nem se o GenDecisions deve embarcar a biblioteca.
- **Testemunhos não reconferidos:** a decisão do owner de 24/11 e o teor das mensagens do Revisor (`c2bc99f4`/`2e527dea`). A existência delas foi confirmada na rodada 3.
- **GenAKLmm:** não reconferido nesta rodada. Nenhuma afirmação sobre ele mudou desde a R5, que o conferiu (HEAD `2e02ee7`).
- **Busca textual:** três regex e leitura integral dos seis arquivos em escopo. Uma frase da mesma classe com vocabulário diferente pode ter escapado. `docs/architecture.md` continua fora do escopo e não foi editado.
- **Sem `.git` no GenDecisions:** mtimes e hashes acima são a única âncora.
- **Lint:** passou nas três execuções e, como ele mesmo declara, não atesta semântica.
