# Direção de design do GenDecisions

**Aviso herdado do documento-fonte (Seção 32):** "As fórmulas neste documento são hipóteses
iniciais. Cada uma deve ser completada, calibrada e validada por um agente específico, com testes e
assinatura, antes de ir para produção." Nada abaixo é ADR técnica aceita sobre os modelos
matemáticos — é a hipótese inicial preservada, igual ao documento-fonte a apresenta. A fronteira de
dependências (quem o GenDecisions chama, e quando) **é a decisão arquitetural proposta** em
`adr/0001-...md` e `adr/0002-...md` — ambas em `Status: Proposta`, com aprovação do owner e
homologação independente ainda pendentes (ver `Homologação rasa` em cada ADR); não é decisão aceita
no sentido de homologada e aprovada, só a direção que este documento segue enquanto isso não fecha.
Os modelos matemáticos em si têm o status ainda mais fraco de "hipótese inicial", descrito abaixo.

## Objeto de Decisão e Decision Memo (estruturas de dados, não schema formal)

**Objeto de Decisão** (campos, Passo 1): objetivo mensurável; restrições duras e moles; alternativas
iniciais; incógnitas; prazo; responsável; critério de sucesso; restrições de governança do motor de
regras do GenAKLmm. Validado pelo usuário antes de qualquer cálculo — um Objeto não validado nunca
avança para o Passo 2.

**Decision Memo** (estrutura obrigatória, documento-fonte §29, 11 campos):

1. Pergunta e Objeto de Decisão
2. Recomendação em uma frase, com confiança e valor esperado
3. Alternativas em tabela: valor esperado, custo, risco, reversibilidade, aderência a regras
4. Evidências com citações clicáveis
5. Contradições e como foram tratadas
6. Dados bloqueados por confidencialidade e por quê
7. Incertezas e o que falta
8. Cenários base, otimista, pessimista, com sensibilidade
9. Próximos passos e responsável
10. O que mudaria a recomendação
11. Trilha de auditoria e prova simbólica (campo atualizado pela V4 do documento-fonte —
    `docs/sources/documento-final-v4/trecho-secao-29-decision-memo.md`; "prova simbólica" pressupõe o
    Motor Neurosimbólico/MCE Verify da Parte H da V4 — por decisão do owner, tratado como coberto pelo
    GenCore0, não como dependência nova (`adr/0001-...md`, adendo de 2026-11-24). O GenCore0 já
    publica `DecisaoAssinadaDoPdp` (decisão do PDP assinada e verificável) e, desde 2026-11-27
    (commit `d79bb561`, `ADR-0045` D45-2-bis), `gendecisions` já está na audience dela — condição
    necessária, não suficiente: isso prova quem recebe o veredito, não que o PDP avalia as restrições
    simbólicas da V4. A "prova" deste campo só existirá de verdade quando houver código real de
    integração e evidência de que essas restrições são de fato avaliadas (`docs/specs/gendecisions.md`
    §13) — nenhum dos dois existe nesta data)

Regra de UX herdada do documento-fonte: nunca mostrar chunk Restrito ou Regulado para usuário sem
clearance, mesmo como preview ou snippet; nunca mostrar contagem que permita inferência de dado
restrito.

**Evento de Decisão** (nó no grafo do GenAKLmm, Passo 9): decisão tomada, alternativa escolhida,
evidência usada (chunk_ids), valor esperado previsto, resultado real (inicialmente desconhecido —
ver `docs/specs/gendecisions.md` §5 Estados, estado "desconhecido"), regras e versão de modelo usadas
no cálculo. Schema proposto em `docs/schemas/evento-de-decisao.schema.json` (hipótese inicial de
estrutura; GenAKLmm é o dono real do grafo e pode exigir forma diferente ao publicar seu contrato).

**Três registros distintos, não um só (esclarecimento do owner, `adr/0002-...md`):** o Decision Memo
(recomendação analítica entregue ao usuário/GenCorpChat), o nó "Evento de Decisão" no grafo do
GenAKLmm (registro analítico/evidencial, escopo deste documento) e os estados de decisão e de
aprendizado que pertencem ao domínio do GenCore1/GenCore2 são três coisas diferentes, com autoridades
de gravação diferentes. O GenAKLmm persistir o nó não torna esse nó o registro canônico das decisões
ou do aprendizado de ML que os Cores mantêm por conta própria. Este documento não descreve nem
assume nenhuma integração direta do GenDecisions com GenCore1/GenCore2 — nenhum contrato bilateral
existe para isso ainda.

