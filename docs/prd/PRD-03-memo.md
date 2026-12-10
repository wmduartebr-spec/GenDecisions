# PRD-03 · Decision Memo e síntese governada

| Campo | Conteúdo |
|---|---|
| Produto / dono | GenDecisions; autoridades externas preservadas abaixo |
| Origem | Consolidado de 09/12/2026, fontes próprias e unidades históricas em COBERTURA.json |
| Documento par | [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) |
| Estado documental | Em revisão; detalhamento de capacidades, mantendo status normativo de cada fonte |
| Estado de entrega | Código/evidência existentes não reexecutados; integração, homologação e operação não inferidas |
| Revisão | 2026-12-09, conversão por capacidade solicitada por William |

## 1. Problema e contexto

Decisores precisam entender recomendação, alternativas e limites em documento auditável antes de agir.

## 2. Objetivos e escopo

Concluir a jornada descrita na seção 4 com resultado rastreável, incluindo os erros materiais. Os RF originais da seção 5 definem o limite do recorte. Fontes históricas complementam análise; conflitos e propostas continuam sujeitos à decisão do responsável. Este PRD não libera onda, provedor, infraestrutura ou dependência nova.

## 3. Atores e regras

| Ator | Consulta / execução | Limite |
|---|---|---|
| Pessoa usuária/consumidor | Inicia tarefa e verifica resultado autorizado | Persona não concede papel nem acesso |
| Curador/analista/revisor | Avalia evidência e propõe/corrige conforme contrato | Não amplia audiência ou substitui autorização |
| Administrador | Configura valores de produto permitidos no seu escopo | Autoridade conferida no backend |
| Operador | Diagnostica e recupera operações permitidas | Não recebe acesso irrestrito ao conteúdo |

Recomendação não autoriza efeito. GenCorpChat é consumidor previsto; contrato bilateral de apresentação ainda pendente e não pode ser tratado como dependência síncrona do Decisions.

## 4. Jornada, telas e configuração

Abrir Memo na superfície consumidora, percorrer onze seções, seguir cada evidência e revisar lacunas/incerteza. Solicitar síntese só pelo gateway; indisponibilidade não gera documento marcado completo.

Configuração específica: Versão de schema do Memo e rota autorizada de síntese; política de modelo no GenLLMGwy, sem chave ou provedor configurado diretamente pelo analista.

| Campo obrigatório de cada controle | Regra aplicável |
|---|---|
| Dono e superfície | Backend GenDecisions para capacidades próprias; apresentação no produto/superfície consumidora autorizada, com contexto da Mesa Única |
| Escopo e tipo | Exibir pessoa/tenant/ambiente e tipo/unidade de cada valor descrito acima; nunca derivar escopo da preferência de idioma |
| Valor e precedência | Mostrar atual, proposto e efetivo; política obrigatória > preferência > padrão contratado; ausência de default fica explícita |
| Permissão e validação | Consultar/alterar somente conforme contrato do backend; validar antes do envio e exibir erro associado ao campo |
| Impacto e aplicação | Informar alvo e instante de aplicação; aplicado, pendente, reinício necessário ou falha somente quando retornados pelo contrato |
| Segredo | Referência mascarada, nunca recuperação do valor na UI ou no erro |
| Concorrência | Usar revisão/versão do contrato existente; recusar sobrescrita silenciosa; se contrato não define controle, lacuna bloqueia mutação concorrente |
| Recuperação | Reabrir valor confirmado, preservar apenas rascunho autorizado não sensível e reconciliar resultado desconhecido antes de repetir efeito |

Carregando, vazio, parcial, negado, indisponível, sessão expirada, conflito e sucesso precisam distinguir a causa real. Resposta atrasada após troca de tenant é descartada; duas abas não podem misturar contextos. Cancelar/desfazer só é oferecido quando suportado pelo backend. Bootstrap anterior à UI requer instalador/host responsável; a ausência dessa jornada permanece pendência de operação.

