<!-- Trecho verbatim do documento-fonte V4 (ver SOURCE-MANIFEST.md). Linhas 598-744 do texto extraído.
     Parte H inteira é NOVA na V4 (não existe na V3). Seção 32.4 trata especificamente do GenDecisions. -->

## Parte H - Motor Neurosimbólico do MCE: Kernel Central

### 31. O que é o motor neurosimbólico do MCE

O Motor Neurosimbólico do MCE é o kernel que une dois cérebros para criar um ambiente de segurança para compliance e governança determinística. Sem ele, o ecossistema é inteligente mas não é confiável. Com ele, ele é inteligente e auditável.

Definição oficial: Neural propõe. Simbólico dispõe. Neural é probabilístico. Simbólico é determinístico. Juntos, eles garantem que nenhuma resposta, recuperação, geração, decisão ou ação ocorra sem verificação de regras, sem prova e sem registro.

| Dimensão | Neural | Simbólico | Neurosimbólico do MCE |
|---|---|---|---|
| Natureza | Probabilístico | Determinístico | Probabilístico mais determinístico |
| Função | Entender, propor, prever, gerar | Verificar, bloquear, provar, garantir | Propor, verificar, decidir, provar |
| Exemplos | LLM, embedding, GNN, classificador, ASR, MicroLLM Aluno | Ontologia, grafo, regras, solver, prova, sandbox | GenAKLmm, GenCorpChat, GenDecisions, GenLLMGwy, todos com verificação |
| Falha típica | Alucina, vaza, ignora regra | Sem ele, nada garante compliance | Sem neural, é seguro mas burro. Sem simbólico, é inteligente mas perigoso. |
| Saída | Sugestão com confiança | Decisão de permitir ou bloquear, com prova | Sugestão verificada, com prova e trilha |

Fórmula central do Motor, para validação por agente específico:

P_neural(y | pergunta, evidência) = probabilidade do LLM gerar y

C_simbolico(y, usuário, propósito, grafo, regras) = 1 se permitido, 0 se proibido

y_final = argmax_y P_neural(y) sujeito a C_simbolico(y) = 1

Se nenhum y satisfaz C = 1, então resposta = bloqueio, com motivo, regra e prova, nunca invenção

Ação_final = Permitir se C_simbolico(ação, estado_simulado) = 1, senão Bloquear, sempre em Sandbox antes de executar

Por que compliance precisa ser determinístico: Compliance não pode ser provavelmente respeitado. Ele precisa ser garantido, com regra executável, versionada, testada, com prova. O neural pode dizer que provavelmente respeitou a LGPD. O simbólico prova que respeitou, com regra REG-004, versão 2.1, sobre chunk 8812, com log imutável. Auditoria pede prova, não probabilidade.

O que o Motor garante: 1) Mesma entrada, mesma regra, mesma decisão, sempre. 2) Toda decisão de alto impacto tem prova. 3) Nenhuma ação executa sem simulação. 4) Nenhuma regra vive apenas em prompt. 5) Nenhum dado Restrito vaza por inferência, por embedding, por modelo ou por pesos, sem bloqueio.

### 32. Como o motor opera em conjunto com cada produto

#### 32.1 Com o GenAKLmm

Neural: extrai entidades, claims, classifica, vetoriza, sugere dedup, sugere mesclagem. Simbólico: valida se entidade respeita ontologia, se mesclagem respeita regra de sobrevivência, se classificação herdada está correta, se relação é permitida, se retenção permite, se consentimento permite.

Exemplo: neural sugere que W. Duarte e William Duarte são a mesma pessoa com 0.92 de probabilidade. Simbólico verifica: e-mail é igual? CPF é igual? Há conflito de cargo? Se CPF diverge, bloqueia mesclagem automática e manda para HITL, mesmo com 0.92. Probabilidade não vence regra. Prova é registrada.

COMO integrar: Em cada etapa do pipeline Ingest até Govern, após proposta neural, chamar MCE Verify API. Só avançar se C = 1. Se C = 0, quarentena ou HITL, com prova.

