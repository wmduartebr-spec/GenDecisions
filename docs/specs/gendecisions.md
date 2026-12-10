# SpecDD — GenDecisions-P01 Núcleo do pipeline de decisão

**Tipo:** Serviço
**Versão/estado:** pronta para RED
**Owner:** arquiteto
**Data:** 2026-11-19
**SHA do baseline auditado:** nenhum (sem código neste commit)
**Origem:** DP-001, ADR-0001, ADR-0002
**Dependências bloqueantes:** nenhuma (ver seção 13 para pendências de contrato)

## 1. Problema, contexto e objetivo

Times de negócio (contratos, preço, lançamento, renovação) precisam de decisões específicas,
auditáveis e baseadas em evidência governada, em vez de intuição ou LLM sem citação. O GenDecisions
resolve isso: processo científico e sistemático que usa evidência proprietária e governada do
GenAKLmm para produzir previsões, projeções e um Decision Memo auditável — nunca decide sem Objeto de
Decisão, alternativas, evidência e Memo (documento-fonte §3.4). Cobre o pipeline completo de 9 passos
descrito em `docs/design.md`.

## 2. Escopo e não objetivos

Entregue neste commit: documentação (arquitetura, direção de design, esta SpecDD, ADR de fronteira,
trechos do documento-fonte com proveniência). Não entregue: código de serviço, contratos OpenAPI
formais, schema JSON do Objeto de Decisão/Decision Memo/Evento de Decisão, calibração dos modelos
matemáticos, qualquer modelo de ML treinado ou homologação de runtime. UI própria não é objetivo
deste projeto: a única superfície do Decision Memo é o GenCorpChat (inferência a partir do
documento-fonte §29, que não o afirma literalmente).

## 3. Composição e dependências

