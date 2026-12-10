# Veredito de homologação independente, rodada 8: ADR-0001 do GenDecisions

- **Data/hora da investigação:** relógio do sistema em 2026-11-27, ~01:05 às 01:25 (-03). O nome deste arquivo segue o path pedido pela coordenadora (`2026-11-28`). O relógio mostra 27/11, e essa diferença importa para o achado R7-B04.
- **Homologador:** subagente Claude (Opus 5.5), invocado pela sessão coordenadora. Não escrevi a ADR-0001, as correções nem os derivados.
- **Objeto:** o adendo de `adr/0001-...event-fabric-assincrono.md`, do "Adendo de 2026-11-24" (`:70`) até o fim de "Casos e desfecho" (`:176`), mais a seção de Homologação e as Fontes. Também `docs/specs/gendecisions.md` §13, item GenCore0/Verify (`:183-189`). Os derivados foram conferidos por grep de classe.
- **Mandato:** auditar se o texto registra com precisão as duas mudanças posteriores à rodada 7, a reconciliação do Revisor e o caminho (a) implementado, sem overclaiming. Não julgo se a cobertura do Verify está resolvida tecnicamente.
- **Fora do escopo:** ADR-0002. `lint_adr.py --hash` = `ceb0cbbf9096`, igual ao homologado, e o mtime 14:46:38 de 26/11 não mudou.

## Veredito

| ADR | Veredito | Hash de conteúdo (`lint_adr.py --hash`) |
|---|---|---|
| **ADR-0001** | **RETER** | `f9ed5130754c` (não é o `72d8eda4649e` homologado na R7, nem o `a983670d4043` que a própria ADR cita como "atual" em `:369-370`) |

**O núcleo do adendo está correto.** Os fatos sobre o GenCore0 conferem: o commit, a audience, a `D45-2-bis` e a linha `:225`. A Reconciliação e a Atualização separam com clareza "audience aberta" de "Verify coberto" (`:129-131`, `:140-144`), e nenhuma frase do adendo confunde as duas coisas.

**O problema é a propagação.** A atualização mudou um fato, o caminho (a), que antes "não existe", agora existe. Esse fato foi atualizado nos parágrafos novos, mas não nos outros lugares que o afirmam. É a mesma classe das rodadas 2→5: corrigir a ocorrência, não a classe. Nesses lugares o texto ficou falso ou contraditório:

- "Casos e desfecho", na própria ADR;
- Fontes, na própria ADR;
- a primeira metade do mesmo item da spec §13, a spec §7, `architecture.md`, `design.md` e `PRODUCT.md`.

Há quatro achados MÉDIO e nenhum ALTO.

## Ambiente e âncoras de instante

O GenDecisions **não tem `.git`**. As âncoras abaixo foram coletadas às 01:12:38 de 27/11.

| Arquivo (GenDecisions) | mtime | bytes | SHA-256 (prefixo) | Mudou desde a R7? |
|---|---|---|---|---|
| `adr/0001-...event-fabric-assincrono.md` | 27/11 00:43:53 | 32755 | `97573c822bc2f43f` | sim (R7: 27085 bytes, `a3929b06…`) |
| `adr/0002-...md` (fora do escopo) | 26/11 14:46:38 | 6613 | `7b62c2e94b5a1b79` | não |
| `docs/specs/gendecisions.md` | 27/11 00:58:09 | 32138 | `59740ce3c4b55ffc` | sim |
| `PRODUCT.md` | 26/11 21:27:01 | 10695 | `790afb63afa25c2c` | sim, depois da R7 (21:27), antes das mudanças de 27/11 |
| `docs/architecture.md` | 26/11 21:17:43 | 10814 | `ea87856ba2a0ff14` | não (hash igual ao da R7) |
| `docs/design.md` | 26/11 21:00:38 | 15762 | `8bd2b9efc32974f2` | não |
| `README.md` | 26/11 20:25:41 | 2470 | `8ebc0b487a6f45b4` | não |
| `docs/quality.md` | 26/11 20:22:23 | 3353 | `caf8a718ce2ee0de` | não |

Os derivados `architecture.md`, `design.md` e `PRODUCT.md` **não foram tocados** depois do commit `d79bb561` (27/11 00:42:52). Por isso continuam afirmando que o caminho (a) não existe.

### GenCore0, conferido diretamente

