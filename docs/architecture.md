# Arquitetura do GenDecisions

Este documento descreve onde o GenDecisions se encaixa no ecossistema Gen* e por quê. É arquitetura
planejada, não implementação comprovada (nenhum código existe neste commit) — ver `docs/quality.md`
para o que "pronto" significa nesta fase, e `adr/0001-...md` para a decisão formal e suas fontes.

## 1. Identidade

GenDecisions é módulo de uso #9 do GenMCE, standalone (`GenMCE/COMPOSICAO-CANONICA.md`, revisão 3,
`DP-001`). Definição oficial (documento-fonte, §3.4): "processo em que, de forma científica e
sistemática, se usa Advanced Data Science para conduzir decisões específicas, com base em informação
proprietária e governada do GenAKLmm, produzindo previsões, projeções e, por fim, decisões melhores,
governadas, compliant e em nível de ML."

Fronteira declarada pelo próprio documento-fonte (§3.4): "Ele nunca acessa dado bruto sem motor de
regras. Ele nunca usa informação externa sem rótulo e validação. Ele nunca decide sem Objeto de
Decisão, alternativas, evidência e Memo."

## 2. Módulo funcional, não Core

A arquitetura de três planos do MCE original (`GenCorpChat/docs/sources/mce/mce-arquitetura-tres-planos-design.md`)
e a `ADR-081` (fronteira entre Application Core, Data Layer e módulo funcional) definem dois testes
para classificar um componente:

- **Teste do valor:** entregue sozinho, o componente já produz resultado de negócio?
- **Teste da dependência:** o Core nunca importa módulo funcional.

GenDecisions passa o teste do valor: entregue sozinho, devolve um Decision Memo com recomendação,
valor esperado e evidências — já é um resultado de negócio completo, não uma capacidade genérica que
todo módulo precisa. Por isso é módulo funcional, não parte do Application Core do GenMCE.

## 3. Dependências diretas síncronas

Três, e só três (`adr/0001-...md`):

| Dependência | Para quê | Síncrono? |
|---|---|---|
| **GenCore0** | Identidade, tenancy, autorização (PDP) — quem pode pedir ou gravar uma decisão. GenCore0, não "GenCore" genérico: é a camada sempre presente (invariante 1 da composição canônica); GenCore1/2 são especializações (LLM/BYOM; GenAKLmm/BYOC) sem relação direta com essa autorização. Por decisão do owner (2026-11-24, `adr/0001-...md` adendo), também cobre a função de verificação simbólica/compliance que a V4 do documento-fonte atribui a um "Motor Neurosimbólico" separado — decisão contra a recomendação do Arquiteto Revisor Gen* MCE. A audience de `DecisaoAssinadaDoPdp` do GenCore0 já foi ampliada para incluir `gendecisions` (2026-11-27, commit `d79bb561`) — condição necessária, não suficiente: isso resolve representação/verificação portátil de um veredito, não prova que as restrições simbólicas da V4 são avaliadas. Cobertura efetiva segue dependendo de uma matriz V4→contrato→evidência e de código real de integração, nenhum dos dois existente (`docs/specs/gendecisions.md` §13) | Sim |
| **GenAKLmm** | Evidência governada, grafo, precedentes de decisões passadas, armazenamento do Evento de Decisão | Sim |
| **GenLLMGwy** | Único caminho para qualquer chamada de modelo — síntese do Decision Memo, extração, classificação | Sim |

Nenhuma outra dependência síncrona. Em particular:

- **Não há dependência direta do MCE original**, de RabbitMQ ou Redis.
- **GenCorpChat não é dependência** — a relação é inversa (inferência a partir do documento-fonte
  §29, que agrupa o chat do GenCorpChat e o Decision Memo sob "Experiência", sem afirmar literalmente
  quem consome quem): o GenCorpChat consome o Decision Memo do GenDecisions, o GenDecisions nunca lê
  nem chama o GenCorpChat.