## O pipeline de 9 passos (documento-fonte, Parte E §21)

Cópia preservada em `docs/sources/documento-final-v3/trecho-parte-e-secoes-21-23.md`. Resumo com o
papel de cada passo nas dependências síncronas (`docs/architecture.md` §3):

### Passo 1 — Formalizar

Transformar pergunta em Objeto de Decisão (ver seção acima). Nenhuma dependência externa síncrona
além do próprio usuário validando.

### Passo 2 — Recuperar evidência governada

Buscar no GenAKLmm apenas o subgrafo visível ao solicitante (autorizado via GenCore0/PDP). Incluir
estruturado para números e não estruturado para contexto. Registrar queries e chunk_ids.

### Passo 3 — Pontuar evidência

Para cada chunk e claim: peso por corroboração após dedup, recência, autoridade da fonte, confiança
de extração e qualidade. Contradições marcadas explicitamente, nunca ocultadas.

### Passo 4 — Encontrar precedentes

kNN sobre decisões passadas no grafo do GenAKLmm: o que foi feito, por quem, com que evidência, e
qual foi o resultado real.

### Passo 5 — Gerar alternativas

Alternativas viáveis, incluindo status quo, piloto, adiamento e cancelamento. Eliminar alternativas
que violam regra semântica do motor de regras do GenAKLmm.

### Passo 6 — Prever e simular

Para cada alternativa, prever resultado com os modelos da seção "Família de modelos de Data Science"
abaixo. Gerar distribuição, não apenas ponto (Anti-padrão 10 do documento-fonte: "Previsão sem
intervalo"). Simular cenários e sensibilidade.

### Passo 7 — Calcular valor esperado

Valor Esperado = soma de Probabilidade × Valor − Custo. Ajustar por risco, reversibilidade e
aderência estratégica (ver "Modelos de cálculo da decisão" abaixo). Calcular confiança a partir de
cobertura e acordo das evidências.

### Passo 8 — Produzir Decision Memo

Recomendação, alternativas, evidências com citações, contradições, dados bloqueados, incertezas,
próximos passos e o que mudaria a recomendação (estrutura completa acima). Toda síntese de texto
passa pelo GenLLMGwy (nunca chamada de modelo direta).

### Passo 9 — Registrar e aprender

Chamar o Record API do GenAKLmm para gravar decisão e resultado esperado como Evento de Decisão.
**Correção de 2026-11-21:** GenDecisions não emite nada ao GenEvent-Fabric — é o GenAKLmm, dono dessa
escrita e do próprio banco, quem emite o fato pelo outbox dele, na mesma transação da escrita dele
(`docs/architecture.md` §4; `adr/0001-...md`, corrigida após RETER da homologação independente).
Quando o resultado real chegar, nova chamada ao GenAKLmm atualiza o nó do grafo dele e compara
previsto versus real nesse registro.

**Decisão do owner (2026-11-24) sobre Motor Neurosimbólico/MCE Verify:** a V4 do documento-fonte trata
"persistir conhecimento"/"executar ação" como ação de alto impacto que deveria passar por um ciclo
simular→verificar→executar→registrar (Sandbox do MCE) antes da chamada ao Record API. O owner decidiu
tratar essa verificação como já coberta pelo escopo do GenCore0 (PDP), não como dependência nova —
**contra a recomendação do Arquiteto Revisor Gen* MCE**, que via isso como capacidade distinta, sem
equivalência de contrato provada (ver `adr/0001-...md`, adendo de 2026-11-24, para o registro completo
do dissenso). Esse ciclo de Sandbox não é adotado neste documento: o GenCore0 tem um contrato de PDP
publicado (`PdpEmCamadas`, biblioteca Python, não serviço HTTP), mas nenhuma função sob esse contrato
implementa a semântica de verificação simbólica/compliance que a V4 descreve — então não há hoje
nenhuma função real a chamar para esse fim específico. O Passo 9 continua descrito apenas como "chama
o Record API do GenAKLmm, síncrono". A `ADR-0045` já foi emendada (2026-11-27, audience de
`DecisaoAssinadaDoPdp` incluindo `gendecisions`) — condição necessária, não suficiente: falta a matriz
V4→contrato→evidência e código real de integração antes de considerar esse fim específico coberto —
ver `docs/specs/gendecisions.md` §13 para o critério de fechamento e o estado verificado em 2026-11-27.