| Artefato | Estado em 27/11 ~01:13 |
|---|---|
| HEAD | **mudou**: `58fdf617` (27/11 00:58:44). `532eb29a..HEAD` tem 3 commits: `d79bb561` (00:42:52), `97d12c42` (00:57:31, docs de conformidade) e `58fdf617` (00:58:44, inventário). `d79bb561..HEAD` só toca `docs/CONFORMIDADE.md`, `docs/INVENTARIO-DESENVOLVIMENTO.md` e `docs/conformidade.json`, nada de `decisao_assinada.py` nem das ADRs. |
| `d79bb561` | Existe: `d79bb5612f86a41dbc4efa54194d561617fd9cce`, "feat(decisao-assinada): abre audience para genworkflow e gendecisions". Toca 4 arquivos: `CHANGELOG.md` (`[Unreleased]`), `ADR-0045`, `decisao_assinada.py` e o teste. **Confere com a ADR.** |
| Tags | `v0.1.0`, `v0.1.1`, `v0.2.0` e `v0.3.0`. `git tag --contains d79bb561` não devolve nada. **"Ainda sem tag" confere.** |
| `src/gencore/decisao_assinada.py:38` | `AUDIENCES_DA_DECISAO = frozenset({"gencore1", "genllmgwy", "genworkflow", "gendecisions"})`. **Confere**, inclusive o número da linha. |
| `ADR-0045` | Status `aceito`. `D45-2` está em `:24` e `D45-2-bis` em `:30`. Ela diz "Mudança aditiva [...] mesmo schema, mesma assinatura, mesma autoridade de chave (`FinalidadeDaChave.DECISAO`)". **Confere** com `adr/0001:137-138`. |
| `decisao_assinada.py:225` | É a docstring de `AssinadorDeDecisao`: "Embrulha e assina um veredito do PDP JÁ TOMADO (`Literal[True] \| Estado`) — nunca decide, nunca importa `pdp_camadas`". A linha é a mesma em `532eb29a` e em HEAD. **A substância confere.** A citação entre aspas não é literal (ver R7-B01). Reforço: `:5` diz "**Não decide nada.** `PdpEmCamadas.decidir` continua sendo o único veredito". |
| Precedente `O-68` (spec §13) | `docs/DECISOES.md:108` confere: decisão do owner de 24/11, camada `PdpPort` só restringe, "Fecha `O6-D4`". |

A `D45-2-bis` corrobora por escrito a leitura da Reconciliação. Ela diz que `DecisaoAssinadaDoPdp` serve para "prova entre processos, não o de `ADR-0026` §2.11 (camada de restrição local [...] que não serve pra prova portátil)". Isso torna verificável, no repositório, o testemunho "o GenCore0 confirmou" (`adr/0001:113`, `:117`).

## Verificações mecânicas reproduzidas

```
lint_adr.py adr/0001-...md      -> OK  exit=0
lint_adr.py adr/0002-...md      -> OK  exit=0
lint_spec.py docs/specs/gendecisions.md -> OK  exit=0
lint_adr.py --hash adr/0001     -> f9ed5130754c
lint_adr.py --hash adr/0002     -> ceb0cbbf9096   (igual ao homologado)
grep -rn "<[A-Za-zÀ-ú]" docs/ adr/ PRODUCT.md AGENTS.md README.md --exclude-dir=despachos
  docs/specs/gendecisions.md:116:`<referência real>`"     (R3-B06, persistente; único)
grep -rn -i "vier primeiro" .  -> 0 ocorrências fora de despachos (o texto antigo saiu do corpo)
```

### Regex de classe das rodadas 4/5/6 (reproduzidos)

Todos foram rodados com `adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources`.

- **Regex 1, da R4** ("nenhum contrato existe"): `adr/0001:84, :208, :232, :280, :283, :298, :307`. São narrativa de correção, a Fonte com "HTTP/OpenAPI" qualificado ou o próprio comando. Também aparecem `design.md:58` (GenCore1/2) e `gendecisions.md:77` (código inexistente). **Classe fechada.** A atualização não a reintroduziu.
- **Regex 2, da coordenadora** (R6 `:81`): `adr/0001:84, :213, :286, :309, :343`, `gendecisions.md:114, :183`, `PRODUCT.md:99` e `README.md:39`. São as mesmas linhas aceitas na R7 (números deslocados). **Nenhuma atribuição nova aos "donos externos".**
- **Regex 3, literal da R5:** `adr/0001:336, :343`, `README.md:39` e `PRODUCT.md:99`. São narrativa ou negação explícita. **Classe fechada.**