## 4. GenEvent-Fabric: GenDecisions nunca o toca, direto ou indireto

**Correção de 2026-11-21:** a versão anterior desta seção dizia que o próprio GenDecisions emitia o
fato "na mesma transação do registro" no GenAKLmm. Isso é irrealizável — GenDecisions e GenAKLmm são
projetos diferentes, com bancos diferentes (invariante 3 da composição canônica: "um banco por
projeto"); a garantia de "mesma transação" do padrão outbox só vale dentro do Postgres de quem
escreve o estado (`ADR-084`: "a garantia é de transação no Postgres, não de mensageria"; "toda
escrita em outbox ocorre dentro da transação que altera a tabela de estado correspondente"). Achado
pela homologação independente de `adr/0001-...md` em 2026-11-21 — ver lá o detalhe.

Mecanismo correto: o GenEvent-Fabric **não** é dependência síncrona nem assíncrona do GenDecisions —
é uma regra do próprio ecossistema MCE que o barramento "não transporta ordens: transporta **fatos
que já aconteceram**" e que ele "não pode ser consultado para decidir"
(`mce-arquitetura-tres-planos-design.md` §3, citação literal). No Passo 9 ("Registrar e aprender"),
GenDecisions só chama, de forma síncrona, o Record API do **GenAKLmm**. É o GenAKLmm — dono da
escrita do nó "Evento de Decisão" no seu próprio grafo/Postgres — quem emite o fato ao Event Fabric
pelo outbox **dele**, na mesma transação da **sua** escrita. GenEvent-Fabric continua presente na
composição (invariante 2: sempre presente, inclusive onde não listado), só que de forma indireta: o
fato nasce no GenAKLmm, nunca no GenDecisions.

```
Usuário → [Passo 1-8: formalizar, recuperar evidência, pontuar, precedentes,
           alternativas, prever/simular, calcular EV/EU, produzir Memo]
         → Decision Memo entregue (síncrono, via GenCorpChat ou API direta)
         → [Passo 9: GenDecisions chama Record API do GenAKLmm, síncrono]
             └─ GenAKLmm grava Evento de Decisão no seu próprio Postgres
                 └─(mesma transação, dentro do GenAKLmm)─→ outbox do GenAKLmm
                     └─→ emite fato ao GenEvent-Fabric (assíncrono; GenDecisions não participa)
```

Este nó "Evento de Decisão" é registro analítico/evidencial próprio do GenAKLmm — não substitui nem
representa os estados de decisão e aprendizado que GenCore1 e GenCore2 persistem em seus próprios
domínios; ver §7.

## 5. As seis fronteiras do MCE aplicadas ao GenDecisions

A arquitetura de três planos (§5) lista fronteiras que nenhum módulo funcional deve cruzar. Aplicadas
ao GenDecisions:

1. **Nunca é PDP:** autorização de quem pode pedir/gravar uma decisão vem sempre do GenCore0.
2. **Nunca é Context Broker:** não resolve contexto de tenant por conta própria; recebe do GenCore0.
3. **Nunca duplica o grafo ou o índice vetorial do GenAKLmm:** lê evidência via a porta governada do
   GenAKLmm (subgrafo visível, §21 Passo 2), nunca mantém cópia própria.
4. **Nunca chama modelo direto:** toda síntese (inclusive do próprio Decision Memo) passa pelo
   GenLLMGwy (documento-fonte §17: "Único caminho para chamar qualquer modelo. Nenhum produto chama
   modelo diretamente"; Anti-padrão 7 do §30: "Chamar modelo direto, sem gateway").
5. **Nunca consulta o Event Fabric para decidir** (seção 4 acima).
6. **Nunca inverte a relação com o GenCorpChat:** é consumido, não consumidor.

## 6. Fluxo de uma decisão (textual)

1. **Formalizar** — pergunta de negócio vira Objeto de Decisão validado pelo usuário (objetivo
   mensurável, restrições, alternativas iniciais, prazo, responsável, critério de sucesso).
2. **Recuperar evidência governada** — GenAKLmm devolve apenas o subgrafo visível ao solicitante.
3. **Pontuar evidência** — peso por corroboração, recência, autoridade, confiança de extração;
   contradições marcadas, nunca ocultadas.
4. **Encontrar precedentes** — kNN sobre decisões passadas (o que foi feito, com que evidência, qual
   foi o resultado real).
5. **Gerar alternativas** — incluindo status quo, piloto, adiamento, cancelamento; eliminar as que
   violam regra semântica do motor de regras do GenAKLmm.
6. **Prever e simular** — distribuição por alternativa, não só ponto; cenários e sensibilidade.
7. **Calcular valor** — EV/EU ajustados por risco, reversibilidade e aderência estratégica; confiança
   a partir de cobertura e acordo das evidências.
8. **Produzir o Decision Memo** — as 11 seções obrigatórias (`docs/design.md` §Decision Memo).
9. **Registrar e aprender** — chama o Record API do GenAKLmm para gravar o Evento de Decisão; o
   GenAKLmm, dono dessa escrita, emite o fato ao GenEvent-Fabric pelo outbox dele, não pelo
   GenDecisions (seção 4 acima); quando o resultado real chegar, nova chamada ao GenAKLmm atualiza o
   registro e compara previsto × real.

Detalhamento completo do pipeline, dos modelos matemáticos e do Decision Memo: `docs/design.md`.
Fundamentação da decisão de fronteira, com alternativas rejeitadas: `adr/0001-...md`.

## 7. GenCore1/GenCore2: domínios de persistência distintos, não dependência (ADR-0002)

**Esclarecimento do owner (2026-11-21):** decisões e aprendizados são produzidos e persistidos no
GenCore1 e no GenCore2 — domínios próprios deles, cada um com sua própria autoridade de gravação.
Decisões também podem gerar aprendizado de ML que se autocorrige com o tempo e é persistido como
aprendizado depois de corrigir padrões de ML. Isso só conflita com a seção 4 acima se os dois
registros forem tratados como a mesma entidade ou a mesma autoridade de persistência — não são
(`adr/0002-fronteira-persistencia-decisao-aprendizado.md`).

Tratamento adotado:

- **GenAKLmm** persiste o nó analítico/evidencial "Evento de Decisão" no seu grafo (Passo 9, Record
  API, outbox próprio — seção 4). Esse registro não é cópia nem substituto canônico dos estados
  internos de GenCore1/GenCore2.
- **GenCore1/GenCore2** persistem os estados de decisão e de aprendizado que pertencem aos seus
  próprios domínios. GenDecisions não lê, não escreve e não tem dependência síncrona ou assíncrona
  com nenhum dos dois neste escopo — a presença deles na composição do GenMCE e a persistência de
  seus próprios estados não constituem, por si sós, dependência de execução do GenDecisions.
- As três dependências diretas síncronas continuam exatamente as da seção 3 (GenCore0, GenAKLmm,
  GenLLMGwy); esta seção não adiciona GenCore1 ou GenCore2 a essa lista.
- O fluxo de feedback — resultado real de uma decisão disparando aprendizado autocorrigido de ML no
  GenCore2 — continua **sem contrato de integração definido**. A existência desse comportamento no
  nível de produto não determina seu protocolo, nem torna o GenDecisions responsável por gravar
  aprendizado no GenCore2.
- Gatilho de revisão: quando GenCore1, GenCore2 ou GenAKLmm publicarem contratos que definam
  ownership, referência entre registros e fluxo de feedback, esta seção e a ADR-0002 devem ser
  revisadas.

Fundamentação completa, alternativas rejeitadas e estado de homologação: `adr/0002-...md` (Proposta,
aprovação do owner e homologação rasa pendentes).
