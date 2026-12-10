# PRD-02 · Alternativas, simulação e validação científica

| Campo | Conteúdo |
|---|---|
| Produto / dono | GenDecisions; autoridades externas preservadas abaixo |
| Origem | Consolidado de 09/12/2026, fontes próprias e unidades históricas em COBERTURA.json |
| Documento par | [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) |
| Estado documental | Em revisão; detalhamento de capacidades, mantendo status normativo de cada fonte |
| Estado de entrega | Código/evidência existentes não reexecutados; integração, homologação e operação não inferidas |
| Revisão | 2026-12-09, conversão por capacidade solicitada por William |

## 1. Problema e contexto

Analistas precisam comparar opções e incerteza sem dar aparência científica a modelos ainda não calibrados.

## 2. Objetivos e escopo

Concluir a jornada descrita na seção 4 com resultado rastreável, incluindo os erros materiais. Os RF originais da seção 5 definem o limite do recorte. Fontes históricas complementam análise; conflitos e propostas continuam sujeitos à decisão do responsável. Este PRD não libera onda, provedor, infraestrutura ou dependência nova.

## 3. Atores e regras

| Ator | Consulta / execução | Limite |
|---|---|---|
| Pessoa usuária/consumidor | Inicia tarefa e verifica resultado autorizado | Persona não concede papel nem acesso |
| Curador/analista/revisor | Avalia evidência e propõe/corrige conforme contrato | Não amplia audiência ou substitui autorização |
| Administrador | Configura valores de produto permitidos no seu escopo | Autoridade conferida no backend |
| Operador | Diagnostica e recupera operações permitidas | Não recebe acesso irrestrito ao conteúdo |

Seis famílias matemáticas continuam hipóteses até validação especializada com dado real. Sem alternativa viável informar bloqueio; ausência de intervalo/parâmetro impede Memo completo.

## 4. Jornada, telas e configuração

Revisar status quo, piloto, adiamento e cancelamento pertinentes; eliminar opções incompatíveis; examinar distribuições, parâmetros, restrições e hipóteses de cada simulação.

Configuração específica: Horizonte, função de utilidade, parâmetros/distribuições e versão do modelo; unidade/moeda explícita quando financeira; calibração e limites publicados pelo especialista, nunca inventados pela UI.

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

### 4.1 Parâmetros que a comparação deve expor

Fonte: SDD R03/R04 e §5. Exibir distribuição por alternativa, valor/utilidade esperada e ajuste por risco, reversibilidade e aderência estratégica. A trilha registra probabilidades, valores, fontes, prior/posterior, λ/μ e seed/N utilizados. Não inventar intervalos/defaults: dependem do modelo e de validação especializada.

Aceites RF-PRD-03/04/08: eliminar todas as alternativas incompatíveis deve produzir estado explícito de nenhuma viável, sem escolha forçada; previsão sem intervalo ou registro dos parâmetros é rejeitada; confiança calculada zero é exibida como zero, sem omissão/arredondamento para outro valor. Relatório de calibração precisa identificar dados, versão e validação especializada para o uso pretendido, sem promover hipótese a modelo operacional.

## 5. Requisitos funcionais e IDs preservados

### RF-PRD-03 — Alternativas reais (P0)