**Isso não é o mesmo "aprendizado" do GenCore2 (`adr/0002-...md`, `docs/architecture.md` §7):** a
atualização previsto×real acima é interna ao nó do GenAKLmm. O aprendizado de ML autocorrigido que o
owner descreveu — decisões gerando padrão de ML que se corrige com o tempo — é persistido no GenCore2,
em domínio e protocolo próprios, ainda sem contrato de integração definido. Este documento não
especifica como (ou se) a atualização do GenAKLmm aciona esse aprendizado; é pendência explícita, não
lacuna de redação.

**Regra de ouro (preservada verbatim do documento-fonte):** se a evidência é insuficiente, o sistema
diz isso, indica o que falta e estima o custo de decidir sem ela — nunca infla confiança.

## Família de modelos de Data Science (Passo 6; documento-fonte §22 — HIPÓTESE INICIAL)

| Família | Uso no GenDecisions | COMO inicial |
|---|---|---|
| Regressão linear e regularizada | Previsão de receita, custo, prazo, churn | Minimizar erro quadrático com regularização L1/L2, validar fora da amostra |
| Regressão logística | Probabilidade de sucesso, aprovação, inadimplência | p = sigmoid(w x + b), calibrar probabilidade |
| Árvore de decisão / Random Forest | Regras explicáveis; voto robusto | Dividir por ganho de informação ou Gini; treinar com bootstrap |
| Gradient Boosting | Correção iterativa de erro, alta precisão em tabular | F(m) = F(m-1) + eta·h(m) |
| kNN | Precedentes mais similares (Passo 4) | k vizinhos por cosseno, prever por moda/média ponderada |
| k-Means | Segmentação de clientes, riscos, projetos | Iterar centroide até convergir |
| Séries temporais | Demanda, sazonalidade, tendência | Decompor tendência/sazonalidade/resíduo, validar com backtest |
| Redes neurais | Padrões em texto e multimodal | a = sigmoid(W x + b) em camadas |
| LLM com RAG governado | Síntese, decomposição, alternativas, Memo | Via GenLLMGwy, com citação obrigatória |
| Monte Carlo | Distribuição e sensibilidade (Passo 6-7) | Amostrar N cenários, estimar distribuição |

**NOTA PARA AGENTE ESPECÍFICO (preservada do documento-fonte):** Agente de Data Science deve escolher
modelo por tipo de dado, calibrar hiperparâmetros, validar fora da amostra, medir calibração e
explicar modelo para decisão de alto risco. Nenhum modelo acima está calibrado neste commit.

## Modelos de cálculo da decisão (Passo 7; documento-fonte §23 — HIPÓTESE INICIAL)

1. **Valor esperado e utilidade esperada:** EV(d) = Σᵢ P(resultadoᵢ|d)·Valor(resultadoᵢ) − Custo(d);
   EU(d) = Σᵢ P(resultadoᵢ|d,evidência)·U(resultadoᵢ,d); decisão ótima d* = argmax EU(d), sujeito a
   restrições de governança e compliance. **Registro obrigatório:** probabilidades, valores e fontes
   usados em cada alternativa (documento-fonte §23).
2. **Atualização Bayesiana:** P(θ|dados) = P(dados|θ)·P(θ)/P(dados) — prior a partir de precedentes,
   atualizado com nova evidência, recalcula EV com o posterior. **Registro obrigatório:** prior,
   likelihood e posterior usados, para auditoria.
3. **Valor da informação:** VPI (informação perfeita) e EVSI (amostral) — se alto, vale coletar mais
   dado antes de decidir; se baixo, decidir agora.
4. **Risco e reversibilidade:** Score(d) = EU(d) − λ·Risco(d) + μ·Reversibilidade(d) — alternativa
   irreversível com alto downside é penalizada mesmo com EV alto. **Registro obrigatório:** os
   valores de λ (aversão a risco) e μ (valor da reversibilidade) usados no cálculo.
