# ADR-0001 — GenDecisions é módulo funcional; dependências síncronas GenCore0+GenAKLmm+GenLLMGwy; GenEvent-Fabric nunca tocado diretamente

**Status:** Proposta
**Data:** 2026-11-21
**Origem:** DP-001
**Impacto:** pesado
**Aprovação do owner:** pendente

*Nota de versão: adendo em 2026-11-24 (ver seção Decisão) registra uma decisão do owner sobre um
ponto específico — fronteira do Motor Neurosimbólico/MCE Verify. Isso não equivale a aprovar os itens
1-4 originais desta ADR, que seguem com "Aprovação do owner: pendente" junto do parecer externo.*

<!-- Revisão 2026-11-21: corrige RETER da homologação independente de 2026-11-21 (hash anterior
6a901e8ebf0b). Mudanças: (1) o mecanismo de emissão ao Event Fabric no Passo 9 era irrealizável —
corrigido para quem de fato pode cumprir a garantia de "mesma transação"; (2) nome do Core corrigido
para GenCore0; (3) alternativa real (quem emite o fato) incluída; (4) casos de falha parcial e
segunda emissão adicionados; (5) citações corrigidas (caminho completo de ADR-081/084, quote literal
do tres-planos, §29 relabelado como inferência); (6) Parecer externo de "não obrigatório" para
"pendente", porque a skill instrui pedir orientação do owner, não assumir dispensa. -->

## Contexto

O documento-fonte (`GenAKLmm-GenCorpChat-GenDecisions-Documento-Final-V3.docx`, §3.4 e Parte E
§21-23) especifica O QUE e COMO o GenDecisions calcula decisões, mas não especifica onde ele se
encaixa na arquitetura de módulos do GenMCE nem quais dependências são síncronas. `GenMCE/COMPOSICAO-CANONICA.md`
(revisão 2, 09/11/2026) não listava GenDecisions. Em 2026-11-19, o owner confirmou, com conhecimento
de uma divergência registrada no mesmo dia (`GenCorpChat/docs/decisoes/DP-001-adocao-parcial-documento-v3.md`,
que havia deixado a questão deliberadamente aberta), que GenDecisions entra como módulo de uso #9,
standalone — decisão registrada em `GenMCE/decisoes/DP-001-gendecisions-modulo-de-uso-9.md` e
refletida em `GenMCE/COMPOSICAO-CANONICA.md` revisão 3. Essa confirmação resolve **onde** o
GenDecisions entra na composição; não resolve **como** ele se relaciona com os demais módulos
síncronos e assíncronos do MCE. É essa segunda pergunta que esta ADR decide — e que a derivada
autorizada original da `DP-001` do GenMCE citava de forma circular (como se já estivesse
pré-aprovada); essa circularidade foi removida da `DP-001` em 2026-11-21: esta ADR é decisão técnica
do arquiteto, sujeita a homologação e aprovação próprias, não pré-autorizada por nenhuma DP.

Critério objetivo usado: a arquitetura de três planos do MCE original (Despacho síncrono / Decisão
síncrona via PDP / Evento assíncrono), medida em
`GenCorpChat/docs/sources/mce/mce-arquitetura-tres-planos-design.md`,
`GenCorpChat/docs/sources/mce/adrs/ADR-081-fronteira-entre-application-core-data-layer-e-modulo-funcional.md`
e `GenCorpChat/docs/sources/mce/adrs/ADR-084-reconciliacao-do-barramento-redis-streams-e-scheduler-rabbitmq-outbox-e-o-barramento.md`,
e os invariantes 1-3 de `GenMCE/COMPOSICAO-CANONICA.md` §1 (GenCore0 sempre presente; GenEvent-Fabric
sempre presente, inclusive onde não listado; banco de dados sempre presente, um por projeto).

## Decisão

1. **GenDecisions é módulo funcional, não Application Core do GenMCE.** Teste do valor da ADR-081
   (`GenCorpChat/docs/sources/mce/adrs/ADR-081-...md` §2.1): entregue sozinho, o GenDecisions devolve
   um Decision Memo com recomendação, valor esperado e evidências — já é resultado de negócio
   completo, não uma capacidade que todo módulo precisa.
2. **Dependências diretas síncronas: GenCore0, GenAKLmm, GenLLMGwy — e só essas três.** GenCore0, não
   "GenCore" genérico: é a camada sempre presente (invariante 1 da composição canônica) que fornece
   identidade, tenancy e PDP base; GenCore1 (LLM/BYOM) e GenCore2 (GenAKLmm/BYOC) são especializações
   que não têm relação direta com autorização de quem pede ou grava uma decisão.
3. **GenDecisions nunca escreve nem lê o GenEvent-Fabric, nem síncrona nem assincronamente.** O
   Evento de Decisão (Passo 9, "Registrar e aprender") é gravado via chamada síncrona ao Record API
   do GenAKLmm. É o **GenAKLmm**, dono dessa escrita e do seu próprio banco (invariante 3: um banco
   por projeto), quem emite o fato ao Event Fabric pelo outbox **dele**, na mesma transação da
   **sua própria** escrita do nó no grafo — nunca o GenDecisions, que não tem transação em comum com
   o Postgres do GenAKLmm para cumprir essa garantia. GenEvent-Fabric continua presente na composição
   (invariante 2), só que de forma indireta: o fato nasce no GenAKLmm, não no GenDecisions. **Esse nó
   é registro analítico/evidencial do GenAKLmm — não substitui nem representa os estados de decisão
   e aprendizado que GenCore1/GenCore2 persistem em seus próprios domínios** (ver `adr/0002-...md`,
   que trata essa distinção em detalhe).
