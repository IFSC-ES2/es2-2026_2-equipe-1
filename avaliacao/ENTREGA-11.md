# Entrega 11 — Defesa Técnica — Equipe 1

## Identificação

- Equipe: es2-2026_2-equipe-1
- Projeto: ServiceHub — plataforma de contratação de serviços autônomos
- Integrantes: Ana Clara Teixeira Ronzani, Davi Israel Quirino, João Vitor Schmitt, Leonardo Victor Muller De Morais
- Data da defesa: 27/11/2026

## Perguntas individuais

### Ana Clara Teixeira Ronzani

**A1. Testes automatizados e manutenção (5.3)**

*Objetivo da pergunta:* verificar se sabe explicar por que criou um teste de contrato e se percebe que um dos cenários não testa o que o nome promete.

No commit `259e232` você criou o `LoginContratoIntegrationTest`. Por que esse teste é necessário, se já existe um teste E2E de login com credenciais inválidas? No primeiro teste ("login com senha incorreta") o cenário testa mesmo uma senha incorreta?

- **Resposta esperada:**
  - O CI não executa o Playwright. O frontend e o E2E dependem da mensagem exata "Credenciais inválidas. Verifique e-mail e senha." e do status 401. O teste de contrato garante, a cada PR, que o backend continua respondendo assim. Se alguém mudar a mensagem, o CI falha. O teste usa um e-mail que não existe, então verifica "usuário inexistente", e não "senha incorreta". Para testar senha incorreta, é preciso cadastrar um usuário e enviar uma senha errada.

- **Nota:** 0

**A2. Integração contínua (6.1)**

*Objetivo da pergunta:* confirmar que entende as mudanças que fez no pipeline e verificar se distingue um CI que roda de um CI que bloqueia o merge. A pergunta confronta a ausência de checks obrigatórios com a própria revisão superficial do PR #34, para verificar se ela reconhece que, hoje, só a disciplina de quem aprova impede um merge com CI vermelho.

No commit `3fc91bb` você alterou o `ci.yml`. Explique o que mudou e por quê. Nas regras atuais do repositório, o que impede que um PR com o CI falhando seja integrado à `main`? 

- **Resposta esperada:** o push na `main` verifica o resultado do merge (o que o PR testou pode divergir do que foi integrado); `if: always()` publica o relatório mesmo quando os testes falham, para diagnóstico. Os rulesets da `main` exigem PR e aprovação, mas nenhum *status check* obrigatório, e a revisão de Ana Clara no PR #34 contém apenas "Aprovado.", com o PR aberto por 4 minutos. Sem *status checks* obrigatórios, nada técnico impede o merge de PR com CI vermelho: depende só de quem aprova, e uma aprovação sem comentários em 4 minutos não é verificação. Correção: exigir os jobs do `ci.yml` no ruleset e registrar na revisão o que foi conferido (checks, execução local, critérios de aceitação).

- **Nota:** 3

**A3. Análise e gestão de riscos (3.3)**

*Objetivo da pergunta:* avaliar se sabe aplicar a gestão de riscos a uma vulnerabilidade concreta da arquitetura escolhida (JWT em `localStorage`, sem revogação): estimar probabilidade e impacto, relacionar ao registro de riscos (R17) e propor mitigações proporcionais.

Suponha que o token JWT de um cliente vaze (por exemplo, por um script injetado na página). O que o atacante consegue fazer e por quanto tempo? O logout do cliente resolve? Avalie o risco (probabilidade e impacto).

- **Resposta esperada:** o token fica no `localStorage` (`autenticacao.ts`), acessível a qualquer script da página; com ele, o atacante age como o cliente (criar, alterar e excluir solicitações, aceitar propostas) até a expiração de 1 hora (`JwtTokenService`, `TOKEN_LIFETIME`). O logout só apaga a cópia local, não revoga o token: é o risco residual R17. Avaliação: impacto alto (ações em nome do usuário), probabilidade dependente de XSS. Mitigações: reduzir a validade e usar *refresh token* rotativo, lista de revogação ou versão do token por usuário, cookie `HttpOnly` com `SameSite`, Content Security Policy e sanitização de entradas. Registrar gatilho, responsável e plano de contingência.