GenDecisions é módulo funcional do GenMCE (módulo de uso #9, `DP-001`), não parte do Application
Core — passa o teste do valor da `ADR-081` do MCE original (entregue sozinho, o Decision Memo já é
resultado de negócio). Dependências diretas síncronas: GenCore0, GenAKLmm, GenLLMGwy. GenDecisions
nunca toca o GenEvent-Fabric, direto ou indireto — quem emite fato ao Event Fabric, pelo outbox
próprio, é o GenAKLmm (dono da escrita do Evento de Decisão), nunca o GenDecisions (correção de
2026-11-21 após RETER da homologação independente de `adr/0001-...md`). GenCorpChat não é
dependência: a relação é inversa. Fundamentação completa em `adr/0001-...md`.

O nó "Evento de Decisão" do GenAKLmm é registro analítico/evidencial próprio dele e não substitui nem
representa os estados de decisão e aprendizado que GenCore1 e GenCore2 persistem em seus próprios
domínios — essas duas coisas são autoridades de gravação distintas (esclarecimento do owner,
`adr/0002-fronteira-persistencia-decisao-aprendizado.md`). GenCore1 e GenCore2 **não** entram na
lista de dependências diretas síncronas acima; nenhuma chamada do GenDecisions a eles existe ou está
prevista neste commit.

| Regra de negócio | Dono único | Contrato |
|---|---|---|
| Nenhuma regra nova; GenDecisions reutiliza autorização (quem pode pedir/gravar uma decisão) | GenCore0 (PDP) | existe como biblioteca Python (`PdpEmCamadas`, `ADR-0026`) — a `ADR-0024` do GenCore0 declara que ele é "só biblioteca", nunca um serviço HTTP; ainda não está decidido se o GenDecisions embarca essa biblioteca ou precisa de um serviço HTTP próprio em torno dela (ver seção 13, verificado em 2026-11-26) |
| Nenhuma regra nova; GenDecisions reutiliza evidência governada, grafo, precedentes e armazenamento do Evento de Decisão | GenAKLmm | o GenAKLmm roda como serviço real (API web própria), mas nenhuma rota sob o nome Ask/Record API foi publicada para o GenDecisions consumir (ver seção 13, verificado em 2026-11-26) |
| Nenhuma regra nova; toda chamada de modelo passa pelo GenLLMGwy (documento-fonte §17; Anti-padrão 7 do §30) | GenLLMGwy | `docs/genllmgwy/openapi-v1-baseline.json` (já publicado no repositório GenLLMGwy) |

| Pronto para container | Atende | Justificativa |
|---|---|---|
| Stateless (estado em store externo) | não | sem código ainda; desenho (docs/architecture.md) prevê todo estado — Objeto de Decisão, Evento de Decisão — no GenAKLmm, nunca em store local deste serviço |
| Configuração por ambiente; segredos por referência | não | sem implementação; princípio adotado para quando houver código, sem exceção prevista |
| Um processo por responsabilidade | não | sem implementação; o pipeline de 9 passos ainda não foi decomposto em processos |
| Health e readiness, encerramento gracioso | não | sem implementação; não há runtime neste commit |
| Contrato versionado | não | Ask/Record API ainda não têm contrato OpenAPI publicado; ver seção 13 |
| Idempotência nas operações com efeito | não | o Evento de Decisão (Passo 9) ainda não tem chave de idempotência definida; fica para a próxima entrega |
| Imagem mínima e versão pinada | não | sem empacotamento; nenhuma imagem de container existe ainda |
| Sem dependência de host | não | sem implementação; nenhuma dependência de host foi introduzida ou descartada ainda |

## 4. Requisitos e aceite

| ID | Requisito | Estados | Comando de verificação | Origem |
|---|---|---|---|---|
| R01 | Ator usuário de negócio; precondição: pergunta de decisão enviada; entrada: pergunta + contexto; resultado: Objeto de Decisão validado pelo usuário (objetivo mensurável, restrições, alternativas iniciais, prazo, responsável, critério de sucesso) antes de qualquer cálculo; erro: objeto sem validação do usuário bloqueia o pipeline antes do Passo 2 | ausente, inválido, vazio | grep -n "Passo 1" docs/design.md | DP-001, ADR-0001 |
| R02 | Ator pipeline; precondição: Objeto de Decisão validado; entrada: subgrafo visível ao solicitante no GenAKLmm; resultado: evidência pontuada por corroboração/recência/autoridade/confiança de extração, contradições marcadas explicitamente; erro: evidência insuficiente é declarada como tal, nunca inflada (regra de ouro) | ausente, indisponível, negado | grep -n "Passo 2" docs/design.md | DP-001, ADR-0001 |
| R03 | Ator pipeline; precondição: evidência pontuada; entrada: grafo de decisões passadas e regras semânticas do GenAKLmm; resultado: alternativas viáveis (incluindo status quo, piloto, adiamento, cancelamento) após eliminar as que violam regra semântica; erro: nenhuma alternativa sobrevive à eliminação | vazio, zero | grep -n "Passo 5" docs/design.md | DP-001, ADR-0001 |
| R04 | Ator pipeline; precondição: alternativas geradas; entrada: modelos de previsão/simulação (docs/design.md); resultado: distribuição de resultado por alternativa (nunca só ponto), Valor Esperado/Utilidade Esperada ajustados por risco/reversibilidade/aderência estratégica, confiança calculada por cobertura/acordo/corroboração/frescor, com registro auditável de probabilidades/valores/fontes, prior/posterior, λ/μ e seed/N usados em cada modelo; erro: previsão sem intervalo é rejeitada (Anti-padrão 10), cálculo sem registro dos parâmetros usados é rejeitado | zero, desconhecido | grep -n "Registro obrigatório" docs/design.md | DP-001, ADR-0001 |
| R05 | Ator pipeline; precondição: valor esperado calculado; entrada: recomendação, alternativas, evidências, contradições; resultado: Decision Memo com as 11 seções obrigatórias do documento-fonte §29; erro: Memo sem citação clicável de evidência é rejeitado | inválido, vazio | grep -n "Decision Memo" docs/design.md | DP-001, ADR-0001 |
| R06 | Ator pipeline; precondição: Decision Memo produzido; entrada: decisão e resultado esperado; resultado: GenDecisions chama o Record API do GenAKLmm, que grava o Evento de Decisão e, dentro da própria transação dele, emite o fato ao GenEvent-Fabric pelo outbox dele (GenDecisions nunca emite nada ao Event Fabric diretamente — corrigido em 2026-11-21); quando resultado real chegar, nova chamada ao GenAKLmm atualiza o registro e a comparação previsto × real; erro: se a chamada ao Record API falhar, GenDecisions trata como estado `indisponível`, nunca presume que o registro ocorreu | desconhecido, indisponível | grep -n "Passo 9" docs/design.md | DP-001, ADR-0001 |
| R07 | Ator pipeline; precondição: qualquer chamada de modelo (síntese, extração, classificação) em qualquer passo; entrada: prompt/contexto governado; resultado: chamada sempre via GenLLMGwy, nunca direta a um modelo; erro: chamada fora do gateway é bloqueada | negado | grep -n "GenEvent-Fabric" docs/architecture.md | DP-001, ADR-0001 |

Não usar "suportar", "seguro" ou "integrado" sem prova observável: nenhum requisito acima usa esses
termos; cada comando de verificação, nesta fase, confere rastreabilidade ao documento de design, não
execução de código (que ainda não existe).

## 5. Estados e regras de falha

- ausente: evidência ausente para uma incógnita do Objeto de Decisão → o Decision Memo declara explicitamente o que falta e estima o custo de decidir sem ela (regra de ouro); nunca infla confiança.
- desconhecido: resultado real de uma decisão passada ainda não chegou (Passo 9 não fechado) → o Evento de Decisão fica com resultado_real = desconhecido até o retorno; precedentes citam essa marca (Passo 4).
- inválido: Objeto de Decisão sem objetivo mensurável, sem responsável, ou com alternativas vazias → o pipeline bloqueia antes do Passo 2 e devolve ao usuário para correção.
- vazio: nenhuma alternativa viável sobrevive à eliminação por regra semântica (Passo 5) → o Memo recomenda explicitamente "nenhuma alternativa viável sob as regras atuais" em vez de forçar uma escolha.
- indisponível: GenCore0, GenAKLmm ou GenLLMGwy indisponível durante o pipeline → a decisão não é calculada com evidência parcial silenciosa; o pipeline aborta e reporta qual dependência falhou.
- negado: GenCore0 nega autorização para o solicitante pedir ou gravar aquela decisão → o pipeline recusa antes do Passo 1, sem expor qualquer evidência.
- zero: confiança calculada (Modelo 6, docs/design.md) igual a zero, ou nenhuma fonte independente corrobora um claim → o Memo mostra confiança zero explicitamente, nunca omite ou arredonda para um valor diferente de zero.

## 6. Cenários RED → GREEN

| ID | Cenário/ameaça | Dado e ação | Asserção exata no RED | Evidência GREEN |
|---|---|---|---|---|
| C01 | Objeto de Decisão sem responsável (R01) | Enviar Objeto de Decisão com todos os campos exceto `responsavel` | Pipeline rejeita antes do Passo 2, estado `inválido`, nenhuma chamada ao GenAKLmm ocorre | não iniciado; referência: — |
| C02 | Objeto não validado pelo usuário (R01) | Enviar Objeto com `validado_pelo_usuario: false` | Pipeline bloqueia; nenhuma chamada a GenCore0, GenAKLmm ou GenLLMGwy ocorre | não iniciado; referência: — |
| C03 | GenAKLmm indisponível na recuperação de evidência (R02) | Objeto válido; GenAKLmm responde com erro de indisponibilidade | Pipeline aborta com estado `indisponível`, reporta qual dependência falhou, não calcula com evidência parcial silenciosa | não iniciado; referência: — |
| C04 | Evidência insuficiente para uma incógnita (R02) | Subgrafo devolvido pelo GenAKLmm não cobre uma incógnita declarada no Objeto | Decision Memo declara explicitamente a lacuna e estima o custo de decidir sem ela; confiança nunca é inflada (regra de ouro) | não iniciado; referência: — |
| C05 | Todas as alternativas violam regra semântica (R03) | Motor de regras do GenAKLmm rejeita as alternativas geradas | Memo recomenda explicitamente "nenhuma alternativa viável sob as regras atuais"; pipeline não força escolha | não iniciado; referência: — |
| C06 | Previsão como ponto único, sem distribuição (R04) | Modelo de previsão devolve um escalar em vez de distribuição | Pipeline rejeita o resultado (Anti-padrão 10); exige distribuição, cenários e sensibilidade antes do Passo 7 | não iniciado; referência: — |
| C07 | Cálculo de EV sem registro dos parâmetros usados (R04) | Passo 7 calcula EV/EU mas não grava λ, μ, seed, N, prior/posterior | Nenhum Decision Memo é produzido sem a trilha de auditoria completa (docs/design.md, "Registro obrigatório") | não iniciado; referência: — |
| C08 | Decision Memo com citação não rastreável (R05) | Passo 8 cita uma evidência sem `chunk_id` válido | Memo é rejeitado antes de ser entregue ao usuário ou ao GenCorpChat | não iniciado; referência: — |
| C09 | GenDecisions tenta emitir fato ao Event Fabric diretamente (R06) | Qualquer caminho do pipeline tenta chamar o GenEvent-Fabric em vez de só o Record API do GenAKLmm | Chamada é bloqueada; GenDecisions nunca fala com o Event Fabric, direto ou indireto — só o GenAKLmm emite, pelo outbox dele (docs/architecture.md §4) | não iniciado; referência: — |
| C09b | Record API do GenAKLmm falha depois do Decision Memo produzido (R06) | GenAKLmm responde com erro à chamada de registro do Evento de Decisão | Pipeline trata como estado `indisponível`; não presume registro nem aciona qualquer emissão | não iniciado; referência: — |
| C10 | Chamada de modelo direta, sem GenLLMGwy (R07) | Qualquer passo do pipeline tenta chamar um provedor de modelo diretamente | Chamada é bloqueada (Anti-padrão 7); só chamadas via GenLLMGwy são permitidas | não iniciado; referência: — |
| C10b | Resultado real de uma decisão chega depois do registro (R06) | Evento observado chega para um Evento de Decisão já gravado no GenAKLmm | GenDecisions chama de novo o Record API do GenAKLmm para atualizar; se isso gera uma segunda emissão ao Event Fabric, é decisão interna do GenAKLmm, não do GenDecisions | não iniciado; referência: — |
| C11 | Solicitante sem autorização pede para gravar decisão (R02, segurança) | GenCore0 nega autorização (PDP) para o solicitante | Pipeline recusa antes do Passo 1, sem expor qualquer evidência ao solicitante | não iniciado; referência: — |
| C12 | Mesma entrada, mesma decisão, sempre (R04; V4 §33.3, Anti-padrão 12) | Rodar o mesmo Objeto de Decisão e a mesma evidência 100 vezes | Pipeline produz o mesmo valor esperado, a mesma alternativa recomendada e os mesmos parâmetros registrados (λ, μ, seed, N, prior/posterior) em todas as execuções | não iniciado; referência: — |
| C13 | Tentativa de calcular recomendação sem registrar os parâmetros de compliance usados (R04; V4 Anti-padrão 12 — "compliance probabilístico") | Passo 7 produz valor esperado/utilidade sem gravar quais regras foram avaliadas na eliminação de alternativas | Decision Memo é rejeitado; compliance determinístico exige que toda eliminação de alternativa cite a regra que eliminou, nunca apenas o resultado numérico | não iniciado; referência: — |

Nenhuma evidência GREEN ainda: zero código neste commit. Os 13 cenários acima cobrem os 7
requisitos (R01-R07) — C12 e C13 acrescentados a partir da V4 do documento-fonte (determinismo
testável e compliance determinístico, Anti-padrão 12). O estado `pronta para RED` do cabeçalho
descreve só a lane "Spec" da matriz §11 (cada requisito com cenário correspondente, provado); a lane
"RED" em si (rodar cada cenário contra uma implementação real e ver falhar) ainda não começou — exige
pelo menos mocks locais de GenCore0/GenAKLmm, já que nenhum dos dois publicou contrato no formato que
o GenDecisions consome (ver seção 13) — e trocar "não iniciado; referência: —" por "passou; ref:
`<referência real>`" conforme o resultado.

## 7. Decisões derivadas

| Decisão | Origem | Análise |
|---|---|---|
| Dependências diretas síncronas = GenCore0 + GenAKLmm + GenLLMGwy; GenDecisions nunca toca o GenEvent-Fabric (quem emite é o GenAKLmm, pelo outbox dele) | ADR-0001 | Teste do valor e da dependência da ADR-081 do MCE, cruzado com a ADR-084 (garantia de outbox é transação no Postgres do dono da escrita, não do GenDecisions) e com a fronteira declarada no documento-fonte §3.4 |
| GenCorpChat não é dependência direta; relação inversa (consome o Decision Memo) | ADR-0001 | Inferência a partir do documento-fonte §29 (agrupa chat e Memo sob "Experiência", sem afirmar literalmente quem consome quem); nenhuma seção do pipeline do GenDecisions (§21-23) lê ou chama o GenCorpChat |
| GenDecisions é módulo de uso #9 do GenMCE, standalone | DP-001 | Confirmado pelo owner em 2026-11-19, com conhecimento da divergência registrada na DP-001 do GenCorpChat; refletido em GenMCE/COMPOSICAO-CANONICA.md revisão 3 |
| GenAKLmm persiste o nó "Evento de Decisão" (analítico/evidencial); GenCore1/GenCore2 persistem os estados de decisão/aprendizado do próprio domínio deles — autoridades distintas, nenhuma dependência síncrona nova | ADR-0002 | Esclarecimento do owner (2026-11-21): decisões e aprendizados são produzidos e persistidos no GenCore1/GenCore2; isso não substitui nem é substituído pelo registro do GenAKLmm |
| Motor Neurosimbólico/MCE Verify (V4) é tratado como coberto pelo escopo do GenCore0 (PDP), não como 4ª dependência síncrona nova | ADR-0001 | Adendo de 2026-11-24: decisão do owner contra a recomendação do Arquiteto Revisor Gen* MCE (que via Verify como capacidade distinta do PDP). Caminho (a) — `ADR-0045` emendada, audience de `DecisaoAssinadaDoPdp` — foi implementado em 2026-11-27 (`GenCore0` commit `d79bb561`); isso é condição necessária, não suficiente: resolve representação/verificação portátil do veredito, não prova que o PDP avalia as restrições simbólicas da V4 (dissenso do Revisor mantido). Caminho (b) — camada `PdpPort` própria, `ADR-0026` §2.11 — continua não implementado. Nenhum código de integração existe no GenDecisions para nenhum dos dois |

## 8. Licenciamento, perfil e seat

Não se aplica: GenDecisions não tem UI própria nem contrato comercial definido neste commit; perfis e
seats, quando existirem, vêm do pacote comercial do GenMCE em que o módulo #9 estiver incluído —
mesmo padrão que a `DP-003` do GenCorpChat fixou para o Gen-MindChat — a confirmar quando a
composição canônica detalhar isso.

## 9. Segurança, privacidade e tenancy

GenDecisions nunca acessa dado bruto do GenAKLmm sem passar pelo motor de regras (gate de
confidencialidade); nunca usa informação externa sem rótulo e validação (fronteira do §3.4). Nenhum
payload ou log deste projeto contém PII não classificada ou credencial do GenCore0/GenAKLmm/GenLLMGwy.
Isolamento de tenant herdado do GenCore0 (PDP) — GenDecisions não implementa autorização própria.
Superfície de segredo: nenhuma neste commit documental. Testes de abuso previstos, quando houver
código: pedir recomendação sem Objeto de Decisão validado; ler chunk Restrito via Decision Memo;
chamar modelo fora do GenLLMGwy — todos devem ser bloqueados.

## 10. UI/UX (obrigatório se Tipo = UI)

Não se aplica: a única superfície de usuário do Decision Memo é consumida pelo GenCorpChat
(documento-fonte §29); o GenDecisions não tem UI própria.

## 11. Rastreabilidade e evidência

| Requisito | Spec | Código/commit | RED | GREEN | Contrato | Integração | Deploy/runtime | Homologação |
|---|---|---|---|---|---|---|---|---|
| R01 | provado; ref: docs/specs/gendecisions.md §4+§6 (C01, C02) | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — |
| R02 | provado; ref: docs/specs/gendecisions.md §4+§6 (C03, C04, C11) | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — |
| R03 | provado; ref: docs/specs/gendecisions.md §4+§6 (C05) | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — |
| R04 | provado; ref: docs/specs/gendecisions.md §4+§6 (C06, C07, C12, C13) | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — |
| R05 | provado; ref: docs/specs/gendecisions.md §4+§6 (C08) | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — |
| R06 | provado; ref: docs/specs/gendecisions.md §4+§6 (C09) | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — |
| R07 | provado; ref: docs/specs/gendecisions.md §4+§6 (C10) | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — | não iniciado; referência: — |

Lane "Spec" provada para os 7 requisitos: cada um tem descrição completa na seção 4 e pelo menos um
cenário RED correspondente na seção 6. Nenhuma outra lane avança enquanto os blocos de pendência não
forem resolvidos — e nem todos são externos: o contrato Ask/Record API do GenAKLmm e a calibração dos
modelos dependem de donos de outros projetos; a emenda da `ADR-0045` do GenCore0 já foi feita, mas a
matriz V4→contrato→evidência e o código real de integração com o PDP dependem também deste
repositório — ver seção 13 para o critério de fechamento completo.

## 12. Rollback e critério de saída

Reversão: todo este commit é documentação; revert é `git revert` do commit único, sem efeito em
nenhum sistema em produção (nenhum existe ainda). Critério de pronto nesta fase: `lint_spec.py` e
`lint_adr.py` saem 0, fonte preservada com hash íntegro (`docs/quality.md`), nenhum código. Antes de
pedir homologação real, exigir: cenários RED→GREEN preenchidos (seção 6), matriz de rastreabilidade
preenchida (seção 11), e veredito de um homologador que não seja o arquiteto que escreveu esta spec.

## 13. Decisões abertas

- Decisão: publicar contrato formal (Ask/Record API) do GenAKLmm para o GenDecisions consumir. Owner: arquiteto do GenAKLmm. Evidência necessária: OpenAPI versionado no repositório GenAKLmm. Bloqueia: R02-R04 saírem de "verificação por grep no documento de design" para verificação real contra contrato. **Correção de 2026-11-26** (verificado em `/Users/wduarte/Projetos DEV/GenAKLmm`): o GenAKLmm não é "sem contrato nenhum" — é um serviço multitenant real em produção interna, com API web própria (`web_server.py`, porta 8776, roteamento via `http.server` sem OpenAPI autogerado), servidor MCP (29 ferramentas), Postgres/Qdrant/Neo4j e 59 ADRs. Ainda assim, nenhuma rota sob o nome ou formato "Ask API"/"Record API" foi encontrada. A `ADR-0054` do GenAKLmm (Proposto, 2026-11-16) define contratos cross-repo, mas na direção oposta — o que o GenAKLmm consome de GenCore0/GenLLMGwy, não o que expõe a consumidores como o GenDecisions. A pendência de publicar um contrato nomeado Ask/Record API continua real.
- Decisão: confirmar, no catálogo e roteamento do GenLLMGwy, um caminho coberto para a síntese do Decision Memo (Passo 8). Owner: arquiteto do GenLLMGwy. Evidência necessária: entrada correspondente em `docs/genllmgwy/openapi-v1-baseline.json`. Bloqueia: R05. **Confirmado em 2026-11-27 (consulta direta à sessão GenLLMGwy):** não existe. Os 129 paths do baseline são genéricos (passthrough de chat/completions e messages por provedor, mais endpoints administrativos do gateway) — nenhum schema, endpoint ou enforcement de citação específico para Decision Memo. Caminho técnico mais próximo hoje: enviar `response_format`/`json_schema` próprio nos endpoints genéricos, que atravessam sem o gateway interferir (tradução de protocolo, não motor de schema) — mas **sem validação de citação do lado do GenLLMGwy**; isso ficaria sob responsabilidade do próprio GenDecisions, não do gateway. Prazo não é decisão de engenharia do GenLLMGwy — é prioridade de produto do owner.
- Decisão: calibração e validação dos 6 modelos matemáticos (EV/EU, Bayes, VPI/EVSI, risco-reversibilidade, Monte Carlo, confiança) por agente especialista, com dados reais. Owner: Agente de Decisão / Agente de Simulação (documento-fonte §32). Evidência necessária: relatório de calibração com dados reais, não hipotéticos. Bloqueia: qualquer código de produção para os Passos 6-7. **Verificado em 2026-11-26, sem mudança:** nenhum "Evento de Decisão" do GenDecisions foi gravado em lugar nenhum — o GenDecisions não tem código, nunca produziu um Decision Memo real. A pendência continua bloqueada na origem (não há decisão real para gerar dado de calibração), não só na falta de um agente que calibre. **Atenção a colisão de nome:** o GenCore0 tem seu próprio conceito chamado `EventoDeDecisao`/`RegistroDeDecisaoPort` (`ADR-0030`, citado em `GenAKLmm/docs/BACKLOG_V0_1_1.md` G7) — é a trilha de auditoria das decisões do **PDP** (autorizado/negado), sem nenhuma relação com o "Evento de Decisão" do GenDecisions (decisão de negócio, nó no grafo do GenAKLmm). Mesmo termo em português, dois conceitos completamente diferentes, em dois projetos diferentes — risco real de confusão ao integrar ou buscar por esse nome no ecossistema.
- Decisão: definir contrato de relação (se houver) entre o nó "Evento de Decisão" do GenAKLmm e os estados de decisão/aprendizado persistidos em GenCore1/GenCore2, incluindo o protocolo do fluxo de feedback que leva resultado real a aprendizado autocorrigido de ML. Owner: arquitetos de GenCore1, GenCore2 e GenDecisions, conjuntamente (`adr/0002-fronteira-persistencia-decisao-aprendizado.md`). Evidência necessária: contrato bilateral publicado. Bloqueia: qualquer chamada síncrona ou assíncrona do GenDecisions a GenCore1/GenCore2 — sem contrato, continuam fora das dependências diretas (§3). **Atualização de 2026-11-26** (verificado em `/Users/wduarte/Projetos DEV/GenCore2/docs/specs/waves/`): já existem propostas concretas, ambas em `Status: proposta`, não aceitas — Onda 5 "Aprendizado e promoção no plano frio" (bloqueada por contratos Event Fabric/GenAKLmm/Citadel; confirma que "GenAKLmm continua dono do conhecimento/memória e recebe derivados somente por sua porta de admissão governada", consistente com o que a `adr/0002-...md` já decidiu) e Onda 6 "Decisão de aplicação e efeitos pelo GenCore1" (bloqueada especificamente por "O-31 do GenCore0" não reconciliado entre PDP local/central do GenCore0 e a proposta do GenCore1 — bloqueio de autoridade, não de desenho). Nenhuma das duas menciona GenDecisions como consumidor; o contrato bilateral que esta pendência pede continua não publicado. **Atualização de 2026-11-27:** o GenCore1 confirmou que o bloqueio de autoridade (`O-31`/`O6-D4`) foi fechado em 2026-11-24 (documentação do GenCore2 corrigida para refletir isso, commit `cd708001...`) — o que resta bloqueado na Onda 6 é só `O6-D1/D2/D3`, execução, não mais desenho de autoridade. Perguntado diretamente se o GenDecisions poderia consumir `DecisionProposal`/`SubmitDecisionProposal` do GenCore2, o Arquiteto Revisor Gen* MCE (via GenCore2) respondeu: **não** como segundo host desse protocolo (é submissão ao GenCore1 para avaliação/HumanGate, não leitura genérica); é **arquiteturalmente plausível** como entrada analítica do próprio Decision Memo, mas só com (1) caso de uso concreto definido, (2) especificação bilateral separada com aceite explícito do owner — não presumida por esta ADR nem pelas homologações já feitas, (3) preservação da semântica abstain/review/deny como está (nunca converter recomendação em concessão), (4) um envelope de entrega governada próprio, já que o schema de `DecisionProposal` não carrega tenant/principal/purpose. Nenhuma dependência nova criada por esta consulta; segue tudo como ADR-0002 já decide.
- Decisão: confirmar se o PDP real do GenCore0 implementa a função de verificação simbólica/compliance que a V4 atribui ao Motor Neurosimbólico/MCE Verify, já que o owner decidiu tratar essa função como coberta pelo GenCore0 (`adr/0001-...md`, adendo 2026-11-24).

  **Estado atual (verificado em 2026-11-27):** o GenCore0 é uma biblioteca Python hospedada por quem a consome (`gencore.montar(...)`, `PdpPort.decidir(...)`, não um serviço HTTP — o GenAKLmm confirma o mesmo padrão ao hospedar sua própria instância, `GenAKLmm/adr/0059-...md`). Dois mecanismos relevantes: (a) `DecisaoAssinadaDoPdp` — veredito do PDP assinado e verificável fora do processo; **audience ampliada em 2026-11-27** (commit `d79bb561`, `ADR-0045` D45-2-bis) para incluir `gendecisions`, antes fechada em `{gencore1, genllmgwy}`. (b) camada `PdpPort` própria dentro do `PdpEmCamadas` do hospedeiro (`ADR-0026` §2.11, desde commit `5c283dbe`) — tem precedente real noutro consumidor (GenCore1, via `O-31`/`O6-D4`), mas o GenDecisions não implementou isso. Nenhuma implementação de "neurosimbólico"/"verify api"/"prova simbólica" existe no GenCore0 sob nenhum dos dois mecanismos — a `D45-2-bis` cita "MCE Verify"/Motor Neurosimbólico só como justificativa textual da emenda (`ADR-0045:32`), não como algo implementado.

  **Reconciliação do Arquiteto Revisor (2026-11-27):** (a) e (b) não são alternativas equivalentes — (a) resolve representação/verificação portátil de um veredito já tomado (`decisao_assinada.py:225`, paráfrase: o assinador embrulha e assina um veredito já tomado, nunca decide); (b) resolve onde uma restrição específica participa do cálculo. Pode ser necessário os dois juntos. Abrir a audience em (a) é **condição necessária, não suficiente** — não prova que o PDP avalia as restrições simbólicas da V4.

  **Critério de fechamento único (substitui qualquer versão anterior deste item):** esta pendência só fecha quando existir uma matriz explícita V4 (`C_simbolico`, regras/versões, entradas, sandbox, falhas) → contrato real do GenCore0 → evidência de implementação, **e** código real no GenDecisions integrando com o mecanismo escolhido — nenhum dos dois existe nesta data. Owner: arquitetos do GenCore0 e do GenDecisions, conjuntamente. Bloqueia: R02 e R04 saírem de "decisão de fronteira" para "contrato real". Pendência relacionada: se o GenDecisions for um processo separado do GenCore0, falta decidir se embarca a biblioteca `gencore` como dependência Python ou se precisa de um serviço HTTP próprio — nenhum repositório verificado expõe o GenCore0 por HTTP para outros produtos.
