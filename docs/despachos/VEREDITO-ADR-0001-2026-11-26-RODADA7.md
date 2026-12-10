# Veredito de homologação independente, rodada 7: ADR-0001 do GenDecisions

- **Data/hora da investigação:** 2026-11-26, ~21:19 às 21:35 (-03)
- **Homologador:** subagente Claude (Opus 5.5), invocado pela sessão coordenadora. Não escrevi a ADR-0001, as correções nem os derivados.
- **Objeto:** estado atual de `adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md` e dos derivados (`docs/specs/gendecisions.md`, `PRODUCT.md`, `docs/architecture.md`, `README.md`; `docs/design.md` e `docs/quality.md` conferidos por hash), depois da correção pós-rodada 6.
- **Mandato:** reproduzir os três regex de classe; confirmar achado a achado da rodada 6 (`VEREDITO-ADR-0001-2026-11-26-RODADA6.md`); reconferir os fatos no GenCore0 real; procurar achado novo; ler a ADR-0001 de ponta a ponta. Não corrijo nada e não julgo mérito. A ADR-0002 está fora do escopo (`lint_adr.py --hash` = `ceb0cbbf9096`, igual ao homologado; mtime 14:46:38, inalterado).

## Veredito

| ADR | Veredito | Hash de conteúdo (`lint_adr.py --hash`) |
|---|---|---|
| **ADR-0001** | **HOMOLOGAR** | **`72d8eda4649e`** |

Os dois critérios de HOMOLOGAR da rodada 6 (`RODADA6.md:192-194`) estão cumpridos e conferidos: a frase de `gendecisions.md` §11 foi reescrita e não atribui mais aos "donos externos" o desbloqueio do GenCore0; o registro na ADR diz agora "§7 e §11" e traz a saída do regex literal da rodada 5, que eu reproduzi com o mesmo resultado. Não há ALTO nem MÉDIO. Os fatos sobre o GenCore0 conferem pela quarta rodada seguida (HEAD inalterado). Ficam BAIXO informativos, nenhum bloqueante.

Conferi que o hash é estável ao preencher `Conteúdo homologado: 72d8eda4649e` e `Veredito: HOMOLOGAR` (cópia no scratchpad, mesmo hash). Qualquer outra edição no corpo da ADR invalida este veredito.

O veredito homologa o **conteúdo** da ADR. Não equivale à aprovação do owner (`Aprovação do owner: pendente`) nem resolve o `Parecer externo: pendente`. Isso continua como está registrado na própria ADR.

## Ambiente e âncoras de instante

O GenDecisions **não tem `.git`**. Âncoras coletadas às 21:19:33:

| Arquivo (GenDecisions) | mtime | bytes | SHA-256 (prefixo) | Mudou desde a R6? |
|---|---|---|---|---|
| `adr/0001-...event-fabric-assincrono.md` | 21:18:08 | 27085 | `a3929b06b06466f4` | sim |
| `adr/0002-...md` (fora do escopo) | 14:46:38 | 6613 | `7b62c2e94b5a1b79` | não |
| `docs/specs/gendecisions.md` | 21:16:37 | 28540 | `61cc220214d5e297` | sim |
| `PRODUCT.md` | 21:17:01 | 10668 | `4547ce3991f66b4f` | sim |
| `docs/architecture.md` | 21:17:43 | 10814 | `ea87856ba2a0ff14` | sim |
| `docs/design.md` | 21:00:38 | 15762 | `8bd2b9efc32974f2` | não (hash igual à R6) |
| `README.md` | 20:25:41 | 2470 | `8ebc0b487a6f45b4` | não |
| `docs/quality.md` | 20:22:23 | 3353 | `caf8a718ce2ee0de` | não |

**GenCore0, conferido diretamente (quarta vez nesta auditoria):**

| Artefato | Estado em 2026-11-26 ~21:22 |
|---|---|
| HEAD | `532eb29a` (20:03:41). `git log 532eb29a..HEAD` vazio: não mudou desde as rodadas 4, 5 e 6. |
| Tags (data do tagger) | `v0.1.0` 09/11 23:31:15; `v0.1.1` 16/11 23:09:58; `v0.2.0` 24/11 20:40:38; `v0.3.0` 26/11 18:32:27. Conferem com `adr/0001:199`. |
| `5c283dbe` | ancestral de `v0.3.0`, não de `v0.2.0`. `v0.3.0..HEAD` não toca `decisao_assinada.py` nem as ADRs 0024/0026/0045. |
| `src/gencore/decisao_assinada.py:38` | `AUDIENCES_DA_DECISAO = frozenset({"gencore1", "genllmgwy"})` |
| `ADR-0045` | `aceito`; D45-2 em `:24`, "Audience fechada". |
| `ADR-0026` §2.11 | `:196-206`: o consumidor "ganha mais um adaptador `PdpPort`, declarado dentro do `PdpEmCamadas` do próprio hospedeiro", só restringe. |
| `ADR-0024` | `aceito`; título "Superfície de integração: só biblioteca"; `:23`. |
| busca `gendecisions` (`*.md`, `*.py`) | 0 arquivos |
| busca `neurosimb\|mce verify\|verify api\|prova simb` | 0 arquivos |

