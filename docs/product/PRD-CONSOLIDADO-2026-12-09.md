# PRD consolidado — GenDecisions — decisões baseadas em evidência governada

**Data:** 2026-12-09.
**Status:** consolidação documental para revisão de produto; não é homologação ou autorização de implementação.
**Baseline inspecionado:** `não disponível — diretório sem repositório Git`.
**Método:** leitura de fontes locais atuais e históricas, inventário de arquivos e estado Git; sem execução de testes, serviços ou fluxos reais.
**Precedência:** decisões aceitas e contratos específicos permanecem válidos; propostas deste PRD não os substituem.

## 1. Problema e resultado esperado

Decisões de contrato, preço, lançamento e renovação misturam hipóteses, evidência e opinião sem registrar alternativas, incerteza ou resultado posterior.

Produzir Decision Memo auditável, com objeto validado, alternativas, previsões e limites explícitos, para que o responsável decida melhor.

O resultado será avaliado pela conclusão das jornadas e pela qualidade da evidência; contagem de prompts ou presença de código não comprova valor entregue.

## 2. Pessoas e contexto de uso

- Responsável de negócio: formalizar a decisão e avaliar opções.
- Analista: reunir evidência, avaliar contradições e explicar premissas.
- Especialista de Data Science/Decisão/Simulação: validar e calibrar modelos antes de produção.
- Auditor autorizado: reconstruir recomendação, parâmetros e resultado real.

## 3. Escopo e limites

**Incluído:** Pipeline de nove passos: formalizar, recuperar, pontuar, precedentes, alternativas, simular, valor esperado, Memo, registrar e aprender.

**Fora do escopo:** UI própria nesta definição, implementação de gateway, emissão direta ao Event Fabric, ML calibrado por mera especificação ou escrita nos bancos dos Cores.

A priorização P0/P1 abaixo é uma proposta de leitura de produto: P0 sustenta a promessa ou impede dano concreto; P1 amplia utilidade. Não altera a ordem de ondas já autorizada.

## 4. Jornadas e falhas

### J01 — Renovar um contrato

- Gatilho: Responsável precisa renovar, renegociar ou encerrar contrato.
- Ação: Valida objetivo, prazo e restrições; recebe alternativas com evidência e projeções.
- Resultado: Memo permite comparar opções, inclusive status quo e adiamento.
- Falha a tratar: Sem evidência suficiente, a lacuna e o custo de decidir sem ela são declarados.
- Evidência de aceite: registro do cenário, ator/tenant, estado observado e referência à fonte, sem dados sensíveis.

### J02 — Comparar lançamento e piloto

- Gatilho: Time avalia lançamento completo ou experimento limitado.
- Ação: Define critério de sucesso; compara distribuições de resultado e sensibilidade.
- Resultado: Risco e reversibilidade ficam explícitos, sem confiança inflada.
- Falha a tratar: Alternativa que viola regra é eliminada; se nenhuma é viável isso é dito.
- Evidência de aceite: registro do cenário, ator/tenant, estado observado e referência à fonte, sem dados sensíveis.

### J03 — Aprender com resultado

- Gatilho: Responsável informa o resultado efetivo da decisão.
- Ação: Relaciona resultado real ao Evento de Decisão e compara previsto versus real.
- Resultado: Histórico torna precedente verificável para decisões futuras.
- Falha a tratar: Falha de gravação mantém estado indisponível; não presume aprendizado concluído.
- Evidência de aceite: registro do cenário, ator/tenant, estado observado e referência à fonte, sem dados sensíveis.

## 5. Requisitos de produto e rastreabilidade

Os IDs PRD não renumeram a SDD. A aceitação abaixo é comportamento esperado, não afirmação de teste executado.

### PRD-01 — Objeto validado (P0)