5. **Monte Carlo e sensibilidade:** N ≥ 1000 cenários com seed fixa (reprodutibilidade); análise de
   sensibilidade para as 3 variáveis mais importantes. **Registro obrigatório:** seed, N, as
   distribuições geradas e os resultados — sem isso a simulação não é reproduzível.
6. **Confiança da decisão:** Conf(d) = w1·Cobertura + w2·Acordo + w3·Corroboração + w4·Frescor — se
   baixa, o Memo diz que é baixa; nunca infla confiança com texto confiante. Reaproveita os mesmos
   sinais do Passo 3 (corroboração, recência, autoridade, confiança de extração): não é uma segunda
   pontuação independente, é a pontuação de evidência vista sob outra combinação de pesos.

**Por que o registro por modelo importa:** cada "Registro obrigatório" acima é o que sustenta, de
forma concreta e auditável, o campo 11 do Decision Memo ("Trilha de auditoria") e o Passo 9
("Registrar e aprender") — sem esses parâmetros gravados, uma decisão não pode ser refeita a partir
do log com as mesmas fontes e regras versionadas (critério de aceite do documento-fonte, §30).

**AGENTE (preservado do documento-fonte):** Agente de Decisão valida VPI/EVSI por caso; Agente de
Simulação valida distribuições, N e reprodutibilidade do Monte Carlo. Fundamentação conceitual:
Savage (1954), Raiffa e Schlaiffer (teoria de decisão Bayesiana) — ver
`docs/sources/documento-final-v3/trecho-anexos-d-e-e-secao-32.md`.

## Exemplo numérico (preservado do documento-fonte, Anexo D)

Alternativa A (lançar agora): EV(A) = 0,60×1.000.000 + 0,40×(−200.000) − 100.000 = R$ 420.000.
Alternativa B (piloto): EV(B) = 0,70×500.000 + 0,30×(−50.000) − 50.000 = R$ 285.000. EV(A) > EV(B),
mas A é irreversível com downside maior — se a aversão a risco λ for alta, B pode vencer no Score
ajustado. Isto é exatamente por que o Memo mostra EV, distribuição, risco e reversibilidade juntos,
nunca EV isolado.

## Roadmap (documento-fonte §30)

GenDecisions é a **Fase 5** do roadmap de 9 fases do ecossistema: "Objeto de Decisão, precedentes,
previsão tabular, Memo", com critério de saída "Memo completo com valor esperado e citações". As
Fases 0-4 (fundação, GenAKLmm Core, Governança, Estruturado+Voz, GenCorpChat v1) são pré-requisito
declarado pelo documento-fonte, não decisão deste repositório.

## Anti-padrões aplicáveis ao GenDecisions (documento-fonte §30)

- **Anti-padrão 7** — Chamar modelo direto, sem gateway. Correto: todo modelo passa pelo GenLLMGwy.
- **Anti-padrão 10** — Previsão sem intervalo. Correto: sempre distribuição, cenários e sensibilidade.
- **Anti-padrão 11 (novo na V4)** — Ação sem sandbox. Correto, segundo a V4: nenhuma ação de alto
  impacto sem simulação e verificação simbólica. O owner decidiu tratar essa função como coberta pelo
  GenCore0, não como dependência nova (ver Passo 9 acima e `adr/0001-...md`, adendo de 2026-11-24) —
  o ciclo de Sandbox em si **não é adotado** aqui: mesmo com a audience de `DecisaoAssinadaDoPdp` já
  aberta para `gendecisions` (2026-11-27), nenhuma função sob o PDP do GenCore0 implementa a semântica
  de verificação simbólica/sandbox que a V4 exige, e nenhum código de integração existe no GenDecisions.
- **Anti-padrão 12 (novo na V4)** — Compliance probabilístico. Correto, segundo a V4: compliance é
  determinístico, com regra, prova e log. Já coerente com a linguagem de "cálculo determinístico" já
  usada neste documento (Passo 7); a V4 acrescenta a exigência explícita de testes de determinismo e
  de adversário — ver `docs/specs/gendecisions.md` §6, cenários C12/C13.

## O que falta para sair de "hipótese inicial"

Cada modelo matemático desta página exige calibração e validação por um agente especialista com
dados reais antes de qualquer uso em produção (documento-fonte §32). Isso é pendência explícita,
não uma lacuna de redação — ver "Decisões abertas" em `docs/specs/gendecisions.md`.