## Verificações mecânicas reproduzidas

```
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_adr.py adr/0001-...event-fabric-assincrono.md   -> OK   exit=0
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_adr.py adr/0002-...md                             -> OK   exit=0
python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_spec.py docs/specs/gendecisions.md               -> OK   exit=0
lint_adr.py --hash adr/0001  -> 72d8eda4649e
lint_adr.py --hash adr/0002  -> ceb0cbbf9096   (igual ao homologado)
grep -rn "<[A-Za-zÀ-ú]" docs/ adr/ PRODUCT.md AGENTS.md README.md --exclude-dir=despachos
  docs/specs/gendecisions.md:116:`<referência real>`" conforme o resultado.     (R3-B06, persistente)
```

### Os três regex, reproduzidos (não aceitei a alegação)

Todos com `adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources`.

**Regex 1, da rodada 4** (classe "nenhum contrato existe"): `adr/0001:84, :172, :196, :244, :247, :262, :271` são narrativa ou o próprio comando; `design.md:58` trata de GenCore1/GenCore2; `gendecisions.md:77` fala do código que ainda não existe. **Classe fechada**, igual à R6.

**Regex 2, o da coordenadora na rodada 5:**

| Linha | Avaliação |
|---|---|
| `adr/0001:84`, `:250`, `:273`, `:303` | narrativa de correção, ou o texto do regex 3 |
| `adr/0001:177` | Consequências: "nem um 'Verify'/'autorização' do GenCore0 sob esse formato". Constatação correta. |
| `gendecisions.md:114` | "nenhum dos dois publicou contrato no formato que o GenDecisions consome". Resíduo informativo aceito desde a R5 (R3-B05); é constatação, não atribuição de quem desbloqueia. |
| `gendecisions.md:183` | §13: apresenta os dois caminhos e o owner duplo. Correto. |
| `PRODUCT.md:99` | "**não** é bloqueio externo no mesmo sentido". Correto. |
| `README.md:39` | "não é certo que os donos do GenCore0 venham a publicar isso". Ressalva correta. |

**Regex 3, o literal sugerido pela rodada 5** (o que a ADR registra em `:303`):

| Linha | Avaliação |
|---|---|
| `adr/0001:296`, `:303` | narrativa desta correção / o próprio comando |
| `README.md:39` | ressalva correta (acima) |
| `PRODUCT.md:99` | negação explícita, correta (acima) |

**`gendecisions.md:164` não aparece mais.** A saída bate com o que a ADR afirma em `:307-308`: "só narrativa desta própria seção e duas negações explícitas".

**Varredura extra, com outro vocabulário** (`bloqueio externo|donos? de outros|externos?|depende(m) (só) do GenCore0|aguard`). Saíram três tipos de linha:
- a nova §11, que é correta;
- `PRODUCT.md:95` e `:108`, que tratam como externos o GenAKLmm e a calibração, o que está correto;
- usos de "parecer externo" e "store externo", que não têm relação com a classe.

Nenhuma linha repete o erro.

## Confirmação achado a achado da rodada 6

Legenda: **CORRIGIDO** · **PARCIAL** · **NÃO TRATADO** (com a indicação de se a ADR alega correção).