### 4.1 Conteúdo verificável do Memo

Fonte: [design.md, estrutura Decision Memo](../design.md), onze campos; é estrutura de produto, não schema formal ratificado:

1. Pergunta e Objeto de Decisão.
2. Recomendação em uma frase, confiança e valor esperado.
3. Tabela de alternativas: valor esperado, custo, risco, reversibilidade e aderência a regras.
4. Evidências com citações clicáveis.
5. Contradições e tratamento.
6. Dados bloqueados por confidencialidade e motivo, limitados ao que a política autoriza revelar.
7. Incertezas e faltas.
8. Cenários base, otimista e pessimista com sensibilidade.
9. Próximos passos e responsável.
10. O que mudaria a recomendação.
11. Trilha de auditoria e prova simbólica; audience `gendecisions` isolada não prova avaliação das restrições Verify.

Aceite RF-PRD-05: Memo sem citação clicável é rejeitado (SDD R05); cada campo obrigatório tem conteúdo/estado verificável, e a lacuna de integração Verify permanece explícita no campo 11. Quando nenhuma alternativa for viável, o Memo declara “nenhuma alternativa viável sob as regras atuais”, sem forçar escolha (SDD §5). RF-PRD-07: síntese/extração/classificação atravessam o gateway, sem fallback direto se ele falhar. Contrato da apresentação no GenCorpChat permanece pendente.

## 5. Requisitos funcionais e IDs preservados

### RF-PRD-05 — Decision Memo (P0)

