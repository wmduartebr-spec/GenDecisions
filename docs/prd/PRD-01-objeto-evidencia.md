# PRD-01 · Formalização e evidência para decidir

| Campo | Conteúdo |
|---|---|
| Produto / dono | GenDecisions; autoridades externas preservadas abaixo |
| Origem | Consolidado de 09/12/2026, fontes próprias e unidades históricas em COBERTURA.json |
| Documento par | [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) |
| Estado documental | Em revisão; detalhamento de capacidades, mantendo status normativo de cada fonte |
| Estado de entrega | Código/evidência existentes não reexecutados; integração, homologação e operação não inferidas |
| Revisão | 2026-12-09, conversão por capacidade solicitada por William |

## 1. Problema e contexto

Decisores precisam delimitar o que decidir e quais evidências podem sustentar a análise, antes de qualquer recomendação.

## 2. Objetivos e escopo

Concluir a jornada descrita na seção 4 com resultado rastreável, incluindo os erros materiais. Os RF originais da seção 5 definem o limite do recorte. Fontes históricas complementam análise; conflitos e propostas continuam sujeitos à decisão do responsável. Este PRD não libera onda, provedor, infraestrutura ou dependência nova.

## 3. Atores e regras

| Ator | Consulta / execução | Limite |
|---|---|---|
| Pessoa usuária/consumidor | Inicia tarefa e verifica resultado autorizado | Persona não concede papel nem acesso |
| Curador/analista/revisor | Avalia evidência e propõe/corrige conforme contrato | Não amplia audiência ou substitui autorização |
| Administrador | Configura valores de produto permitidos no seu escopo | Autoridade conferida no backend |
| Operador | Diagnostica e recupera operações permitidas | Não recebe acesso irrestrito ao conteúdo |

Autorização Core0 não prova validade analítica. Verify exige matriz V4→contrato→evidência; audience gendecisions sozinha é insuficiente.

## 4. Jornada, telas e configuração

Na superfície consumidora, preencher objetivo, restrições, alternativas iniciais, prazo, responsável e sucesso; validar explicitamente; só então recuperar evidência permitida e examinar recência, autoridade e contradições.

Configuração específica: Objetivo e restrições (texto/estrutura do schema), horizonte e fuso, métricas de sucesso e escopo de evidência. Defaults ausentes não são presumidos; validar pelo schema do Objeto.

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

## 5. Requisitos funcionais e IDs preservados

### RF-PRD-01 — Objeto validado (P0)

