# Qualidade — critério de "pronto" para este commit documental

Este repositório ainda não tem código, API nem schema formal. "Pronto", nesta fase, significa:

## Checklist mecânico

- `git diff`/`git status` do commit mostram apenas arquivos de documentação (`.md`, `.gitignore`);
  nenhum arquivo em `src/`, `tests/` ou equivalente.
- Cada arquivo em `docs/sources/documento-final-v3/` é cópia byte a byte do trecho correspondente do
  documento-fonte (nenhuma edição de texto, link ou nomenclatura); `SOURCE-MANIFEST.md` registra o
  SHA-256 do arquivo original completo e a data da extração.
- `python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_spec.py docs/specs/gendecisions.md`
  sai 0 (nenhuma violação estrutural).
- `python3 ~/.claude/skills/arquiteto-produtos-mind/scripts/lint_adr.py adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md`
  sai 0.
- Nenhum arquivo novo contém placeholder `<...>` literal (os dois lints já rejeitam isso
  automaticamente; `grep -rn "<[A-Za-zÀ-ú]" docs/ adr/ PRODUCT.md AGENTS.md README.md
  --exclude-dir=despachos` não encontra nada fora de blocos de código — `docs/despachos/` é excluído
  porque os pareceres de homologação citam trechos da spec, inclusive exemplos de placeholder, como
  dado a auditar, não como placeholder real deixado em aberto).
- `GenMCE/COMPOSICAO-CANONICA.md` e o `DP-001` correspondente se referenciam mutuamente (link
  relativo funciona nos dois sentidos).

## Checklist de honestidade do conteúdo

- Nenhuma fórmula matemática deste projeto (EV/EU, Bayes, VPI/EVSI, risco-reversibilidade, Monte
  Carlo, confiança) é apresentada como calibrada ou validada — todas seguem marcadas "HIPÓTESE
  INICIAL", igual ao documento-fonte as apresenta (§32).
- Nenhum documento derivado (`architecture.md`, `design.md`, `specs/gendecisions.md`) descreve
  arquitetura planejada como se fosse implementação comprovada.
- Toda decisão derivada cita a DP ou ADR de origem (nunca uma derivada "solta", sem rastro de quem
  decidiu e com que análise).
- Checklist de container do `docs/specs/gendecisions.md` responde "não" (não implementado) em cada
  item, não "sim" por antecipação — honesto sobre o estado real: zero código.

## O que este commit explicitamente não tenta provar

- Que os três módulos de dependência já publicaram um contrato HTTP/OpenAPI nomeado para o
  GenDecisions consumir — só o do GenLLMGwy (`docs/genllmgwy/openapi-v1-baseline.json`) existe nesse
  formato hoje. GenCore0 e GenAKLmm já têm contratos próprios reais (PDP como biblioteca Python no
  GenCore0, que a `ADR-0024` dele declara "só biblioteca", nunca serviço HTTP; serviço web e MCP no
  GenAKLmm — verificado em 2026-11-26), mas nenhum publicou um contrato sob o nome Ask/Record API, e
  não está decidido se o GenCore0 um dia terá um serviço HTTP de autorização ou se o GenDecisions
  embarca a biblioteca dele diretamente — pendência registrada em `docs/specs/gendecisions.md` §13.
- Que qualquer modelo matemático produz um resultado correto ou calibrado.
- Que a composição canônica do GenMCE está fechada para sempre — revisões futuras continuam
  possíveis, desde que citem DP/ADR, não "corrijam por conta própria" (regra do skill
  `arquiteto-produtos-mind`).
