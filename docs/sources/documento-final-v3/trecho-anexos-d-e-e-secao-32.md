<!-- Trecho verbatim do documento-fonte (ver SOURCE-MANIFEST.md). Linhas 1160-1223 do texto extraído. -->

#### Anexo D - Exemplo de cálculo de decisão com números

Alternativa A: Lançar agora. P(sucesso) = 0.60, Valor se sucesso = R$ 1.000.000, P(falha) = 0.40, Valor se falha = -R$ 200.000, Custo = R$ 100.000. EV(A) = 0.60*1.000.000 + 0.40*(-200.000) - 100.000 = R$ 420.000.

Alternativa B: Piloto com 20 clientes. P(sucesso) = 0.70, Valor se sucesso = R$ 500.000, P(falha) = 0.30, Valor se falha = -R$ 50.000, Custo = R$ 50.000. EV(B) = 0.70*500.000 + 0.30*(-50.000) - 50.000 = R$ 285.000.

EV(A) maior que EV(B), mas A é irreversível e tem downside maior. Se aversão a risco lambda é alta, B pode vencer no Score ajustado. O Memo deve mostrar EV, distribuição, risco e reversibilidade, não apenas EV. E deve mostrar que, se coletarmos dado sobre demanda, VPI pode justificar adiar e fazer piloto primeiro.

#### Anexo E - Checklist para o arquiteto

- Desenhar diagrama do ecossistema com GenAKLmm, GenCorpChat, GenDecisions, GenLLMGwy e MicroLLM Aluno, com os 3 gates.

- Definir ontologia, dicionário de entidades e relações, e esquema do grafo granular.

- Definir esquema do índice vetorial particionado por confidencialidade.

- Definir mapeamento de cada sistema estruturado para o grafo, com CDC e qualidade.

- Definir pipeline Ingest até Govern, chunking, dedup e resolução, com métricas e modelos matemáticos calibrados.

- Definir taxonomia de confidencialidade e regras de herança.

- Definir motor de regras com formato, versionamento e logs.

- Definir GenLLMGwy: catálogo, roteamento, políticas, custo, avaliação, fallback.

- Definir GenCorpChat: fluxos KMS, JIT, HITL, 4 fontes, persistência de volta.

- Definir GenDecisions: Objeto de Decisão, modelos, simulação, Memo, feedback de resultado real, com fórmulas de EV, EU, VPI, Monte Carlo.

- Definir Destilação: Distilled Nodes, perda de informação, herança de confidencialidade.

- Definir MicroLLM Aluno: LoRA, Knowledge Distillation, versionamento, testes de vazamento e avaliação versus professor.

- Definir APIs OpenAPI para os 4 produtos mais Aluno.

- Definir avaliação, observabilidade e plano de testes de segurança.

- Definir roadmap, SLA, custo e rollout por fases.

### 32. Referências e modelos para validação por agentes

As fórmulas neste documento são hipóteses iniciais. Cada uma deve ser completada, calibrada e validada por um agente específico, com testes e assinatura, antes de ir para produção.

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

Fim do documento final v3.0. Manter versionado. Qualquer mudança em ontologia, regra, modelo ou fórmula deve gerar nova versão, com migração, reindexação, re-treino e revalidação planejados.
