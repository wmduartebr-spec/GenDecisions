# Veredito de homologação independente, rodada 10: ADR-0001 do GenDecisions

- **Data/hora da investigação:** relógio do sistema em 2026-11-27, ~01:46 às 02:00 (-03). O nome do arquivo segue o path pedido pela coordenadora (`2026-11-28`); o relógio marca 27/11.
- **Homologador:** subagente Claude (Opus 5.5), invocado pela sessão coordenadora. Não escrevi a ADR-0001, as correções nem os derivados.
- **Objeto:** `adr/0001-...event-fabric-assincrono.md` inteiro, com foco na síntese "Estado vigente" (`:70-79`), no adendo (`:81-195`) e na Homologação rasa (`:275-431`). Derivados tocados: `docs/design.md` (campo 11 e Passo 9), `PRODUCT.md` (Out of scope, Constraints e Next delivery) e `docs/specs/gendecisions.md` §7, §11 e §13. `docs/architecture.md`, `README.md` e `AGENTS.md` foram conferidos por grep.
- **Fora do escopo:** ADR-0002. `lint_adr.py --hash` = `ceb0cbbf9096`, igual ao homologado. O mtime, 26/11 14:46:38, não mudou.

## Veredito

| ADR | Veredito | Hash de conteúdo (`lint_adr.py --hash`, rodado por mim) |
|---|---|---|
| **ADR-0001** | **HOMOLOGAR** | `4a247f4ce038` (bate com o registrado em `:427`) |

Os três MÉDIO da rodada 9 estão corrigidos. Fiz a enumeração exaustiva das linhas com `ADR-0045` ou `PdpPort` e uma busca pela união de todos os regex de classe das rodadas 4 a 9. Nenhuma linha vigente repete a classe de erro das rodadas 8 e 9. A síntese "Estado vigente" é precisa e não contradiz nenhum parágrafo datado.

Restam só achados BAIXO, que não bloqueiam. Um deles é a terceira reintrodução de data futura (`2026-11-28`).

Este veredito cobre só o conteúdo técnico. Não substitui a aprovação do owner, que continua `pendente`, nem o Parecer externo, que também continua `pendente`.

## Âncoras de instante

Sem `.git` no GenDecisions. As âncoras foram coletadas às 01:46 de 27/11.

| Arquivo | mtime | bytes | SHA-256 (prefixo) | Mudou desde a R9? |
|---|---|---|---|---|
| `adr/0001-...md` | 27/11 01:45:43 | 38453 | `588d0d3758e516d1` | sim (R9: 35893, `c654c2d3…`) |
| `adr/0002-...md` | 26/11 14:46:38 | 6613 | `7b62c2e94b5a1b79` | não |
| `docs/specs/gendecisions.md` | 27/11 01:44:31 | 31171 | `05c6815b1db56f6f` | sim |
| `docs/design.md` | 27/11 01:43:33 | 16067 | `14c8b29b7a63685d` | sim |
| `PRODUCT.md` | 27/11 01:43:22 | 10951 | `a6c805904c5f05f8` | sim |
| `docs/architecture.md` | 27/11 01:29:14 | 11041 | `47e72b6dfe3ec88c` | não |
| `README.md` | 26/11 20:25:41 | 2470 | `8ebc0b487a6f45b4` | não |
| `docs/quality.md` | 26/11 20:22:23 | 3353 | `caf8a718ce2ee0de` | não |

O mtime da ADR é o mais recente. Isso é consistente com a Homologação rasa ter sido escrita por último.

## GenCore0, conferido diretamente (27/11 ~01:50)