4. **GenCorpChat não é dependência direta do GenDecisions.** A relação é inversa — inferência a partir
   do documento-fonte §29, que descreve o Decision Memo como parte da "Experiência" consumida junto
   com o chat do GenCorpChat (o documento não afirma literalmente "o GenCorpChat consome o Memo"; é
   leitura razoável do contexto, não citação direta). O GenDecisions não lê nem chama o GenCorpChat.

> **Estado vigente do adendo abaixo (síntese, atualizada em 2026-11-28 — o resto do adendo é histórico
> datado, mantido por rastreabilidade, não precisa ser lido em ordem para entender o estado atual):**
> Motor Neurosimbólico/MCE Verify é tratado como coberto pelo GenCore0, por decisão do owner, contra a
> recomendação do Arquiteto Revisor. Dois mecanismos existem: (a) `DecisaoAssinadaDoPdp` com audience
> já aberta para `gendecisions` desde 2026-11-27 (`ADR-0045` D45-2-bis) — condição necessária, não
> suficiente; (b) camada `PdpPort` própria (`ADR-0026` §2.11) — não implementada, com precedente real
> noutro consumidor. **Falta**, para considerar a cobertura real: uma matriz V4→contrato do
> GenCore0→evidência, e código de integração no GenDecisions (nenhum existe). Dissenso técnico do
> Revisor permanece: abrir a audience prova quem recebe o veredito, não que o PDP avalia as restrições
> simbólicas da V4.

