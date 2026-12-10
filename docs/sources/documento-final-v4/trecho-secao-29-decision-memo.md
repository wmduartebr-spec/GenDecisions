<!-- Trecho verbatim do documento-fonte V4 (ver SOURCE-MANIFEST.md). Linhas 541-556 do texto extraído. -->

### 29. Experiência: Chat JIT e Decision Memo

Chat do GenCorpChat: conversa com contexto da tarefa, citações clicáveis, sugestão de conhecimento existente, proposta de persistência, modo HITL visível, histórico com trilha e prova simbólica visível quando usuário tem permissão.

KMS JIT: ao abrir ticket, contrato, proposta ou reunião, o sistema entrega automaticamente pacote: precedentes, contrato, decisão passada, risco, próximos passos. Sem busca manual. COMO: trigger por evento de abertura de tarefa, com busca governada e pacote pré-montado, verificado simbolicamente.

Decision Memo: estrutura obrigatória:

1. Pergunta e Objeto de Decisão
2. Recomendação em uma frase, com confiança e valor esperado
3. Alternativas em tabela: valor esperado, custo, risco, reversibilidade, aderência a regras simbólicas
4. Evidências com citações clicáveis
5. Contradições e como foram tratadas
6. Dados bloqueados por confidencialidade e por que, com regra que bloqueou
7. Incertezas e o que falta
8. Cenários base, otimista, pessimista, com sensibilidade
9. Próximos passos e responsável
10. O que mudaria a recomendação
11. Trilha de auditoria e prova simbólica

Regra de UX: Nunca mostrar chunk Restrito ou Regulado para usuário sem clearance, mesmo como preview ou snippet. Nunca mostrar contagem que permita inferência de dado restrito. O simbólico verifica UX antes de renderizar.