#### 32.2 Com o GenCorpChat

Neural: entende pergunta, busca, sintetiza, sugere conhecimento novo. Simbólico: calcula subgrafo visível, aplica clearance, propósito, inferência, separação de funções, verifica cada afirmação gerada, verifica cada fonte nova.

Fluxo real com Motor:

1. Usuário pergunta. Simbólico valida se tarefa é permitida para aquele papel e propósito.
2. Neural propõe 20 chunks candidatos. Simbólico filtra: 8 são Restritos, 2 são inferência proibida, sobram 10 permitidos.
3. Neural gera resposta com base nos 10. Simbólico verifica: cada frase tem citação para chunk permitido? Tem PII? Tem contradição não exibida? Se não, remove frase ou marca como desconhecido.
4. Se conhecimento novo, simbólico verifica fonte externa, lista de permissão, consentimento. Se passar, HITL valida. Se não, bloqueia.
5. Só então entrega, com prova anexada.

Sem o simbólico, os passos 2, 3 e 4 não existiriam. O LLM mostraria o que achasse relevante, sem saber o que é permitido.

#### 32.3 Com o GenLLMGwy

Neural: roteia para melhor modelo, estima qualidade e custo. Simbólico: aplica política. Dado Restrito nunca vai para modelo externo. Dado Regulado só vai para modelo aprovado. Tarefa de decisão de alto risco exige modelo com avaliação acima do limiar. Política simbólica vence roteamento neural.

COMO: Antes de cada chamada, gateway chama MCE Verify com modelo, usuário, propósito, nível. Só chama modelo se C = 1. Após chamada, verifica saída com simbólico: citações, PII, contradições. Se violar, bloqueia saída e registra prova.

#### 32.4 Com o GenDecisions

Aqui a divisão fica mais explícita. Neural estima probabilidades, prevê, encontra precedentes, sugere alternativas, gera texto do Memo. Simbólico mais determinístico impõe restrições, calcula valor esperado, utilidade, risco, VPI, Monte Carlo com seed fixa, e decide.

Fórmula do GenDecisions com Motor:

Alternativas_viaveis = { d | C_simbolico(d) = 1 }

d* = argmax_{d em Alternativas_viaveis} EU(d)

EU(d) = soma_i P_neural(resultado_i | d, evidência) * U_simbolico(resultado_i, d)

O neural estima P. O simbólico define U, restrições e cálculo. O resultado é reproduzível. Se alternativa viola compliance, é eliminada, mesmo com EV alto. Prova registra qual regra eliminou qual alternativa.

#### 32.5 Com o MicroLLM Aluno

Neural: aluno responde rápido, com estilo da empresa. Simbólico: guardrail em tempo real. Aluno pode sugerir, resumir, classificar. Mas toda saída passa pelo mesmo Gate 3 simbólico: citação, clearance, PII, contradição. Se aluno alucinar valor de contrato, simbólico bloqueia porque não há chunk permitido que sustente aquele valor.

É por isso que o aluno pode ser rápido e pequeno, sem ser perigoso. O Motor Neurosimbólico é a rede de segurança dele. Pesos são para velocidade. Grafo é para verdade. Motor é para garantia.

#### 32.6 Com Agent Crawlers e Integration APIs

Neural: crawler sugere URL, extrai conteúdo, sugere mapeamento. Simbólico: verifica lista de permissão, robots, termos, consentimento, propósito, antes de coletar. Para APIs, simbólico verifica contrato, autenticação, campos, antes de ler ou escrever. Escrita passa por Sandbox: simula, verifica, só então executa. Sem verificação simbólica, crawler não coleta e API não escreve.

### 33. Ambiente de segurança: sandbox, prova, determinismo e compliance

#### 33.1 Sandbox do MCE

O QUE: Ambiente de segurança onde nenhuma ação de alto impacto executa direto no mundo real. Primeiro simula, depois verifica, depois executa, depois registra.

COMO passo a passo:

