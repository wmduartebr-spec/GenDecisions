# GenDecisions

## ✅ Composição canônica: reconciliada e confirmada (2026-11-19)

Esta sessão perguntou ao owner onde o GenDecisions se encaixa na composição
canônica do GenMCE, e a resposta recebida foi "novo módulo de uso #9,
standalone". Um fork desta mesma sessão aplicou essa resposta em
`GenMCE/COMPOSICAO-CANONICA.md` (revisão 3) e criou
`GenMCE/decisoes/DP-001-gendecisions-modulo-de-uso-9.md`.

**Ao executar o pacote de documentação, foi encontrado um registro de
decisão diferente, do mesmo dia, já existente em outro repositório:**
`GenCorpChat/docs/decisoes/DP-001-adocao-parcial-documento-v3.md` (owner,
2026-11-19 — sessão anterior a esta) decidia explicitamente que GenDecisions,
proposto pelo mesmo documento-fonte, "não entra na composição canônica
agora" e deixava a pergunta "se e quando GenDecisions... entrará na
composição canônica do GenMCE" deliberadamente aberta para decisão futura
do owner.

As duas respostas não podiam ficar ambas vigentes sem reconciliação. Um
fork desta sessão, por cautela — sem visibilidade, naquele momento, de
confirmação do owner sobre qual resposta deveria prevalecer — tratou a
`DP-001` do GenCorpChat como a vigente e reverteu `COMPOSICAO-CANONICA.md`
e a `DP-001` do GenMCE para o estado anterior (revisão 2, sem módulo #9),
deixando explícito que a reaplicação exigia confirmação direta do owner,
com conhecimento dessa `DP-001` do GenCorpChat.

Essa confirmação foi obtida no mesmo dia, na sessão principal do GenCorpChat,
com as duas respostas apresentadas ao owner lado a lado: o owner confirmou
que "módulo de uso #9, standalone" é a decisão que vale, superando a
pergunta deixada aberta na `DP-001` do GenCorpChat — que foi exatamente
essa decisão futura, exercida minutos depois. `GenMCE/COMPOSICAO-CANONICA.md`
(revisão 3) e `GenMCE/decisoes/DP-001-gendecisions-modulo-de-uso-9.md` estão
reaplicados e confirmados, não mais provisórios. `GenCorpChat/docs/decisoes/DP-001-adocao-parcial-documento-v3.md`
recebeu uma nota de reconciliação apontando para esta confirmação.

Tudo abaixo que não depende de um número de módulo específico (as três
dependências síncronas, a regra do Event Fabric assíncrono, o pipeline de 9
passos) é arquitetura válida independentemente desse número e não muda com
a reconciliação.

## Problem and objective

O GenDecisions é o processo científico e sistemático que, a partir de
evidência proprietária e governada do GenAKLmm, produz previsões, projeções
e decisões melhores — governadas, compliant, em nível de ML. Ele nunca
decide sem um Objeto de Decisão formalizado, alternativas explícitas,
evidência citável e um Decision Memo auditável.

Pipeline de 9 passos (documento-fonte, Parte E, Seção 21): Formalizar Objeto
de Decisão → Recuperar evidência governada → Pontuar evidência → Encontrar
precedentes → Gerar alternativas → Prever e simular → Calcular valor
esperado → Produzir Decision Memo → Registrar e aprender.

**Regra de ouro:** se a evidência é insuficiente, o sistema diz isso, indica
o que falta e estima o custo de decidir sem ela — nunca infla confiança.

## Audience and roles

- Times de negócio que precisam decidir (contratos, preço, lançamento,
  renovação) e recebem o Decision Memo.
- Arquitetos e engenharia de dados que vão implementar o pipeline e as
  integrações com GenAKLmm/GenLLMGwy/GenCore0.
- Agentes especialistas (Data Science, Decisão, Simulação, Governança) que
  devem calibrar e validar os modelos matemáticos antes de produção — nenhum
  deles é definitivo neste documento.

## Initial release flows

Este primeiro commit é documental:

1. localizar a composição canônica (`GenMCE/COMPOSICAO-CANONICA.md`) e
   confirmar o status de GenDecisions nela — módulo de uso #9, standalone,
   reconciliado e confirmado (ver seção acima);
2. ler a arquitetura em `docs/architecture.md`;
3. consultar `docs/sources/documento-final-v3/` para a fonte íntegra;
4. transformar em plano técnico com contratos reais, somente depois (ver
   "Next delivery").

## MVP documental

- Preservar os trechos relevantes do documento-fonte (§3.4, §17, Parte E
  §21-23 completa, §29, §30, Anexos D/E e §32) com manifesto e hash SHA-256
  `e2242bd79b7ea5cef42325249202ed05fde5a9f000fa39015e6e10b015116d29`
  (`docs/sources/documento-final-v3/`, feito).
- Declarar GenCore0, GenAKLmm e GenLLMGwy como únicas dependências diretas
  síncronas previstas; GenEvent-Fabric só no plano assíncrono de emissão de
  fato (nunca consultado para decidir).
- Deixar as demais pendências explícitas (listadas em "Assumptions and pending decisions").

## Out of scope

- Código do serviço de decisão.
- Contrato OpenAPI formal de Ask API / Record API (GenAKLmm) — **bloqueio
  externo, não resolvível por este repositório**: é publicado pelo dono
  desse módulo, não pelo GenDecisions. GenLLMGwy já tem
  `docs/genllmgwy/openapi-v1-baseline.json`, mas nem esse confirma um
  caminho coberto para a síntese do Decision Memo (ver seção 13 da spec).
- Para autorização (GenCore0): **não** é bloqueio externo no mesmo sentido —
  o GenCore0 é biblioteca Python por desenho (`ADR-0024` dele, "só
  biblioteca"), não vai publicar um serviço HTTP de autorização por conta
  própria. A audience de `DecisaoAssinadaDoPdp` já foi ampliada para incluir
  `gendecisions` (2026-11-27) — condição necessária, não suficiente; falta
  ainda a matriz V4→contrato→evidência e código real de integração, escopo
  deste repositório e do GenCore0, conjuntamente — ver seção 13 da spec.
- Calibração real dos 6 modelos matemáticos (valor esperado/utilidade,
  Bayes, valor da informação, risco/reversibilidade, Monte Carlo,
  confiança) — **bloqueio externo**: exige dado real de decisões já
  tomadas, que só existe depois que GenAKLmm estiver operando em produção
  (Fases 0-4 do roadmap, documento-fonte §30); nenhuma quantidade de
  trabalho de especificação antecipa isso.
- Qualquer modelo de ML treinado, deploy ou homologação de runtime.

Schema JSON formal do Objeto de Decisão, do Decision Memo e do nó Evento de Decisão **saiu** desta
lista: feito em `docs/schemas/` (ver seção "Next delivery").

## Requirements

- As cópias de fonte devem permanecer byte a byte idênticas à origem, com
  manifesto de proveniência e hash SHA-256.
- Nenhuma fórmula deste projeto é apresentada como definitiva.
- A posição do GenDecisions na composição canônica (módulo de uso #9,
  standalone) foi reconciliada e confirmada diretamente pelo owner em
  2026-11-19 (ver seção acima); deixa de ser tratada como provisória.

## Constraints and technical decisions

- Repositório documental; não escolhe stack de implementação neste commit.
- A única superfície de usuário do Decision Memo é consumida pelo
  GenCorpChat (Seção 29 do documento-fonte) — o GenDecisions não tem UI
  própria.
- As únicas dependências diretas síncronas previstas são GenCore0, GenAKLmm
  e GenLLMGwy; o contrato do GenLLMGwy já existe (`docs/genllmgwy/openapi-v1-baseline.json`);
  o do GenAKLmm sob o nome Ask/Record API ainda não foi publicado; o do
  GenCore0 existe como biblioteca Python (`ADR-0026`); a emenda da
  `ADR-0045` (audience de `DecisaoAssinadaDoPdp`) já foi feita em 2026-11-27
  — falta ainda a matriz V4→contrato→evidência e o código real de
  integração (ver seção 13 da spec).

## Assumptions and pending decisions

- Relação exata com GenAIA-AIAdvancedCapabilities / GenABI-AdvancedBI
  (módulos #6/#7 já existentes na composição canônica) não foi perguntada
  nem resolvida.
- Contrato do GenAKLmm (Ask/Record API) ainda a verificar/publicar no
  repositório dele; o do GenLLMGwy já existe
  (`docs/genllmgwy/openapi-v1-baseline.json`), mas sem confirmação de que
  cobre a síntese do Decision Memo.

## Acceptance criteria

- Git contém só documentação.
- Fonte copiada passa em comparação byte a byte com o documento original.
- Manifesto registra origem, hash SHA-256 e data da extração.
- `lint_spec.py` e `lint_adr.py` (skill `arquiteto-produtos-mind`) passam
  estruturalmente (saída 0) sobre `docs/specs/gendecisions.md` e sobre
  `adr/0001-...md` — verificado em 2026-11-19/20, ambos saída 0.
- O conflito de composição canônica está registrado de forma visível neste
  documento, com a resolução direta do owner citada, não resolvido por
  conta própria.

## Next delivery

Entregue: `docs/architecture.md`, `docs/design.md`, `docs/specs/gendecisions.md`
(estado `pronta para RED`, 7 requisitos, 13 cenários RED, matriz de
rastreabilidade com lane Spec provada), `docs/quality.md`,
`docs/sources/documento-final-v3/` e `v4/`, `docs/schemas/` (3 JSON Schemas
validados, Draft 2020-12, com exemplo real conferido contra cada um),
`adr/0001-...md` e `adr/0002-...md` (ambas Status Proposta; 10 rodadas de
homologação independente ao todo — a 1ª, de 2026-11-21, registrada só no
corpo da ADR-0001; as 9 seguintes com parecer em `docs/despachos/` — ambas
as ADRs **homologadas no conteúdo** nesta data (ADR-0001 fechada na rodada
10, depois de reaberturas por correções substantivas de arquitetura);
aprovação do owner e parecer externo continuam pendentes, ver `Homologação
rasa` em cada
arquivo).

Pendente, por quem resolve:
- **Owner:** aprovar ou recusar `adr/0001-...md` e `adr/0002-...md` depois
  que a homologação de conteúdo fechar para as duas (ainda não é a mesma
  coisa que confirmar "módulo #9" — é aprovar o texto destas ADRs
  específicas sobre dependências).
- **Dono do GenAKLmm:** publicar um contrato sob o nome Ask/Record API no
  formato que o GenDecisions consome (HTTP/OpenAPI) — o projeto já existe e
  roda (serviço web/MCP, verificado em 2026-11-26), mas não nesse formato
  ainda; sem isso, R02-R07 continuam provados só na "Spec", nunca em
  "Contrato" ou "Integração".
- **Arquitetos de GenCore0 e GenDecisions, juntos:** a audience de
  `DecisaoAssinadaDoPdp` já inclui `gendecisions` (`ADR-0045` D45-2-bis,
  2026-11-27) — falta construir a matriz V4→contrato→evidência que o
  Arquiteto Revisor apontou, e o código real de integração (ou, como
  alternativa/complemento, uma camada `PdpPort` própria via `ADR-0026`
  §2.11); o GenCore0 é biblioteca Python por desenho (`ADR-0024`), não vai
  publicar um serviço HTTP de autorização por conta própria.
- **Agente de Data Science / Agente de Decisão / Agente de Simulação**
  (documento-fonte §32): calibrar os 6 modelos matemáticos com dado real,
  quando ele existir.
- **Ninguém ainda, de propósito:** especificação de integração
  GenCorpChat ↔ GenDecisions (a relação já está decidida — inversa — mas o
  contrato não foi desenhado).

## Maintenance

Mudanças no documento-fonte exigem nova captura, novo manifesto e novo
registro de hash. Decisões derivadas sempre citam a DP ou ADR de origem.