- Requisito: Considerar status quo, piloto, adiamento e cancelamento quando pertinentes.
- Aceite observável: Eliminar opções incompatíveis com regras; não forçar escolha sem alternativa viável.
- Rastreabilidade: [SDD R03](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


### RF-PRD-04 — Previsão auditável (P0)

- Requisito: Apresentar distribuição e parâmetros de cálculo, não só ponto estimado.
- Aceite observável: Ausência de intervalo ou parâmetros impede Memo aprovado como completo.
- Rastreabilidade: [SDD R04](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


### RF-PRD-08 — Validação científica (P0)

- Requisito: Tratar as seis famílias de modelos como hipóteses até calibração.
- Aceite observável: Relatório explicita dados, versão e validação do especialista para uso pretendido.
- Rastreabilidade: [SDD R04](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.


Todos estes RF vinculam PU-03, PU-09–14 nas jornadas e configuração; PU-01/02/04/05/08/15 em sua apresentação gráfica. PU-06 aplica a timestamps/agendas; PU-07 aplica a valores monetários. Ausência de função financeira torna PU-07 N/A neste recorte, exceto se um RF acima tratar custo/valor. Nenhum N/A dispensa a revisão de aplicabilidade.

## 6. Requisitos transversais

Autorização atual antes de ler/mutar; isolamento também em contagens, identificadores, caches, exportação e trilha. Registrar correlação, versão e instante seguros sem conteúdo privado. UI reutiliza tokens aprovados e testa teclado, foco, rótulo/erro, contraste, zoom/reflow e leitor de tela; teste automático isolado não prova WCAG 2.2 AA. Idiomas e metas são os contratados, com lacunas explícitas quando ausentes.

## 7. Aceite positivo, negativo e recuperação

| Cenário | RF | Resultado esperado e evidência necessária |
|---|---|---|
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-03 | Eliminar opções incompatíveis com regras; não forçar escolha sem alternativa viável. Captura/trace e dados de entrada vinculados ao candidato. |
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-04 | Ausência de intervalo ou parâmetros impede Memo aprovado como completo. Captura/trace e dados de entrada vinculados ao candidato. |
| Positivo: ator autorizado executa o RF com entradas válidas | PRD-08 | Relatório explicita dados, versão e validação do especialista para uso pretendido. Captura/trace e dados de entrada vinculados ao candidato. |
| Negativo de domínio | PRD-03, PRD-04, PRD-08 | Seis famílias matemáticas continuam hipóteses até validação especializada com dado real. Sem alternativa viável informar bloqueio; ausência de intervalo/parâmetro impede Memo completo. Verificar recusa/lacuna com evidência; nunca completar estado por plausibilidade. |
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

- [PRODUCT.md](../../PRODUCT.md) — especificacao_ou_contexto; SHA-256 `d5c74e3d0a8a1275b76c427fd102ed32b9ad4819dcef8074d3cdc9375122b56b`.
- [adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md](../../adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md) — decisao; SHA-256 `030bf0785518693456c3ed8b76e46337b66dfb84d3a8759371c6d7f1670f9ace`.
- [docs/quality.md](../../docs/quality.md) — especificacao_ou_contexto; SHA-256 `caf8a718ce2ee0de24e01f425a9122b7436cf0954af164df8b6bdb8d7eb571df`.
- [docs/design.md](../../docs/design.md) — especificacao_ou_contexto; SHA-256 `14c8b29b7a63685d839eff298c8be1a8d51872b0935e01833d7da606f8f628dc`.
- [docs/adrs/ADR-PRD-UX-0001-operacao-configuracao-por-requisito.md](../../docs/adrs/ADR-PRD-UX-0001-operacao-configuracao-por-requisito.md) — decisao; SHA-256 `81a92c80191959bddc0b0350a806617985ea3583e4cb7307c2a7618c264ea885`.

### Unidades do legado com destino neste recorte


## 11. Obrigações do documento par neste recorte

IDs, conteúdo e estado da fonte são preservados. Comandos e resultados históricos não foram executados nesta revisão. Linhas de parecer e inventário ficam em `evidencias_historicas_indexadas` da COBERTURA, não são requisitos funcionais.

### docs/specs/gendecisions.md

- Linha 69:  R03  ·  Ator pipeline; precondição: evidência pontuada; entrada: grafo de decisões passadas e regras semânticas do GenAKLmm; resultado: alternativas viáveis (incluindo status quo, piloto, adiamento, cancelamento) após eliminar as que violam regra semântica; erro: nenhuma alternativa sobrevive à eliminação  ·  vazio, zero  ·  grep -n "Passo 5" docs/design.md  ·  DP-001, ADR-0001 
- Linha 70:  R04  ·  Ator pipeline; precondição: alternativas geradas; entrada: modelos de previsão/simulação (docs/design.md); resultado: distribuição de resultado por alternativa (nunca só ponto), Valor Esperado/Utilidade Esperada ajustados por risco/reversibilidade/aderência estratégica, confiança calculada por cobertura/acordo/corroboração/frescor, com registro auditável de probabilidades/valores/fontes, prior/posterior, λ/μ e seed/N usados em cada modelo; erro: previsão sem intervalo é rejeitada (Anti-padrão 10), cálculo sem registro dos parâmetros usados é rejeitado  ·  zero, desconhecido  ·  grep -n "Registro obrigatório" docs/design.md  ·  DP-001, ADR-0001 

## 13. Prontidão para execução e lacunas do recorte

Os RF do consolidado foram transpostos com seus IDs. Requisitos das SDDs permanecem identificados na seção 11 e em `requisitos_fontes`/`requisitos_fontes_nao_transpostos_em_rf_prd` da COBERTURA; não foram convertidos artificialmente em uma segunda numeração. O contrato par governa campos, limites e estados técnicos.

A jornada e as regras específicas acima orientam a entrega; onde a fonte ainda não fixa schema, default, concorrência ou contrato de retorno, o passo correspondente permanece pendente antes da construção. Esses pontos não bloqueiam tarefas independentes já autorizadas. Para fechamento, ligar cada cenário a versão de contrato, código, evidência e candidato exato; o presente texto não declara os critérios executados.