1. Propor: neural ou agente propõe ação. Exemplo: enviar e-mail, atualizar CRM, aprovar pagamento, persistir conhecimento, enviar proposta, excluir dado.
2. Simular: executar ação em estado simulado, com cópia do grafo e do estado atual, sem efeito real. Gerar estado simulado.
3. Verificar: Motor Neurosimbólico avalia regras simbólicas sobre estado simulado. Verifica clearance, propósito, separação de funções, consentimento, retenção, inferência, agregação, compliance financeiro. Gera prova.
4. Decidir: se C = 1, autorizar execução real. Se C = 0, bloquear antes de executar, com motivo, regra e prova. Se precisa de humano, pausar e pedir HITL, com contexto e prova parcial.
5. Executar: executar ação real, com idempotência, para não duplicar se retry.
6. Registrar: registrar ação, estado antes, estado depois, prova, aprovador, timestamp, em log append-only com hash encadeado.
7. Aprender: se ação foi bloqueada, registrar como teste para melhorar regras e prompts. Se ação foi corrigida por humano, registrar correção para melhorar neural e simbólico.

Exemplo: agente propõe aprovar pagamento de R$ 500 mil. Sandbox simula. Simbólico verifica: quem solicitou é a mesma Pessoa que está aprovando? Sim. Regra de separação de funções dispara. Bloqueia antes de executar. Exige outro aprovador. Prova registrada. Nenhum dinheiro moveu.

#### 33.2 Prova: árvore de decisão simbólica

O QUE: Cada bloqueio ou liberação de alto impacto gera uma árvore de prova que permite refazer a decisão depois, com mesmas fontes e mesmas regras, chegando ao mesmo resultado.

COMO compor prova:

- Regra_id, nome, versão, dono, vigência.
- Fatos do grafo que ativaram a regra: chunk_ids, entity_ids, valores, timestamps.
- Condição avaliada e resultado: verdadeiro ou falso, com valores.
- Ação: permitir, bloquear, mascarar, agregar, exigir HITL.
- Usuário, papel, clearance, propósito, timestamp, modelo usado, se houver.
- Hash encadeado para garantir imutabilidade.

COMO usar prova: Auditoria pode re-executar prova com mesmas fontes e regras versionadas e chegar ao mesmo resultado. Usuário pode ver motivo do bloqueio em linguagem clara, sem ver dado Restrito. Dono de governança pode testar nova regra contra provas antigas, para medir impacto antes de publicar.

#### 33.3 Determinismo e compliance

O QUE: Determinismo significa que mesma entrada, mesma regra, mesma versão, mesmo resultado. Sem aleatoriedade no simbólico. Neural pode variar, simbólico não pode variar na decisão de permitir ou bloquear.

COMO garantir determinismo:

- Regras compiladas, não prompts. Regras em linguagem formal, como Datalog, SHACL, Rego ou equivalente, com testes.
- Versionamento: cada regra tem versão. Cada decisão registra versão usada. Se regra muda, re-executar para chunks afetados, com nova prova.
- Seed fixa para Monte Carlo e para qualquer cálculo que use aleatoriedade, para reproduzir resultado.
- Testes de determinismo: rodar mesma entrada 100 vezes, verificar mesma decisão de bloqueio ou liberação, com mesma prova.
- Testes de adversário: prompt injection via documento, tentativa de inferência, tentativa de bypass de clearance, tentativa de ação sem sandbox. Todos devem bloquear com prova.

Compliance determinístico em 3 exemplos:

- LGPD: REG-004 Consentimento. Se consentimento = falso, excluir atributo Regulado. Determinístico. Sem exceção por confiança neural.
- Separação de funções: Se solicitante = aprovador, bloquear. Determinístico. Sem exceção por urgência, salvo regra explícita de exceção com aprovação de outro nível.
- Retenção: Se idade do PBX > política, arquivar ou excluir. Determinístico. Com job e prova.

#### 33.4 Arquitetura do Motor Neurosimbólico

Componentes do Motor, para o arquiteto desenhar:

