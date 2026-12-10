<!-- Trecho verbatim do documento-fonte V4 (ver SOURCE-MANIFEST.md). Linhas 557-597 do texto extraído. -->

### 30. Roadmap, riscos, anti-padrões e critérios de aceite

| Fase | Entrega | Critério de saída |
|---|---|---|
| Fase 0 - Fundação | Ontologia, grafo, contratos, motor de regras v1, auditoria, GenLLMGwy v1, Motor Neurosimbólico v1 | Ontologia aprovada, regras nos 3 gates, gateway roteando, motor verificando com prova |
| Fase 1 - GenAKLmm Core | Ingestão de 3 fontes, dedup, chunking, grafo, busca híbrida | Busca com citações, sem vazamento, com prova |
| Fase 2 - Governança | Classificação por chunk, RAG com clearance, motor semântico completo, Sandbox | Testes de vazamento e inferência passando, com prova |
| Fase 3 - Estruturado mais Voz | ERP e CRM, PBX com ASR | Números via estruturado, voz com timestamps e prova |
| Fase 4 - GenCorpChat v1 | KMS, JIT, HITL, 4 fontes, persistência de volta | Conhecimento novo persistido com validação, trilha e prova |
| Fase 5 - GenDecisions v1 | Objeto de Decisão, precedentes, previsão tabular, Memo | Memo completo com valor esperado, citações e prova |
| Fase 6 - Destilação e Aluno | Distilled Nodes, LoRA, MicroLLM Aluno v1, guardrail simbólico | Aluno com qualidade acima do limiar, sem vazamento por pesos, com prova |
| Fase 7 - Avançado | Monte Carlo, séries temporais, crawlers em escala, feedback de resultado real, solver avançado | Previsão versus real monitorado, com prova |
| Fase 8 - Escala | Multi-tenant, otimização de custo, curadoria em escala, prova em escala | SLA, custo por decisão e qualidade estáveis, com prova |

Riscos e anti-padrões, com COMO evitar:

- Anti-padrão 1: Tratar LLM como memória. Correto: LLM é síntese, memória é grafo mais vetor governado, com verificação simbólica.
- Anti-padrão 2: Filtrar confidencialidade após a geração. Correto: filtrar antes da recuperação, simbolicamente.
- Anti-padrão 3: Contar duplicata como corroboração. Correto: dedup antes de contar, com regra de independência.
- Anti-padrão 4: Classificar documento inteiro. Correto: classificar por chunk, atributo e relação.
- Anti-padrão 5: Regra apenas em prompt. Correto: regra executável, versionada e auditável, com prova.
- Anti-padrão 6: Chat sem persistência. Correto: conhecimento novo validado volta para GenAKLmm, com prova.
- Anti-padrão 7: Chamar modelo direto, sem gateway. Correto: todo modelo passa pelo GenLLMGwy e pelo Motor.
- Anti-padrão 8: Destilar memória base e apagar granular. Correto: destilar como camada, com distilled-from e prova.
- Anti-padrão 9: MicroLLM aluno como única fonte. Correto: aluno mais RAG no GenAKLmm, mais verificação simbólica, sempre.
- Anti-padrão 10: Previsão sem intervalo. Correto: sempre distribuição, cenários e sensibilidade, com cálculo determinístico.
- Anti-padrão 11: Ação sem sandbox. Correto: nenhuma ação de alto impacto sem simulação e verificação simbólica.
- Anti-padrão 12: Compliance probabilístico. Correto: compliance é determinístico, com regra, prova e log.

Critérios de aceite: O sistema só está pronto quando todos passam:

- Toda pergunta retorna citações válidas para chunks permitidos, sem alucinação em auditoria humana, com prova simbólica.
- Usuário sem clearance não consegue recuperar, inferir ou ver snippet de chunk Restrito, com bloqueio e prova.
- Mesmo fato em 3 fontes conta como 1, com 3 fontes ligadas, com regra de independência.
- Número financeiro vem de agregação reproduzível, não de estimativa, com cálculo determinístico.
- Duas fontes contraditórias são exibidas, não ocultadas, com prova de que ambas foram preservadas.
- Regras de separação de funções, consentimento e propósito bloqueiam e logam com prova, de forma determinística.
- GenCorpChat: conhecimento novo só persiste após HITL e Govern, com proveniência externa marcada e prova.
- GenLLMGwy: nenhuma chamada de modelo ocorre fora do gateway, com custo, modelo e prova registrados.
- Memo contém recomendação, alternativas, valor esperado, risco, evidências, trilha e prova.
- Cada decisão pode ser refeita a partir do log, com mesmas fontes e regras versionadas, chegando ao mesmo resultado de bloqueio ou liberação.
- Eliminação de dado pessoal propaga para grafo, vetor, logs e pesos do aluno, com registro da eliminação e prova.
- MicroLLM Aluno: qualidade acima do limiar, sem vazamento por pesos, com versão, snapshot e prova.
- Busca híbrida governada responde dentro do SLA, com custo por decisão monitorado.
- Motor Neurosimbólico: mesma entrada, mesma regra, mesma decisão, sempre. Prova gerada para cada bloqueio e liberação de alto impacto.
- Nenhuma ação de alto impacto executa sem passar por Sandbox do MCE, com simulação, verificação e prova.