- Requisito: Produzir as onze seções exigidas e citar a evidência.
- Aceite observável: Citação sem origem rastreável impede entrega do Memo.
- Rastreabilidade: [SDD R05](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


### RF-PRD-07 — Gateway único (P0)

- Requisito: Encaminhar síntese, extração e classificação pelo GenLLMGwy.
- Aceite observável: Tentativa de chamada direta a modelo é bloqueada.
- Rastreabilidade: [SDD R07](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


Todos estes RF vinculam PU-03, PU-09–14 nas jornadas e configuração; PU-01/02/04/05/08/15 em sua apresentação gráfica. PU-06 aplica a timestamps/agendas; PU-07 aplica a valores monetários. Ausência de função financeira torna PU-07 N/A neste recorte, exceto se um RF acima tratar custo/valor. Nenhum N/A dispensa a revisão de aplicabilidade.

## 6. Requisitos transversais

Autorização atual antes de ler/mutar; isolamento também em contagens, identificadores, caches, exportação e trilha. Registrar correlação, versão e instante seguros sem conteúdo privado. UI reutiliza tokens aprovados e testa teclado, foco, rótulo/erro, contraste, zoom/reflow e leitor de tela; teste automático isolado não prova WCAG 2.2 AA. Idiomas e metas são os contratados, com lacunas explícitas quando ausentes.

## 7. Aceite positivo, negativo e recuperação

| Cenário | RF | Resultado esperado e evidência necessária |
|---|---|---|
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-05 | Citação sem origem rastreável impede entrega do Memo. Captura/trace e dados de entrada vinculados ao candidato. |
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-07 | Tentativa de chamada direta a modelo é bloqueada. Captura/trace e dados de entrada vinculados ao candidato. |
| Negativo de domínio | PRD-05, PRD-07 | Recomendação não autoriza efeito. GenCorpChat é consumidor previsto; contrato bilateral de apresentação ainda pendente e não pode ser tratado como dependência síncrona do Decisions. Verificar recusa/lacuna com evidência; nunca completar estado por plausibilidade. |
| Isolamento e expiração | Todos | Negar ator sem autorização sem revelar recurso; expirar sessão durante tarefa e descartar resposta do contexto anterior, incluindo duas abas. |
| Concorrência e falha parcial | RF com alteração/efeito | Duas edições da mesma versão não sobrescrevem silenciosamente; dependência indisponível não aparece como sucesso. Evidenciar versão e erro seguro. |
| Recuperação após timeout | RF com efeito | Consultar/reconciliar estado confirmado antes de repetir; não duplicar efeito nem apagar pendência. Quando contrato de reconciliação faltar, registrar bloqueio do recorte. |
| Experiência gráfica | Todos com apresentação | Executar a jornada da seção 4 em claro/escuro, idiomas entregues, teclado/leitor de tela, desktop e reflow. Registrar sucesso/tempo/erros com baseline. |

## 8. Dependências e integração

Core0 mantém identidade/tenant/autorização; GenDecisions mantém apenas sua responsabilidade. Dependências específicas estão nos documentos pares e nas fontes abaixo. Usar versão/schema ratificado do produtor; nome de API não cria endpoint. Indisponibilidade conserva distinção de vazio/negado e bloqueia só o passo dependente. Aceite bilateral exige produtor e consumidor reais em candidato exato, incluindo negação e recuperação; FAKE não fecha integração.

## 9. Pendências, riscos e decisões

- Contratos e superfícies ainda não implementados continuam pendentes. Completar somente o recorte necessário antes da construção/aceite; não exigir todo roadmap para tarefa independente.
- Evidência histórica não foi reexecutada. Aprovação de conteúdo não prova implementação; revisão editorial não supera RETER nem muda proposta para aceita.
- Divergências do corpus ficam nas unidades abaixo com status original. Arquiteto/produtor resolve contrato; William decide produto; homologador verifica candidato.

## 10. Rastreabilidade e estado

COBERTURA.json liga RF originais, fontes com hash e unidades do legado a este PRD. O documento par mantém seus IDs/cenários, que não são renumerados. Testes/SHAs citados nas fontes são históricos; veredito desta conversão é somente **documentado, em revisão**. I/T/integração/homologação/operação não foram reavaliados.

### Fontes próprias e documentos pares adicionais



### Unidades do legado com destino neste recorte


## 11. Obrigações do documento par neste recorte

IDs, conteúdo e estado da fonte são preservados. Comandos e resultados históricos não foram executados nesta revisão. Linhas de parecer e inventário ficam em `evidencias_historicas_indexadas` da COBERTURA, não são requisitos funcionais.

### docs/specs/gendecisions.md

- Linha 71:  R05  ·  Ator pipeline; precondição: valor esperado calculado; entrada: recomendação, alternativas, evidências, contradições; resultado: Decision Memo com as 11 seções obrigatórias do documento-fonte §29; erro: Memo sem citação clicável de evidência é rejeitado  ·  inválido, vazio  ·  grep -n "Decision Memo" docs/design.md  ·  DP-001, ADR-0001 
- Linha 73:  R07  ·  Ator pipeline; precondição: qualquer chamada de modelo (síntese, extração, classificação) em qualquer passo; entrada: prompt/contexto governado; resultado: chamada sempre via GenLLMGwy, nunca direta a um modelo; erro: chamada fora do gateway é bloqueada  ·  negado  ·  grep -n "GenEvent-Fabric" docs/architecture.md  ·  DP-001, ADR-0001 

## 13. Prontidão para execução e lacunas do recorte

Os RF do consolidado foram transpostos com seus IDs. Requisitos das SDDs permanecem identificados na seção 11 e em `requisitos_fontes`/`requisitos_fontes_nao_transpostos_em_rf_prd` da COBERTURA; não foram convertidos artificialmente em uma segunda numeração. O contrato par governa campos, limites e estados técnicos.

A jornada e as regras específicas acima orientam a entrega; onde a fonte ainda não fixa schema, default, concorrência ou contrato de retorno, o passo correspondente permanece pendente antes da construção. Esses pontos não bloqueiam tarefas independentes já autorizadas. Para fechamento, ligar cada cenário a versão de contrato, código, evidência e candidato exato; o presente texto não declara os critérios executados.