| Achado (R6) | Estado | Evidência |
|---|---|---|
| **R5-M01**, item 1: `gendecisions.md` §11 | **CORRIGIDO** | `:162-167`: "Nenhuma outra lane avança enquanto os blocos de pendência não forem resolvidos — e nem todos são externos: o contrato Ask/Record API do GenAKLmm e a calibração dos modelos dependem de donos de outros projetos, mas o caminho de consumo do PDP do GenCore0 (emenda da ADR-0045 dele, ou camada `PdpPort` própria registrada pelo GenDecisions) depende também deste repositório — ver seção 13." Coerente com §13 `:183` (owner duplo), §7 `:126`, `PRODUCT.md:99-105`/`:184-189` e `architecture.md:38`. Li a §11 inteira (`:150-167`): a tabela só traz status de lane e não tem outra frase da classe. Também não há nada equivalente em §12 (`:169-175`). |
| **R5-M01**, item 2: registro na ADR | **CORRIGIDO** | `adr/0001:275-276`: "§7 e **§11** (não §13 [...] era erro de citação desta própria ADR)". `:299-308`: registra o regex literal da R5 e uma saída que reproduzi idêntica. A alegação falsa "todos os pontos citados pela rodada 5", que estava em `:290-292` na R6, foi removida. `:308-309` declara que a correção ainda não tinha passado pela rodada 7. |
| **R5-B01**: `PRODUCT.md` ADR-0026→0024 | **CORRIGIDO** | `PRODUCT.md:100-101`: "(`ADR-0024` dele, \"só biblioteca\")". É consistente com `:188` (`ADR-0024`), `README.md:13`/`:37` e `gendecisions.md:48`. `PRODUCT.md:135` cita `ADR-0026` para "existe como biblioteca Python", e isso está certo, porque a `ADR-0026` é a do `PdpEmCamadas`, não a da superfície. |
| **R5-B02**: "contratos [...] ainda a verificar" | **PARCIAL** (BAIXO) | `PRODUCT.md:144-147` agora separa o GenLLMGwy ("já existe [...] sem confirmação de que cobre a síntese") do GenAKLmm. A palavra "verificar" continua: "ainda a verificar/publicar". Para o GenAKLmm, a verificação já foi feita (spec §13 `:179`, "verificado em 2026-11-26"); o que falta é só publicar. Resíduo de uma palavra, sem efeito sobre a decisão. |
| **R5-B03**: numeração das rodadas | **Tratado por nota** | `adr/0001:288-291` explica que "rodada 2" e "Terceira rodada" se referem ao mesmo `RODADA2.md` e por quê. `:93-94` e `:236` não mudaram. É uma escolha razoável para um achado informativo: não reescreve o histórico e deixa a explicação a quem lê. |
| **R5-B04**: "enquanto" em Casos e desfecho | **NÃO TRATADO** (a ADR não alega correção) | `adr/0001:135-140`, texto idêntico ao da R6. A ADR registra o achado em `:291-292` e não diz que o corrigiu, então não há alegação falsa. A substância está em `:103-110`. Continua informativo. |
| **R3-B06**: placeholder | **NÃO TRATADO** (persistente) | `gendecisions.md:116`. |
| Observação da R6: `architecture.md:38` | **CORRIGIDO** | Agora diz que "cobertura efetiva depende de um dos dois caminhos abertos ser percorrido (GenCore0 emendar a `ADR-0045` [...]; ou GenDecisions registrar camada `PdpPort` própria, `ADR-0026` §2.11) — nenhum dos dois existe nesta data". Bate palavra por palavra com `gendecisions.md:126` e com `adr/0001:103-110`. O resto do `architecture.md` não contradiz: §5 item 1 ("Nunca é PDP") é compatível com a §2.11, que diz expressamente que o consumidor "não ganha um segundo PDP". |

## Achados novos ou remanescentes

### ALTO

Nenhum.

### MÉDIO

Nenhum.

### BAIXO (não bloqueantes)

- **R6-B01, novo, veio desta correção: parágrafo pós-rodada 5 ficou como toco.**
  - `adr/0001:281-282` agora diz só "Correção pós-rodada 5 (...): as duas classes varridas juntas." Na R6, esse trecho (`:286-292`) tinha o regex 2 da coordenadora, a saída dele e a frase "todos os pontos citados pela rodada 5". Foi tudo removido.
  - Remover a alegação falsa era o certo. O efeito colateral é que a evidência da correção pós-rodada 5 sumiu da ADR. Essa evidência continua no `RODADA6.md:78-93`.
  - Também por isso, `:287` ("esta ADR alegava 'todos os pontos... corrigidos'") aponta para um texto que não está mais no arquivo. É a mesma classe do R4-B01.
  - Não afeta substância.
- **R6-B02, registro do pedido, não da ADR.** O pedido desta rodada diz que a ADR registra "a saída de **três** regex: o da rodada 4, o da coordenadora (rodada 5) e o literal". O arquivo registra **dois**: o da rodada 4 em `:262` e o literal da R5 em `:303`. O da coordenadora foi removido (ver R6-B01). A ADR em si não alega três, então isso não afeta o veredito. Registro para a coordenadora não repetir essa descrição em outro lugar.
- **R6-B03, contagem de rodadas desatualizada.**
  - `PRODUCT.md:168-170` diz "5 rodadas de homologação independente ao todo — a 1ª [...] as 4 seguintes com parecer em `docs/despachos/`".
  - Quando o `PRODUCT.md` foi editado (21:17:01), o `RODADA6.md` (21:15) já existia. Eram 6 rodadas e 5 pareceres, e com este parecer passam a 7 e 6.
  - É a mesma classe do R4-B02. A frase "ADR-0001 ainda em correção" também fica desatualizada se este veredito for registrado.
