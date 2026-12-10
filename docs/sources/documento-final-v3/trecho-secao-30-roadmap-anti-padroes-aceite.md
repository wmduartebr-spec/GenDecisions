<!-- Trecho verbatim do documento-fonte (ver SOURCE-MANIFEST.md). Linhas 1056-1145 do texto extraído. -->

### 30. Roadmap, riscos, anti-padrões e critérios de aceite

| Fase | Entrega | Critério de saída |
|---|---|---|
| Fase 0 - Fundação | Ontologia, grafo, contratos, motor de regras v1, auditoria, GenLLMGwy v1 | Ontologia aprovada, regras nos 3 gates, gateway roteando |
| Fase 1 - GenAKLmm Core | Ingestão de 3 fontes, dedup, chunking, grafo, busca híbrida | Busca com citações, sem vazamento |
| Fase 2 - Governança | Classificação por chunk, RAG com clearance, motor semântico completo | Testes de vazamento e inferência passando |
| Fase 3 - Estruturado mais Voz | ERP e CRM, PBX com ASR | Números via estruturado, voz com timestamps |
| Fase 4 - GenCorpChat v1 | KMS, JIT, HITL, 4 fontes, persistência de volta | Conhecimento novo persistido com validação e trilha |
| Fase 5 - GenDecisions v1 | Objeto de Decisão, precedentes, previsão tabular, Memo | Memo completo com valor esperado e citações |
| Fase 6 - Destilação e Aluno | Distilled Nodes, LoRA, MicroLLM Aluno v1 | Aluno com qualidade acima do limiar, sem vazamento por pesos |
| Fase 7 - Avançado | Monte Carlo, séries temporais, crawlers em escala, feedback de resultado real | Previsão versus real monitorado |
| Fase 8 - Escala | Multi-tenant, otimização de custo, curadoria em escala | SLA, custo por decisão e qualidade estáveis |

Riscos e anti-padrões, com COMO evitar:

Anti-padrão 1: Tratar LLM como memória. Correto: LLM é síntese, memória é grafo mais vetor governado.

Anti-padrão 2: Filtrar confidencialidade após a geração. Correto: filtrar antes da recuperação.

Anti-padrão 3: Contar duplicata como corroboração. Correto: dedup antes de contar.

Anti-padrão 4: Classificar documento inteiro. Correto: classificar por chunk, atributo e relação.

Anti-padrão 5: Regra apenas em prompt. Correto: regra executável e auditável.

Anti-padrão 6: Chat sem persistência. Correto: conhecimento novo validado volta para GenAKLmm.

Anti-padrão 7: Chamar modelo direto, sem gateway. Correto: todo modelo passa pelo GenLLMGwy.

Anti-padrão 8: Destilar memória base e apagar granular. Correto: destilar como camada, com distilled-from.

Anti-padrão 9: MicroLLM aluno como única fonte. Correto: aluno mais RAG no GenAKLmm, sempre.

Anti-padrão 10: Previsão sem intervalo. Correto: sempre distribuição, cenários e sensibilidade.

Critérios de aceite: O sistema só está pronto quando todos passam:

- Toda pergunta retorna citações válidas para chunks permitidos, sem alucinação em auditoria humana.

- Usuário sem clearance não consegue recuperar, inferir ou ver snippet de chunk Restrito.

- Mesmo fato em 3 fontes conta como 1, com 3 fontes ligadas.

- Número financeiro vem de agregação reproduzível, não de estimativa.

- Duas fontes contraditórias são exibidas, não ocultadas.

- Regras de separação de funções, consentimento e propósito bloqueiam e logam.

- GenCorpChat: conhecimento novo só persiste após HITL e Govern, com proveniência externa marcada.

- GenLLMGwy: nenhuma chamada de modelo ocorre fora do gateway, com custo e modelo registrados.

- Memo contém recomendação, alternativas, valor esperado, risco, evidências e trilha.

- Cada decisão pode ser refeita a partir do log, com mesmas fontes e regras versionadas.

- Eliminação de dado pessoal propaga para grafo, vetor e logs, com registro da eliminação.

- MicroLLM Aluno: qualidade acima do limiar, sem vazamento por pesos, com versão e snapshot registrados.

- Busca híbrida governada responde dentro do SLA, com custo por decisão monitorado.