| Artefato | Estado |
|---|---|
| HEAD | `58fdf617` (27/11 00:58:44). **Sem mudança desde a R9**: `git log 58fdf617..HEAD` vem vazio. |
| Tags | `git tag --contains d79bb561` vem vazio. "Ainda sem tag" confere. |
| `decisao_assinada.py:38` | `AUDIENCES_DA_DECISAO = frozenset({"gencore1", "genllmgwy", "genworkflow", "gendecisions"})`. Confere. |
| `decisao_assinada.py:224/:327` | `AssinadorDeDecisao` e `VerificadorDeDecisao`. A ADR (`:154-155`) agora diz `AssinadorDeDecisao` para compor e assinar. Correto. |
| `ADR-0045` | `D45-2-bis` em `:30`. Em `:32` está a origem, que cita "MCE Verify"/Motor Neurosimbólico como pedido do GenDecisions. Em `:34` está "mudança aditiva". Em `:36` está "quem compõe [...] é o PRÓPRIO consumidor (GenDecisions para `gendecisions`)". Em `:72` estão as "lacunas abertas" do Princípio 2. As citações da ADR e da spec conferem. |
| `ADR-0026` §2.11 | `:196-208`: generalização para "qualquer consumidor", originada do `O6-D4` do GenCore2/GenCore1. "Isto fecha `O6-D4`" está em `:208`. Isso sustenta o "precedente real noutro consumidor (GenCore1, via `O-31`/`O6-D4`)" da spec `:185` e da síntese `:75` como **precedente de decisão**. Não reconferi se o GenCore1 tem uma camada `PdpPort` própria implementada (ver Limites). |

## Verificações mecânicas reproduzidas

```
lint_adr.py adr/0001-...md              -> OK  exit=0
lint_adr.py adr/0002-...md              -> OK  exit=0
lint_spec.py docs/specs/gendecisions.md -> OK  exit=0
lint_adr.py --hash adr/0001             -> 4a247f4ce038   (= registrado em :427)
lint_adr.py --hash adr/0002             -> ceb0cbbf9096   (= homologado)
grep -rn "<[A-Za-zÀ-ú]" docs/ adr/ PRODUCT.md AGENTS.md README.md --exclude-dir=despachos
  docs/specs/gendecisions.md:116  `<referência real>`   (R3-B06, residual aceito; único)
grep -rn "2026-11-28" adr docs PRODUCT.md README.md --exclude-dir=despachos
  adr/0001:70   "síntese, atualizada em 2026-11-28"       -> ver R9-B01
  adr/0001:391  só no nome do arquivo RODADA8 (a data do texto agora é 27/11, R8-B02 fechado)
  adr/0001:412  "Nona rodada, 2026-11-28"                 -> ver R9-B01
```

## Enumeração `ADR-0045|PdpPort` (passo 3)

Rodei `grep -rn -E "ADR-0045|PdpPort" adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources` e ele devolve **25 linhas**, e não 23 (ver R9-B02). Li cada uma:

