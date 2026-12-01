# Avaliação da Entrega 9 - Release Candidate

## Identificação

- Equipe: es2-2026_2-equipe-1
- Projeto: ServiceHub — plataforma de contratação de serviços autônomos
- Entrega: 9 - Release Candidate
- Repositório confirmado pela configuração: `IFSC-ES2/es2-2026_2-equipe-1`
- Pull request avaliado: [#34](https://github.com/IFSC-ES2/es2-2026_2-equipe-1/pull/34), `entrega-9` → `main`.
- Versão avaliada: `f324229`, merge do PR #34 em 18/11/2026 às 23h57 (UTC−3); HEAD da branch `entrega-9` em `b8f1632`.
- Prazo: 18/11/2026.
- Release esperada: `v1.0.0-rc.1`

## Documentos Consultados

- `README.md` e `USO-IA.md`.
- `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/task_template.md` e `.github/workflows/ci.yml`.
- `.env.example`, `docker-compose.yml` e `ServiceHub/playwright.config.ts`.
- `docs/entregas/release-candidate.md`, `docs/release-candidate.md`, `docs/ACEITACAO.md` e `docs/RETROSPECTIVA.md`.
- `docs/DEPLOY.md`, `docs/PLANO-DE-TESTES.md`, `docs/COBERTURA-JACOCO.md`, `docs/METRICAS.md`, `docs/riscos.md`, `docs/qualidade.md`, `docs/ci.md` e `docs/CEP.md`.
- `docs/ARQUITETURA.md`, `docs/PADROES-DE-PROJETO.md`, `docs/REENGENHARIA.md`, diagramas e ADRs `ADR-0001` a `ADR-0005`.
- `docs/contribuições/CONTRIBUICOES-SPRINT-4.md`.
- `ServiceHub/e2e/servicehub.spec.ts`, `ServiceHub/package.json` e testes backend/frontend versionados.
- `SecurityConfig.java`, `SolicitacaoServicoController.java` e `SolicitacaoServicoService.java`.
- PR #34, issues #8 e #9, checks do GitHub Actions e [release `v1.0.0-rc.1`](https://github.com/IFSC-ES2/es2-2026_2-equipe-1/releases/tag/v1.0.0-rc.1).

## 1. Descrição — Resumo da Entrega

O MVP declarado é uma plataforma para cadastro e login de clientes e prestadores, publicação de solicitações, disponibilização aos profissionais, envio de propostas, aceite e acompanhamento do serviço. Na RC, a equipe explicitou que o pagamento Asaas foi retirado do escopo e que a recusa formal persistida pelo prestador não foi implementada (`README.md:42–46`; `docs/RETROSPECTIVA.md:24–37`).

A entrega apresenta Release Candidate integrada, matriz de aceitação, retrospectiva, roteiro de demonstração, documentação de deploy, testes automatizados, hardening de autenticação/autorização e a tag `v1.0.0-rc.1`. O fluxo principal é exercitado no E2E: cadastro, solicitação, proposta, aceite, conclusão e consulta posterior (`ServiceHub/e2e/servicehub.spec.ts:185–259`).

Persistem a ausência da recusa no MVP sem reconciliação completa do README, a possibilidade de alteração direta do status da solicitação, contradições documentais e um processo de integração concentrado no fechamento. O merge ocorreu às 23h57 de 18/11, dentro do prazo; a release foi publicada às 00h08 de 19/11, minutos depois, o que foi tolerado.

## 2. Itens Obrigatórios da Entrega

### 2.1 Revisão final e retrospectiva do projeto

- **Atendido:** `docs/RETROSPECTIVA.md` compara o planejado com o entregue, registra as mudanças de escopo (Asaas e recusa) e traz retrospectiva sobre processo, colaboração, riscos e qualidade (`docs/RETROSPECTIVA.md:1–62`).
- **Parcialmente atendido:** a classificação de funcionalidades concluídas, removidas e pendentes não está reconciliada com o README, que ainda anuncia “aceite ou recusa” (`README.md:124–132`), nem com as issues (A1).

#### A1 — Escopo do MVP não reconciliado entre retrospectiva, README e backlog

- **Categoria:** aderência aos requisitos e escopo do MVP.
- **Relevância:** média.
- **Evidência:** `README.md:42–46` e `docs/RETROSPECTIVA.md:24–26` reconhecem que a recusa formal não foi implementada, mas `README.md:124–132` a lista entre as funcionalidades. Controllers e serviços expõem proposta e aceite, sem operação de recusa (`SolicitacaoServicoController.java:100–121`; `SolicitacaoServicoService.java:148–175`). As issues #8 e #9 permanecem com critérios desmarcados.
- **Impacto:** a RC é funcional no fluxo replanejado, mas não há uma única definição do MVP entregue; a demonstração pode prometer o que não existe.
- **Recomendação:** consolidar o escopo efetivo e atualizar README, backlog, matriz de aceitação e retrospectiva com a mesma classificação.

### 2.2 MVP completo e integrado

- **Atendido:** solicitação, proposta, aceite e conclusão estão implementados no frontend, backend e persistência (`SolicitacaoServicoController.java:81–128`; `SolicitacaoServicoService.java:110–187`) e integrados no fluxo exercitado pelo E2E.
- **Parcialmente atendido:** a recusa formal pelo prestador não foi implementada; a redução foi declarada e é tratada como MVP reduzido e documentado, não como ocultação. O backlog não indica claramente itens concluídos, removidos e pendentes (A1).

### 2.3 Hardening do sistema

- **Atendido:** há JWT stateless, verificações de propriedade, ajustes de CORS, correções de configuração, `.env.example` versionado e testes adicionais (`SecurityConfig.java:63–103`; `SolicitacaoServicoService.java:228–257`). Limitações conhecidas aparecem no README, na retrospectiva e na release.
- **Parcialmente atendido:** as correções estão registradas em commits e no PR #34, mas não em issues próprias. A atualização genérica da solicitação permite alterar o status diretamente (A2).

#### A2 — Integridade do ciclo da solicitação não está protegida

- **Categoria:** qualidade de implementação e segurança.
- **Severidade:** alta; cenário identificado por análise estática, sem exploração destrutiva ou mutante.
- **Evidência:** `SolicitacaoServicoController.java:130–137` e `SolicitacaoServicoService.java:214–225` permitem atualização genérica pelo proprietário e copiam `statusSolicitacao` recebido. Não há teste que impeça alteração direta para `EM_ANDAMENTO` ou `CONCLUIDO`.
- **Impacto:** cliente autenticado pode alterar o estado do domínio, contornando as transições específicas de proposta, aceite e conclusão.
- **Recomendação:** restringir campos mutáveis na atualização genérica e testar transições válidas, inválidas e autorização.

### 2.4 Integração contínua obrigatória

- **Atendido:** `.github/workflows/ci.yml` executa em pull requests para `main` e em push na `main`. Os jobs verificam arquivos básicos, executam `./gradlew test jacocoTestReport`, build, testes e lint do frontend e validam o Compose. Os quatro checks passaram no PR #34 e o run de push em `f324229` terminou com sucesso.
- **Parcialmente atendido:** os cenários Playwright não são executados pelo CI, apenas localmente; os rulesets da `main` exigem PR e aprovação, mas nenhum check obrigatório.

### 2.5 Testes de aceitação

- **Atendido:** `docs/ACEITACAO.md:11–127` define oito casos com resultados; a documentação registra 138 testes backend, 35 frontend e três cenários Playwright aprovados localmente (`docs/PLANO-DE-TESTES.md:80–119`; `docs/COBERTURA-JACOCO.md:6–16`).
- **Parcialmente atendido:** a associação aos critérios das issues é fraca e parte da evidência não é reproduzível pelo pipeline (A3).

#### A3 — Aceitação com rastreabilidade incompleta

- **Categoria:** testes e verificação.
- **Relevância:** média.
- **Evidência:** as issues #8 e #9 permanecem com critérios desmarcados, embora a matriz declare resultados; o PR #34 não referencia issue. O CT-03 valida cadastro/associação de endereço, mas não exercita a chamada real ao ViaCEP (`docs/ACEITACAO.md:39–54`; `ServiceHub/e2e/servicehub.spec.ts:154–183`). Os E2E não têm execução vinculada ao commit da tag.
- **Impacto:** os resultados declarados não podem ser confrontados diretamente com os critérios de aceitação das histórias.
- **Recomendação:** marcar os critérios nas issues, vincular cada caso à issue/história e registrar execução (log, captura ou run) associada à tag.

### 2.6 Ambiente de execução acessível

- **Atendido:** em 23/11/2026, o frontend `https://frontservicehub.jvs.dev.br` respondeu HTTP 200 e a API `https://servicehub.jvs.dev.br/api` respondeu exigindo autenticação (HTTP 401). README, `docs/DEPLOY.md` e `docs/entregas/release-candidate.md:48–140` informam URLs, contas sintéticas e execução local com `.env.example` e Compose.
- **Parcialmente atendido:** `docs/DEPLOY.md` mantém descrições incompatíveis entre H2 em memória e PostgreSQL/Compose, o que dificulta reproduzir o ambiente publicado (A4).

### 2.7 Revisão final da documentação

- **Atendido:** README, deploy, arquitetura, ADRs, padrões, métricas, riscos e `USO-IA.md` foram revisados na janela.
- **Parcialmente atendido:** permanecem contradições, referências quebradas e métricas sem cálculo (A4).

#### A4 — Documentação final contém fontes contraditórias e referências quebradas

- **Categoria:** documentação e rastreabilidade.
- **Relevância:** média.
- **Evidência:** `docs/DEPLOY.md` descreve topologias incompatíveis (H2 e PostgreSQL); `docs/COBERTURA-JACOCO.md` apresenta percentual frontend e depois informa que a medição não foi executada; `docs/riscos.md:192–194` afirma que `.env.example` não existe, embora o arquivo esteja entregue. M-02 afirma média inferior a 24 horas sem amostra ou cálculo (`docs/METRICAS.md:59–66, 85–89`). `docs/REENGENHARIA.md` e o diagrama de contêineres descrevem sessão/CSRF sem marcar o caráter histórico, enquanto a RC usa JWT stateless. `USO-IA.md:177–179` referencia `docs/evidencias/`, ausente, e `USO-IA.md:216–218` referencia `docs/ADRs/`, enquanto o diretório é `docs/adrs/`.
- **Impacto:** reduz a confiabilidade de execução, métricas e evidências para a apresentação final.
- **Recomendação:** escolher uma fonte oficial por assunto, marcar trechos históricos, apresentar cálculos reproduzíveis das métricas e validar links antes da release.

### 2.8 Preparação para apresentação final

- **Atendido:** há roteiro de demonstração, contas sintéticas, ambientes, limitações e riscos residuais (`docs/entregas/release-candidate.md:48–140`; `README.md:49–116, 241–252`). A versão a demonstrar está identificada pela tag `v1.0.0-rc.1`.
- **Parcialmente atendido:** o roteiro depende de uma definição de escopo ainda inconsistente no README (A1).

### 2.9 Fluxo de trabalho evidenciado no repositório

- **Atendido:** `entrega-9` foi integrada por PR #34 com aprovação de Ana, checks bem-sucedidos e merge commit `f324229`. A API confirmou os rulesets ativos `20533295` e `20533407` aplicáveis à `main`, ambos exigindo PR e uma aprovação, bloqueando deleção e non-fast-forward e sem bypass.
- **Parcialmente atendido:** os rulesets não exigem checks; o PR não referencia issue; a revisão contém apenas “Aprovado.”; o trabalho ficou concentrado no fechamento (A5).

#### A5 — Processo Git formalmente correto, mas pouco incremental

- **Categoria:** processo GitHub.
- **Relevância:** média.
- **Evidência:** PR #34 foi aberto às 23h53 e integrado às 23h57 de 18/11 (UTC−3), quatro minutos depois. Os 28 commits da RC estão concentrados em 18/11; a revisão de Ana contém apenas “Aprovado.”. O vínculo entre issues, correções e PR não é explícito.
- **Impacto:** existe rastreabilidade de integração, mas concentração, revisão superficial e ausência de checks obrigatórios reduzem previsibilidade e confiança.
- **Recomendação:** trabalhar incrementalmente, vincular PRs a issues, exigir checks nos rulesets e registrar revisões técnicas substantivas.

### 2.10 Release Candidate

- **Atendido:** a release `v1.0.0-rc.1` existe e aponta para `f324229`, merge do PR #34. As notas trazem funcionalidades entregues, correções e melhorias, limitações conhecidas e o ambiente de teste (frontend e API).
- **Parcialmente atendido:** publicada às 00h08 de 19/11, minutos após o prazo, o que foi tolerado; não foi marcada como pré-release no GitHub.

### 2.11 Registro de contribuição individual

- **Atendido:** `docs/entregas/release-candidate.md`, seção 4, registra as contribuições de cada integrante na Entrega 9.
- **Parcialmente atendido:** o vínculo com commits, PRs e issues é desigual; a evidência direta na branch é menor que o conjunto atribuído a alguns integrantes.

#### Análise das Contribuições Individuais

Notas de contribuição são distintas da nota coletiva. Foram consideradas relevância, oportunidade, periodicidade, responsabilidades, integração, revisões e comunicação rastreável; não são calculadas por contagem bruta de commits.

- **Ana Clara Teixeira Ronzani:** 16 commits de testes, CI, métricas, riscos, cobertura e documentação, coerentes com a responsabilidade de QA. Aprovou o PR #34, mas sem comentários técnicos. A atividade concentrou-se no fechamento.

- **Davi Israel Quirino:** corrigiu o carrossel e atualizou documentação e `USO-IA.md`, de forma coerente com o papel de frontend. A evidência direta na branch é menor que o conjunto amplo atribuído a ele no registro de contribuições, e não há revisão sua no PR.

- **João Vitor Schmitt:** trabalhou em Compose, banco, Coolify, portas e documentação operacional, com impacto relevante no ambiente e na reprodutibilidade. Realizou o merge e publicou a release, mas não há revisão técnica independente sua; a atividade concentrou-se no fechamento.

- **Leonardo Victor Muller De Morais:** contribuição ampla em arquitetura, JWT, aceitação, testes, retrospectiva, métricas, riscos e roteiro, além de ser autor do PR #34. A maior parte foi documental e concentrada, sem discussão técnica extensa no review.

**Colaboração e limites:** a concentração de atividade em 18/11 é fato rastreável para todos os integrantes; não foi presumido prejuízo específico a dependências além da redução do tempo de revisão e integração.

## 3. Critérios de Avaliação (10 pts)

### Nota da Entrega

| Critério                                                         |   Máximo |    Nota |
| ---------------------------------------------------------------- | -------: | ------: |
| Revisão final e retrospectiva, com escopo comparado ao planejado |      1,0 |     0,8 |
| MVP completo, integrado e demonstrável                           |      2,0 |     1,5 |
| Hardening, correções e limitações documentadas                   |      1,0 |     0,6 |
| CI em PRs e no ramo principal, com testes e checks               |      1,5 |     1,2 |
| Testes de aceitação definidos, associados e executados           |      1,5 |     1,1 |
| Ambiente acessível ou reprodutível, com instruções e credenciais |      1,0 |     0,8 |
| Documentação final revisada                                      |      1,0 |     0,6 |
| Fluxo de trabalho, checks, merge e release `v1.0.0-rc.1`         |      1,0 |     0,7 |
| **Total**                                                        | **10,0** | **7,3** |

### Justificativa da Nota

**Nota coletiva: 7,3/10,0.** A equipe entregou uma RC substancial, com fluxo principal integrado, hardening relevante, CI em PRs e na `main`, testes backend fortes, matriz de aceitação, ambiente publicado acessível, roteiro de demonstração, PR aprovado e tag correta, com release descritiva.

Os descontos decorrem da redução do escopo de recusa sem reconciliação do README e do backlog (A1), do risco de alteração direta do status (A2), da aceitação pouco vinculada às issues e sem execução no pipeline (A3), das contradições documentais (A4) e de um processo concentrado, sem checks obrigatórios e com revisão superficial (A5).

### Notas Individuais

Escala 0–10, considerando conteúdo, relevância, aderência às responsabilidades, periodicidade/oportunidade, integração, revisão, comunicação e apoio aos colegas; não são proporcionais à contagem de commits.

| Integrante                       | Nota individual | Justificativa resumida                                                                                                      |
| -------------------------------- | --------------: | --------------------------------------------------------------------------------------------------------------------------- |
| Ana Clara Teixeira Ronzani       |         **9,0** | Testes, CI, métricas, riscos e cobertura coerentes com QA; aprovação do PR sem comentários técnicos e atividade concentrada. |
| Davi Israel Quirino              |         **6,8** | Correção do carrossel e documentação; evidência direta menor que a atribuída e sem revisão no PR.                            |
| João Vitor Schmitt               |         **8,5** | Compose, banco, Coolify e documentação operacional relevantes; merge e release, sem revisão técnica e com concentração.     |
| Leonardo Victor Muller De Morais |         **8,8** | Contribuição mais ampla (arquitetura, JWT, aceitação, testes, retrospectiva, roteiro) e autoria do PR; predominância documental e concentração. |

### Notas Compostas por Integrante

A nota composta da Entrega 9 combina 30% da nota coletiva e 70% da contribuição individual, com peso 10 para a entrega, em continuidade ao registro das Entregas 5–8. A média parcial está registrada em `NOTAS.md`.

`nota composta = (nota coletiva × 0,30) + (nota individual × 0,70)`

| Integrante                       | Coletiva | Individual |                              Cálculo | Nota composta |
| -------------------------------- | -------: | ---------: | -----------------------------------: | ------------: |
| Ana Clara Teixeira Ronzani       |      7,3 |        9,0 | `(7,3 × 0,30) + (9,0 × 0,70) = 8,49` |       **8,5** |
| Davi Israel Quirino              |      7,3 |        6,8 | `(7,3 × 0,30) + (6,8 × 0,70) = 6,95` |       **7,0** |
| João Vitor Schmitt               |      7,3 |        8,5 | `(7,3 × 0,30) + (8,5 × 0,70) = 8,14` |       **8,1** |
| Leonardo Victor Muller De Morais |      7,3 |        8,8 | `(7,3 × 0,30) + (8,8 × 0,70) = 8,35` |       **8,4** |

## 4. Observações

### Observações sobre Uso de IA

`USO-IA.md` registra usos da Entrega 9 nas entradas de 18/11/2026, incluindo Copilot, Gemini, Claude Code e AbacusAI para autenticação, infraestrutura, testes, CI, aceitação, métricas, retrospectiva e documentação (`USO-IA.md:193–276`). Os artefatos citados existem em sua maioria e correspondem ao histórico. Há problemas de precisão: referências a `docs/evidencias/` e `docs/ADRs/` não correspondem aos caminhos existentes, e os números de testes/cobertura de uma entrada diferem dos números finais sem identificar a medição como intermediária.

**Conclusão explícita:** `USO-IA.md` é **majoritariamente compatível** com os artefatos da Entrega 9. Não foi encontrada evidência suficiente de uso de IA não declarado. Os registros cumprem o mínimo do protocolo (ferramenta, finalidade, artefato, aproveitamento e validação), mas têm referências quebradas, não há seção explícita “Entrega 9” e as validações humanas nem sempre são precisas. Essas imprecisões foram consideradas no critério documental (A4).

### Recomendações para a Equipe

- Consolidar o escopo efetivo do MVP e reconciliar README, issues, board, matriz de aceitação e retrospectiva.
- Impedir atualização arbitrária de status e criar testes de transição e autorização do ciclo da solicitação.
- Vincular os casos de aceitação aos critérios das issues e registrar execução associada à tag; considerar executar os E2E no CI.
- Corrigir contradições de deploy, cobertura, riscos e arquitetura histórica; remover referências quebradas.
- Apresentar cálculos reproduzíveis das métricas, distinguindo medições intermediárias e finais.
- Trabalhar incrementalmente, vincular PRs a issues, exigir checks nos rulesets e realizar revisões técnicas substantivas.
- Manter o ambiente publicado acessível até a apresentação final e a defesa.
