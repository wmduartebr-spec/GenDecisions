<!-- Trecho verbatim do documento-fonte V4 (ver SOURCE-MANIFEST.md). Linhas 337-351 do texto extraído. -->

### 17. GenLLMGwy: COMO governar LLMs e MicroLLMs

O QUE: Único caminho para chamar qualquer modelo. Nenhum produto chama modelo diretamente. Neural propõe roteamento, simbólico autoriza chamada.

COMO:

- Catálogo: registrar cada modelo com capacidades, custo por token, latência, idioma, janela, nível de segurança, avaliação de qualidade e alucinação. Incluir LLMs gerais, especializados e MicroLLMs.

- Roteamento neural: escolher menor modelo capaz de resolver a tarefa com qualidade exigida. Exemplo: classificação e extração vão para MicroLLM. Síntese complexa e decisão vão para LLM maior. Domínio jurídico ou financeiro vai para modelo especializado. Implementar como função de roteamento com regras e score.

- Políticas simbólicas: por usuário, papel, propósito, confidencialidade e custo. Exemplo: dado Restrito nunca vai para modelo externo. Dado Regulado só vai para modelo aprovado e com log. Implementar como tabela de políticas avaliadas antes de cada chamada, com prova. Política simbólica vence roteamento neural.

- Segurança: redigir PII antes de enviar, bloquear prompt injection vindo de documento, filtrar saída, verificar citações. Se filtro simbólico dispara, bloquear e logar com prova.

- Custo e quota: orçamento por usuário, equipe e projeto, com alerta e bloqueio determinístico. Registrar tokens, custo e latência por chamada.

- Avaliação: cada modelo tem score contínuo. Modelo abaixo do limiar é desabilitado automaticamente. Avaliação por conjunto de teste com gabarito e por feedback humano.

- Fallback: se modelo falha, tentar próximo modelo aprovado, com registro da troca e nova verificação simbólica.

- Auditoria: cada chamada registra modelo, versão, prompt redigido, contexto usado com chunk_ids, saída, custo, latência, decisão do usuário e prova simbólica.

Roteamento neural inicial: escolher modelo m que minimiza Custo(m) sujeito a Qualidade_estimada(m, tarefa) >= Qualidade_mínima e Segurança(m, nível) = permitido

Chamada final: Permitir_chamada = Roteamento_neural(m) E C_simbolico(m, usuário, propósito, nível) = 1

Custo total: Custo = tokens_entrada * preço_entrada + tokens_saída * preço_saída, somado por chamada e por projeto

NOTA PARA AGENTE ESPECÍFICO: Agente de Gateway deve calibrar roteamento, limiares de qualidade, políticas de segurança e orçamentos.