| Linha | Classificação |
|---|---|
| `adr/0001:74-75` | Síntese. (a) aberta desde 27/11, necessária e não suficiente; (b) não implementada. **Correta.** |
| `adr/0001:111, :113, :115, :120, :121` | Parágrafo "Correção de 2026-11-26" e gatilho original. Histórico datado: o cabeçalho tem data, o gatilho está marcado como "já disparado em 2026-11-27" (`:119`) e a síntese declara o resto como histórico. **Aceitável como histórico.** |
| `adr/0001:133, :136` | Reconciliação 27/11 ("A+B"). **Correta.** |
| `adr/0001:150, :154, :155` | Atualização 27/11, (a) implementado, `AssinadorDeDecisao`. **Correta.** |
| `adr/0001:191, :194` | Casos e desfecho. (a) foi implementado e (b) não; "ver Reconciliação acima". **Correta.** |
| `adr/0001:254` | Fontes. **Correta.** |
| `adr/0001:400, :423` | Narrativa da Homologação rasa. **Aceitável.** |
| `gendecisions.md:126` (§7) | (a) foi implementado, necessário e não suficiente; (b) não foi implementado. **Correta.** |
| `gendecisions.md:165` (§11) | "a emenda da `ADR-0045` do GenCore0 já foi feita, mas a matriz [...] e o código real [...] dependem também deste repositório — ver seção 13 para o critério de fechamento completo". **Correta. R8-M03 fechado.** |
| `gendecisions.md:185` (§13) | Estado 27/11, `neurosimbólico` qualificado como citação textual em `ADR-0045:32`. **Correta. R8-B04 fechado.** |
| `design.md:37` | Campo 11. **Correta.** |
| `design.md:129` | Passo 9: "A `ADR-0045` já foi emendada (2026-11-27 [...]) — condição necessária, não suficiente: falta a matriz [...] e código real [...] — ver [...] §13 [...] verificado em 2026-11-27". Sem "até [...] ser percorrido", sem "ou" e com a data atual. **Correta. R8-M01 fechado.** |
| `PRODUCT.md:136` | Constraints: "a emenda da `ADR-0045` [...] já foi feita em 2026-11-27 — falta ainda a matriz [...] e o código real". **Correta. R8-M02 fechado.** |
| `PRODUCT.md:187, :190` | Next delivery. "(ou, como alternativa/complemento, uma camada `PdpPort`)" é linguagem já aceita na R9. O "complemento" cobre o A+B, e a alternativa é ao código de integração, não ao caminho (a). **Aceitável.** |

### Varredura complementar, pela união dos regex das rodadas 4 a 9

Usei a união de `ser percorrido|for percorrido|um dos dois caminhos|ainda não foi escolhido|ainda não foi decidido|ADR-0045( dele)?,? ou|emenda (de|da) .ADR-0045. ou|nenhum dos dois|um ou outro|já pode,? tecnicamente|alternativ|VerificadorDeDecisao`, mais `DecisaoAssinada|audience|MCE Verify|neurosimb|d79bb561|gatilho`, filtrando o que já estava na enumeração.

Nenhuma ocorrência vigente repete a classe:

- **`nenhum dos dois`:** `design.md:41`, `architecture.md:38` e `adr/0001:195` falam de matriz e código, ou de integração, e são corretos. `README.md:14` e `gendecisions.md:114` falam de GenCore0/GenAKLmm sem contrato HTTP Ask/Record, outra classe e verdadeira. `architecture.md:138` é sobre GenCore1/2 e não tem relação.
- **`alternativ`:** só o domínio (alternativas de decisão), os títulos de seção e a narrativa histórica.
- **`VerificadorDeDecisao`:** só a narrativa de `:418`.

## Conferência dos achados da rodada 9

| Achado R9 | Estado | Evidência (linha atual) |
|---|---|---|
| **R8-M01**, `design.md:128-132` | **Corrigido** | `design.md:128-132`. Ver a tabela acima. |
| **R8-M02**, `PRODUCT.md:134-137` | **Corrigido** | `PRODUCT.md:133-138`. O `PRODUCT.md` deixou de ser internamente contraditório: `:101-105`, `:134-138` e `:185-191` dizem a mesma coisa. Fica o detalhe "biblioteca Python (`ADR-0026`)" em `:135`, que a R9 já tinha considerado defensável. |
| **R8-M03**, registro e §11 | **Corrigido** | A §11 está corrigida em `gendecisions.md:163-167`. O registro em `:412-427` agora descreve a varredura por enumeração, que reproduzi. Ressalva numérica em R9-B02. |
| R8-B01, `PRODUCT.md:166-173` "7 rodadas [...] homologadas no conteúdo" | **NÃO corrigido** | O texto não mudou e não consta da lista de BAIXO que a Homologação rasa dá como corrigidos (`:418-421`), então o registro não alega a correção. Continua BAIXO: ver R9-B03. |
| R8-B02, "Oitava rodada, 2026-11-28" | **Corrigido** | `:391` diz "Oitava rodada, 2026-11-27". A mesma classe reaparece em `:70` e `:412` (R9-B01). |
| R8-B03, `VerificadorDeDecisao` | **Corrigido** | `:154-155`: `AssinadorDeDecisao` "para compor e assinar". Confere com `decisao_assinada.py:224` e com `ADR-0045:36`. |
| R8-B04, "nenhuma ocorrência" de neurosimbólico | **Corrigido** | `gendecisions.md:185`: "nenhuma implementação [...] a `D45-2-bis` cita [...] só como justificativa textual da emenda (`ADR-0045:32`)". Confere. |
| R8-B05, "abaixo"→"acima" | **Corrigido** | `:194` diz "(ver Reconciliação acima)". Também conferi `:119` ("ver 'Atualização' abaixo"): a Atualização está em `:146`, abaixo. Correto. |
| R8-B06, legibilidade | **Corrigido** | Síntese em `:70-79`. Ver passo 4. |

