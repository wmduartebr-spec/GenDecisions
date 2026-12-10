<!-- Trecho verbatim do documento-fonte V4 (ver SOURCE-MANIFEST.md). Linhas 401-463 do texto extraído. -->

## Parte E - GenDecisions: Decisão Científica

### 21. GenDecisions: O QUE e COMO calcular decisões

O QUE: Processo científico e sistemático para conduzir decisões específicas, com base em informação proprietária e governada do GenAKLmm, produzindo previsões, projeções e decisões melhores, governadas e compliant. No GenDecisions, a divisão neurosimbólica é mais explícita: neural estima, simbólico restringe, determinístico calcula.

COMO passo a passo, do início ao fim:

Passo 1 - Formalizar: Transformar pergunta em Objeto de Decisão. Objetivo mensurável, restrições duras e moles, alternativas iniciais, incógnitas, prazo, responsável, critério de sucesso. Incluir restrições de governança do motor de regras. Validar Objeto com usuário antes de calcular. Restrições duras são simbólicas e não negociáveis.

Passo 2 - Recuperar evidência governada: Buscar no GenAKLmm apenas subgrafo visível. Incluir estruturado para números e não estruturado para contexto. Registrar queries, chunk_ids e prova simbólica.

Passo 3 - Pontuar evidência: Para cada chunk e claim, calcular peso neural por corroborração após dedup, recência, autoridade da fonte, confiança de extração e qualidade. Marcar contradições explicitamente com verificação simbólica.

Passo 4 - Encontrar precedentes: kNN sobre decisões passadas no grafo. O que foi feito, por quem, com que evidência, e qual foi o resultado real. Ver Seção 22. O simbólico garante que precedente só é usado se for comparável por ontologia.

Passo 5 - Gerar alternativas: Alternativas viáveis, incluindo status quo, piloto, adiamento e cancelamento. Eliminar alternativas que violam regras simbólicas, mesmo com EV alto.

Passo 6 - Prever e simular: Para cada alternativa, prever resultado com modelos neurais. Gerar distribuição, não apenas ponto. Simular cenários e sensibilidade com cálculo determinístico. Ver Seção 23.

Passo 7 - Calcular valor esperado: Valor Esperado = soma de Probabilidade x Valor - Custo. Ajustar por risco, reversibilidade e aderência estratégica. Calcular confiança a partir de cobertura e acordo das evidências. Cálculo é determinístico e reproduzível.

Passo 8 - Produzir Memo: Recomendação, alternativas, evidências com citações, contradições, dados bloqueados, incertezas, próximos passos e o que mudaria a recomendação. O simbólico verifica cada afirmação do Memo tem citação permitida.

Passo 9 - Registrar e aprender: Gravar decisão e resultado esperado como Evento de Decisão no GenAKLmm, com prova. Quando resultado real chegar, comparar previsto versus real e atualizar aprendizado neural e regras simbólicas.

Regra de ouro: Se evidência é insuficiente, dizer que é insuficiente, indicar o que falta e estimar custo de decidir sem ela, em vez de inventar confiança. O simbólico impede inflar confiança.

### 22. Modelos de Data Science: COMO prever, classificar, clusterizar e simular

| Família | Uso no GenDecisions | Entrada do GenAKLmm | COMO inicial |
|---|---|---|---|
| Regressão linear e regularizada | Previsão de receita, custo, prazo, churn | Séries estruturadas mais features de grafo | Minimizar erro quadrático com regularização L1/L2, validar fora da amostra |
| Regressão logística | Probabilidade de sucesso, aprovação, inadimplência | Features estruturadas mais claims | p = sigmoid(w x + b), calibrar probabilidade |
| Árvore de decisão | Regras explícitas e explicáveis | Features de decisões passadas | Dividir por ganho de informação ou Gini, podar para evitar overfitting |
| Random Forest | Voto robusto, redução de variância | Muitas features, precedentes | Treinar muitas árvores com bootstrap, prever por moda ou média |
| Gradient Boosting | Correção iterativa de erro, alta precisão em tabular | Dados estruturados mais erro passado | F(m) = F(m-1) + eta h(m), onde h corrige resíduo, eta é taxa de aprendizado |
| kNN | Precedentes mais similares | Embeddings de decisões mais grafo | Encontrar k vizinhos por cosseno, prever por moda ou média ponderada |
| k-Means | Segmentação de clientes, riscos, projetos | Embeddings de entidades | Iterar: atribuir cada ponto ao centroide mais próximo, atualizar centroide como média, até convergir |
| Séries temporais | Previsão de demanda, sazonalidade, tendência | Séries estruturadas com validade temporal | Decompor tendência, sazonalidade e resíduo, validar com backtest |
| Redes neurais | Padrões em texto e multimodal | Chunks mais embeddings | a = sigmoid(W x + b) em camadas, com dropout e validação |
| LLM com RAG governado | Síntese, decomposição, alternativas, Memo | Apenas subgrafo permitido, com citações e verificação simbólica | Via GenLLMGwy, com Gate 3 exigindo citação e prova |
| Simulação Monte Carlo | Distribuição e sensibilidade | Distribuições de parâmetros | Amostrar N cenários, calcular resultado para cada, estimar distribuição, com seed fixa |

Modelos matemáticos iniciais para validação:

Gini: G = 1 - soma_k p_k^2, onde p_k é proporção da classe k no nó

Regressão: y_chapeu = w x + b, com perda MSE = (1/n) soma (y - y_chapeu)^2