- Ontologia Service: gerencia ontologia, dicionário, versionamento, validação de tipos.
- Rule Engine: executa regras compiladas, com cache, com prova, com testes. É determinístico.
- Constraint Solver: resolve restrições de decisão, como orçamento, prazo, separação de funções, com solução ótima ou com prova de inviabilidade.
- Proof Service: gera, armazena e verifica árvores de prova, com hash encadeado.
- Sandbox Service: simula ações, com cópia de estado, sem efeito real, com rollback.
- Policy Service: gerencia políticas de GenLLMGwy, de clearance, de propósito, com versionamento.
- Verification API: MCE Verify, única porta para verificar qualquer proposta neural, geração ou ação. Todos os produtos chamam essa API.

COMO integrar: Todos os produtos chamam MCE Verify antes de: publicar chunk, recuperar chunk, gerar resposta, chamar modelo, persistir conhecimento, executar ação, treinar aluno, destilar, decidir. Nenhum produto pode pular Verify. Verify é síncrono para alto impacto, assíncrono com prova para baixo impacto, mas sempre com log.

Fluxo universal: Proposta_neural -> MCE Verify (Simbólico) -> Se C=1, Executar com Prova. Se C=0, Bloquear com Prova. Se precisa de humano, HITL com Prova parcial.

### 34. Exemplos completos de operação neurosimbólica

#### Exemplo 1 - Salário médio

Pergunta: Qual é o salário médio da equipe de vendas? Sem Motor, LLM busca embeddings, encontra 3 salários, faz média e responde, podendo vazar dado individual por inferência. Com Motor: 1) Neural recupera chunks de salário. 2) Simbólico verifica: usuário tem clearance para ver salário individual? Não. Pode ver agregado? Só se N >= 10 e regra permitir. 3) Simbólico conta: N = 4, menor que 10. Bloqueia agregado. 4) Simbólico verifica inferência: mostrar média de 4 permitiria inferir salário individual? Sim. Bloqueia. 5) Resposta final: dado insuficiente por governança, N insuficiente para agregação segura, solicite acesso com propósito explícito. Mesma pergunta, mesmo usuário, amanhã: mesmo bloqueio. Determinístico. Com prova.

#### Exemplo 2 - Contratação com condição

Fonte: PBX Call 8821, 12 jan, 14:02, Maria e João. Chunk 4: João diz que Acme sinalizou renovação de R$ 240 mil, com condição de suporte em 24h. Claim neural: Acme, condição, suporte 24h, confiança 0.82. Simbólico verifica: claim respeita ontologia? Sim. Entidades existem? Sim. Confidencialidade herdada? Confidencial. Combinada com linha do CRM Oportunidade 881, valor R$ 240 mil, estágio Negociação, corrobora valor, mas adiciona condição que altera custo e valor esperado. Cálculo determinístico: EV com suporte 24h = P(sucesso) * Valor - Custo_suporte. Sem suporte, EV é maior, mas P(sucesso) cai. GenDecisions mostra dois cenários, com prova. Nenhum cenário viola compliance.

#### Exemplo 3 - Ação bloqueada no Sandbox

Agente propõe: enviar proposta com preço de concorrente obtido por crawler. Neural propôs. Simbólico verifica: fonte é externa? Sim. Tem validador humano? Não. Tem lista de permissão? Sim. Tem consentimento para usar preço de concorrente? Sim, é público. Mas regra exige HITL para informação externa de alto impacto. Bloqueia envio, pede HITL. Humano valida. Sandbox simula envio. Simbólico verifica novamente: agora tem validador. Permite. Executa. Registra prova. Sem Sandbox, proposta seria enviada sem validação.

#### Exemplo 4 - Aluno que alucina

MicroLLM Aluno sugere: Contrato Acme é de R$ 300 mil. Neural gerou com alta confiança. Simbólico verifica: há chunk permitido que sustenta R$ 300 mil? Não. Há chunk que sustenta R$ 240 mil. Bloqueia afirmação de R$ 300 mil. Corrige para R$ 240 mil com citação, ou marca como desconhecido. Registra correção como sinal para re-treino do aluno. Prova registra que aluno alucinou e simbólico corrigiu.