## Passo 4: a síntese "Estado vigente" (`:70-79`)

Conferi cada afirmação da síntese contra o corpo:

- **"coberto pelo GenCore0, por decisão do owner, contra a recomendação do Arquiteto Revisor"** corresponde a `:89-92`. Confere.
- **"(a) [...] audience já aberta [...] desde 2026-11-27 (`ADR-0045` D45-2-bis) — condição necessária, não suficiente"** corresponde a `:146-152`. Confere, e confere também com o GenCore0.
- **"(b) camada `PdpPort` própria (`ADR-0026` §2.11) — não implementada, com precedente real noutro consumidor"** corresponde a `:194-195` e à spec `:185`. Confere. "Precedente" é de decisão (`ADR-0026:196-208`).
- **"Falta [...] matriz V4→contrato→evidência, e código de integração no GenDecisions (nenhum existe)"** é o mesmo critério único da spec `:189`. Não reintroduz "ou".
- **"Dissenso técnico do Revisor permanece"** corresponde a `:141-144` e `:157-160`. Confere.

Não há contradição com os parágrafos datados. Os dois que estão no presente com fatos superados (`:109-118`, "não pode usá-la", "nenhum dos dois [...] decidido nem implementado nesta data") estão explicitamente cobertos pela frase "o resto do adendo é histórico datado".

A síntese omite o "Novo gatilho de revisão" (`:162-163`). Isso não é defeito, porque a síntese é de estado e não de procedimento.

O único problema da síntese é a data do cabeçalho (R9-B01).

## Achados

### ALTO

Nenhum.

### MÉDIO

Nenhum.

### BAIXO (não bloqueiam)

**R9-B01: data futura reintroduzida pela terceira vez (classe R7-B04/R8-B02).**

- `adr/0001:70` diz "síntese, atualizada em 2026-11-28".
- `adr/0001:412` diz "Nona rodada, 2026-11-28".
- O relógio do sistema marca 27/11 neste instante (01:46). A R9 registra no próprio parecer (`:3`) que rodou em 27/11.
- A correção do R8-B02 consertou `:391` e, no mesmo passe, escreveu a data errada em duas linhas novas.
- Sugestão: usar a data do relógio e, se for o caso, "(arquivo nomeado `-28`)", como já foi feito em `:391`.

**R9-B02: os números da varredura registrada não se reproduzem e são ambíguos (`adr/0001:422-424`).**

- O registro diz "todas as 23 linhas [...] foram lidas [...]; 17 seguem mencionando o tema de forma factualmente correta, nenhuma repete a classe".
- O comando, reproduzido agora, devolve 25 linhas (17 em `adr/0001`, 3 na spec, 2 em `design.md` e 3 em `PRODUCT.md`).
- "17 de 23 corretas" deixa 6 sem classificação, e um leitor pode entender que estão incorretas. Pela minha leitura, as 6 provavelmente são os parágrafos históricos datados (`:111-121`) mais a narrativa.
- A alegação substantiva, "nenhuma repete a classe", é **verdadeira**: verifiquei linha a linha. Só o registro numérico é impreciso.
- Sugestão: registrar o comando exato e a contagem por categoria (corretas / histórico datado / narrativa).