Logística: p = 1 / (1 + exp(-(w x + b)))

Gradient Boosting: F_m(x) = F_{m-1}(x) + eta * h_m(x), onde h_m minimiza perda sobre resíduos

kNN: previsão = moda ou média dos k vizinhos mais próximos por cos ou euclidiana

k-Means: mu_j = média dos pontos no cluster j, repetir até convergir

Rede neural: a = sigma(W x + b), com sigma como sigmoid ou ReLU, em camadas

NOTA PARA AGENTE ESPECIFICO: Agente de Data Science deve escolher modelo por tipo de dado, calibrar hiperparâmetros, validar fora da amostra, medir calibração e explicar modelo para decisão de alto risco. O Motor Neurosimbólico exige que modelo de alto risco seja explicável e tenha prova de validação.

### 23. Cálculo da decisão: valor esperado, utilidade, risco, valor da informação, Monte Carlo

O QUE: Decisão não é escolher a opção com maior previsão pontual. É escolher a opção com maior utilidade esperada, sob incerteza, risco e governança. Neural estima P, simbólico define U e restrições, determinístico calcula EU.

Modelo 1 - Valor esperado e utilidade esperada:

Valor Esperado: EV(d) = soma_i P(resultado_i | d) * Valor(resultado_i) - Custo(d)

Utilidade Esperada: EU(d) = soma_i P(resultado_i | d, evidência) * U(resultado_i, d), onde U é utilidade, que pode incluir aversão a risco

Decisão ótima neurosimbólica: d* = argmax_{d: C_simbolico(d)=1} EU(d), sujeito a restrições de governança e compliance

COMO: Para cada alternativa, listar resultados possíveis, estimar probabilidade com modelos neurais do GenDecisions, atribuir valor e utilidade com dono de negócio e regras simbólicas, calcular EV e EU, ordenar. Registrar probabilidades, valores, fontes e prova. Se utilidade não for linear, como aversão a perda, usar função de utilidade côncava, calibrada com negócio. O cálculo é determinístico: mesmas entradas, mesmo resultado.

Modelo 2 - Atualização Bayesiana:

Posterior: P(theta | dados) = P(dados | theta) * P(theta) / P(dados), onde theta é parâmetro incerto, como demanda, e dados são evidência do GenAKLmm

COMO: Começar com prior a partir de precedentes. Atualizar com nova evidência, como novo contrato ou nova chamada de PBX. Recalcular EV com posterior. Registrar prior, likelihood e posterior para auditoria. O simbólico verifica se prior e dados respeitam ontologia e governança.

Modelo 3 - Valor da informação:

Valor da Informação Perfeita: VPI = E[ max_d EU(d | informação perfeita) ] - max_d EU(d | evidência atual)

Valor da Informação Amostral: EVSI = E[ max_d EU(d | nova amostra) ] - max_d EU(d | evidência atual)

COMO: Se VPI é alto, vale a pena coletar mais dado antes de decidir. Se VPI é baixo, decidir agora. O GenDecisions deve recomendar: decidir agora, coletar dado X, ou fazer piloto. O custo de coletar dado deve ser comparado com VPI. O simbólico verifica se coletar dado X é permitido por consentimento e propósito. AGENTE: Agente de Decisão deve validar cálculo de VPI e EVSI por caso.

Modelo 4 - Risco e reversibilidade:

Risco ajustado inicial: Score(d) = EU(d) - lambda * Risco(d) + mu * Reversibilidade(d), onde lambda é aversão a risco e mu é valor da reversibilidade, calibráveis

Exemplo de risco: Risco(d) = P(pior resultado) * Perda(pior resultado), ou desvio padrão da distribuição de resultados

COMO: Alternativa irreversível com alto downside deve ser penalizada, mesmo com EV alto. Alternativa reversível, como piloto, ganha bônus. Registrar lambda e mu usados e quem aprovou. O simbólico verifica se reversibilidade declarada é real no grafo, por exemplo se contrato tem cláusula de saída.

Modelo 5 - Monte Carlo e sensibilidade:

Monte Carlo: para s = 1 até N, amostrar theta_s de P(theta), calcular resultado_s = Modelo(d, theta_s), estimar distribuição de resultado_s

Sensibilidade: variar um parâmetro por vez, medir mudança em EV(d), identificar qual parâmetro mais muda a decisão

COMO: Amostrar N = 1000 ou mais cenários, com seed fixa para reprodutibilidade. Gerar distribuição, intervalo de confiança, probabilidade de atingir meta, pior caso. Fazer análise de sensibilidade para as 3 variáveis mais importantes. Registrar seed, N, distribuições e resultados. O determinismo vem da seed fixa e do cálculo reproduzível. AGENTE: Agente de Simulação deve validar distribuições, N e reprodutibilidade.

Modelo 6 - Confiança da decisão:

Confiança inicial: Conf(d) = w1 * Cobertura + w2 * Acordo + w3 * Corroboração + w4 * Frescor, onde cada termo em [0,1] e soma de w = 1

Cobertura = fração de incógnitas cobertas por evidência. Acordo = 1 - taxa de contradição. Corroboração = fração de claims com >=2 fontes independentes. Frescor = fração de evidência dentro da validade.

COMO: Se confiança é baixa, o Memo deve dizer que é baixa, indicar o que falta e estimar custo de decidir sem essa evidência. Nunca inflar confiança com texto confiante. O simbólico impede que confiança seja maior que o que a evidência sustenta.