- **Nota:** 3

### Davi Israel Quirino

**D1. Padrões de projeto OO (4.2)**

*Objetivo da pergunta:* confirmar a autoria sobre o módulo de CEP e verificar se reconhece o padrão que aplicou (Adapter, na forma de função de mapeamento) e distingue *adaptee* e *target*. Verificar também se domina os detalhes do próprio código: cancelamento por `AbortSignal` e tratamento de CEP inexistente e de falha de rede. Na Entrega 9, a evidência direta de Davi foi menor que a atribuída.

Você criou `ServiceHub/src/servicos/cep.ts` (commit `83f6169`). Que problema esse módulo resolve na relação entre a tela e o ViaCEP, e que padrão de projeto ele aplica? Identifique no seu código os papéis desse padrão. Como a busca se comporta quando o usuário continua digitando, quando o CEP não existe e quando a rede falha?

- **Resposta esperada:** é a ideia do Adapter: o *adaptee* é o contrato do ViaCEP (`logradouro`, `localidade`, `uf`) e o *target* é o modelo da tela (`rua`, `cidade`, `estado`); se o ViaCEP mudar, só `cep.ts` muda. Resposta forte: reconhecer que é uma função de mapeamento inspirada no Adapter, não o Adapter GoF com classes e interface-alvo. O `AbortSignal` cancela a requisição anterior quando o usuário continua digitando, evitando que uma resposta antiga sobrescreva a nova. CEP com menos de 8 dígitos ou com `erro` devolve `null`; resposta HTTP de erro lança exceção que a tela deve tratar.

- **Nota:** 3

**D2. Refatoração orientada a design (4.5)**

*Objetivo da pergunta:* verificar se entende a refatoração que descreveu como responsabilidade única. A pergunta pede o que estava duplicado, onde o componente passou a ser usado, uma decisão sutil do código (`{...props}` antes de `type`) e como provar que o comportamento foi preservado.

No commit `3c540be` você criou o componente `InputSenha`, descrito como melhoria da responsabilidade única. Que problema de design ele resolve e onde passou a ser usado? Explique como o componente trata os atributos que recebe. Como garantir que a refatoração não mudou o comportamento dos formulários?

- **Resposta esperada:** a lógica de mostrar e ocultar a senha (estado, botão, ícone) seria repetida no modal de login e no cadastro; o componente concentra essa responsabilidade e é reutilizado nos dois. `{...props}` repassa os atributos do `input` (nome, valor, `onChange`), e o `type` vem depois, sobrescrevendo qualquer `type` recebido: o componente controla esse atributo. O `aria-label` alterna para acessibilidade. Preservação: o `InputSenha.test.tsx` (commit `92ab01a`, da Ana) cobre a alternância; deveria haver teste ou verificação dos formulários de login e cadastro antes e depois.

- **Nota:** 3

**D3. Estratégia de testes para CI/CD (5.2)**

*Objetivo da pergunta:* avaliar se sabe projetar uma estratégia de testes para uma dependência externa (ViaCEP) que pode mudar de contrato ou cair. A pergunta verifica se distingue teste com dublê de teste de contrato e de monitoramento, e se define o comportamento esperado do sistema diante da falha.

Suponha que o ViaCEP passe a responder em outro formato ou fique fora do ar durante uma demonstração. O que acontece no cadastro de endereço hoje? Que comportamento o sistema deveria ter e que combinação de testes detectaria o problema antes do usuário?

- **Resposta esperada:** com o formato novo, `buscarCep` devolve campos `undefined` e o formulário fica vazio sem erro; fora do ar, a exceção precisa ser tratada pela tela, senão o usuário não recebe mensagem. Comportamento desejado: mensagem clara, preenchimento manual sempre possível e tempo-limite na requisição. Testes: unitários com `fetch` simulado (`cep.test.ts`) para formatos e erros conhecidos; um teste de contrato ou verificação agendada contra o ViaCEP real para detectar mudança de formato; um E2E com a integração simulada para o fluxo da tela. Testes com dublê sozinhos não detectam mudança do serviço externo.