**Adendo de 2026-11-24 — decisão do owner sobre Motor Neurosimbólico/MCE Verify (V4):** a V4 do
documento-fonte (recapturada em `docs/sources/documento-final-v4/`, Parte H, §§32.4/33.1/33.4)
descreve um "Motor Neurosimbólico do MCE"/"MCE Verify API" que toda decisão e toda ação de alto
impacto deveria consultar antes de executar — conceito ausente da V3 e desta ADR. Consultado em
2026-11-22/24, via agent-bridge (sessão Codex "Arquiteto Revisor Gen* MCE", `01a1fd98...`; mensagens
`c2bc99f4`/`2e527dea` e respostas associadas), o Arquiteto Revisor Gen* MCE recomendou **não** tratar
isso como o mesmo contrato do PDP do GenCore0 com outro nome ("há sobreposição no resultado
allow/block, não equivalência de contrato/escopo"), e sugeriu modelar uma porta lógica "Verify"
separada em vez de presumir equivalência sem um contrato que a prove. **O owner decidiu, mesmo
assim, tratar essa função como já coberta pelo escopo do GenCore0** (item 2 acima: identidade,
tenancy, PDP), não adicionar uma 4ª dependência síncrona. Esta ADR registra a decisão e o dissenso
explícito do parecer técnico.

**Correção de 2026-11-24 (achado ALTO da homologação independente, `docs/despachos/VEREDITO-ADR-0001-0002-2026-11-24.md`):**
a primeira redação deste adendo afirmava "nenhum contrato formal de GenCore0 está publicado" — isso é
falso. O GenCore0 (`/Users/wduarte/Projetos DEV/GenCore0`) tem releases taggeadas `v0.1.0` (09/11) e
`v0.1.1` (16/11), com um PDP público e aceito — `PdpEmCamadas` (`docs/adrs/ADR-0026-pdp-em-camadas.md`
§2.5, deny-overrides, documentado em `docs/INTEGRACAO.md` §2) — e estava desenvolvendo
`DecisaoAssinadaDoPdp` (`CHANGELOG.md [0.2.0] - 2026-11-24`, então sem tag de release). O que de fato
não existe, verificado por busca direta no repositório do GenCore0 (`neurosimb`, `MCE Verify`,
`verify api`, `prova simb`: zero ocorrências), é qualquer contrato do GenCore0 que use a terminologia
ou semântica de "verificação simbólica"/"Motor Neurosimbólico" da V4.

**Correção de 2026-11-26 (achados R2-A01/R2-A02 da homologação independente, rodada 2,
`docs/despachos/VEREDITO-ADR-0001-0002-2026-11-26-RODADA2.md`):** a redação original deste adendo,
de 2026-11-24, continha um gatilho de revisão ("quando o GenCore0 taggear uma release de
`DecisaoAssinadaDoPdp`") que **já disparou** antes mesmo de uma correção anterior ter sido registrada
aqui — e por isso essa redação já foi substituída pela atual, sem manter o texto do gatilho antigo.
O GenCore0 taggeou `v0.2.0` em 2026-11-24 às 20:40:38. Mais importante: `DecisaoAssinadaDoPdp`
(`src/gencore/decisao_assinada.py:38`) só aceita os consumidores `{gencore1, genllmgwy}` — o
GenDecisions **não pode usá-la** sem que o GenCore0 emende a `ADR-0045` (confirmado em `ADR-0045-...md`
D45-2) para incluí-lo na audience. E a `ADR-0026` §2.11 (commit `5c283dbe`, 24/11 22:18) passou a
permitir que qualquer consumidor acrescente sua própria camada `PdpPort` dentro do `PdpEmCamadas` —
um caminho alternativo de cobertura que não existia quando o adendo foi escrito. Nenhum dos dois
caminhos (`DecisaoAssinadaDoPdp` com audience ampliada, ou uma camada `PdpPort` própria do
GenDecisions) está decidido nem implementado nesta data; a cobertura decidida pelo owner continua
sem contrato real que a sustente, mas a forma exata mudou desde 2026-11-24 e precisa ser reavaliada
com o GenCore0 — não presumir qual dos dois caminhos vale sem essa conversa. **Gatilho de revisão
original (já disparado em 2026-11-27 — ver "Atualização" abaixo, substituído por um gatilho novo lá):**
reavaliar quando o GenCore0 decidir (a) emendar a `ADR-0045` para incluir `gendecisions` na audience de
`DecisaoAssinadaDoPdp`, ou (b) quando o GenDecisions mesmo registrar uma camada `PdpPort` própria sob a
`ADR-0026` §2.11.

**Reconciliação de 2026-11-27 (parecer do Arquiteto Revisor Gen* MCE, consultado de novo via
agent-bridge, mesma sessão Codex `01a1fd98...`, após o GenCore0 confirmar tecnicamente a leitura
abaixo):** (a) e (b) **não são caminhos alternativos nem necessariamente excludentes** — o gatilho
acima, como estava redigido, dava a entender que qualquer um dos dois, sozinho, fechava a cobertura do
Verify. Isso é impreciso. São dois problemas diferentes: (a) `DecisaoAssinadaDoPdp` resolve a
**representação/verificação portátil entre processos** de um veredito já tomado — o GenCore0 confirmou
que isso é o mecanismo certo se o caso de uso for um executor externo consultando o resultado
(`src/gencore/decisao_assinada.py:225`, paráfrase, não citação literal: o assinador embrulha e assina
um veredito do PDP **já tomado**, nunca decide).
(b) a camada `PdpPort` por `ADR-0026` §2.11 resolve **onde uma restrição específica participa do
cálculo** do resultado composto, mas não entrega prova portátil por si só. Pode ser necessário **A+B**:
uma camada de verificação simbólica obrigatória dentro do `PdpEmCamadas` (via §2.11) **e** a assinatura
do resultado final para uma audience autorizada (via `ADR-0045` emendada). O "gatilho" corrigido acima
deve disparar **revisão desta ADR**, não ser lido como "qualquer um dos dois fecha a pendência". Próximo
fechamento concreto, segundo o Revisor: uma matriz explícita de V4 (`C_simbolico`, regras/versões,
entradas, sandbox quando exigido, falhas) → o que o contrato real do GenCore0 cobre → evidência de
implementação — formato de evidência a ser ratificado pelo GenCore0, nunca inventado por este
repositório. **Dissenso técnico que permanece, independente de qualquer um dos dois caminhos ser
percorrido:** PDP base e o Verify da V4 não se tornam semanticamente equivalentes só porque uma
decisão de ownership foi tomada ou porque a audience foi aberta — isso resolve consumo/representação
do veredito, não prova que as restrições simbólicas da V4 foram de fato avaliadas.

**Atualização de 2026-11-27 — caminho (a) implementado:** o owner do GenCore0 aprovou e já aplicou a
emenda. Commit `d79bb5612f86a41dbc4efa54194d561617fd9cce` (27/11, "feat(decisao-assinada): abre
audience para genworkflow e gendecisions"), verificado diretamente no repositório: `AUDIENCES_DA_DECISAO`
em `src/gencore/decisao_assinada.py:38` agora é `frozenset({"gencore1", "genllmgwy", "genworkflow",
"gendecisions"})`; `ADR-0045` ganhou a entrada `D45-2-bis` documentando a mudança como aditiva (mesmo
schema, mesma assinatura, mesma autoridade de chave). Commitado, ainda sem tag de release nesta data.
Isso é **condição necessária, não suficiente**: a audience aberta remove o bloqueio de quem pode
receber o veredito, mas quem compõe e assina a decisão continua sendo o próprio consumidor (`D45-2-bis`,
`ADR-0045:36`) — o GenDecisions ainda precisaria de código real que chame o PDP, monte o payload e use
`AssinadorDeDecisao` para compor e assinar; a `ADR-0045:72` mantém essas lacunas do lado do consumidor
como pré-condição, e
este repositório não decidiu nem implementou nada disso (nenhum código existe no GenDecisions). **O
que isso não fecha, pelo dissenso registrado acima:** nenhuma evidência de que o PDP do GenCore0 avalia
as restrições simbólicas que a V4 atribui ao Motor Neurosimbólico (`C_simbolico`, regras, sandbox) — a
audience aberta prova quem pode receber o veredito, não o que o veredito em si cobre. A matriz V4 →
contrato do GenCore0 → evidência, que o Revisor apontou como próximo fechamento concreto, continua não
feita. **Novo gatilho de revisão:** reavaliar quando essa matriz existir, ou quando o GenDecisions
tiver código real integrando com `DecisaoAssinadaDoPdp` (ainda inexistente neste repositório).

Casos e desfecho:

- GenDecisions precisa autorizar quem pode pedir ou gravar uma decisão → consulta o GenCore0 (PDP),
  síncrono.
- GenDecisions precisa de evidência, grafo ou precedentes → consulta o GenAKLmm, síncrono; nunca
  acessa dado bruto sem o motor de regras do GenAKLmm (fronteira do documento-fonte §3.4).
- GenDecisions precisa sintetizar o Decision Memo ou fazer qualquer chamada de modelo → sempre via
  GenLLMGwy, nunca direto (documento-fonte §17 e Anti-padrão 7 do §30).
- O Passo 9 chega: GenDecisions chama o Record API do GenAKLmm com o Evento de Decisão → GenAKLmm
  grava o nó no seu próprio grafo/Postgres e, na mesma transação, grava a linha de outbox que o
  relay dele emite ao GenEvent-Fabric. GenDecisions não participa dessa emissão.
- A chamada ao Record API do GenAKLmm falha ou GenAKLmm está indisponível → GenDecisions trata como
  estado `indisponível` (`docs/specs/gendecisions.md` §5); não presume que o registro ocorreu, não
  segue para qualquer emissão própria.
- O resultado real de uma decisão chega depois (comparação previsto × real) → GenDecisions chama de
  novo o Record API do GenAKLmm para atualizar o Evento de Decisão existente; é o GenAKLmm, de novo,
  quem decide se essa atualização gera uma segunda emissão ao Event Fabric, pelo mesmo mecanismo de
  outbox próprio.
- Alguém pede ao GenDecisions para decidir consultando o Event Fabric em tempo real (leitura síncrona
  do barramento) → recusado; "O barramento não transporta ordens: transporta **fatos que já
  aconteceram**" (`mce-arquitetura-tres-planos-design.md` §3, citação literal).
- O GenCorpChat quer exibir o Memo → consome uma API do GenDecisions (contrato ainda a publicar); o
  GenDecisions não importa nem depende do GenCorpChat.
- GenDecisions precisa de verificação simbólica/compliance gate antes de decidir ou de registrar
  (Motor Neurosimbólico/MCE Verify da V4) → pelo adendo de 2026-11-24, essa função é tratada como
  parte do escopo do GenCore0 (PDP); não há chamada separada a um "Verify" distinto. O caminho (a) —
  `ADR-0045` emendada, audience de `DecisaoAssinadaDoPdp` incluindo `gendecisions` — foi implementado
  em 2026-11-27 (`GenCore0` commit `d79bb561`), mas isso resolve só a representação/verificação
  portátil de um veredito do PDP já tomado, não prova que as restrições simbólicas da V4 são avaliadas
  (ver Reconciliação acima). O caminho (b) — camada `PdpPort` própria sob `ADR-0026` §2.11 — continua
  não implementado. Nenhum código de integração existe neste repositório para nenhum dos dois.

## Alternativas consideradas

- GenDecisions como parte do Application Core do GenMCE: rejeitada — falha o teste da dependência da
  ADR-081 (o Core nunca importa módulo funcional) e o teste do valor (decidir não é capacidade
  universal a todos os módulos, é um resultado de negócio específico de quem a usa).
- GenEvent-Fabric como dependência síncrona plena, consultado também para decidir (não só para
  receber um fato depois do registro): rejeitada — viola a regra do próprio MCE ("o barramento não
  transporta ordens"), introduziria acoplamento síncrono a um componente desenhado para ser
  assíncrono (ADR-084), e quebraria a reprodutibilidade de uma decisão (o Event Fabric não é fonte de
  verdade auditável como o GenAKLmm).
- **GenDecisions emite o fato ele mesmo, com outbox e banco próprios** (a alternativa real que faltava
  na primeira versão desta ADR, apontada pela homologação de 2026-11-21): rejeitada — exigiria que
  GenDecisions mantivesse uma segunda cópia do estado "Evento de Decisão registrado" no seu próprio
  Postgres, só para ter uma transação local da qual emitir; isso duplica a fonte de verdade que já é
  do GenAKLmm (viola "uma regra de negócio, um dono") e cria risco real de inconsistência entre os
  dois bancos (GenDecisions grava e emite, mas a escrita real no grafo do GenAKLmm falha depois, ou
  vice-versa) sem nenhum ganho — o GenAKLmm já está na posição certa para cumprir a garantia de
  "mesma transação" porque é ele quem possui o Postgres onde o nó é escrito.
- GenCorpChat como dependência direta do GenDecisions: rejeitada — inverteria a relação inferida do
  documento-fonte (quem consome o Memo é o GenCorpChat, não o contrário) e criaria um ciclo de
  dependência entre os dois módulos.

## Consequências

O que muda: GenDecisions ganha fronteira de dependências explícita e mais simples do que a versão
anterior desta ADR propunha — ele nunca implementa nada relacionado a outbox ou Event Fabric, porque
essa responsabilidade pertence inteiramente ao GenAKLmm. Isso reduz a superfície de implementação do
GenDecisions (menos um componente a construir) e move a complexidade de emissão para quem já deveria
tê-la (o dono do dado). O que não muda: nenhum dos três módulos de dependência precisa alterar seu
contrato formal hoje para o que esta ADR decide (Passo 9/outbox). **Correção de 2026-11-26 (achado
R2-A01 da homologação independente):** a frase anterior aqui dizia "nenhum contrato de GenCore0 ou
GenAKLmm existe ainda" — falso, e já contradizia o adendo de 2026-11-24 no mesmo arquivo. O GenCore0
tem um contrato de PDP publicado e aceito (`PdpEmCamadas`, `ADR-0026`) como biblioteca Python; o
GenAKLmm é um serviço real em produção interna (API web, MCP). O que de fato não existe, para nenhum
dos dois, é um contrato HTTP/OpenAPI nomeado para consumo pelo GenDecisions — nem "Record API" do
GenAKLmm, nem um "Verify"/"autorização" do GenCore0 sob esse formato; o GenLLMGwy já publica
`docs/genllmgwy/openapi-v1-baseline.json`; a arquitetura de três planos do MCE permanece intacta.
Custo: isso exige que o **Record API do GenAKLmm**, quando publicado, já contemple internamente a
semântica de outbox para o nó "Evento de Decisão" — uma exigência nova sobre o contrato do GenAKLmm
que esta ADR registra, mas não pode impor (pendência cross-projeto, registrada em
`docs/specs/gendecisions.md` §13). O que se perde: nada de funcional — a versão anterior desta ADR já
estava descrevendo um mecanismo que não era realizável; esta versão troca uma promessa impossível por
uma real. Gatilho de revisão nomeado: se o GenAKLmm decidir que não quer ser o dono da emissão ao
Event Fabric para este caso, esta ADR deve ser revista antes de qualquer implementação do Passo 9.

## Fontes e data da pesquisa

- `GenCorpChat/docs/sources/mce/mce-arquitetura-tres-planos-design.md`, lido integralmente em 2026-11-19 e 2026-11-21.
- `GenCorpChat/docs/sources/mce/adrs/ADR-081-fronteira-entre-application-core-data-layer-e-modulo-funcional.md`, lida integralmente em 2026-11-19 e 2026-11-21 (caminho corrigido em 2026-11-21; a versão anterior citava só "GenCorpChat", sem o caminho completo).
- `GenCorpChat/docs/sources/mce/adrs/ADR-084-reconciliacao-do-barramento-redis-streams-e-scheduler-rabbitmq-outbox-e-o-barramento.md`, lida integralmente em 2026-11-19 e 2026-11-21 (caminho corrigido em 2026-11-21); confirma, em 2026-11-21, que a garantia de "mesma transação" do outbox "é de transação no Postgres, não de mensageria" e que "toda escrita em outbox ocorre dentro da transação que altera a tabela de estado correspondente" — a base do item 3 da Decisão.
- `GenMCE/COMPOSICAO-CANONICA.md` revisão 3 (incluindo os invariantes 1-3 da seção 1) e `GenMCE/decisoes/DP-001-gendecisions-modulo-de-uso-9.md`, consultados em 2026-11-19 e 2026-11-21.
- `GenMCE/GLOSSARIO-CANONICO.md`, consultado em 2026-11-21, para confirmar que "GenCore0/1/2" são os três projetos atuais do núcleo — "GenCore" sozinho não é nome canônico.
- `GenCorpChat/docs/decisoes/DP-001-adocao-parcial-documento-v3.md`, com a seção de reconciliação, consultado em 2026-11-19.
- Documento-fonte `GenAKLmm-GenCorpChat-GenDecisions-Documento-Final-V3.docx`, Parte E (§21-23), §3.4, §17, §29 e §30, lido integralmente em 2026-11-19 (SHA-256 e2242bd79b7ea5cef42325249202ed05fde5a9f000fa39015e6e10b015116d29).
- `docs/genllmgwy/openapi-v1-baseline.json` (GenLLMGwy), verificado em 2026-11-19 como o único contrato **HTTP/OpenAPI** já publicado dos três módulos de dependência (correção de 2026-11-26, achado R3-A01: a redação anterior, "o único contrato já publicado", sem qualificar o formato, era falsa desde 2026-11-19 — o GenCore0 já tinha `v0.1.0` taggeada em 09/11 com `PdpEmCamadas` público; ver adendo e Consequências acima para o contrato de biblioteca do GenCore0 e o serviço real do GenAKLmm).
- `docs/sources/documento-final-v4/` (GenDecisions), recapturado em 2026-11-22 (Parte H, §§31-35, base do adendo de 2026-11-24), SHA-256 `fb16fb4602e61044b10bd017c80e0891457cf7738298ba5ee78c1349a11d1260`.
- `GenAKLmm/adr/0057-motor-neurosimbolico-mce-supersessao-parcial-adr036-e-adr018.md`, Aceita em 2026-11-22, consultada em 2026-11-24 para o adendo.
- `GenCore0` (`/Users/wduarte/Projetos DEV/GenCore0`), verificado em 2026-11-24, 2026-11-26 e 2026-11-27: tags `v0.1.0`/`v0.1.1`/`v0.2.0` (esta última criada 2026-11-24 20:40:38) e `v0.3.0` (2026-11-26 18:32:27, DLP/classificação/egress — não altera `decisao_assinada.py` nem a audience), `docs/adrs/ADR-0026-pdp-em-camadas.md` (`PdpEmCamadas`, inclui §2.11 sobre `PdpPort` de terceiros desde commit `5c283dbe`), `docs/adrs/ADR-0024-superficie-de-integracao.md` ("só biblioteca"), `docs/adrs/ADR-0045-...md` (D45-2 e, desde 27/11, `D45-2-bis`), `docs/INTEGRACAO.md` §2, `src/gencore/decisao_assinada.py`.
- `GenCore0`, commit `d79bb5612f86a41dbc4efa54194d561617fd9cce` (2026-11-27 00:42:52, "feat(decisao-assinada): abre audience para genworkflow e gendecisions"), verificado diretamente em 2026-11-27: `AUDIENCES_DA_DECISAO` passou de `{gencore1, genllmgwy}` para `{gencore1, genllmgwy, genworkflow, gendecisions}`; HEAD do GenCore0 avançou para `58fdf617` depois desse commit, com mudanças só em documentos de conformidade/inventário, sem tocar `decisao_assinada.py` de novo.
- Segunda consulta ao Arquiteto Revisor Gen* MCE via agent-bridge (sessão Codex `01a1fd98...`) e ao GenCore0/GenCore1/GenCore2 diretamente (sessões peer nativas), em 2026-11-27 — base da Reconciliação registrada no adendo acima.
- Consulta original ao Arquiteto Revisor Gen* MCE via agent-bridge (sessão Codex `01a1fd98...`), realizada entre 2026-11-22 e 2026-11-24 nesta mesma sessão de trabalho do GenDecisions — base do dissenso registrado no adendo.

## Parecer externo

Situação: pendente
A skill `arquiteto-produtos-mind` (§5) diz que, até existir uma regra do owner sobre quais classes de
decisão exigem parecer externo obrigatório, decisão de impacto pesado deve ser "tratada como decisão
pesada e pedir orientação" — não assumir dispensa silenciosamente. A versão anterior desta ADR tratou
a ausência de regra como "não obrigatório", o que a homologação de 2026-11-21 corretamente apontou
como inconsistente com essa instrução. Correção: situação marcada como `pendente`; a causa é que esta
ADR ainda não pediu orientação explícita do owner sobre a necessidade de parecer externo para esta
classe de decisão (fronteira de dependências de um módulo funcional, impacto pesado). Essa orientação
fica pendente, junto da aprovação do owner.

Nota (2026-11-24): o owner decidiu um ponto específico (adendo Motor Neurosimbólico/MCE Verify) sem
que isso resolva esta pendência mais ampla — "parecer externo" aqui se refere a uma orientação sobre
a necessidade de revisão externa formal da ADR como um todo, questão distinta e ainda sem resposta.

## Homologação rasa

Obrigatória em toda ADR. Homologador: modelo diferente do arquiteto que escreveu esta ADR.

Histórico: homologação de 2026-11-21 sobre o conteúdo de hash `6a901e8ebf0b` (versão anterior desta
ADR) devolveu **RETER**, com 5 bloqueadores (mecanismo de "mesma transação" irrealizável; emissão ao
Event Fabric não marcada como derivação; alternativa real ausente; nome "GenCore" não canônico; casos
de falha parcial ausentes) e observações de fidelidade às fontes (citação não literal, caminhos
incompletos, inferência apresentada como citação direta, situação de parecer externo mal rotulada).
Todos os 5 bloqueadores e as observações de fidelidade foram corrigidos nesta revisão — ver
comentário de revisão no topo do arquivo.

Segunda rodada, 2026-11-24, sobre o adendo Motor Neurosimbólico/MCE Verify: **RETER**, 1 achado ALTO
(premissa factual errada sobre contrato do GenCore0) e 7 achados MÉDIOS (consistência interna:
cabeçalho, Fontes, Parecer externo, Casos e desfecho, rastreabilidade em `docs/specs/gendecisions.md`,
citação da ADR-0057, e `docs/design.md:7-8` descrevendo esta ADR como "decisão arquitetural aceita"
enquanto ela está em `Proposta`). Parecer: `docs/despachos/VEREDITO-ADR-0001-0002-2026-11-24.md`.

Terceira rodada, 2026-11-26 (`docs/despachos/VEREDITO-ADR-0001-0002-2026-11-26-RODADA2.md`):
**RETER**, 2 achados ALTO (R2-A01: premissa factual sobre contrato do GenCore0 repetida na seção
Consequências; R2-A02: gatilho de revisão do adendo já disparado, audience fechada não registrada) e
achados BAIXO (caminho da ADR-0026; contradição "pronta para RED"/"draft").

Quarta rodada, 2026-11-26 (`docs/despachos/VEREDITO-ADR-0001-2026-11-26-RODADA4.md`): **RETER** de
novo — a correção da rodada 3 consertou a ocorrência citada, não a classe inteira do erro (mesmo
padrão já visto na rodada 2→3). Achado ALTO novo (**R3-A01**): a seção Fontes (então linha 189) ainda
dizia "o único contrato já publicado", sem qualificar formato — falso desde 2026-11-19, já que o
GenCore0 tinha `v0.1.0` taggeada desde 09/11. A seção de Homologação também alegava "corrigido" sem
essa verificação. Achado MÉDIO (**R3-M01**): `docs/specs/gendecisions.md` descrevia
`DecisaoAssinadaDoPdp` como "em desenvolvimento" sem citar a audience fechada nem a alternativa
`ADR-0026` §2.11. Achado MÉDIO novo, introduzido pela própria correção da rodada 3 (**R3-M02**):
`README.md`, `PRODUCT.md`, `docs/quality.md` e a tabela §3 da spec passaram a atribuir aos donos do
GenCore0 a publicação de um contrato HTTP/OpenAPI de autorização — contradiz a `ADR-0024` do próprio
GenCore0 ("só biblioteca"). Achados BAIXO: referência a um gatilho removido (R3-B01); `docs/design.md`
sem o mesmo ajuste (R3-B02); `PRODUCT.md` com contagem de cenários desatualizada e alegando veredito
"não recebido" quando já havia 3 pareceres (R3-B03); contradição "pronta para RED" ainda presente,
só a palavra "draft" tinha saído (R3-B04); mesma ambiguidade de formato em `gendecisions.md:109-110`
(R3-B05).

Correção desta revisão (2026-11-26, pós-rodada 4): todos os achados acima corrigidos, desta vez por
varredura de classe, não só pela linha citada. Evidência da varredura, reproduzida depois das
correções:

```
grep -rn -i -E "único contrato|nenhum contrato|em desenvolvimento|ainda não (existe|publicou)" \
  adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources
```

Resultado: só ocorrências narrativas sobre a própria correção (ex.: "a redação anterior... afirmava")
e menções a pendências não relacionadas (GenCore1/GenCore2, código ainda inexistente) — nenhuma
repetição da premissa factual corrigida.

Quinta rodada, 2026-11-26 (`docs/despachos/VEREDITO-ADR-0001-2026-11-26-RODADA5.md`): **RETER**, sem
achado ALTO. A classe do R3-A01/R3-M01 (premissa de "nenhum contrato existe") foi confirmada fechada.
Mas o regex da rodada 4 cobria só essa classe — uma classe **irmã e distinta** (atribuir aos donos do
GenCore0 a publicação futura de um contrato HTTP/OpenAPI de autorização, contradizendo a própria
`ADR-0024` do GenCore0, "só biblioteca") sobrevivia em 5 pontos que o regex não alcançava (**R4-M01**,
MÉDIO): `adr/0001` (Casos e desfecho), `PRODUCT.md` (Out of scope e Next delivery), `gendecisions.md`
§7 e **§11** (não §13 — corrigido abaixo, era erro de citação desta própria ADR), `design.md` (Passo 9
e Anti-padrão 11). Achados BAIXO: referência a um gatilho já reescrito (R4-B01); contagem de pareceres
desatualizada (R4-B02); descrição da varredura anterior mais forte do que ela sustentava (R4-B03); tag
`v0.3.0` do GenCore0 não citada (R4-B04); linguagem residual "contratos a verificar" (R4-B05).

Correção pós-rodada 5 (2026-11-26, com aprovação explícita do usuário para prosseguir depois de 5
rodadas sem HOMOLOGAR — ver `homologacao-limite-de-rodadas.md`): as duas classes varridas juntas,
achados R4-M01 (5 pontos) e BAIXO da rodada 5 corrigidos. Evidência completa (os dois regex rodados,
antes e depois da correção) registrada no próprio parecer da rodada 6
(`docs/despachos/VEREDITO-ADR-0001-2026-11-26-RODADA6.md`), não reproduzida aqui para não inflar esta
seção (achado R6-B01 da rodada 7: esta nota antes ficava truncada, sem apontar onde a evidência está).

Sexta rodada, 2026-11-26 (`docs/despachos/VEREDITO-ADR-0001-2026-11-26-RODADA6.md`): **RETER**, sem
ALTO. **R5-M01 (MÉDIO):** a correção pós-rodada 5 citou "§7 e §13" em vez de "§7 e §11" (o próprio erro
de citação acima, agora corrigido) — por isso o ponto real, `gendecisions.md` §11, nunca foi alcançado,
e esta ADR alegava "todos os pontos... corrigidos" sem isso ser verdade. Achados BAIXO: **R5-B01**
(`PRODUCT.md` atribuía "só biblioteca" à `ADR-0026` em vez de à `ADR-0024`); **R5-B03** (este parecer
cita o mesmo arquivo `RODADA2.md` ora como "rodada 2" ora como "Terceira rodada" — ambos corretos,
rodada 2 é sobre o adendo e "terceira" conta a história completa desde 21/11, mas a mistura confunde);
**R5-B04** (redação de "Casos e desfecho" podia sugerir um Verify separado após percorrer um caminho,
quando os dois ficam dentro do próprio PDP). Confirmado também: nenhuma mudança no GenCore0 desde a
rodada 4 (HEAD `532eb29a`); todos os fatos já registrados sobre tags/ADRs continuam corretos.

Correção desta revisão (2026-11-26, pós-rodada 6): `gendecisions.md` §11 corrigido (não mais "pelos
donos externos"); `PRODUCT.md` ADR-0026→ADR-0024 corrigido, e a linha "contratos... ainda a verificar"
distingue GenAKLmm (pendente) de GenLLMGwy (já publicado); `docs/architecture.md` §3 (fora do escopo
formal da rodada 6, mas mesma classe, achado R3-B05 nunca fechado ali) também corrigido para o mesmo
padrão de dois caminhos. Evidência — regex literal sugerido pela rodada 5, reproduzido depois da
correção:

```
grep -rn -i -E "GenCore0 (ainda não |não )?publica|donos? (desses|do GenCore0|externos)|autorização \(GenCore0\)|contratos de GenCore0" \
  adr/ docs/ README.md PRODUCT.md --exclude-dir=despachos --exclude-dir=sources
```

Resultado: só narrativa desta própria seção e duas negações explícitas ("não é bloqueio externo", "não
é certo que os donos... venham a") — nenhuma atribuição indevida restante.

Sétima rodada, 2026-11-26 (`docs/despachos/VEREDITO-ADR-0001-2026-11-26-RODADA7.md`): **HOMOLOGAR**.
Os dois critérios da rodada 6 (`gendecisions.md` §11 corrigido; registro com "§7 e §11" e os três regex)
foram confirmados linha a linha, com os três regex reproduzidos de novo pelo próprio homologador — a
classe inteira (premissa de inexistência de contrato + atribuição indevida ao GenCore0) está fechada.
GenCore0 conferido pela quarta vez consecutiva sem mudança (HEAD `532eb29a`). Achados remanescentes,
todos BAIXO e explicitamente não-bloqueantes: R6-B01 (parágrafo truncado acima, corrigido nesta
revisão); R6-B02 (o pedido desta rodada presumia três regex registrados, a ADR registra dois — o da
coordenadora/rodada 5 tinha sido removido num corte anterior; não é achado contra a ADR); R6-B03
(`PRODUCT.md` com contagem de rodadas desatualizada, corrigido nesta revisão); residuais aceitos em
rodadas anteriores (R5-B02, R5-B04, R3-B06) permanecem, por não bloquearem o veredito de conteúdo.
Hash verificado pelo próprio homologador com `lint_adr.py --hash`: `72d8eda4649e`.

Este veredito cobre só o conteúdo técnico da ADR — não substitui a aprovação do owner (cabeçalho,
ainda `pendente`) nem resolve a situação do `Parecer externo` acima (ainda `pendente`).

**Reabertura de 2026-11-27:** o conteúdo mudou depois do HOMOLOGAR da rodada 7 por dois motivos
substantivos: (1) a reconciliação do Arquiteto Revisor corrigiu a imprecisão de que os caminhos (a)/(b)
seriam alternativas equivalentes/excludentes; (2) o caminho (a) foi de fato implementado pelo GenCore0
(commit `d79bb561`).

Oitava rodada, 2026-11-27 (`docs/despachos/VEREDITO-ADR-0001-2026-11-28-RODADA8.md`): **RETER**. O
núcleo factual estava certo (commit, audience, `D45-2-bis`, a reconciliação) — o problema foi
propagação, de novo: a "Atualização — caminho (a) implementado" ficou isolada em parágrafos novos, e o
resto do documento (Casos e desfecho, Fontes, `docs/specs/gendecisions.md` §7/§13,
`docs/architecture.md`, `docs/design.md`, `PRODUCT.md`) continuou afirmando "nenhum dos dois caminhos"
ou implicando que abrir a audience já bastava — dois erros opostos em lugares diferentes. Achados
MÉDIO: Casos e desfecho desatualizado (corrigido); Fontes sem registrar o commit/consulta de 27/11
(corrigido); §13 com dois critérios de fechamento incompatíveis no mesmo item (corrigido — critério
único); ":139-140" sugeria que abrir a audience já bastava para "obter" a decisão assinada, quando
`ADR-0045:72`/`D45-2-bis` deixam claro que compor e assinar continua sendo responsabilidade do próprio
consumidor (corrigido — reformulado como condição necessária, não suficiente). Achados BAIXO: citação
de `:225` entre aspas sem ser literal (corrigido, marcado como paráfrase); nota de reabertura citando
um gatilho já removido e hash desatualizado (este parágrafo, reescrito); erro de digitação; data errada
em `gendecisions.md` (27/11, não 28/11); gatilho original não marcado como superado (corrigido).

Evidência de varredura de classe, reproduzida depois das correções: os regex das rodadas 4, 5 e 6
(premissa "nenhum contrato existe" / atribuição indevida ao GenCore0) continuam sem repetição; grep
novo para a classe desta rodada (`"nenhum dos dois (caminhos|mecanismos)"`, `"já pode,? tecnicamente"`,
`"um ou outro"`) não encontra nenhuma ocorrência fora desta própria narrativa. `lint_adr.py`/`lint_spec.py`
saem 0. Hash do conteúdo após esta correção: `0e55035efe85`.

Nona rodada, 2026-11-27 (`docs/despachos/VEREDITO-ADR-0001-2026-11-28-RODADA9.md`): **RETER**, 3 MÉDIO,
sem ALTO. Hash conferido bateu (`0e55035efe85`). Causa raiz nomeada pelo próprio homologador: terceira
vez que o regex de varredura registrado é mais estreito que a classe real do erro — a rodada 8 citou
as linhas por número, mas o regex só pegava duas das três frases-irmãs. Achados: `docs/design.md`
(parágrafo do Passo 9, nunca tocado — corrigido); `PRODUCT.md` (Constraints, "ainda não foi escolhido"
— corrigido); `docs/specs/gendecisions.md` §11 (terceira ocorrência da classe, nunca citada antes nesta
auditoria — corrigida). BAIXO: `VerificadorDeDecisao`→`AssinadorDeDecisao` (quem assina, não quem
verifica); "ver Reconciliação abaixo"→"acima"; data da rodada 8 corrigida (27/11, não 28/11); claim de
"nenhuma ocorrência" de neurosimbólico/Verify no GenCore0 qualificado (existe citação textual na
`D45-2-bis`, não implementação); sem mudança no GenCore0 (HEAD `58fdf617` seguiu igual). **Desta vez a
varredura não usou regex novo — foi exaustiva por construção:** todas as 25 linhas do repositório
citando `ADR-0045` ou `PdpPort` (fora de `despachos/`) foram lidas uma a uma depois da correção; todas
seguem mencionando o tema de forma factualmente correta, nenhuma repete a classe de erro das rodadas
8/9. Acrescentada também uma síntese de "Estado vigente" no topo do adendo (pedida desde a rodada 6),
pra quem não quiser atravessar o histórico datado inteiro. Hash do conteúdo após esta correção:
`4a247f4ce038`.

Décima rodada, 2026-11-27: **HOMOLOGAR**. Hash conferido bateu (`4a247f4ce038`), zero achado ALTO ou
MÉDIO. 4 BAIXO não-bloqueantes, aceitos como residuais e corrigidos fora do conteúdo hasheado nesta
mesma passagem (não reabrem o hash): data "2026-11-28"→"2026-11-27" na linha da Nona rodada acima;
contagem da varredura exaustiva "23 linhas / 17 corretas"→"25 linhas, todas corretas" (confirmado por
`grep` independente); `PRODUCT.md` (Next delivery) ainda citava "7 rodadas... 6 seguintes" — corrigido
para "10 rodadas... 9 seguintes"; `README.md` ainda dizia a Parte H "ainda não incorporada às specs" —
corrigido para refletir a incorporação já feita (anti-padrões 11/12, cenários C12/C13, campo 11 do
Decision Memo, adendo desta ADR). Nenhum dos 4 toca Contexto/Decisão/Alternativas/Consequências/Fontes
desta ADR — hash permanece `4a247f4ce038`.

Conteúdo homologado: 4a247f4ce038

Veredito: HOMOLOGAR
