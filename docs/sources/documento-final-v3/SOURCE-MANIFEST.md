# Manifesto de origem — Documento Final v3.0

**Arquivo original:** `GenAKLmm-GenCorpChat-GenDecisions-Documento-Final-V3.docx`
**Path original:** `/Users/wduarte/Downloads/GenAKLmm-GenCorpChat-GenDecisions-Documento-Final-V3.docx`
**SHA-256 (arquivo completo):** `e2242bd79b7ea5cef42325249202ed05fde5a9f000fa39015e6e10b015116d29`
**Hash curto do AKL (Aetheris Knowledge Lake):** `e2242bd79b7ea5ce`
**Data da extração:** 2026-11-19
**Ferramenta de extração:** `mcp__genakl__parse_document` + `mcp__genakl__save_knowledge_synthesis` (OCR/parse de alta resolução, 1223 linhas de texto extraído).
**Status declarado pelo próprio documento:** "v3.0, Documento Final Completo de Especificação para o Arquiteto de IA". O documento se autodeclara, na Seção 32, como contendo "hipóteses iniciais" para toda fórmula matemática, "cada uma deve ser completada, calibrada e validada por um agente específico, com testes e assinatura, antes de ir para produção".

## O que este repositório copia, e o que não copia

Este diretório preserva, **byte a byte idênticos à origem** (sem edição manual de texto, link ou nomenclatura — conforme `AGENTS.md`), os trechos do documento que fundamentam decisões derivadas do GenDecisions:

- `trecho-definicao-3.4-gendecisions.md` — definição oficial do GenDecisions (Seção 3.4) e do MicroLLM Aluno (3.5, para contraste de fronteira).
- `trecho-genllmgwy-secao-17.md` — Seção 17 completa (GenLLMGwy), fundamenta a regra "toda chamada de modelo passa pelo gateway".
- `trecho-parte-e-secoes-21-23.md` — Parte E completa (Seções 21, 22 e 23): o pipeline de 9 passos, a família de modelos de Data Science e os 6 modelos de cálculo de decisão. É o núcleo do GenDecisions.
- `trecho-secao-29-decision-memo.md` — Seção 29 (estrutura obrigatória do Decision Memo, 11 campos).
- `trecho-secao-30-roadmap-anti-padroes-aceite.md` — Seção 30 completa (roadmap de 9 fases, 10 anti-padrões, critérios de aceite do ecossistema).
- `trecho-anexos-d-e-e-secao-32.md` — Anexo D (exemplo numérico de cálculo de decisão), Anexo E (checklist do arquiteto) e Seção 32 (referências conceituais para validação por agente especialista).

**O que NÃO está copiado neste repositório:** as Partes B, C (Seções 4-16, exceto a 17) e F (Seções 24-25), que especificam GenAKLmm, confidencialidade/governança/motores de regra e MicroLLM Aluno — matéria de outros repositórios (GenAKLmm) ou fora da composição canônica atual. Quem precisar do documento inteiro deve consultar `GenCorpChat/docs/sources/genaklmm-corpchat-decisions-v3/`, que já preserva a cópia completa (1223 linhas) para fins do GenCorpChat.

## Por que a extração não foi refeita aqui

A cópia completa do documento V3 já existe, íntegra, em `GenCorpChat/docs/sources/genaklmm-corpchat-decisions-v3/` (outra sessão, 2026-11-19, mesmo SHA-256). Reextrair o documento inteiro neste repositório duplicaria uma fonte que já tem um dono — este manifesto preserva apenas os trechos que o GenDecisions cita diretamente, com proveniência completa, em vez de copiar o documento inteiro de novo.