- Requisito: Exigir objetivo, restrições, alternativas iniciais, prazo, responsável e sucesso.
- Aceite observável: Objeto não validado pelo usuário bloqueia o pipeline antes da recuperação.
- Rastreabilidade: [SDD R01](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


### RF-PRD-02 — Evidência governada (P0)

- Requisito: Recuperar somente evidência permitida com autoridade, recência e contradições.
- Aceite observável: Evidência insuficiente é informada sem inflar confiança.
- Rastreabilidade: [SDD R02](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


### RF-PRD-09 — Limites de autoridade (P0)

- Requisito: Separar autorização do pedido da validade substantiva da decisão.
- Aceite observável: Matriz V4→contrato→evidência demonstra cada obrigação antes da alegação de Verify completo.
- Rastreabilidade: [SDD seção 13](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


Todos estes RF vinculam PU-03, PU-09–14 nas jornadas e configuração; PU-01/02/04/05/08/15 em sua apresentação gráfica. PU-06 aplica a timestamps/agendas; PU-07 aplica a valores monetários. Ausência de função financeira torna PU-07 N/A neste recorte, exceto se um RF acima tratar custo/valor. Nenhum N/A dispensa a revisão de aplicabilidade.

## 6. Requisitos transversais

Autorização atual antes de ler/mutar; isolamento também em contagens, identificadores, caches, exportação e trilha. Registrar correlação, versão e instante seguros sem conteúdo privado. UI reutiliza tokens aprovados e testa teclado, foco, rótulo/erro, contraste, zoom/reflow e leitor de tela; teste automático isolado não prova WCAG 2.2 AA. Idiomas e metas são os contratados, com lacunas explícitas quando ausentes.

## 7. Aceite positivo, negativo e recuperação

| Cenário | RF | Resultado esperado e evidência necessária |
|---|---|---|
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-01 | Objeto não validado pelo usuário bloqueia o pipeline antes da recuperação. Captura/trace e dados de entrada vinculados ao candidato. |
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-02 | Evidência insuficiente é informada sem inflar confiança. Captura/trace e dados de entrada vinculados ao candidato. |
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-09 | Matriz V4→contrato→evidência demonstra cada obrigação antes da alegação de Verify completo. Captura/trace e dados de entrada vinculados ao candidato. |
| Negativo de domínio | PRD-01, PRD-02, PRD-09 | Autorização Core0 não prova validade analítica. Verify exige matriz V4→contrato→evidência; audience gendecisions sozinha é insuficiente. Verificar recusa/lacuna com evidência; nunca completar estado por plausibilidade. |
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

- [README.md](../../README.md) — especificacao_ou_contexto; SHA-256 `a48246fa869ee0895f6b5af0e47fd6cc3d39aac01a6645d858ab77a0f57e8242`.
- [AGENTS.md](../../AGENTS.md) — especificacao_ou_contexto; SHA-256 `df1e1b0bf535b4b4bf0b55be8565855d8c32c5194fef3a5ba6789d8ab24a09ba`.
- [adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md](../../adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md) — decisao; SHA-256 `030bf0785518693456c3ed8b76e46337b66dfb84d3a8759371c6d7f1670f9ace`.
- [docs/architecture.md](../../docs/architecture.md) — especificacao_ou_contexto; SHA-256 `47e72b6dfe3ec88c0bbbe2de1da5c64dc0b46dd1e498601b7eef516901cad35f`.
- [docs/design.md](../../docs/design.md) — especificacao_ou_contexto; SHA-256 `14c8b29b7a63685d839eff298c8be1a8d51872b0935e01833d7da606f8f628dc`.
- [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) — especificacao_ou_contexto; SHA-256 `05c6815b1db56f6fd0a55375096d51b06bed70c255435d6c9190f58961ed94d7`.
- [docs/schemas/decision-memo.schema.json](../../docs/schemas/decision-memo.schema.json) — especificacao_ou_contexto; SHA-256 `ae11ec33990410c36a007531cba8fc017b4468b22597325c8cad6d27196c5ae6`.
- [docs/schemas/objeto-de-decisao.schema.json](../../docs/schemas/objeto-de-decisao.schema.json) — especificacao_ou_contexto; SHA-256 `115e91ead636896c264fdc97a21bf0393ae6876c26d8dfaa24b0d8ada0698461`.
- [docs/schemas/evento-de-decisao.schema.json](../../docs/schemas/evento-de-decisao.schema.json) — especificacao_ou_contexto; SHA-256 `aae2bc0815f0034de1b7f8ad71e11b5d07e50602f8a3861481ae66160aa2fdad`.

### Unidades do legado com destino neste recorte

#### MCE-194-U09 — Decisão neurossimbólica combina probabilismo/regras/evidência com controles determinísticos.

Classificação original: **COBERTO**. Conflito/superado/referência não constitui RF aceito.

Fonte: [docs/mind-cortex/mce-product-definition-commercial.md](<../../../GenMCE/docs/product/auditoria-legado-2026-12-09/fontes-legado/docs/mind-cortex/mce-product-definition-commercial.md>), linhas 92-96. SHA-256: `c913ca626a31d73286e420015b5cc6a607fbfe8b07b9089fb99b6d9ac18be230`.

Destino no PRD: ### PRD-09 — Limites de autoridade (P0).

**Avaliação:** PRD separa validade analítica e autoridade, além de calibração R08.


## 11. Obrigações do documento par neste recorte

IDs, conteúdo e estado da fonte são preservados. Comandos e resultados históricos não foram executados nesta revisão. Linhas de parecer e inventário ficam em `evidencias_historicas_indexadas` da COBERTURA, não são requisitos funcionais.

### docs/specs/gendecisions.md

- Linha 67:  R01  ·  Ator usuário de negócio; precondição: pergunta de decisão enviada; entrada: pergunta + contexto; resultado: Objeto de Decisão validado pelo usuário (objetivo mensurável, restrições, alternativas iniciais, prazo, responsável, critério de sucesso) antes de qualquer cálculo; erro: objeto sem validação do usuário bloqueia o pipeline antes do Passo 2  ·  ausente, inválido, vazio  ·  grep -n "Passo 1" docs/design.md  ·  DP-001, ADR-0001 
- Linha 68:  R02  ·  Ator pipeline; precondição: Objeto de Decisão validado; entrada: subgrafo visível ao solicitante no GenAKLmm; resultado: evidência pontuada por corroboração/recência/autoridade/confiança de extração, contradições marcadas explicitamente; erro: evidência insuficiente é declarada como tal, nunca inflada (regra de ouro)  ·  ausente, indisponível, negado  ·  grep -n "Passo 2" docs/design.md  ·  DP-001, ADR-0001 

## 13. Prontidão para execução e lacunas do recorte

Os RF do consolidado foram transpostos com seus IDs. Requisitos das SDDs permanecem identificados na seção 11 e em `requisitos_fontes`/`requisitos_fontes_nao_transpostos_em_rf_prd` da COBERTURA; não foram convertidos artificialmente em uma segunda numeração. O contrato par governa campos, limites e estados técnicos.

A jornada e as regras específicas acima orientam a entrega; onde a fonte ainda não fixa schema, default, concorrência ou contrato de retorno, o passo correspondente permanece pendente antes da construção. Esses pontos não bloqueiam tarefas independentes já autorizadas. Para fechamento, ligar cada cenário a versão de contrato, código, evidência e candidato exato; o presente texto não declara os critérios executados.