- Requisito: Exigir objetivo, restrições, alternativas iniciais, prazo, responsável e sucesso.
- Aceite observável: Objeto não validado pelo usuário bloqueia o pipeline antes da recuperação.
- Rastreabilidade: [SDD R01](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-02 — Evidência governada (P0)

- Requisito: Recuperar somente evidência permitida com autoridade, recência e contradições.
- Aceite observável: Evidência insuficiente é informada sem inflar confiança.
- Rastreabilidade: [SDD R02](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-03 — Alternativas reais (P0)

- Requisito: Considerar status quo, piloto, adiamento e cancelamento quando pertinentes.
- Aceite observável: Eliminar opções incompatíveis com regras; não forçar escolha sem alternativa viável.
- Rastreabilidade: [SDD R03](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-04 — Previsão auditável (P0)

- Requisito: Apresentar distribuição e parâmetros de cálculo, não só ponto estimado.
- Aceite observável: Ausência de intervalo ou parâmetros impede Memo aprovado como completo.
- Rastreabilidade: [SDD R04](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-05 — Decision Memo (P0)

- Requisito: Produzir as onze seções exigidas e citar a evidência.
- Aceite observável: Citação sem origem rastreável impede entrega do Memo.
- Rastreabilidade: [SDD R05](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-06 — Registro e retorno (P0)

- Requisito: Gravar Evento de Decisão via contrato do GenAKLmm e comparar resultado posterior.
- Aceite observável: Falha de Record API é indisponível; não reportar gravação nem emissão concluída.
- Rastreabilidade: [SDD R06](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-07 — Gateway único (P0)

- Requisito: Encaminhar síntese, extração e classificação pelo GenLLMGwy.
- Aceite observável: Tentativa de chamada direta a modelo é bloqueada.
- Rastreabilidade: [SDD R07](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-08 — Validação científica (P0)

- Requisito: Tratar as seis famílias de modelos como hipóteses até calibração.
- Aceite observável: Relatório explicita dados, versão e validação do especialista para uso pretendido.
- Rastreabilidade: [SDD R04](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-09 — Limites de autoridade (P0)

- Requisito: Separar autorização do pedido da validade substantiva da decisão.
- Aceite observável: Matriz V4→contrato→evidência demonstra cada obrigação antes da alegação de Verify completo.
- Rastreabilidade: [SDD seção 13](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

### PRD-10 — Feedback sem duplicação (P1)

- Requisito: Preservar fronteira entre evento evidencial e estados dos Cores.
- Aceite observável: Registro no AKL não é apresentado como atualização comprovada do aprendizado no Core2.
- Rastreabilidade: [SDD R06](../specs/gendecisions.md).
- Estado de prova: consultar a matriz de capacidades; não há nova prova funcional produzida por este PRD.

## 6. Entregue, parcial e faltante

| Capacidade | Estado sustentado | Limite da evidência |
|---|---|---|
| Posição no produto | Módulo #9 confirmado pelo owner | Composição canônica revisão 3; não reabrir a decisão |
| Documentação e schemas | Arquivos presentes em docs e docs/schemas | Não há runtime ou .git neste diretório |
| ADR-0001/0002 | Conteúdo com homologações registradas | Status Proposta e aprovação do owner pendente nos documentos |
| Pipeline R01–R07 | Especificado, sem implementação comprovada | Comandos de grep na spec verificam texto, não comportamento |
| Verify / integração Core0 | Critério de fechamento documentado | Audience gendecisions reportada; matriz e código real continuam necessários |
| Modelos calibrados e release | Não entregues nesta base documental | Nenhum dado operacional, treino ou deploy validado nesta consolidação |

Um parecer citado vale para seu objeto/hash e escopo. Testes reportados nas fontes não foram reproduzidos nesta consolidação. Artefatos locais não demonstram operação em cliente.

## 7. Dependências e ownership

- GenCore0: autorização; composição e prova de integração são responsabilidade do consumidor com contrato da biblioteca.
- GenAKLmm: evidência, precedentes e Evento de Decisão; seu outbox emite fato após sua própria gravação.
- GenLLMGwy: único caminho para chamadas de modelo.
- GenCorpChat: consumidor do Memo; relação inversa, não dependência direta do GenDecisions.
- GenCore1/2: donos de estados decisórios/aprendizado próprios; nenhuma integração nova definida neste PRD.

## 8. Experiência, acesso e internacionalização

P0 para legibilidade, unidades, estados e acesso necessários à jornada essencial do Memo; a superfície consumidora responde pelos critérios visuais do mandato. Melhorias adicionais são P1, sem criar UI própria.

- Tenant ativo e escopo de acesso devem estar compreensíveis em toda jornada; troca de tenant não pode reutilizar conteúdo autorizado do anterior.
- Mesa de Luz é a referência canônica. Adoção do sistema não equivale a conformidade visual ou funcional.
- Claro/escuro: apresentar estados equivalentes, contraste e foco em ambos; registrar preferência conforme o mandato aplicável.
- Idioma/locale: separar idioma da interface, idioma da fonte e formatação regional; não traduzir evidência de modo a perder o original.
- Datas: conservar instante/offset na trilha e mostrar timezone compreensível; prazo de negócio deve preservar a zona declarada.
- Moeda: valores devem exibir código monetário quando aplicável; não inferir conversão nem confundir moeda de custo com moeda de decisão.
- Acessibilidade: exigir evidência de WCAG 2.2 AA nas superfícies aplicáveis, incluindo teclado, foco, leitor de tela, contraste e mensagens de estado.
- Vazio, carregando, erro, degradado, sem permissão e sucesso precisam de linguagem distinta; falta de evidência não é sucesso.
- Critérios de UX ainda sem SDD local são propostas de detalhamento para a onda correspondente; não declarar conformidade nesta consolidação.
- Aplicação no GenDecisions: os critérios visuais pertencem ao consumidor do Memo; o serviço fornece textos, estados, unidades e procedência, sem criar UI própria.

## 9. Métricas propostas e validação de valor

Metas quantitativas serão definidas após baseline e escolha do piloto pelo owner; nenhum valor medido é inventado aqui.

| Métrica proposta | Como observar | Responsabilidade |
|---|---|---|
| Jornada concluída com evidência | Cenário iniciado versus resultado verificável, com falhas separadas | Produto e consumidor |
| Utilidade da evidência | Revisão da pertinência, citação e origem no contexto da tarefa | Curadoria/negócio |
| Retrabalho evitado | Comparação documentada da tarefa com e sem capacidade | Responsável da tarefa |
| Falhas e recuperação | Estado, causa e retomada por operação, sem conteúdo privado em telemetria | Operação |
| Custo por resultado útil | Uso confirmado pelo gateway ligado à tarefa e moeda explícita | Produto/FinOps |
| Violação de acesso | Cenários negativos por tenant e papel; qualquer exposição investigada | Segurança/engenharia |

## 10. Roadmap orientado a resultado

1. Consolidar o baseline documental e preservar decisões já aceitas; reconciliar somente as divergências listadas.
2. Completar a menor fatia que fecha uma jornada principal, usando as SDDs e componentes existentes.
3. Produzir evidência de contrato e integração real separada dos testes unitários ou herméticos.
4. Validar jornada com usuário autorizado, incluindo falha, recuperação, isolamento e acessibilidade aplicável.
5. Autorizar operação e expansão por capacidade conforme evidência e decisões de produto; sem datas ou promessa de release inventadas.

Esta sequência é proposta de produto; não substitui o plano de ondas nem autoriza executar pendências de outros projetos.

## 11. Pendências e conflitos registrados

- Schema JSON está presente em docs/schemas e PRODUCT já o declara entregue; a seção 2 da spec ainda diz não entregue. É divergência documental, não ausência de schema.
- Não há .git; nenhum HEAD pode ser inventado. Esta consolidação registra SHA-256 das fontes consultadas.
- ADRs foram homologadas no conteúdo; isso não substitui aprovação do owner nem encerra parecer externo pendente.
- A decisão de módulo #9 está reconciliada. Relação detalhada com GenABI/GenAIA continua aberta sem invalidar esse aceite.
- Contrato Ask/Record do GenAKLmm e cobertura do caminho de síntese no gateway são dependências documentadas; disponibilidade atual não foi retestada.
- O tratamento do Verify V4 preserva decisão do owner e dissenso técnico documentado; ampliar audience é condição necessária, não suficiência demonstrada.

## 12. Legado MCE: manter, adaptar e descartar

- Manter: Decisions e decisão neurossimbólica como valor de evidência, regras e explicabilidade da definição MCE.
- Adaptar: visão ampla ao módulo de uso #9 e ao pipeline documental V3/V4.
- Descartar: equivalência entre Memo analítico, nó evidencial e estado interno dos Cores.
- Não transformar fórmulas iniciais em metodologia validada nem fontes MCE em dependência de runtime.

O PRD-MVP antigo usava vault/Obsidian e Flywheel como fronteiras de memória. A composição moderna e ADR-0048 do AKL alteram essa distribuição. Preservar o problema de negócio e a procedência não obriga a preservar a topologia antiga.

## 13. Fontes e âncoras

Links abaixo apontam às fontes lidas; os hashes permitem detectar mudança posterior. Hash de documento não prova sua implementação.

- [PRODUCT.md](../../PRODUCT.md) — SHA-256 `d5c74e3d0a8a1275b76c427fd102ed32b9ad4819dcef8074d3cdc9375122b56b`.
- [docs/specs/gendecisions.md](../../docs/specs/gendecisions.md) — SHA-256 `05c6815b1db56f6fd0a55375096d51b06bed70c255435d6c9190f58961ed94d7`.
- [docs/design.md](../../docs/design.md) — SHA-256 `14c8b29b7a63685d839eff298c8be1a8d51872b0935e01833d7da606f8f628dc`.
- [docs/architecture.md](../../docs/architecture.md) — SHA-256 `47e72b6dfe3ec88c0bbbe2de1da5c64dc0b46dd1e498601b7eef516901cad35f`.
- [adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md](../../adr/0001-gendecisions-modulo-funcional-dependencias-sincronas-event-fabric-assincrono.md) — SHA-256 `030bf0785518693456c3ed8b76e46337b66dfb84d3a8759371c6d7f1670f9ace`.
- [adr/0002-fronteira-persistencia-decisao-aprendizado.md](../../adr/0002-fronteira-persistencia-decisao-aprendizado.md) — SHA-256 `7b62c2e94b5a1b79961ab18324c9432b50f38b7fea44b8370aac4633dd749d06`.
- [docs/despachos/VEREDITO-ADR-0001-2026-11-28-RODADA10.md](../../docs/despachos/VEREDITO-ADR-0001-2026-11-28-RODADA10.md) — SHA-256 `9cd80ec2a5723343565a23942d2b770e39e9a53b56c4788b810c0554aff5899d`.
- [docs/sources/documento-final-v4/trecho-parte-e-secoes-21-23.md](../../docs/sources/documento-final-v4/trecho-parte-e-secoes-21-23.md) — SHA-256 `a77d176885606bae2aeb4213ede23f3d56f435e56cdd1104f34183e676e71cac`.

- [Composição canônica](../../../GenMCE/COMPOSICAO-CANONICA.md), revisão 3: módulos, nomes, compras e fronteiras.
- [PRD-MVP histórico](<../../../GenAKLmm/docs/sources/mce-snapshot-2026-11-06/documents/Mind Cortex Ecosystem Design, Docs and Specifications/docs/mind-cortex/PRD-MVP.md>): objetivos, falhas e critérios da origem.
- [Definição comercial MCE](<../../../GenAKLmm/docs/sources/mce-snapshot-2026-11-06/documents/Mind Cortex Ecosystem Design, Docs and Specifications/docs/mind-cortex/mce-product-definition-commercial.md>): taxonomia, problema e públicos.

## 14. Critério de conclusão desta consolidação

- Problema, público, jornadas, escopo, requisitos, dependências e limitações estão explicitados.
- Existe separação entre capacidade pretendida, artefato presente, teste reportado, integração e operação.
- Aceites anteriores permanecem no seu escopo; pendências não foram fechadas por redação.
- Nenhum código, contrato compartilhado, arquitetura, deploy ou nova oferta comercial foi criado por este documento.

## Conferência exaustiva do legado MCE — 09/12/2026

O [anexo de rastreabilidade](PRD-CONSOLIDADO-2026-12-09-RASTREABILIDADE-LEGADO.md) confronta este PRD com o corpus histórico, por fonte e unidade material. Ele integra esta consolidação documental e registra complementos, regras substituídas e conflitos ainda não resolvidos. **Não equivale a aprovação de implementação nem amplia o escopo autorizado.**

## UX/UI — operação e configuração por requisito (09/12/2026)

**Baseline documental obrigatório:** [PU-01–PU-15](../../../GenMCE/design-system/CRITERIOS-PRD-UX-OPERACAO.md), que operacionaliza o mandato UX01–15. Não declara telas prontas nem PRD integralmente completo. Nenhum requisito funcional é homologado em UX apenas por citar o padrão: precisa das evidências aplicáveis.

| Dimensão | Aplicação neste produto |
|---|---|
| Personas de trabalho (hipóteses) | Decisor e analista de negócio |
| Rastreabilidade funcional | PRD-01–PRD-10; manter IDs existentes e associar PU aplicáveis na spec/teste de cada requisito. |
| Superfície e ownership | Superfície de decisão e Decision Memo. |
| Configuração que precisa de inventário | Objetivo, alternativas, restrições, horizonte/fuso, métricas e fontes autorizadas. Cada opção deve preencher os campos obrigatórios de configuração do baseline; limites/defaults vêm do contrato, nunca desta tabela. |
| Jornadas de operação prioritárias | Comparar alternativas; examinar evidências/incerteza; registrar decisão; acompanhar resultado real. |
| Falhas e limites específicos | Recomendação não autoriza efeito; correlação não prova causalidade; ausência de resultado não é sucesso. |

### Aceite de experiência deste recorte

- **Operar:** concluir as jornadas acima graficamente, com contexto ativo, ação principal clara, detalhe avançado sob demanda e feedback real. Sem depender de CLI para tarefa humana essencial.
- **Configurar:** localizar configuração pelo objetivo, entender escopo e valor efetivo, editar só quando autorizado, validar, salvar e confirmar efeito. Demonstrar caso inválido, negação, conflito concorrente e recuperação aplicáveis. Quando depender de outro Gen*, identificar contrato, versão e dono; não inventar configuração local substituta.
- **Personalizar:** claro/escuro/sistema, idiomas declarados, fuso e locale independentes; moeda somente onde houver valor financeiro. Política obrigatória explicada; troca de preferência não perde rascunho autorizado.
- **Acessibilidade:** teclado/foco, rótulos e erros, leitor de tela, reflow/zoom, contraste e movimento reduzido nas jornadas efetivas. Componentes/tokens reutilizados exigem verificação renderizada.
- **Evidenciar:** por requisito, registrar jornada, PU aplicáveis, candidato/SHA, teste, capturas e limitações; FAKE, teste local, integração e homologação separados. Medir esforço/erros com tarefas reais; não inventar validação com personas.

### Trabalho documental e de implementação ainda aberto

A tabela acima é o recorte inicial, não inventário exaustivo de todos os campos/telas. Antes de declarar um requisito pronto para construção, sua spec deve completar o inventário de configuração, sequência da jornada e estados aplicáveis, com responsável. Antes de homologá-lo, apresentar a evidência de operação/recuperação. Funcionalidade ausente fica pendente, não N/A. Correção estética opcional não cria gate fora do mandato. Este adendo não libera novas ondas nem reabre aprovações anteriores sem evidência material.

## Adoção do modelo SGO-Argus — 09/12/2026

Este consolidado passa a servir como **visão geral e índice de capacidades (papel de PRD-00)**. O detalhamento deve seguir o [modelo por capacidade](../../../GenMCE/docs/product/MODELO-PRD-CAPACIDADE-GEN.md), baseado nos PRDs reais do SGO-Argus. Preservar os IDs de requisitos e sua rastreabilidade; agrupar por jornada/domínio, não dividir mecanicamente um arquivo por requisito. Cada capacidade terá regras, configuração/UI, cenários de aceite e documento SDD par.

**Estado da conversão:** ainda pendente. O anexo legado e os critérios UX permanecem fontes de cobertura; não substituem regras específicas nem provam integração. Nenhum recorte já autorizado é suspenso por esta organização documental; novos recortes precisam de especificação suficiente e autorização no escopo.


## Conjunto por capacidade — 09/12/2026

O detalhamento está em [PRD-00](../prd/PRD-00-visao-geral.md), com [cobertura](../prd/COBERTURA.json). A conversão editorial foi produzida; o conjunto permanece em revisão, com pendências explícitas de contratos/UX e sem nova prova de implementação. Este ponteiro atualiza o estado editorial anterior, sem modificar decisões ou pareceres.
