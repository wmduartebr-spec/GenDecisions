# Manifesto de origem — Documento Final v4.0

**Arquivo original:** `GenAKLmm-GenCorpChat-GenDecisions-Documento-Final-V4.docx`
**Path original:** `/Users/wduarte/Downloads/GenAKLmm-GenCorpChat-GenDecisions-Documento-Final-V4.docx`
**SHA-256 (arquivo completo):** `fb16fb4602e61044b10bd017c80e0891457cf7738298ba5ee78c1349a11d1260`
**Data da extração:** 2026-11-22
**Ferramenta de extração:** `python-docx`, em modo somente-leitura, iterando `document.element.body` para preservar a ordem real de parágrafos e tabelas. **Diferente da extração da V3** (`mcp__genakl__parse_document`, indisponível nesta sessão — venv do GenAKLmm ausente — `ENOENT: /Users/wduarte/GenAKLmm/venv/bin/python`) e do `doc-deep-reader` (tentado primeiro; recusado pelo MCP gateway por falta de tenant autenticado: `decisao_recusada`/`mcp_gateway`/`sem tenant autenticado`). `pandoc` foi bloqueado por um hook de proteção de peças jurídicas (falso positivo para este documento técnico; não contornado — usado o caminho permitido).
**Status declarado pelo próprio documento:** tabela de metadados do documento diz: *"Versão | Final v4.0 - Substitui v1.0, v2.0 e v3.0. Incorpora tudo."* e *"Status dos modelos matemáticos | HIPÓTESES INICIAIS. Devem ser completadas, calibradas e validadas por agentes específicos antes da implementação. Nenhuma fórmula neste documento é definitiva."*

## O que mudou da V3 para a V4 (relevante ao GenDecisions)

- **Parte H inteira é nova** (Seções 31-35): "Motor Neurosimbólico do MCE: Kernel Central". Não existe equivalente na V3. A Seção 32.4 trata especificamente de como o Motor se integra ao GenDecisions.
- **Numeração da Seção 3 mudou.** Na V3, GenDecisions era a definição §3.4 e MicroLLM Aluno era §3.5 (conforme `docs/sources/documento-final-v3/trecho-definicao-3.4-gendecisions.md`). Na V4, foi inserida uma nova subseção §3.4 "GenLLMGwy" (fronteira), empurrando GenDecisions para **§3.5** e MicroLLM Aluno para **§3.6**. Referências a "§3.4" para GenDecisions, em qualquer documento derivado antigo, ficam desatualizadas se a V4 virar fonte ativa.
- **Seção 17 (GenLLMGwy) foi reescrita**, não só a Parte H é nova: a V4 insere linguagem neurosimbólica em praticamente toda seção já existente na V3 (ex.: "Roteamento" vira "Roteamento neural", "Políticas" vira "Políticas simbólicas", adiciona "com prova" a quase toda frase de auditoria, adiciona a fórmula "Chamada final: Permitir_chamada = Roteamento_neural(m) E C_simbolico(...) = 1" que a V3 não tinha).
- **Seções 21-23 (Parte E, núcleo do GenDecisions) têm o mesmo conteúdo factual da V3** — pipeline de 9 passos, Objeto de Decisão, os 6 modelos de cálculo (EV/EU, Bayes, VPI/EVSI, risco-reversibilidade, Monte Carlo, confiança), mesmo exemplo numérico do Anexo B. A V4 acrescenta linguagem neurosimbólica pontual (ex.: Passo 9 ganha "com prova"; §21 abre com "No GenDecisions, a divisão neurosimbólica é mais explícita").
- **Seção 22 ganhou tabela própria** ("Família | Uso no GenDecisions | Entrada do GenAKLmm | COMO inicial") que a V3 não tinha nesse formato — mesmo conteúdo, com uma coluna nova ("Entrada do GenAKLmm").
- **Decision Memo (§29):** campo 6 ganhou "com regra que bloqueou"; campo 11 mudou de "Trilha de auditoria" para "Trilha de auditoria **e prova simbólica**".
- **Anti-padrões (§30):** de 10 para **12** — novos: Anti-padrão 11 (ação sem sandbox) e Anti-padrão 12 (compliance probabilístico). Ambos relevantes ao Passo 9 e ao Passo 7 do GenDecisions.
- **Roadmap (§30):** Fase 5 (GenDecisions v1) ganhou "e prova" no critério de saída.

## O que este diretório copia, e o que não copia

Preserva, **byte a byte idênticos à origem** (sem edição manual de texto, link ou nomenclatura, conforme `AGENTS.md`), os trechos que fundamentam decisões derivadas do GenDecisions — mesmo critério de seleção da V3, mais a Parte H inteira por ser nova e diretamente aplicável:

- `trecho-definicoes-3.1-3.4-3.5-3.6.md` — §3.1 (MCE e Motor Neurosimbólico, novo), §3.4 (GenLLMGwy, novo como subseção própria), §3.5 (GenDecisions, era §3.4 na V3) e §3.6 (MicroLLM Aluno, era §3.5 na V3).
- `trecho-genllmgwy-secao-17.md` — Seção 17 completa, versão V4 (reescrita com linguagem neurosimbólica).
- `trecho-parte-e-secoes-21-23.md` — Parte E completa (Seções 21, 22 e 23): núcleo do GenDecisions, incluindo a tabela nova da Seção 22.
- `trecho-secao-29-decision-memo.md` — Seção 29 (Decision Memo, 11 campos, com a mudança do campo 11).
- `trecho-secao-30-roadmap-anti-padroes-aceite.md` — Seção 30 completa, incluindo a tabela de roadmap e os 12 anti-padrões (eram 10 na V3).
- `trecho-parte-h-motor-neurosimbolico-secoes-31-35.md` — Parte H inteira (Seções 31-35): o Motor Neurosimbólico do MCE, kernel central novo na V4, com a Seção 32.4 específica do GenDecisions.

**O que NÃO está copiado neste diretório:** as Partes B, C (Seções 4-16, exceto a 17) e F (Seções 24-25), pela mesma razão da V3 — especificam GenAKLmm, confidencialidade/governança/motores de regra e MicroLLM Aluno, matéria de outros repositórios ou fora da composição canônica atual deste repositório. Seções 1, 2, 18-20, 24-28 (Origem/Visão, GenCorpChat, Destilação, Entrega) também não copiadas, mesmo critério.

## Pendência explícita desta recaptura

Este manifesto registra a captura da V4. **Não decide** se o "Motor Neurosimbólico/MCE Verify API" da Parte H é uma 4ª dependência síncrona do GenDecisions ou se mapeia para uma função já coberta pelo GenCore0 na ADR-0001 — essa é uma pergunta de arquitetura em aberto, a resolver separadamente (ver conversa que motivou esta recaptura). Nenhum documento derivado (`architecture.md`, `design.md`, `docs/specs/gendecisions.md`, `adr/`) foi alterado por este commit de recaptura.