Conclusão: a classe antiga (inexistência de contrato e atribuição indevida ao GenCore0) não voltou. **A classe nova é outra:** um fato que deixou de ser verdade e continua afirmado. Ela é varrida em R7-M03.

## Achados

### ALTO

Nenhum.

### MÉDIO

**R7-M01: "Casos e desfecho" ficou contraditório com a Reconciliação e com a Atualização.**

- `adr/0001:171-176` diz: "não há chamada separada a um 'Verify' distinto **enquanto nenhum dos dois caminhos abertos (a: GenCore0 emendar a `ADR-0045` [...]; b: [...]) for percorrido**".
- Hoje o (a) **foi percorrido** (`:133-139`). Lida ao pé da letra, a condição do "enquanto" acabou. O texto passa a sugerir que agora haveria chamada a um Verify distinto, o oposto do que o adendo quer dizer.
- A frase também mantém o enquadramento "qualquer um dos dois caminhos, sozinho, muda o estado". É exatamente o que a Reconciliação (`:114-124`) declara impreciso.
- É a seção normativa que o leitor sem histórico consulta, e o R5-B04, informativo desde a R6, virou contradição concreta.
- `docs/design.md:128-131` tem a mesma estrutura: "até um dos dois caminhos abertos ser percorrido".

**R7-M02: as Fontes não registram a fonte dos fatos novos e continuam afirmando o estado antigo.**

- `adr/0001:235` ainda diz que o GenCore0 foi "verificado em 2026-11-24 e novamente em 2026-11-26 (HEAD `532eb29a`)", com "`ADR-0045-...md` (D45-2, audience fechada)" e "`decisao_assinada.py` (`DecisaoAssinadaDoPdp`, audience `{gencore1, genllmgwy}`)".
- Faltam a verificação de 27/11, o commit `d79bb561` e a `D45-2-bis`, que sustentam `:133-139`.
- `adr/0001:236` limita a consulta ao Revisor a "entre 2026-11-22 e 2026-11-24". A Reconciliação (`:112-113`) cita uma nova consulta, de 27/11, que não aparece em Fontes.
- É a mesma seção e a mesma classe do R3-A01 da R4: Fontes atrás do corpo. Aqui as datas ainda tornam o texto historicamente verdadeiro, por isso fica em MÉDIO, não ALTO. Mesmo assim, a seção não ampara o fato principal da atualização.

**R7-M03: os derivados ainda afirmam que o caminho (a) não existe ou tratam (a) e (b) como "um ou outro".**

Grep de classe, com `gencore1, ?genllmgwy|não está nela|nenhum dos dois (existe|está)|for percorrido|ser percorrido`, mais leitura das linhas:

| Local | Texto atual | Problema |
|---|---|---|
| `gendecisions.md:126` (§7) | "cobertura efetiva ainda depende de um dos dois caminhos abertos [...] — nenhum dos dois existe nesta data" | É falso desde `d79bb561` e usa o enquadramento "um dos dois". |
| `gendecisions.md:183` (§13, primeira metade do item) | "a audience é fechada em `{gencore1, genllmgwy}` [...] o GenDecisions não está nela"; "a escolha entre os dois caminhos não está feita"; **"Evidência necessária: ADR-0045 emendada incluindo `gendecisions` na audience, OU uma camada `PdpPort`"** | O critério de evidência, lido literalmente, **já está satisfeito pelo (a) sozinho**. Isso contradiz as linhas `:186-189` do mesmo item ("Falta a matriz [...] antes de considerar R02/R04 cobertos"). O item tem dois critérios de fechamento incompatíveis. O trecho "Estado verificado em 2026-11-26" é datado, e isso o salva; o critério de "Evidência necessária" não é datado. |
| `architecture.md:38` | "nenhum dos dois existe nesta data" | Falso, e o arquivo não foi tocado depois de `d79bb561`. |
| `design.md:36-39` | "a audience dela é fechada em `{gencore1, genllmgwy}` [...] — o GenDecisions não está nela" | Falso hoje e sem data. |
| `design.md:217` | "nenhum dos dois caminhos abertos [...] foi percorrido" | Falso hoje. |
| `PRODUCT.md:136-137`, `:185-188` | "ainda não foi escolhido"; "decidir entre emendar a `ADR-0045` [...] ou [...]" | A emenda foi feita, e o "entre... ou" contradiz a Reconciliação. |

