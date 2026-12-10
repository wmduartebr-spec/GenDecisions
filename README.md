# GenDecisions

Repositório documental para a especificação do **GenDecisions** — o processo
científico e sistemático que, a partir de evidência proprietária e governada
do GenAKLmm, produz previsões, projeções e decisões melhores, governadas e
compliant. Ele nunca decide sem um Objeto de Decisão formalizado, alternativas
explícitas, evidência citável e um Decision Memo auditável.

Este commit contém documentação e schema: arquitetura, direção de design,
especificação (SpecDD, estado `pronta para RED`) e os 3 JSON Schemas das
estruturas de dados centrais. Não há código nem API formal ainda — o GenCore0
e o GenAKLmm já existem como projetos reais (PDP via biblioteca Python no
GenCore0, que a própria `ADR-0024` dele declara "só biblioteca", nunca
serviço HTTP; serviço web/MCP no GenAKLmm), mas nenhum dos dois publicou um
contrato sob o nome Ask/Record API, e não está decidido se o GenDecisions
embarca a biblioteca do GenCore0 ou precisa de um serviço HTTP próprio em
torno dela (ver `docs/specs/gendecisions.md` §13).

## Documentação

- [Produto e escopo](PRODUCT.md)
- [Instruções para agentes](AGENTS.md)
- [Arquitetura](docs/architecture.md)
- [Direção de design](docs/design.md)
- [Especificação (SpecDD)](docs/specs/gendecisions.md)
- [Schemas (Objeto de Decisão, Decision Memo, Evento de Decisão)](docs/schemas/)
- [Qualidade](docs/quality.md)
- [Fontes do documento final v3.0](docs/sources/documento-final-v3/)
- [Fontes do documento final v4.0](docs/sources/documento-final-v4/) — recaptura 2026-11-22; a V4 se autodeclara "substitui v1.0, v2.0 e v3.0, incorpora tudo" e introduz a Parte H (Motor Neurosimbólico do MCE), já incorporada às specs abaixo (anti-padrões 11/12, cenários C12/C13, adendo da ADR-0001) — ver manifesto
- [Decisões arquiteturais](adr/)

## Próxima entrega

Contratos OpenAPI de Ask API e Record API (GenAKLmm) — ambos projetos já
existem e rodam de verdade, mas nesse formato específico continua bloqueio
externo, publicado pelo dono do GenAKLmm; e, para o GenCore0, decisão ainda
em aberto entre embarcar a biblioteca `PdpEmCamadas` (que a `ADR-0024` dele
declara "só biblioteca", nunca serviço HTTP) ou construir um serviço HTTP
próprio em torno dela — não é certo que os donos do GenCore0 venham a
publicar isso;
aprovação do owner e homologação independente de `adr/0001-...md`;
calibração dos 6 modelos matemáticos com dado real; especificação de
integração GenCorpChat ↔ GenDecisions.
