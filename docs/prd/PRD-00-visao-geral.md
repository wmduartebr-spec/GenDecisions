# PRD-00 · GenDecisions: visão geral e mapa de capacidades

Revisão 2026-12-09. Conversão documental conforme instrução de William e modelo SGO-Argus. Em revisão; não concede aprovação de arquitetura, construção, homologação ou operação.

## Problema e objetivo

Transformar um Objeto de Decisão validado em alternativas e recomendação auditável, registrar resultados e aprender com evidência governada sem inflar confiança.

## Perfis e cadeia principal

Pessoa consumidora consulta e verifica; curador/revisor corrige somente no escopo autorizado; administrador configura políticas de seu domínio; operador acompanha falhas e recupera. Personas são hipóteses de trabalho, não concessão de permissão. Core0 fornece identidade/tenant/autorização. William decide produto, Arquiteto decide arquitetura e homologador avalia candidato exato.

Formalização e evidência para decidir → Alternativas, simulação e validação científica → Decision Memo e síntese governada → Registro de decisão e resultado observado

## Capacidades e estado

| PRD | RF do consolidado | Documento par | Estado |
|---|---|---|---|
| [Formalização e evidência para decidir](PRD-01-objeto-evidencia.md) | PRD-01, PRD-02, PRD-09 | [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) | Documentado; aceite funcional/integrado não reexecutado |
| [Alternativas, simulação e validação científica](PRD-02-alternativas-simulacao.md) | PRD-03, PRD-04, PRD-08 | [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) | Documentado; aceite funcional/integrado não reexecutado |
| [Decision Memo e síntese governada](PRD-03-memo.md) | PRD-05, PRD-07 | [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) | Documentado; aceite funcional/integrado não reexecutado |
| [Registro de decisão e resultado observado](PRD-04-registro-aprendizado.md) | PRD-06, PRD-10 | [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) | Documentado; aceite funcional/integrado não reexecutado |

## Evidência e limites

| Capacidade | Estado sustentado | Limite da evidência |
|---|---|---|
| Posição no produto | Módulo #9 confirmado pelo owner | Composição canônica revisão 3; não reabrir a decisão |
| Documentação e schemas | Arquivos presentes em docs e docs/schemas | Não há runtime ou .git neste diretório |
| ADR-0001/0002 | Conteúdo com homologações registradas | Status Proposta e aprovação do owner pendente nos documentos |
| Pipeline R01–R07 | Especificado, sem implementação comprovada | Comandos de grep na spec verificam texto, não comportamento |
| Verify / integração Core0 | Critério de fechamento documentado | Audience gendecisions reportada; matriz e código real continuam necessários |
| Modelos calibrados e release | Não entregues nesta base documental | Nenhum dado operacional, treino ou deploy validado nesta consolidação |

Um parecer citado vale para seu objeto/hash e escopo. Testes reportados nas fontes não foram reproduzidos nesta consolidação. Artefatos locais não demonstram operação em cliente.


## Cobertura, fontes e dependências

[COBERTURA.json](COBERTURA.json) registra hashes, classificação, destinação, IDs originais, unidades integrais do legado e exclusões. [Inventário de módulos](INVENTARIO-MODULOS.md) registra superfície estática; nomes não são prova de comportamento. O grafo não estava disponível entre as ferramentas desta sessão: fallback por leitura/indexação local. [Consolidado](../product/PRD-CONSOLIDADO-2026-12-09.md) permanece origem histórica dos RF.

Todas as fontes próprias indexadas têm destino de capacidade ou contexto transversal em PRD-00. A indexação de títulos/IDs não equivale a auditoria semântica integral de cada linha de implementação. Nenhuma capacidade é homologada por hash ou contagem. Fontes históricas, evidências e decisões propostas conservam limites próprios; conflitos não viram requisitos aprovados.

## Requisitos transversais e métricas

Aplicar [PU-01–15](../../../GenMCE/design-system/CRITERIOS-PRD-UX-OPERACAO.md): Mesa Única/Mesa de Luz, temas claro/escuro/sistema, tenant visível, idiomas entregues declarados, locale/fuso/moeda independentes, acessibilidade e recuperação. Biblioteca sem UI depende de superfície autorizada; ausência de superfície é pendência e não N/A. Medir sucesso/tempo/erros de cada jornada com baseline e tarefa real, sem meta inventada. Instantes UTC com apresentação IANA; moeda decimal somente nas capacidades financeiras.

Flywheel é visão de aprendizado com experiência e conhecimento: AKL conserva autoridade da memória, produtores conservam seus estados e Cores seus estados de aprendizado. Captura, admissão, feedback e Onda 5 não são sinônimos de aprendizado implementado.


## Conflitos, diferenças temporais e fechamento entre produtos

- Sem .git e sem runtime comprovado neste diretório; schemas/SDD não são implementação. ADR-0001/0002 mantêm status Proposta, embora conteúdo tenha pareceres favoráveis. Composição módulo #9 foi confirmada e não é reaberta.
- Audience gendecisions em Core0 é condição necessária, não prova avaliação de todas restrições simbólicas Verify. Matriz V4→contrato→evidência e código bilateral são pendências concretas.
- Ask/Record API é nome de contrato esperado pelo consumidor; não inferir endpoint do Context Broker/Managed Memory. Contrato da síntese de Memo no gateway também exige confirmação.
- A interface do Memo é prevista no consumidor GenCorpChat. Ausência de UI própria não dispensa jornada gráfica de formalização/configuração: superfície responsável e contrato ainda precisam fechamento.
- Record do AKL e estados dos Cores têm autoridades separadas. GenDecisions não publica em Event Fabric; outbox pertence ao AKL. Calibração necessita dado real e especialista, não mais documentação.
