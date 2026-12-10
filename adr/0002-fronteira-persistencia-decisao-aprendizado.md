# ADR-0002 — Fronteira entre persistência decisória, Evento de Decisão e aprendizado

**Status:** Proposta
**Data:** 2026-11-21
**Origem:** técnica
**Impacto:** pesado
**Aprovação do owner:** pendente

## Contexto

O owner esclareceu que decisões e aprendizados são produzidos e persistidos no GenCore1/GenCore2, e que decisões também podem gerar aprendizado de ML autocorrigido e persistido. A ADR-0001 e `docs/design.md` atribuem ao GenAKLmm a persistência do nó `Evento de Decisão`, por seu Record API e outbox próprio. Esses enunciados só entram em conflito se forem tratados como a mesma entidade ou como a mesma autoridade de persistência.

Os artefatos consultados não publicam contratos bilaterais que definam entidades, APIs, identificadores, sequência de gravação ou sincronização entre GenDecisions, GenCore1, GenCore2 e GenAKLmm para esse fluxo. O `PRODUCT.md` do GenCore2 ainda lista stack e persistência como pendentes. Portanto esta ADR não presume tais contratos.

A V4 do documento-fonte (recapturada em 2026-11-22, `docs/sources/documento-final-v4/`), não consultada na primeira versão desta ADR, descreve o Passo 9 como "Registrar e aprender: Gravar decisão e resultado esperado como Evento de Decisão no GenAKLmm, com prova. Quando resultado real chegar, comparar previsto versus real e atualizar aprendizado neural e regras simbólicas" (`trecho-parte-e-secoes-21-23.md`). Essa frase não distingue, no documento-fonte, se "atualizar aprendizado neural e regras simbólicas" é algo que acontece dentro do próprio nó do GenAKLmm ou se é o aprendizado autocorrigido do GenCore2 referido acima — o documento-fonte não usa a terminologia GenCore1/GenCore2 em lugar nenhum. Esta ADR não resolve essa ambiguidade; trata como mais uma instância do mesmo fluxo de feedback sem contrato de integração definido (ver Consequências).

## Decisão

1. Tratar como responsabilidades distintas, conforme o esclarecimento do owner: GenCore1/GenCore2 persistem os estados decisórios e de aprendizado que pertencem aos seus próprios domínios; GenAKLmm persiste o nó analítico/evidencial `Evento de Decisão` no seu grafo. A existência do nó no GenAKLmm não o torna registro canônico dos estados internos dos Cores.
2. Manter, no escopo atual, as únicas dependências diretas síncronas do GenDecisions: GenCore0, GenAKLmm e GenLLMGwy. O Passo 9 continua chamando o Record API do GenAKLmm para o `Evento de Decisão`; o GenAKLmm permanece responsável por sua própria gravação e emissão ao GenEvent-Fabric via seu outbox.
3. Não adicionar chamadas síncronas do GenDecisions ao GenCore1 ou GenCore2, nem definir uma integração assíncrona entre eles, até que os owners publiquem contratos para o fluxo. A presença de GenCore1/GenCore2 na composição do GenMCE e a persistência de seus próprios estados não constituem, por si sós, dependência de execução do GenDecisions.
4. Não especificar nesta ADR campos, IDs de correlação, payloads, garantias de entrega ou protocolo para relacionar o `Evento de Decisão` a registros do GenCore1/GenCore2. Se os contratos futuros exigirem essa relação, ela será decidida bilateralmente antes da implementação.

## Alternativas consideradas

- Transferir para GenCore1/GenCore2 a persistência do `Evento de Decisão` e deixar o GenAKLmm apenas com evidências/grafo: rejeitada por conflitar com a fronteira de escrita já proposta na ADR-0001 e por não haver contrato publicado que transfira esse ownership.
- Manter o GenAKLmm como persistidor do evento e adicionar dependências síncronas GenCore1/GenCore2 ao GenDecisions: rejeitada por impor integrações e APIs ainda não publicadas e ampliar sem evidência a superfície de dependências.
- Tratar todas as gravações como cópias da mesma decisão: rejeitada porque mistura autoridades e estados de domínios diferentes; os contratos futuros devem definir relações sem duplicar a autoridade de cada owner.

## Consequências

- A ADR-0001 pode manter GenAKLmm como owner do registro `Evento de Decisão`, mas deve deixar explícito que isso não substitui as persistências próprias de GenCore1/GenCore2.
- `docs/design.md` deve distinguir o Decision Memo/recomendação analítica, o registro do evento no grafo do GenAKLmm e os estados de decisão/aprendizado pertencentes aos Cores; não deve descrever integração direta com GenCore1/GenCore2 como existente.
- O fluxo de feedback de resultado real para aprendizado autocorrigido continua sem contrato de integração definido. A existência desse comportamento no nível de produto não determina seu protocolo nem torna o GenDecisions responsável por gravar o aprendizado no GenCore2.
- Revisar esta decisão quando GenCore1, GenCore2 ou GenAKLmm publicarem contratos que definam ownership, referência entre registros e fluxo de feedback.

## Fontes e data da pesquisa

- Esclarecimento do owner encaminhado nesta consulta, 2026-11-21.
- `adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md`, consultada em 2026-11-21.
- `docs/design.md`, `docs/architecture.md`, `PRODUCT.md` e `AGENTS.md` do GenDecisions, consultados em 2026-11-21.
- `PRODUCT.md` do GenCore2 e documentação de fronteiras do GenCore1, consultados em 2026-11-21; sem contrato bilateral localizado para este fluxo.
- `docs/sources/documento-final-v4/trecho-parte-e-secoes-21-23.md` (GenDecisions, recapturado em 2026-11-22), consultado em 2026-11-24 para a frase do Passo 9 sobre "atualizar aprendizado neural e regras simbólicas".

## Parecer externo

Situação: pendente
Parecer externo sobre ownership dos registros e integração futura ainda não recebido.

## Homologação rasa

Homologação independente em 2026-11-24: **PENDENTE**, 2 lacunas corrigíveis (sem contradição) — (1)
faltava, na ADR-0001, o texto explícito de que o registro no GenAKLmm não substitui as persistências
do GenCore1/GenCore2 (corrigido em `adr/0001-...md`, item 3); (2) a V4 não tinha sido confrontada com
a frase do Passo 9 sobre "atualizar aprendizado neural e regras simbólicas" (corrigido acima, em
Contexto). Parecer: `docs/despachos/VEREDITO-ADR-0001-0002-2026-11-24.md`.

Segunda rodada, 2026-11-26 (`docs/despachos/VEREDITO-ADR-0001-0002-2026-11-26-RODADA2.md`):
**HOMOLOGAR** o conteúdo desta ADR — as 2 lacunas da rodada anterior foram confirmadas corrigidas, sem
achado novo. Este veredito cobre só o conteúdo técnico; não substitui a aprovação do owner, que
continua `pendente` no cabeçalho.

Conteúdo homologado: ceb0cbbf9096

Veredito: HOMOLOGAR