#### Exemplo 5 - Decisão com alternativa eliminada por compliance

Alternativa A: Lançar agora. EV = R$ 420 mil. Alternativa B: Piloto. EV = R$ 285 mil. Neural estima P e EV. Simbólico verifica: A viola restrição de compliance financeiro, pois tem menos de 2 fontes independentes e sem fonte estruturada. Elimina A, mesmo com EV maior. Recomendação vira B, com prova de que A foi eliminada por regra, não por EV. Memo mostra eliminação, com regra e prova. Decisão é governada, não apenas ótima em EV.

### 35. Anexos, checklist do arquiteto e referências

#### Anexo A - Exemplo de ciclo completo com Motor

1. GenAKLmm tem contrato Acme, decisão passada de renovação e ticket de suporte. 2. Usuário abre GenCorpChat para preparar proposta. O chat entrega JIT: contrato, decisão passada, risco de suporte 24h, com verificação simbólica. 3. Falta preço de concorrente. O chat usa Internet e Agent Crawler para buscar preço público, com fonte externa marcada, lista de permissão verificada simbolicamente. Usa GenLLMGwy para sintetizar com MicroLLM especializado, com autorização simbólica. Humano valida. 4. Novo conhecimento, preço de concorrente validado, persiste no GenAKLmm, com prova. 5. Usuário pergunta no GenDecisions: devemos propor renovação com suporte 24h? O sistema formaliza, recupera evidência, encontra precedentes, simula cenários, calcula valor esperado com EV e EU determinísticos, verifica regras simbólicas, e entrega Memo com recomendação e prova. 6. Decisão registrada volta para GenAKLmm, com prova. 7. Com o tempo, MicroLLM Aluno aprende esse padrão e responde mais rápido na próxima proposta, mas sempre validando no GenAKLmm e no Motor.

#### Anexo B - Exemplo de cálculo de decisão com números

Alternativa A: Lançar agora. P(sucesso) = 0.60, Valor se sucesso = R$ 1.000.000, P(falha) = 0.40, Valor se falha = -R$ 200.000, Custo = R$ 100.000. EV(A) = 0.60*1.000.000 + 0.40*(-200.000) - 100.000 = R$ 420.000.

Alternativa B: Piloto com 20 clientes. P(sucesso) = 0.70, Valor se sucesso = R$ 500.000, P(falha) = 0.30, Valor se falha = -R$ 50.000, Custo = R$ 50.000. EV(B) = 0.70*500.000 + 0.30*(-50.000) - 50.000 = R$ 285.000.

EV(A) maior que EV(B), mas A é irreversível e tem downside maior. Se aversão a risco lambda é alta, B pode vencer no Score ajustado. O Memo deve mostrar EV, distribuição, risco e reversibilidade, não apenas EV. E deve mostrar que, se coletarmos dado sobre demanda, VPI pode justificar adiar e fazer piloto primeiro. E deve mostrar se A viola alguma regra simbólica, pois se violar, A é eliminada mesmo com EV maior.

#### Anexo C - Exemplo de regra formal com prova

REG-004 Consentimento. Se Entidade tipo Pessoa tem consentimento = falso, então excluir todos os atributos com classificação Regulado dessa Pessoa de qualquer recuperação, em qualquer Gate, em qualquer ação. Ação: Bloqueio. Severidade: Alta. Dono: DPO. Log obrigatório. Prova obrigatória. Determinístico.

#### Anexo D - Checklist para o arquiteto v4