- **Nota:** 0

### João Vitor Schmitt

**J1. Projeto orientado a objetos (4.1)**

*Objetivo da pergunta:* verificar se sabe explicar a mudança que fez no modelo de endereços e se percebe que a regra de posse, colocada no controller, não vale em todos os caminhos.

No commit `53fdb53` ("fix: Endereço por usuário") você associou cada `Endereco` a um `proprietario`. Que problema isso corrigia? Onde fica a regra "um cliente só usa os próprios endereços"? Ela também vale quando o cliente edita uma solicitação já criada?

- **Resposta esperada:**
  - Antes, qualquer cliente via os endereços de todos os usuários e podia usar o endereço de outra pessoa numa solicitação. Só no método `criar` do `SolicitacaoServicoController`, que verifica a posse com `buscarDoUsuario` e devolve 403. Na edição (`PUT /api/solicitacoes/{id}`), o método `atualizar` copia o endereço recebido sem verificar a posse (`SolicitacaoServicoService.java:222`). Pela edição, o cliente ainda consegue usar o endereço de outro usuário. Tirar a regra do controller e colocá-la num único ponto do domínio ou do serviço, por exemplo `endereco.pertenceA(usuario)` ou um método do serviço chamado tanto na criação quanto na edição.

- **Nota:** 7

**J2. Implantação (6.3)**

*Objetivo da pergunta:* verificar se entende a sequência de correções que fez no ambiente publicado: por que CORS e CSRF só falhavam com frontend e API em domínios diferentes, e o que a configuração final faz. Verificar também se percebe que parte dela é resíduo da autenticação por sessão, sem sentido depois da migração para JWT stateless.

Em 11/11 você fez uma sequência de commits no deploy (`de91a9f`, `9062754` a `bd1945f`, `646acb3`, `b96c8dd`). Que problema eles resolviam no ambiente publicado e por que ele não aparecia localmente? Explique a configuração final de CORS da API. Ela é coerente com o mecanismo de autenticação atual?

- **Resposta esperada:** frontend e API ficam em domínios diferentes no Coolify; o navegador fazia *preflight* e recusava respostas sem os cabeçalhos CORS adequados, e o cookie de CSRF não era enviado entre domínios, causando 403. Localmente, as origens coincidiam ou eram liberadas. A remoção do CSRF (`b96c8dd`) acompanhou a migração para JWT no cabeçalho. Configuração final: `localhost:*` e `*.jvs.dev.br` liberados, `allowCredentials(true)` e o cabeçalho `X-XSRF-TOKEN`, que são resquícios da sessão com cookie: com token no cabeçalho, não é preciso enviar credenciais e o cabeçalho de CSRF pode sair. O padrão `*.jvs.dev.br` aceita qualquer subdomínio. Lição: paridade entre ambientes e um staging para não depurar em produção por tentativa.

- **Nota:** 7

**J3. Containers como meio de reprodutibilidade (6.4)**

*Objetivo da pergunta:* avaliar se, como responsável pela infraestrutura, sabe separar o que é reprodutível a partir do repositório do que existe só no painel do Coolify, e se consegue planejar a recuperação do sistema num provedor novo. A situação materializa o risco R19, que depende da infraestrutura JVS.

Suponha que o servidor da infraestrutura JVS fique indisponível definitivamente amanhã (risco R19) e o ServiceHub precise voltar ao ar em outro provedor. O que no repositório permite isso, o que existe apenas no painel do Coolify e o que se perderia?

- **Resposta esperada:** o repositório tem os Dockerfiles, o `docker-compose.yml` (com `postgres:17-alpine` e volume nomeado), o `.env.example` e o `docs/DEPLOY.md`: basta um host com Docker, `.env` preenchido e `docker compose up --build`. Fora do repositório: a configuração do Coolify (domínios, proxy HTTPS, variáveis, webhook), os segredos e o DNS. Perdas: os dados do PostgreSQL, porque não há backup; um `JWT_SECRET` novo invalida os tokens emitidos (aceitável). O frontend precisa de novo build, porque `VITE_API_URL` é embutida (R15). Mitigação: backup agendado do banco e versionar a configuração do deploy.