- **R5-B02 residual:** `PRODUCT.md:144`, "ainda a verificar/publicar" (ver tabela).
- **R5-B04 residual:** `adr/0001:135-140`, o "enquanto" (ver tabela).
- **R3-B06 persistente:** placeholder em `gendecisions.md:116`.
- **Redação menor:** `adr/0001:276`, "corrigido abaixo", na verdade aponta para a correção registrada no próprio parágrafo e em `:295`. Não induz a erro.

### Observação fora de achado (mérito, não julgo)

`gendecisions.md:140` (§9) diz que o "GenDecisions não implementa autorização própria". Se o caminho (b) for escolhido, o GenDecisions passa a ter uma camada `PdpPort` própria, que só pode restringir. Isso não é contradição hoje: (b) é um caminho aberto, e a §2.11 do GenCore0 diz que a camada não é um segundo PDP. Mas o texto da §9 precisará ser revisto se (b) for o escolhido. Cabe no gatilho de revisão já nomeado em `adr/0001:107-110`.

## Leitura de ponta a ponta da ADR-0001 (`:1-313`)

Li como quem não acompanhou as rodadas.

- **Substância: coerente, sem contradição interna.**
  - Contexto (`:21-43`) leva à Decisão 1-4 (`:45-68`). Depois vêm o adendo do owner (`:70-81`), a correção de 24/11 (`:83-91`) e a correção de 26/11 com o gatilho vigente (`:93-110`).
  - Na sequência: Casos e desfecho (`:112-140`), Alternativas (`:142-162`), Consequências (`:164-185`) e Fontes (`:187-200`).
  - Em todos esses trechos, o estado do GenCore0 é descrito da mesma forma: biblioteca, `PdpEmCamadas` público, `DecisaoAssinadaDoPdp` com audience fechada e dois caminhos abertos.
  - Status e pendências também são coerentes: `Proposta`, owner pendente, parecer externo pendente, e a nota de versão (`:9-11`) separa o adendo da aprovação dos itens 1-4.
- **Legibilidade: aceitável, com custo conhecido.**
  - Cerca de 30% do arquivo (`:218-313`) é histórico de homologação, e o adendo ainda chega ao leitor em três camadas.
  - Quem chega sem histórico consegue achar o estado vigente: está em `:103-110` (dois caminhos e gatilho) e em `:135-140`.
  - O R6-B01 (toco em `:281-282`) é o único ponto em que a narrativa da homologação fica truncada para esse leitor.
  - A sugestão da R6 continua valendo e não bloqueia: uma síntese de 3-4 linhas do estado vigente do adendo, logo depois da Decisão.

## Alerta de rodadas (`homologacao-limite-de-rodadas.md`)

A 7ª rodada fecha com HOMOLOGAR. Classificação dos achados restantes pela regra 2:
- R6-B01 e R6-B03 vieram da correção desta rodada, ou ficaram para trás nela. Os dois são de registro e contagem.
- Os demais já existiam.
- Nenhum é de substância.

O invariante de processo sugerido na R6 foi seguido: rodar literalmente o comando do parecer anterior e conferir cada linha citada. Isso explica por que a correção desta vez fechou o ponto real.

## Limites deste parecer

- **Mérito:** não avalio (a) × (b), embarcar a biblioteca × serviço HTTP, nem se uma camada §2.11 cobriria o Verify da V4.
- **Testemunhos não reconferidos:** a decisão do owner de 24/11 e o teor das mensagens do Revisor (`c2bc99f4`/`2e527dea`). A existência delas foi confirmada na rodada 3.
- **GenAKLmm:** não reconferido. Nenhuma afirmação sobre ele mudou desde a R5 (HEAD `2e02ee7` naquela rodada).
- **Busca textual:** três regex, uma varredura extra com outro vocabulário e a leitura integral de `adr/0001`, `gendecisions.md`, `PRODUCT.md`, `architecture.md` e `README.md`. `design.md` e `quality.md` foram conferidos só por hash (iguais aos da R6, onde foram lidos).
- **Sem `.git` no GenDecisions:** mtimes e hashes acima são a única âncora. Não tenho diff byte a byte contra a versão da R6. As remoções em `adr/0001` foram inferidas cruzando as linhas citadas no `RODADA6.md` com o arquivo atual.
- **Lint:** passou nas três execuções e, como ele mesmo declara, não atesta semântica.