As duas metades do item §13 (`:183` e `:184-189`) foram escritas no mesmo arquivo, mas não reconciliadas. A metade nova está precisa. A antiga continua com um critério de saída que fecha cedo demais.

**R7-M04: "já pode, tecnicamente, obter uma `DecisaoAssinadaDoPdp` do GenCore0" diz mais do que a fonte que cita.**

- `adr/0001:139-140` apresenta a emenda como se o GenCore0 passasse a fornecer a decisão assinada ao GenDecisions.
- A própria `D45-2-bis` (`ADR-0045:36`) diz: "Quem compõe a decisão assinada para cada novo consumidor é o PRÓPRIO consumidor (GenCore1 para `genworkflow`, **GenDecisions para `gendecisions`**) — `AssinadorDeDecisao` é usado por quem possui a ação, não por um compositor central".
- A `ADR-0045:72` mantém como "pré-condições de código" lacunas do lado de quem consome: frescor, replay, revogação, rotação e recibo de consumo.
- A spec §13 (`:183`) mantém em aberto se o GenDecisions embarca a biblioteca `gencore` ou um serviço HTTP.

A abertura da audience é condição necessária, não "já pode obter". O texto omite que, pela fonte citada, quem compõe e assina é o próprio GenDecisions. Isso muda a leitura de quem tem trabalho a fazer. Não confunde audience com Verify, mas exagera a prontidão do (a).

### BAIXO

- **R7-B01: citação não literal entre aspas.** `adr/0001:119` e `gendecisions.md:183` citam `decisao_assinada.py:225` como "o assinador embrulha um veredito **já tomado**, nunca decide". O texto real é "Embrulha e assina um veredito do PDP JÁ TOMADO (`Literal[True] | Estado`) — nunca decide, nunca importa `pdp_camadas`". A substância e o número de linha conferem, e o sujeito "o assinador" é fiel, porque é a docstring de `AssinadorDeDecisao`. Mesmo assim, aspas sugerem citação literal, e a rodada 1 já apontou essa classe ("citação não literal").
- **R7-B02: a nota "Reabertura" ficou para trás.** `adr/0001:366-367` cita "o gatilho 'o que vier primeiro'", texto que não existe mais no arquivo (mesma classe do R4-B01 e do R6-B01). Em `:369-370`, "hash atual `a983670d4043`" já não é o atual (`f9ed5130754c`). A nota fala só da Reconciliação e não registra a segunda mudança, o caminho (a) implementado.
- **R7-B03: redação.** Em `adr/0001:117-118`, falta um "que" em "o GenCore0 confirmou isso é o mecanismo certo". O testemunho em si agora está corroborado pela `D45-2-bis` (ver acima).
- **R7-B04: data futura na spec.** `gendecisions.md:182` (item GenCore1/GenCore2, fora do núcleo desta rodada) tem uma "**Atualização de 2026-11-28**". O relógio do sistema marca 27/11 01:12, o mtime da spec é 27/11 00:58 e o commit citado do GenCore2 (`cd70800`) é de 27/11 00:51:14. Essa data não pode estar certa.
- **R7-B05: cadeia de gatilhos.** Há três gatilhos em sequência:
  - o "Novo gatilho de revisão" (`:107-110`, de 26/11);
  - a Reconciliação, que diz que esse gatilho "deve disparar revisão" (`:123-124`);
  - o "Gatilho de revisão atualizado" (`:144-146`).

  Lidos na ordem, são coerentes: o primeiro disparou com o (a), e esta revisão é a resposta. Mas `:107` não marca o gatilho como disparado ou substituído, e quem lê só aquele parágrafo fica sem saber. Vale a sugestão já feita na R6/R7: uma síntese de 3-4 linhas do estado vigente.
- **Residuais aceitos:** R3-B06 (placeholder em `gendecisions.md:116`) e R5-B02 (`PRODUCT.md`, "a verificar"). O R5-B04 foi absorvido e agravado em R7-M01.