**R9-B03: R8-B01 permanece (`PRODUCT.md:166-173`).**

- O texto continua dizendo "7 rodadas [...] ambas as ADRs **homologadas no conteúdo** nesta data".
- Hoje são 10 rodadas para a ADR-0001, e o conteúdo atual só passa a estar homologado se este parecer for aceito.
- A coordenadora não alegou ter corrigido. É a mesma classe de R3-B03 e R6-B03.

**R9-B04: preexistente e fora da classe (`README.md:29`).**

- O texto diz que a Parte H da V4 "ainda não [foi] incorporada às specs abaixo".
- A spec e o design já incorporam a V4: campo 11, Anti-padrões 11 e 12, e os cenários C12/C13 citando "V4 §33.3".
- O mtime do `README.md` é de 26/11 20:25, então isto não foi introduzido por esta correção.

**Residuais aceitos, sem mudança:** R3-B06 (`gendecisions.md:116`), R5-B02 e a referência "biblioteca Python (`ADR-0026`)" em `PRODUCT.md:135`, que a R9 já considerou defensável.

## Passo 8: achado novo introduzido por esta correção?

Só R9-B01, a data futura na síntese e em `:412`, e R9-B02, a contagem do registro. Os dois são BAIXO.

Nenhuma das três reescritas (`design.md` Passo 9, `PRODUCT.md` Constraints, spec §11) introduziu "ou" entre (a) e (b), condicional já cumprido ou contradição com o critério único da §13.

## Passo 9: um leitor sem histórico entende o estado atual?

**Sim.** A síntese de `:70-79` sozinha responde às cinco perguntas que a R9 pediu:

- o que está feito: (a);
- o que não está feito: (b);
- se o Verify está provado: não;
- o que fecha a pendência: a matriz **e** o código;
- se o dissenso se mantém: sim.

Ela avisa explicitamente que o resto é histórico. O bullet final de Casos e desfecho (`:188-195`) e a §13 da spec dizem a mesma coisa com as mesmas palavras. Um leitor que pare na síntese não sai com nenhuma informação errada.

## Alerta de rodadas (`homologacao-limite-de-rodadas.md`)

Esta é a 10ª rodada e a 3ª desde a reabertura. A mudança de método da coordenadora resolveu a causa raiz que as rodadas 5, 8 e 9 apontaram: trocou o regex por enumeração exaustiva por âncora (`ADR-0045|PdpPort`), com leitura de cada linha.

Reproduzi a enumeração e a complementei com a união de todos os regex anteriores. A classe está fechada por enumeração, não por amostra.

A data futura (R9-B01) é a única classe que reincide, pela terceira vez. Ela continua não-substantiva, mas mostra que datas escritas à mão em texto novo devem ser conferidas contra o relógio, e não copiadas do nome dos arquivos de parecer.

## Limites deste parecer

- **Mérito:** não avalio se o PDP do GenCore0 cobre o Verify da V4, nem se A+B é necessário.
- **Testemunhos não reconferidos:**
  - o teor das consultas de 27/11 ao Revisor e às sessões GenCore0, GenCore1 e GenCore2 (`adr/0001:256`);
  - a existência de uma camada `PdpPort` implementada no GenCore1. O "precedente real" foi conferido só como precedente de decisão (`ADR-0026` §2.11, que fecha `O6-D4`).
- **GenAKLmm, GenLLMGwy e GenCore2:** não reconferidos. Os itens da §13 sobre eles estão fora do mandato.
- **Sem `.git` no GenDecisions:** não há diff byte a byte contra a versão da R9. As mudanças foram identificadas por mtime, hash e leitura.
- **Lint:** passa e não atesta semântica.