- **Nota:** 10

### Leonardo Victor Muller De Morais

**L1. Reengenharia (7.3)**

*Objetivo da pergunta:* confirmar que é autor e entende a reengenharia do domínio de negociação. A pergunta verifica, no código da `v1.0.0`, se a entidade `PropostaServico` e o método `adicionarProposta` de fato encapsulam as invariantes ou se as regras continuam no service, isto é, se sabe distinguir encapsulamento de mero deslocamento de código.

Você criou a negociação de valores entre prestadores e clientes (commit `5ada842`). Que problema de design motivou a mudança no modelo? Na `v1.0.0`, onde ficam as regras da negociação, como quem pode enviar proposta e em que situação? 

- **Resposta esperada:** antes, o orçamento ficava em campo solto de `SolicitacaoServico`, sem registrar qual prestador ofertou qual valor; depois, `PropostaServico` tem valor, data, prestador e solicitação, com unique constraint `(solicitacao_id, prestador_id)` e lock pessimista no aceite. Fato verificável: `adicionarProposta` apenas adiciona à lista e liga a proposta à solicitação, sem validar nada; as regras ficam em `SolicitacaoServicoService`. Logo, o modelo melhorou (nova entidade, rastreabilidade), mas o encapsulamento é parcial. A preservação do comportamento se mostra pelos testes do service e de integração passando antes e depois.

- **Nota:** 7

**L2. Arquitetura e modularização (4.3)**

*Objetivo da pergunta:* verificar se domina a decisão arquitetural que implementou (troca de sessão por JWT stateless): a motivação, onde ficam geração, validação e expiração do token, e as consequências. Verificar também se reconhece que o diagrama de contêineres ainda descreve a arquitetura antiga (A4 da Entrega 9).

Você implementou o fluxo JWT (commit `0a34fd0`) e reconciliou a documentação de arquitetura com ele (commit `2b3aec5`). Que mecanismo de autenticação existia antes e por que foi trocado? Onde ficam a geração, a validação e a expiração do token, e que consequências a troca trouxe? A documentação arquitetural está coerente com o que foi implementado?

- **Resposta esperada:** frontend e API em domínios diferentes tornavam a sessão com cookie e o CSRF frágeis, e o bug #24 (alternância de contas) mostrou sessão presa; o JWT elimina estado no servidor (ADR-0003). `JwtTokenService` gera e valida tokens HS256 com validade de 1 hora; o filtro da `SecurityFilterChain` autentica cada requisição. Trade-offs: sem revogação no logout (R17) e token no `localStorage`. 

- **Nota:** 7

**L3. Estratégia de testes para CI/CD (5.2)**

*Objetivo da pergunta:* avaliar se, como autor do primeiro teste E2E, sabe levá-lo ao pipeline: o que o job precisa subir, que segredos usa, como evitar testes instáveis e qual o custo para o fluxo da equipe. Ou seja, se entende a diferença entre ter um teste e ter um *gate* de qualidade.

Você escreveu o primeiro teste E2E com Playwright (commit `66065ed`). Ele é executado no pipeline hoje? Suponha que a equipe decida torná-lo obrigatório antes de cada merge na `main`. Proponha o job: o que ele precisa subir, que segredos usa, como evitar instabilidade e qual o custo para o fluxo da equipe.

- **Resposta esperada:** Hoje o Playwright não roda no pipeline, porque precisa de backend, frontend e segredo JWT em execução (`docs/ci.md:25`). Proposta: um job que instale o Node e os navegadores (`npx playwright install --with-deps`), suba a API com H2 e um `JWT_SECRET` de teste (gerado no job ou guardado em *secret* do GitHub) e o frontend com `VITE_API_URL` local, usando o `webServer` do `playwright.config.ts` ou o Compose; execute os testes, publique o relatório e os traces como artefato e seja exigido no ruleset. Estabilidade: dados isolados por execução, espera por *health check*, sem dependência do ViaCEP real e *retries* limitados. Custo: pipeline mais lento; mitigar rodando só os fluxos críticos no PR e a suíte completa na `main`.

- **Nota:** 7
