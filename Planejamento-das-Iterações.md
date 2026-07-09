# Planejamento das Iterações

## Atalhos
- [1ª Iteração (Sprint I)](#1ª-iteração)

## Histórico de revisões deste documento

| Data | Versão | Descrição | Ator |
|------|--------|-----------|------|
| 27/05/2026 | 0.1 | Sprint 1: Planejamento | Lucas |
| 10/06/2026 | 0.2 | Sprint 1: Planejamento da Sprint | Lucas Almeida |
| 16/06/2026 | 0.3 | Sprint 1: Documentação do encerramento (Review + Retrospective) | Lucas Almeida |

---

## 1ª Iteração

### Informações da Sprint

| Descrição | Valor |
|-----------|-------|
| Data de Início | 28/05/2026 |
| Data de Término | 11/06/2026 |
| Total de Pontos | _(preencher após Planning Poker)_ |
| Duração | 14 dias |
| Líder da Sprint | Lucas Almeida |

### Papéis

| Papel | Nome |
|-------|------|
| Líder da Sprint, Desenvolvedor e Revisor | Lucas Almeida |
| Desenvolvedor e Revisor | Jordanne Filho |
| Desenvolvedor e Revisor | Douglas Calvacante |
| Desenvolvedor e Revisor | Emmanuel Mendes |
| Desenvolvedor e Revisor | João Felipe |

---

### Planejamento da Sprint

| Atividade | Issue | Pontos | Responsável | Finalizada |
|-----------|-------|--------|-------------|------------|
| Módulo I (Front-end login) — estrutura base | #1 | | Lucas Almeida | [X] |
| Módulo I (Backend) — estrutura base | #2 | | Lucas Almeida | [X] |
| Módulo Chat I — estrutura base | #3 | | Douglas Calvacante | [X] |
| Módulo Feed I — estrutura base | #4 | | Lucas Almeida | [X] |
| Módulo Perfil I | #5 | | João Felipe | [X] |
| UX/UI Front | #6 | | Lucas Almeida | [X] |
| Lógica Interna do Front-end | #8 | | Lucas Almeida | [X] |
| Configurar dependências e settings JWT — Instalar | #10 | | Emmanuel Mendes | [X] |
| Configurar dependências e settings JWT | #11 | | Emmanuel Mendes | [X] |
| Criar entidade User no domínio | #12 | | Emmanuel Mendes | [X] |
| Configuração e Infraestrutura JWT | #13 | | Emmanuel Mendes | [X] |
| Lógica Interna do Back-end JWT | #14 | | Emmanuel Mendes | [X] |
| Funcionalidades backend do chat | #16 | | Douglas Calvacante | [X] |
| Desenvolver interface do chat em tempo real | #17 | | Douglas Calvacante | [ ] |
| Regras de negócio e feed personalizado | #19 | | Jordanne Filho | [X] |
| Criação de UI/UX telas completas da aplicação | #21 | | Lucas Almeida | [ ] |
| Modelagem do banco de dados | #22 | | _(preencher)_ | [ ] |

> **Nota:** Preencher os campos de _Pontos_ após a sessão de Planning Poker. Associar cada issue ao responsável correspondente conforme distribuição final da equipe.

---

## 4. Avaliação da Equipe

Conforme a regra da iteração: a equipe tem n = 5 pontos (um por integrante), distribuídos pelo líder entre os 5 membros. 1,0 indica contribuição equivalente à esperada; valores abaixo/acima penalizam/bonificam.

| Integrante | Atividades desenvolvidas | Pontuação |
|------------|---------------------------|-----------|
| Lucas Almeida (Líder da Sprint) | Estrutura base do Front-end (login), Backend (estrutura base), UX/UI Front, lógica interna do Front-end, criação de UI/UX das telas completas da aplicação; coordenação geral da Sprint. | 1,0 |
| Jordanne Filho | Módulo Feed I — estrutura completa do módulo (11 arquivos: types, factories com Factory Method para 3 tipos de post — simples, diagnóstico via IA e oportunidade —, components PostCard/FilterBar/ComposeBox, hook useFeed, postService mock e FeedScreen); implementação das regras de negócio do feed personalizado, incluindo paginação, filtros por categoria, curtidas com optimistic update e badges por tipo de post. | 1,0 |
| Douglas Calvacante | Módulo Chat I — estrutura base; funcionalidades de backend do chat; desenvolvimento da interface do chat em tempo real (em andamento). | 1,0 |
| Emmanuel Mendes | Módulo de Autenticação Backend JWT completo — configuração de dependências e settings JWT, entidade User no domínio, AuthRepository, TokenService, LoginUseCase, RefreshTokenUseCase, SupabaseAuthRepository, LoginView/RefreshTokenView, JWTMiddleware, rotas de autenticação e suíte de testes unitários (PR #15, branch feature/modulo-i-backend-jwt → main). | 1,0 |
| João Felipe | Módulo Perfil I — estrutura base e desenvolvimento das funcionalidades de perfil do usuário dentro da aplicação, contribuindo para a base de telas e fluxos da camada de apresentação do projeto. | 1,0 |
| **Total** | | **5,0** |

---

### Sprint Review

**Planejado**
- Módulo de Autenticação (Backend JWT): geração/validação de tokens, entidade `User`, contrato `AuthRepository`, `TokenService`, `LoginUseCase`, `RefreshTokenUseCase`, repositório `SupabaseAuthRepository`, controllers/rotas REST e middleware de proteção de rotas
- Módulo Feed: estrutura completa de diretórios (types, factories, components, hooks, services, screen), com exibição de posts, filtros por categoria, curtidas e composição de posts
- Módulo Chat: estrutura base e funcionalidades de backend
- Módulo Front-end (login, UX/UI, lógica interna): estrutura base e telas

**Implementado**
- **Backend JWT (PR #15, branch `feature/modulo-i-backend-jwt` → `main`)**: todas as entregas planejadas foram concluídas — entidade `User`, `AuthRepository`, `TokenService` (access token 15 min, refresh token 7 dias), `LoginUseCase`, `RefreshTokenUseCase`, `SupabaseAuthRepository`, `LoginView`/`RefreshTokenView`, `JWTMiddleware`, rotas `/auth/login` e `/auth/refresh`, `settings_jwt.py` e suíte de testes unitários (6 cenários cobrindo login e refresh)
- **Módulo Feed (branch `correcao_feed`)**: 11 arquivos criados cobrindo types, factories (Factory Method com 3 tipos de post — simples, diagnóstico via IA e oportunidade), componentes (`PostCard`, `FilterBar`, `ComposeBox`), hook `useFeed`, `postService` (mock) e `FeedScreen`; recursos entregues incluem paginação, filtros por categoria, curtidas com optimistic update e badges por tipo de post
- Demais módulos (Chat, Perfil, Front-end): estrutura base entregue conforme planejado nas respectivas issues

---

### Sprint Retrospective

**Problemas**

*Backend JWT:*
1. Verificação de senha (`verify_password`) implementada no repositório mas não integrada ao `LoginUseCase`, permitindo login sem validar a senha real — Segurança
2. `SupabaseAuthRepository` instanciado diretamente no controller, quebrando injeção de dependência e dificultando testes — Arquitetura
3. Ausência de trailing slash nas rotas, podendo causar redirecionamento inesperado — Configuração
4. `settings_jwt.py` separado do `settings.py` principal, gerando ambiguidade sobre qual arquivo está ativo — Ambiente
5. Falta de testes de integração reais com o Supabase (apenas testes unitários com mocks) — Qualidade/Testes

*Módulo Feed:*
1. `postService` (em `application/services`) importa de `presentation/`, violando a separação de camadas da Clean Architecture — Severidade média
2. Dependência implícita do Firebase Auth em `useFeed` e `postService`, sem mock/fallback para ambiente de dev/test — Severidade alta
3. Ausência total de testes unitários (`.test.ts`/`.spec.ts`) — Severidade média
4. Mock data estático, sem cobertura de casos extremos (posts vazios, tags longas) — Severidade baixa
5. Documentação técnica incompleta (sem comentários de decisões de design nem `INTEGRATION.md`) — Severidade baixa

**Ações**

*Backend JWT (Time Backend):*
1. Integrar `verify_password` ao `LoginUseCase` para validar senha via bcrypt antes de emitir tokens — Prioridade Alta
2. Implementar Composition Root / injeção de dependência no controller — Prioridade Alta
3. Adicionar trailing slash nas rotas ou configurar `APPEND_SLASH=False` explicitamente — Prioridade Média
4. Consolidar `settings_jwt.py` no `settings.py` principal e documentar hierarquia de configurações por ambiente — Prioridade Média
5. Criar testes de integração com Supabase em ambiente de staging — Prioridade Baixa

*Módulo Feed:*
1. Refatorar importações de `postService.ts` para respeitar a Clean Architecture — Prioridade Alta (Dev)
2. Adicionar fallback/mock para Firebase Auth em modo development — Prioridade Alta (Dev)
3. Criar testes unitários para factories e hooks (`useFeed.test.ts`) — Prioridade Média (QA)
4. Criar `INTEGRATION.md` com guia de setup no `App.tsx` — Prioridade Média (Dev)
5. Expandir `MOCK_POSTS` com edge cases — Prioridade Baixa (Dev, Backlog)
6. Documentar diagrama de fluxo do Feed (publicação → like → paginação) — Prioridade Baixa (Tech Lead, Backlog)

**Pendências para a Próxima Iteração**
- Integrar verificação de senha (bcrypt) no fluxo de login
- Implementar Composition Root para injeção de dependências nos controllers
- Criar endpoint de logout com invalidação de refresh token
- Testes de integração com Supabase em staging
- Consolidar configurações de settings e documentar ambientes
- Avaliar blacklist de tokens para revogação
- Integração do Feed com Firebase (auth + Firestore) e upload de imagens (Cloudinary)
- Testes end-to-end (Detox ou Maestro) no módulo Feed

---
# 2ª Iteração — Planejamento da Sprint

## Histórico de revisões

| Data | Versão | Descrição | Ator |
|------|--------|-----------|------|
| 25/06/2026 | 0.1 | Sprint 2: Planejamento inicial | Douglas Cavalcante |

---

## Informações da Sprint

| Descrição | Valor |
|-----------|-------|
| Data de Início | 12/06/2026 |
| Data de Término | 09/07/2026 |
| Duração | 14 dias |
| Total de Pontos | _(120)_ |
| Líder da Sprint | Douglas Cavalcante |

## Papéis

| Papel | Nome |
|-------|------|
| Líder da Sprint, Desenvolvedor e Revisor | Douglas Cavalcante |
| Desenvolvedor e Revisor | Lucas Almeida |
| Desenvolvedor e Revisor | Jordanne Filho |
| Desenvolvedor e Revisor | Emmanuel Mendes |
| Desenvolvedor e Revisor | João Felipe |

---

# Planejamento da Sprint

## Módulo Chat II — Douglas Cavalcante
| Atividade | Issue | Pontos | Responsável | Finalizada |
| :--- | :--- | :---: | :--- | :---: |
| Persistência do histórico de mensagens no banco | #23 | 5 | Douglas Cavalcante | [x] |
| Carregar histórico ao abrir conversa (paginação) | #24 | 3 | Douglas Cavalcante | [x] |
| Indicador de mensagem enviada / entregue / lida | #25 | 2 | Douglas Cavalcante | [x] |
| Interface de lista de conversas (inbox) | #26 | 3 | Douglas Cavalcante | [x] |
| Testes unitários do módulo Chat (TDD) | #27 | 3 | Douglas Cavalcante | [] |

## Módulo Notificações — Emmanuel Mendes
| Atividade | Issue | Pontos | Responsável | Finalizada |
| :--- | :--- | :---: | :--- | :---: |
| Configurar push notifications (FCM / Expo Notifications) | #28 | 5 | Emmanuel Mendes | [x] |
| Alerta de nova postagem no feed para seguidores | #29 | 3 | Emmanuel Mendes | [x] |
| Notificação de nova mensagem no chat | #30 | 2 | Emmanuel Mendes | [x] |
| Tela de central de notificações (listagem + lida/não lida) | #31 | 5 | Emmanuel Mendes | [x] |
| Testes unitários do módulo Notificações (TDD) | #32 | 3 | Emmanuel Mendes | [x] |

## Módulo Oportunidades — Jordanne Filho
| Atividade | Issue | Pontos | Responsável | Finalizada |
| :--- | :--- | :---: | :--- | :---: |
| Formulário de cadastro de oportunidade por produtor rural | #33 | 5 | Jordanne Filho | [x] |
| Listagem de oportunidades com filtros (região, tipo, cultura) | #34 | 5 | Jordanne Filho | [x] |
| Tela de detalhe da oportunidade | #35 | 3 | Jordanne Filho | [x] |
| Backend: endpoint de criação e listagem de oportunidades | #36 | 5 | Jordanne Filho | [x] |
| Testes unitários do módulo Oportunidades (TDD) | #37 | 5 | Jordanne Filho | [x] |

## Módulo Perfil II — João Felipe
| Atividade | Issue | Pontos | Responsável | Finalizada |
| :--- | :--- | :---: | :--- | :---: |
| Sistema de reputação: pontuação e exibição no perfil | #38 | 3 | João Felipe | [x] |
| Upload e validação de certificado para agrônomos | #39 | 5 | João Felipe | [x] |
| Badge de agrônomo certificado no perfil | #40 | 2 | João Felipe | [x] |
| Tela de visualização de perfil público com reputação | #41 | 3 | João Felipe | [x] |
| Testes unitários do módulo Perfil (TDD) | #42 | 3 | João Felipe | [] |

## Módulo IA — Diagnóstico — Lucas Almeida
| Atividade | Issue | Pontos | Responsável | Finalizada |
| :--- | :--- | :---: | :--- | :---: |
| Integração com API de IA (OpenAI / Gemini) para diagnóstico de lavoura | #43 | 8 | Lucas Almeida | [x] |
| Fluxo de envio de foto + descrição do problem pelo usuário | #44 | 5 | Lucas Almeida | [x] |
| Tela de resultado do diagnóstico com recomendações | #45 | 5 | Lucas Almeida | [x] |
| Histórico de diagnósticos do usuário | #46 | 3 | Lucas Almeida | [x] |
| Testes unitários do módulo IA (TDD) | #47 | 5 | Lucas Almeida | [x] |

---


<img width="672" height="377" alt="Captura de tela 2026-07-09 071744" src="https://github.com/user-attachments/assets/2fccb312-7566-491e-9f58-57467f444bc0" />

---

## Quebra das atividades principais

### Módulo Chat II — histórico persistido
*   Modelar tabela messages no banco (id, chat_id, sender_id, content, status, created_at)
*   Endpoint GET /chat/{id}/messages com paginação por cursor
*   Subscription em tempo real (Supabase Realtime) para novas mensagens
*   Scroll infinito para cima carregando mensagens anteriores
*   Atualizar status da mensagem (entregue → lida) ao abrir conversa

### Módulo Notificações — push + alertas
*   Registrar device token no backend ao login (tabela push_tokens)
*   Trigger no Supabase ao inserir novo post → disparar push para seguidores via FCM
*   Trigger ao inserir nova mensagem → push para o destinatário
*   Tela de notificações: lista cronológica, marcar como lida, badge no ícone

### Módulo Oportunidades — cadastro por produtores rurais
*   Entidade Opportunity: título, descrição, cultura, região, contato, produtor_id, created_at
*   Formulário multietapa: dados básicos → localização → contato → revisão
*   Validação de campos obrigatórios e máscara de telefone/CEP
*   Listagem com busca textual e filtro por estado/tipo de cultura
*   Tela de detalhe com botão de interesse (salvar / compartilhar)

### Módulo Perfil II — reputação e certificação
*   Lógica de pontuação: +1 post publicado, +2 resposta útil, +5 diagnóstico aceito
*   Exibir score e nível (Iniciante / Colaborador / Especialista) no perfil
*   Upload de PDF/imagem de certificado → armazenar no Storage (Supabase ou Cloudinary)
*   Validação manual ou automática do certificado → setar flag is_certified
*   Badge visual no card de perfil e nos posts do agrônomo certificado

### Módulo IA — diagnóstico de lavoura
*   Definir prompt base: contexto agrícola, formato de resposta (problema, causa, solução, produtos)
*   Tela de envio: câmera/galeria para foto + campo de descrição livre
*   Chamada à API de IA com imagem (base64 ou URL) + texto do usuário
*   Parser da resposta em seções renderizadas (cards por tópico)
*   Salvar diagnóstico na tabela diagnoses vinculada ao usuário

---

# Padrões de Projeto Utilizados

A arquitetura do *IAgroplant* adota os padrões de projeto **Factory Method* e *Facade* para resolver problemas concretos de comunicação, criação e encapsulamento de complexidade nos seus principais módulos.

---

### 1. Factory Method (Módulo Feed)
*   *O Problema:* O Feed do aplicativo precisa instanciar e gerenciar publicações polimórficas com estruturas radicalmente diferentes: posts de texto comuns, posts de oportunidades de estágio e posts de diagnóstico de lavoura gerados por IA.
*   *A Solução:* Adotamos o padrão para delegar a criação dos objetos de publicação. A fábrica decide dinamicamente as chaves e propriedades obrigatórias (como tags padrões, região e metadados) de cada tipo de post. Isso previne que a tela de composição de posts conheça os detalhes internos de construção de cada classe concreta de publicação.

No IAgroplant, o feed pode trabalhar com publicações de naturezas diferentes, como:
- post comum;
- post de diagnóstico;
- post de oportunidade.

Cada tipo de post possui campos e comportamentos próprios. Por exemplo, um post de diagnóstico precisa receber um selo de IA e um aviso técnico, enquanto um post de oportunidade recebe um selo de vaga. Para evitar que essa lógica ficasse espalhada pela tela do feed ou pela tela de criação de posts, foi criada uma estrutura de fábricas.

A fábrica abstrata define a interface comum para criação de posts:

<img width="913" height="83" alt="Captura de tela 2026-07-09 141606" src="https://github.com/user-attachments/assets/7088ac60-28f2-4a66-8727-fd86d80774ca" />

Cada fábrica concreta implementa o método create() de acordo com o tipo específico de publicação que precisa construir:

<img width="906" height="685" alt="Captura de tela 2026-07-09 141714" src="https://github.com/user-attachments/assets/2785691e-5800-488c-a299-243ed4194171" />

<img width="911" height="425" alt="Captura de tela 2026-07-09 141822" src="https://github.com/user-attachments/assets/1be77f92-8b87-4905-a102-2487ffc1786a" />

Para que o código cliente não precise instanciar diretamente cada fábrica concreta, foi criado um registro que associa cada tipo de post à sua respectiva fábrica:

<img width="916" height="320" alt="Captura de tela 2026-07-09 141900" src="https://github.com/user-attachments/assets/c7896d1d-e4c4-4f0c-8127-503508e76615" />

Com isso, o fluxo de criação de uma publicação fica simplificado:

<img width="712" height="396" alt="Captura de tela 2026-07-09 145650" src="https://github.com/user-attachments/assets/53db8e61-52ed-48f3-b672-47b90c89c962" />

A vantagem principal dessa implementação é a separação de responsabilidades. A tela de composição ou o feed não precisam conhecer os detalhes internos de criação de cada tipo de publicação. Eles apenas informam o tipo desejado, e a fábrica correta constrói o objeto.
Além disso, o padrão facilita a extensibilidade do sistema. Caso futuramente seja necessário adicionar um novo tipo de post, como um post de evento ou alerta agrícola, basta criar uma nova fábrica concreta e registrá-la no registry, sem alterar a lógica principal do feed.

---

### 2. Facade (Módulo IA / Diagnóstico)
*   *O Problema:* O pipeline de análise de pragas por inteligência artificial do Gemini envolve etapas complexas: compressão e validação da imagem capturada pela câmera, estruturação do prompt em formato agronômico específico, envio da requisição autenticada e parsing da resposta JSON em um objeto de recomendação amigável.
*   *A Solução:* A DiagnosticFacade encapsula toda essa complexidade operacional sob um único método público simples: diagnose(image, description). A tela de diagnóstico do aplicativo consome o serviço da fachada sem precisar conhecer chaves de autenticação, APIs de IA ou conversores de dados.

Para evitar que a tela de diagnóstico conheça todos esses detalhes, foi criada uma fachada que oferece um método simples para executar o diagnóstico.
No frontend mobile, o facade está localizada em:

[`IAgroplant-Mobile/mobile/facade/DiagnosticFacade.ts`](https://github.com/ES2-UFPI/IAgroplant/blob/dev/IAgroplant-project/IAgroplant-Mobile/mobile/facade/DiagnosticFacade.ts)

Ela expõe o método diagnose(image, description):

<img width="911" height="682" alt="Captura de tela 2026-07-09 142507" src="https://github.com/user-attachments/assets/a1de345e-864b-4ba6-94a5-dee240dbefbe" />

Essa classe esconde da tela a montagem manual do FormData. A interface do aplicativo não precisa saber como a imagem deve ser enviada, qual nome o arquivo terá ou como a descrição será anexada à requisição.
A tela ou ViewModel apenas chama a fachada:

<img width="911" height="243" alt="Captura de tela 2026-07-09 142555" src="https://github.com/user-attachments/assets/e0b4a7d2-1f82-4956-b524-c01bcf060aed" />

No backend, também existe uma fachada para o diagnóstico:
[`IAgroplant-back/domains/ai/application/facade/diagnostic_facade.py`](https://github.com/ES2-UFPI/IAgroplant/blob/dev/IAgroplant-project/IAgroplant-back/domains/ai/application/facade/diagnostic_facade.py)

Ela recebe os bytes da imagem e a descrição, cria um objeto DiagnosticInput e delega a execução para o caso de uso DiagnoseUseCase:

<img width="908" height="661" alt="Captura de tela 2026-07-09 142710" src="https://github.com/user-attachments/assets/5711d9a4-2b41-44c0-950c-d043ac396ead" />

<img width="913" height="382" alt="Captura de tela 2026-07-09 142725" src="https://github.com/user-attachments/assets/310a844e-8a00-4fd9-abe3-9b51ccf30500" />

Com isso, o controller não precisa conhecer os detalhes da criação do DTO nem da execução interna do caso de uso. Ele apenas instancia a fachada e chama o método diagnose.
No controller, o uso fica assim:

<img width="912" height="235" alt="Captura de tela 2026-07-09 142812" src="https://github.com/user-attachments/assets/765c932d-5537-45a6-934a-d30c024a8c62" />

A escolha do provedor de IA é feita por uma fábrica separada, localizada em:
[`IAgroplant-back/domains/ai/infrastructure/composition/ai_factory.py`](https://github.com/ES2-UFPI/IAgroplant/blob/dev/IAgroplant-project/IAgroplant-back/domains/ai/infrastructure/composition/ai_factory.py)

<img width="911" height="723" alt="Captura de tela 2026-07-09 143028" src="https://github.com/user-attachments/assets/09b42ba5-a8ea-4eb5-8d69-1046b84371e2" />
Assim, a fachada recebe um repositório/provedor de IA já criado, sem precisar saber qual implementação concreta está sendo usada.

O fluxo principal do diagnóstico fica assim:
<img width="707" height="623" alt="Captura de tela 2026-07-09 145835" src="https://github.com/user-attachments/assets/b1783aba-c7c1-4b62-95cc-2f36a5557569" />

A principal vantagem dessa implementação é o encapsulamento da complexidade. Dessa forma, o padrão Facade reduz o acoplamento entre as camadas, melhora a organização do código e facilita futuras mudanças no pipeline de diagnóstico, como trocar o formato da requisição, alterar o provedor de IA ou modificar a estrutura interna do caso de uso sem impactar diretamente a tela do aplicativo.

---

# Testes

O projeto **IAgroplant** possui uma estrutura inicial de testes automatizados focada principalmente no backend, com o objetivo de validar regras de negócio e reduzir regressões durante a evolução do sistema.

No backend, os testes estão organizados no diretório `IAgroplant-back/tests/` e utilizam o framework `pytest`. A suíte atual está concentrada em testes unitários, localizados em `IAgroplant-back/tests/unit/`, cobrindo casos de uso importantes da aplicação, como autenticação, usuários, postagens, oportunidades, conexões, reputação, moderação, notificações, histórico de diagnósticos e chat.

## Estrutura de Testes

A estrutura de testes está separada por categorias:

- `tests/unit/`: testes unitários das regras de negócio e casos de uso.
- `tests/integration/`: reservado para testes de integração.
- `tests/contract/`: reservado para testes de contrato.
- `tests/e2e/`: reservado para testes ponta a ponta, contendo documentação inicial.
- `mobile/tests/`: estrutura reservada para futuros testes relacionados ao módulo mobile do backend.

---

## Testes

| PR do Teste |
|---|
| [Implementação de notificações do feed por tags seguidas](https://github.com/ES2-UFPI/IAgroplant/pull/38) |
| [Implementação de notificações de novas mensagens no chat](https://github.com/ES2-UFPI/IAgroplant/pull/39) |
| [Implementação de notificações de novas oportunidades](https://github.com/ES2-UFPI/IAgroplant/pull/40) |
| [Implementação de preferências de notificações](https://github.com/ES2-UFPI/IAgroplant/pull/41) |
| [Implementação do domínio de oportunidades](https://github.com/ES2-UFPI/IAgroplant/pull/48) |
| [Implementação do módulo de perfil](https://github.com/ES2-UFPI/IAgroplant/pull/51) |
| [Implementação do módulo de notificações](https://github.com/ES2-UFPI/IAgroplant/pull/52) |
| [Implementação do módulo de IA / diagnósticos](https://github.com/ES2-UFPI/IAgroplant/pull/55) |
| [Implementação da pontuação individual de usuários](https://github.com/ES2-UFPI/IAgroplant/pull/60) |

---

## Dependências

As dependências necessárias para execução dos testes do backend estão listadas em `IAgroplant-back/requirements.txt`, incluindo `pytest` e `pytest-django`.

---

## Sprint Review

### Planejado
*   Desenvolvimento do Módulo Chat II (inbox, histórico persistente no banco e indicadores de leitura).
*   Desenvolvimento do Módulo Notificações (central de notificações e disparos locais e via push).
*   Desenvolvimento do Módulo Oportunidades (formulários, filtros por região e integração de mapas).
*   Desenvolvimento do Módulo Perfil II (certificação agrônoma por badges e reputação).
*   Desenvolvimento do Módulo IA (diagnóstico inteligente Gemini e recomendações).
*   Suíte de testes de unidade completa no Backend cobrindo os novos Casos de Uso.

### Implementado
*   Todos os módulos e atividades planejadas foram implementados, integrados e testados com sucesso em ambiente de simulação local (contando com isolamento completo de dados ao alternar perfis e injeção automática de candidaturas recebidas nas notificações dos respectivos produtores).
*   Configurada pipeline de Integração Contínua (CI) no GitHub Actions que valida o TypeScript no mobile e roda testes em Pytest no backend a cada Push/PR.

---

## Sprint Retrospective

### Problemas
*   Erros de rotas aninhadas e REPLACE no React Navigation ao executar logoff.
*   Conflitos no indexador e chaves duplicadas no Feed durante paginação de posts.
*   Sobreposição visual do botão do Gemini e botão de criar vagas.

### Ações
*   Reestruturação da pilha condicional de login no `AuthGate`.
*   Inserção de filtro de IDs únicos no carregamento de posts.
*   Reposicionamento simétrico dos botões flutuantes (Gemini na esquerda e criar vagas na direita).

---

## Avaliação da Equipe

Conforme a regra da iteração: a equipe tem n = 5 pontos (um por integrante), distribuídos pelo líder entre os 5 membros. 1,0 indica contribuição equivalente à esperada; valores abaixo/acima penalizam/bonificam.

| Integrante | Atividades desenvolvidas | Pontuação |
| :--- | :--- | :---: |
| Douglas Calvacante (Líder da Sprint) | Persistência do Chat II, indicadores e testes unitários. | 0,9 |
| Lucas Almeida | Integração com a API de IA e histórico de diagnósticos. | 1,2 |
| Jordanne Filho | Geolocalização e cadastro de vagas, banco de dados do módulo Oportunidades. | 1,2 |
| Emmanuel Mendes | Push notifications, notificações in-app e central de alertas. | 0,9 |
| João Felipe | Sistema de reputação, badges de verificação e isolamento de perfis. | 0,8 |
| **Total** | | **5,0** |

---