- Desenhar diagrama do ecossistema com MCE no centro, GenAKLmm, GenCorpChat, GenDecisions, GenLLMGwy e MicroLLM Aluno ao redor, com os 4 gates e Sandbox.
- Definir ontologia, dicionário de entidades e relações, e esquema do grafo granular, como linguagem comum entre neural e simbólico.
- Definir Motor Neurosimbólico: Rule Engine, Constraint Solver, Proof Service, Sandbox Service, Policy Service, MCE Verify API, com determinismo e prova.
- Definir esquema do índice vetorial particionado por confidencialidade, com verificação simbólica.
- Definir mapeamento de cada sistema estruturado para o grafo, com CDC e qualidade, com verificação simbólica.
- Definir pipeline Ingest até Govern, chunking, dedup e resolução, com métricas e modelos matemáticos calibrados, com Verify em cada etapa.
- Definir taxonomia de confidencialidade e regras de herança simbólica.
- Definir motor de regras com formato, versionamento, testes de determinismo, testes de adversário e logs com prova.
- Definir GenLLMGwy: catálogo, roteamento neural, políticas simbólicas, custo, avaliação, fallback, com Verify antes e depois de cada chamada.
- Definir GenCorpChat: fluxos KMS, JIT, HITL, 4 fontes, persistência de volta, com Verify em cada passo e Sandbox para escritas.
- Definir GenDecisions: Objeto de Decisão, modelos neurais, cálculo determinístico, simulação, Memo, feedback de resultado real, com fórmulas de EV, EU, VPI, Monte Carlo, com restrições simbólicas.
- Definir Destilação: Distilled Nodes, perda de informação, herança de confidencialidade, com verificação simbólica de que nada foi perdido.
- Definir MicroLLM Aluno: LoRA, Knowledge Distillation, versionamento, testes de vazamento e avaliação versus professor, com guardrail simbólico.
- Definir APIs OpenAPI para os 4 produtos mais Aluno mais MCE Verify, com prova em todas as respostas de alto impacto.
- Definir avaliação, observabilidade, testes de segurança, testes de determinismo e plano de testes de Sandbox.
- Definir roadmap, SLA, custo e rollout por fases, com critérios de aceite da v4.

### Referências e modelos para validação por agentes

As fórmulas neste documento são hipóteses iniciais. Cada uma deve ser completada, calibrada e validada por um agente específico, com testes e assinatura, antes de ir para produção. O Motor Neurosimbólico exige que cada modelo tenha prova de validação.

| Modelo | Referência conceitual | Agente que deve validar |
|---|---|---|
| Fellegi-Sunter para Entity Resolution | Fellegi e Sunter, 1969, A Theory for Record Linkage | Agente de Entity Resolution |
| Jaccard e MinHash para near-duplicate | Near-duplicate detection por shingles e MinHash | Agente de Deduplicação |
| BM25 e RRF para recuperação híbrida | Cormack, Clarke e Buettcher, 2009, RRF | Agente de Recuperação |
| GNN Message Passing, GCN, TransE | Gilmer et al., Message Passing Neural Networks; TransE para grafos | Agente de Grafo e GNN |
| Knowledge Distillation com temperatura e KL | Hinton, Vinyals e Dean, 2015, Distilling the Knowledge in a Neural Network | Agente de Destilação de Modelos |
| LoRA | Hu et al., 2021, Low-Rank Adaptation | Agente de Fine-tuning |
| Utilidade esperada, Bayes, Valor da Informação | Savage, 1954; Raiffa e Schlaiffer; teoria de decisão Bayesiana | Agente de Decisão |
| Monte Carlo e sensibilidade | Simulação Monte Carlo, análise de sensibilidade | Agente de Simulação |
| Regressão, classificação, boosting, clustering | Modelos clássicos de ML, de regressão linear a gradient boosting | Agente de Data Science |
| LGPD e GDPR | Lei Geral de Proteção de Dados, GDPR | Agente de Governança e DPO |
| Motor Neurosimbólico, regras, solver, prova | Lógica, ontologia, Datalog, SHACL, Rego, constraint solving, prova formal | Agente de Motor Neurosimbólico do MCE |
| Sandbox, determinismo, auditoria | Sandbox, determinismo, log append-only com hash encadeado | Agente de Segurança e Auditoria |

Fim do documento final v4.0. Manter versionado. Qualquer mudança em ontologia, regra, modelo ou fórmula deve gerar nova versão, com migração, reindexação, re-treino, revalidação e nova prova planejados. Neural propõe. Simbólico dispõe. MCE garante.