## Pergunta 4: a ADR confunde "audience aberta" com "Verify coberto"?

**No adendo, não.**

- `:129-131`: "isso resolve consumo/representação do veredito, não prova que as restrições simbólicas da V4 foram de fato avaliadas".
- `:140-144`: "a audience aberta prova quem recebe o veredito, não o que o veredito em si cobre".
- `:124`: "não ser lido como 'qualquer um dos dois fecha a pendência'".

As três frases são precisas, e a spec `:186-189` repete a mesma ressalva. A busca por `verify (coberto|resolvid|fechad)|cobertura [...] (fechada|resolvida)|fecha a (cobertura|pend)` só devolve a negação em `:124`.

**A confusão aparece por herança.** Os critérios antigos de "um ou outro" continuam vigentes (R7-M01 e R7-M03), e ao pé da letra declaram fechado o que o adendo diz estar aberto. O exagero de R7-M04 trata de prontidão, não de cobertura do Verify.

## Pergunta 5: consistência interna do adendo

Lidos em ordem (`:93-146`), o Novo gatilho, a Reconciliação e a Atualização se encaixam como camadas cronológicas, sem contradição entre si. A Atualização substitui explicitamente o gatilho. **A contradição está fora dessas três camadas:**

- "Casos e desfecho" `:171-176` (R7-M01);
- Fontes `:235-236` (R7-M02);
- a nota de Reabertura `:365-371` (R7-B02).

## Critério para HOMOLOGAR na rodada 9

1. Reescrever `adr/0001:171-176` sem a condição "enquanto nenhum dos dois [...] for percorrido". A nova redação deve ficar coerente com a Reconciliação: (a) feito; Verify ainda sem evidência; nenhuma chamada separada por decisão do owner.
2. Atualizar Fontes `:235-236`: verificação de 27/11, `d79bb561`, `D45-2-bis`, HEAD na data e a consulta ao Revisor de 27/11.
3. Varrer a classe "caminho (a) inexistente / um-ou-outro" em todos os derivados. Pontos mínimos: `gendecisions.md:126` e `:183`, incluindo o "Evidência necessária: ... OU ...", `architecture.md:38`, `design.md:36-39`, `:128-131` e `:217`, e `PRODUCT.md:136-137` e `:185-188`. Registrar a saída do grep usado, e não só as linhas acima.
4. Ajustar `:139-140` ao que a `D45-2-bis` diz (quem compõe e assina é o próprio GenDecisions) ou qualificar como "condição necessária".
5. Os BAIXO não bloqueiam. O R7-B04 (data futura) merece correção por ser fato datado incorreto.

## Alerta de rodadas (`homologacao-limite-de-rodadas.md`)

Esta é a 8ª rodada e reabre uma ADR já homologada, porque o conteúdo mudou por causa externa legítima. Classificação pela regra 2:

- os quatro MÉDIO e o R7-B02 vieram **da atualização desta rodada**, que não foi propagada;
- o R7-B01 veio da mesma atualização;
- o R7-B04 é novo e independente.

O padrão é o mesmo de R2→R5: fato corrigido na ocorrência, não na classe. **Invariante sugerido:** toda mudança de fato externo (estado do GenCore0) é acompanhada de grep do enunciado antigo (aqui, `{gencore1, genllmgwy}`, "nenhum dos dois", "ser percorrido", " OU ") em `adr/ docs/ README.md PRODUCT.md`, com a saída registrada.

## Limites deste parecer

- **Mérito:** não avalio se o PDP do GenCore0 cobre o Verify da V4, nem se A+B é necessário. Só verifico a precisão do texto.
- **Testemunhos não reconferidos:** o teor das consultas de 27/11 ao Revisor, ao GenCore0 e ao GenCore1. O conteúdo atribuído ao GenCore0 está corroborado pela `D45-2-bis`, e o atribuído ao GenCore1 (`O-68`) por `GenCore0/docs/DECISOES.md:108`.
- **GenAKLmm e GenLLMGwy:** não reconferidos. A frase sobre o GenLLMGwy em §13 (`:180`, 27/11) está fora do mandato desta rodada.
- **Sem `.git` no GenDecisions:** não tenho diff byte a byte contra a versão da R7. As mudanças foram identificadas por mtime e hash e pela leitura integral do adendo.
- **Lint:** passou nas três execuções e não atesta semântica.
