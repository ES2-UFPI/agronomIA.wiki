<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Funcionalidade: Comentários em Postagens</h1>
<p><strong>Exame Final — Engenharia de Software II</strong></p>
<p><strong>Aluno:</strong> [SEU NOME COMPLETO] (<a href="https://github.com/seu-usuario-github">@seu-usuario-github</a>)</p>
<p><strong>Disciplina:</strong> Engenharia de Software II — Prof. Guilherme Amaral Avelino</p>
<h2>Contexto e justificativa</h2>
<p>O feed é o coração social do IAgroplant, mas até então a interação com postagens se limitava a curtidas: o card de post exibia um contador de comentários (💬) puramente estático, o domínio <code>comments</code> do backend existia apenas como pasta vazia (<code>domains/comments/.gitkeep</code>) e não havia nenhuma forma de um usuário responder a um diagnóstico, tirar dúvidas sobre uma vaga ou discutir uma técnica de manejo. A funcionalidade foi escolhida por ser central ao propósito do app (troca de conhecimento entre agrônomos, produtores, técnicos e estudantes), por constar do Product Backlog do módulo Feed e por não ter sido previamente iniciada por nenhum membro da equipe — sem sobreposição com os trabalhos em andamento de filtragem por tags (#64–#69) e busca de especialistas (#73–#77).</p>
<h2>Metodologia de desenvolvimento</h2>
<p>O desenvolvimento seguiu TDD (testes escritos e commitados <strong>antes</strong> da implementação correspondente), com todas as etapas na branch <code>feature/post-comments</code> criada a partir da <code>dev</code>, cada atividade controlada por uma issue própria e todos os commits vinculados às issues, no mesmo padrão adotado pelo grupo nas demais funcionalidades.</p>

# | Etapa | Camada | Issue | Commits
-- | -- | -- | -- | --
1 | Entidade Comment + contrato CommentRepository (TDD) | Backend — domínio | #81 | 6a4488d (test), b3dd263 (feat)
2 | CreateCommentUseCase e ListCommentsUseCase (TDD) | Backend — aplicação | #82 | 0e16abe (test), 2c6e127 (feat)
3 | Repositórios Postgres (in-memory) e Supabase (TDD) | Backend — infraestrutura | #83 | 9a3f79d (test), 104299f (feat)
4 | Endpoints GET/POST /api/posts/<id>/comments | Backend — apresentação | #84 | 2852283
5 | Entidade, use cases e repositórios no mobile | Mobile — domínio/aplicação | #85 | 38aa120
6 | UI de comentários (modal no feed) | Mobile — apresentação | #86 | ca6373a
7 | Bugfix: contagem real de comentários no feed (TDD) | Backend | #87 | af6f25d (test), c878b0f (feat)


<blockquote>
<p><strong>Nota sobre rastreabilidade:</strong> as issues foram planejadas com os codinomes C1–C6 antes de serem criadas no GitHub. Os quatro primeiros commits (<code>6a4488d</code>, <code>b3dd263</code>, <code>0e16abe</code>, <code>2c6e127</code>) referenciam os codinomes literais <code>#C1</code> e <code>#C2</code>, que correspondem respectivamente às issues <a href="https://github.com/ES2-UFPI/IAgroplant/issues/81">#81</a> e <a href="https://github.com/ES2-UFPI/IAgroplant/issues/82">#82</a>; os demais commits já referenciam os números definitivos.</p>
</blockquote>
<p>Todas as etapas foram integradas à <code>dev</code> através do <a href="https://github.com/ES2-UFPI/IAgroplant/pull/NN">PR #NN</a>. &lt;!-- substituir NN pelo número do PR --&gt;</p>
<h2>Detalhamento por etapa</h2>
<h3>1. Domínio backend — entidade e contrato (#81)</h3>
<p>Seguindo TDD, primeiro foram escritos os testes da entidade em <code>tests/unit/test_comments_entities.py</code> (commit <code>6a4488d</code>), verificados em estado vermelho, e só então implementados (commit <code>b3dd263</code>):</p>
<ul>
<li><code>domains/comments/domain/entities/comment.py</code> — dataclass <code>Comment</code> com <code>id</code>, <code>post_id</code>, <code>author_id</code>, <code>author_name</code>, <code>author_role</code>, <code>author_initials</code>, <code>content</code> e <code>created_at</code> (UTC por padrão), espelhando o estilo da entidade <code>Post</code>.</li>
<li><code>domains/comments/domain/repositories/comment_repository.py</code> — classe abstrata <code>CommentRepository</code> com <code>save</code>, <code>list_by_post</code> e <code>count_by_post</code>. O domínio depende apenas desta interface, nunca de implementações concretas (Clean Architecture).</li>
</ul>
<h3>2. Casos de uso backend — TDD (#82)</h3>
<p>Testes primeiro em <code>tests/unit/test_comments_use_cases.py</code> (commit <code>0e16abe</code>, repositórios mockados com <code>MagicMock</code>), implementação depois (commit <code>2c6e127</code>):</p>
<ul>
<li><code>CreateCommentUseCase</code> — valida conteúdo não vazio (<code>ValueError</code>), verifica existência do post, cria o comentário com <code>uuid4</code>, persiste e incrementa <code>comments_count</code> do post.</li>
<li><code>ListCommentsUseCase</code> — retorna os comentários do post ordenados do mais antigo para o mais novo.</li>
</ul>
<h3>3. Infraestrutura backend — persistência (#83)</h3>
<p>Testes do repositório em <code>tests/unit/test_comments_repositories.py</code> (commit <code>9a3f79d</code>), implementações no commit <code>104299f</code>:</p>
<ul>
<li><code>PostgresCommentRepository</code> — repositório in-memory com dados de demonstração, no mesmo padrão do <code>PostgresPostRepository</code>.</li>
<li><code>SupabaseCommentRepository</code> — persistência real na tabela <code>comments</code> do Supabase, com fallback silencioso quando o cliente não está configurado.</li>
<li>Registro de <code>get_comment_repository()</code> na <code>shared/utils/repository_factory.py</code>, que escolhe a implementação conforme a disponibilidade do Supabase.</li>
</ul>
<h3>4. API backend — endpoints (#84)</h3>
<p>Commit <code>2852283</code>: criado <code>domains/comments/presentation/controllers/comments_controller.py</code> com <code>CommentSerializer</code> e <code>ListCreateCommentsView</code>:</p>
<ul>
<li><code>GET /api/posts/&lt;post_id&gt;/comments</code> — lista comentários serializados (autor com iniciais e papel, tempo relativo "há 2h").</li>
<li><code>POST /api/posts/&lt;post_id&gt;/comments</code> — exige autenticação JWT (<code>request.current_user</code>), valida o corpo e devolve 201 com o comentário criado; 400 para corpo inválido e 404 para post inexistente.</li>
<li>Rota registrada em <code>backend/api/routes/comments_urls.py</code> e incluída em <code>backend/api/routes/urls.py</code>.</li>
</ul>
<p>Como o autor é extraído do token JWT no servidor, o comentário fica permanentemente vinculado à conta que o criou — trocar de conta no app não altera nem remove comentários já publicados.</p>
<h3>5. Mobile — domínio e aplicação (#85)</h3>
<p>Commit <code>38aa120</code>, replicando a Clean Architecture do app:</p>
<ul>
<li><code>mobile/domain/entities/comment.entity.ts</code> — tipos <code>Comment</code> e <code>CommentAuthor</code>.</li>
<li><code>mobile/domain/repositories/CommentRepository.ts</code> — interface <code>ICommentRepository</code>.</li>
<li><code>mobile/application/use-cases/GetCommentsUseCase.ts</code> e <code>AddCommentUseCase.ts</code> — casos de uso com injeção de dependência; <code>AddCommentUseCase</code> valida conteúdo não vazio.</li>
<li><code>mobile/application/services/commentService.ts</code> — <code>ApiCommentService</code> (consome os endpoints REST) com fallback para <code>MockCommentService</code> (dados em memória) quando a API está indisponível, mesmo padrão do <code>postService</code>.</li>
</ul>
<h3>6. Mobile — interface (#86)</h3>
<p>Commit <code>ca6373a</code>:</p>
<ul>
<li><code>mobile/presentation/feed/hooks/useComments.ts</code> — hook/ViewModel análogo ao <code>useFeed</code>, com estados de carregamento, envio e erro.</li>
<li><code>mobile/presentation/feed/components/CommentsModal.tsx</code> — bottom-sheet com lista de comentários (avatar de iniciais, nome, papel, tempo), estado vazio ("Seja o primeiro a comentar"), campo de texto e botão enviar.</li>
<li>Integração: o botão 💬 do <code>PostCard</code> abre o modal (<code>onCommentPress</code>), e <code>incrementCommentCount</code> no <code>useFeed</code> atualiza o contador do post na hora em que um comentário é publicado.</li>
</ul>
<h3>7. Bugfix — contagem real de comentários (#87)</h3>
<p>Durante os testes manuais, o ícone 💬 exibia o valor estático <code>comments_count</code> gravado no post, divergindo dos comentários realmente existentes. Seguindo TDD (teste <code>af6f25d</code> antes, correção <code>c878b0f</code> depois), o <code>GET /api/posts</code> passou a calcular a contagem via <code>count_by_post()</code> do repositório de comentários. No mesmo commit, as exceções silenciadas nos repositórios Supabase passaram a ser logadas, facilitando o diagnóstico de falhas transitórias (ex.: projeto Supabase gratuito "acordando" após pausa por inatividade).</p>
<h2>Integração Contínua</h2>
<p>O pipeline em <code>.github/workflows/ci.yml</code> roda a cada push em branches <code>feature/**</code> e validou o PR antes do merge:</p>
<ul>
<li>✅ <strong>Backend Test Suite (Pytest)</strong> — inclui os novos testes de entidade, casos de uso e repositórios de comentários (16 testes).</li>
<li>✅ <strong>Frontend Typecheck (TypeScript)</strong> — <code>npx tsc --noEmit</code> sem erros com os novos arquivos do mobile.</li>
</ul>
<h2>Como rodar o projeto localmente</h2>
<h3>1. Backend</h3>
<pre><code>cd IAgroplant-project/IAgroplant-back
python manage.py runserver 0.0.0.0:8000
</code></pre>
<h3>2. App mobile</h3>
<pre><code>cd IAgroplant-project/IAgroplant-Mobile
npm install
</code></pre>
<p><strong>⚠️ Endereço do backend:</strong> ajuste a constante <code>API_URL</code> em <code>mobile/infrastructure/api/api.ts</code> para o IP da sua máquina na rede local (descubra com <code>ipconfig</code>/<code>ifconfig</code>). Depois:</p>
<pre><code>npx expo start -c
</code></pre>
<p>Escaneie o QR code com o Expo Go, com o celular na mesma rede Wi-Fi.</p>
<h2>Como testar manualmente</h2>
<ol>
<li>Faça login com qualquer conta de demonstração (ex.: <code>joao.agro@exemplo.com</code> / <code>password123</code>).</li>
<li>No feed, toque no ícone <strong>💬</strong> de qualquer postagem → abre o modal de comentários com os comentários existentes (ou o estado vazio).</li>
<li>Escreva um comentário e toque em <strong>Enviar</strong> → o comentário aparece na lista com seu nome/papel e o contador do post é incrementado imediatamente.</li>
<li>Feche o modal, saia da conta e entre com <strong>outra</strong> conta → abra o mesmo post: o comentário continua lá, atribuído à conta que o criou.</li>
<li>Verifique que o número exibido no ícone 💬 corresponde à quantidade real de comentários do post.</li>
</ol>
<h2>Vídeo de demonstração</h2>
<p>[link do vídeo aqui]</p></body></html><!--EndFragment-->
</body>
</html># Funcionalidade: Comentários em Postagens

**Exame Final — Engenharia de Software II**

**Aluno:** [SEU NOME COMPLETO] ([[@seu-usuario-github](https://github.com/seu-usuario-github)](https://github.com/seu-usuario-github))

**Disciplina:** Engenharia de Software II — Prof. Guilherme Amaral Avelino

## Contexto e justificativa

O feed é o coração social do IAgroplant, mas até então a interação com postagens se limitava a curtidas: o card de post exibia um contador de comentários (💬) puramente estático, o domínio `comments` do backend existia apenas como pasta vazia (`domains/comments/.gitkeep`) e não havia nenhuma forma de um usuário responder a um diagnóstico, tirar dúvidas sobre uma vaga ou discutir uma técnica de manejo. A funcionalidade foi escolhida por ser central ao propósito do app (troca de conhecimento entre agrônomos, produtores, técnicos e estudantes), por constar do Product Backlog do módulo Feed e por não ter sido previamente iniciada por nenhum membro da equipe — sem sobreposição com os trabalhos em andamento de filtragem por tags (#64–#69) e busca de especialistas (#73–#77).

## Metodologia de desenvolvimento

O desenvolvimento seguiu TDD (testes escritos e commitados **antes** da implementação correspondente), com todas as etapas na branch `feature/post-comments` criada a partir da `dev`, cada atividade controlada por uma issue própria e todos os commits vinculados às issues, no mesmo padrão adotado pelo grupo nas demais funcionalidades.

| # | Etapa | Camada | Issue | Commits |
| --- | --- | --- | --- | --- |
| 1 | Entidade `Comment` + contrato `CommentRepository` (TDD) | Backend — domínio | [[#81](https://github.com/ES2-UFPI/IAgroplant/issues/81)](https://github.com/ES2-UFPI/IAgroplant/issues/81) | `6a4488d` (test), `b3dd263` (feat) |
| 2 | `CreateCommentUseCase` e `ListCommentsUseCase` (TDD) | Backend — aplicação | [[#82](https://github.com/ES2-UFPI/IAgroplant/issues/82)](https://github.com/ES2-UFPI/IAgroplant/issues/82) | `0e16abe` (test), `2c6e127` (feat) |
| 3 | Repositórios Postgres (in-memory) e Supabase (TDD) | Backend — infraestrutura | [[#83](https://github.com/ES2-UFPI/IAgroplant/issues/83)](https://github.com/ES2-UFPI/IAgroplant/issues/83) | `9a3f79d` (test), `104299f` (feat) |
| 4 | Endpoints `GET/POST /api/posts/<id>/comments` | Backend — apresentação | [[#84](https://github.com/ES2-UFPI/IAgroplant/issues/84)](https://github.com/ES2-UFPI/IAgroplant/issues/84) | `2852283` |
| 5 | Entidade, use cases e repositórios no mobile | Mobile — domínio/aplicação | [[#85](https://github.com/ES2-UFPI/IAgroplant/issues/85)](https://github.com/ES2-UFPI/IAgroplant/issues/85) | `38aa120` |
| 6 | UI de comentários (modal no feed) | Mobile — apresentação | [[#86](https://github.com/ES2-UFPI/IAgroplant/issues/86)](https://github.com/ES2-UFPI/IAgroplant/issues/86) | `ca6373a` |
| 7 | Bugfix: contagem real de comentários no feed (TDD) | Backend | [[#87](https://github.com/ES2-UFPI/IAgroplant/issues/87)](https://github.com/ES2-UFPI/IAgroplant/issues/87) | `af6f25d` (test), `c878b0f` (feat) |

> **Nota sobre rastreabilidade:** as issues foram planejadas com os codinomes C1–C6 antes de serem criadas no GitHub. Os quatro primeiros commits (`6a4488d`, `b3dd263`, `0e16abe`, `2c6e127`) referenciam os codinomes literais `#C1` e `#C2`, que correspondem respectivamente às issues [[#81](https://github.com/ES2-UFPI/IAgroplant/issues/81)](https://github.com/ES2-UFPI/IAgroplant/issues/81) e [[#82](https://github.com/ES2-UFPI/IAgroplant/issues/82)](https://github.com/ES2-UFPI/IAgroplant/issues/82); os demais commits já referenciam os números definitivos.

Todas as etapas foram integradas à `dev` através do [[PR #NN](https://github.com/ES2-UFPI/IAgroplant/pull/NN)](https://github.com/ES2-UFPI/IAgroplant/pull/NN). <!-- substituir NN pelo número do PR -->

## Detalhamento por etapa

### 1. Domínio backend — entidade e contrato (#81)

Seguindo TDD, primeiro foram escritos os testes da entidade em `tests/unit/test_comments_entities.py` (commit `6a4488d`), verificados em estado vermelho, e só então implementados (commit `b3dd263`):

- `domains/comments/domain/entities/comment.py` — dataclass `Comment` com `id`, `post_id`, `author_id`, `author_name`, `author_role`, `author_initials`, `content` e `created_at` (UTC por padrão), espelhando o estilo da entidade `Post`.
- `domains/comments/domain/repositories/comment_repository.py` — classe abstrata `CommentRepository` com `save`, `list_by_post` e `count_by_post`. O domínio depende apenas desta interface, nunca de implementações concretas (Clean Architecture).

### 2. Casos de uso backend — TDD (#82)

Testes primeiro em `tests/unit/test_comments_use_cases.py` (commit `0e16abe`, repositórios mockados com `MagicMock`), implementação depois (commit `2c6e127`):

- `CreateCommentUseCase` — valida conteúdo não vazio (`ValueError`), verifica existência do post, cria o comentário com `uuid4`, persiste e incrementa `comments_count` do post.
- `ListCommentsUseCase` — retorna os comentários do post ordenados do mais antigo para o mais novo.

### 3. Infraestrutura backend — persistência (#83)

Testes do repositório em `tests/unit/test_comments_repositories.py` (commit `9a3f79d`), implementações no commit `104299f`:

- `PostgresCommentRepository` — repositório in-memory com dados de demonstração, no mesmo padrão do `PostgresPostRepository`.
- `SupabaseCommentRepository` — persistência real na tabela `comments` do Supabase, com fallback silencioso quando o cliente não está configurado.
- Registro de `get_comment_repository()` na `shared/utils/repository_factory.py`, que escolhe a implementação conforme a disponibilidade do Supabase.

### 4. API backend — endpoints (#84)

Commit `2852283`: criado `domains/comments/presentation/controllers/comments_controller.py` com `CommentSerializer` e `ListCreateCommentsView`:

- `GET /api/posts/<post_id>/comments` — lista comentários serializados (autor com iniciais e papel, tempo relativo "há 2h").
- `POST /api/posts/<post_id>/comments` — exige autenticação JWT (`request.current_user`), valida o corpo e devolve 201 com o comentário criado; 400 para corpo inválido e 404 para post inexistente.
- Rota registrada em `backend/api/routes/comments_urls.py` e incluída em `backend/api/routes/urls.py`.

Como o autor é extraído do token JWT no servidor, o comentário fica permanentemente vinculado à conta que o criou — trocar de conta no app não altera nem remove comentários já publicados.

### 5. Mobile — domínio e aplicação (#85)

Commit `38aa120`, replicando a Clean Architecture do app:

- `mobile/domain/entities/comment.entity.ts` — tipos `Comment` e `CommentAuthor`.
- `mobile/domain/repositories/CommentRepository.ts` — interface `ICommentRepository`.
- `mobile/application/use-cases/GetCommentsUseCase.ts` e `AddCommentUseCase.ts` — casos de uso com injeção de dependência; `AddCommentUseCase` valida conteúdo não vazio.
- `mobile/application/services/commentService.ts` — `ApiCommentService` (consome os endpoints REST) com fallback para `MockCommentService` (dados em memória) quando a API está indisponível, mesmo padrão do `postService`.

### 6. Mobile — interface (#86)

Commit `ca6373a`:

- `mobile/presentation/feed/hooks/useComments.ts` — hook/ViewModel análogo ao `useFeed`, com estados de carregamento, envio e erro.
- `mobile/presentation/feed/components/CommentsModal.tsx` — bottom-sheet com lista de comentários (avatar de iniciais, nome, papel, tempo), estado vazio ("Seja o primeiro a comentar"), campo de texto e botão enviar.
- Integração: o botão 💬 do `PostCard` abre o modal (`onCommentPress`), e `incrementCommentCount` no `useFeed` atualiza o contador do post na hora em que um comentário é publicado.

### 7. Bugfix — contagem real de comentários (#87)

Durante os testes manuais, o ícone 💬 exibia o valor estático `comments_count` gravado no post, divergindo dos comentários realmente existentes. Seguindo TDD (teste `af6f25d` antes, correção `c878b0f` depois), o `GET /api/posts` passou a calcular a contagem via `count_by_post()` do repositório de comentários. No mesmo commit, as exceções silenciadas nos repositórios Supabase passaram a ser logadas, facilitando o diagnóstico de falhas transitórias (ex.: projeto Supabase gratuito "acordando" após pausa por inatividade).

## Integração Contínua

O pipeline em `.github/workflows/ci.yml` roda a cada push em branches `feature/**` e validou o PR antes do merge:

- ✅ **Backend Test Suite (Pytest)** — inclui os novos testes de entidade, casos de uso e repositórios de comentários (16 testes).
- ✅ **Frontend Typecheck (TypeScript)** — `npx tsc --noEmit` sem erros com os novos arquivos do mobile.

## Como rodar o projeto localmente

### 1. Backend

```
cd IAgroplant-project/IAgroplant-back
python manage.py runserver 0.0.0.0:8000
```

### 2. App mobile

```
cd IAgroplant-project/IAgroplant-Mobile
npm install
```

**⚠️ Endereço do backend:** ajuste a constante `API_URL` em `mobile/infrastructure/api/api.ts` para o IP da sua máquina na rede local (descubra com `ipconfig`/`ifconfig`). Depois:

```
npx expo start -c
```

Escaneie o QR code com o Expo Go, com o celular na mesma rede Wi-Fi.

## Como testar manualmente

1. Faça login com qualquer conta de demonstração (ex.: `joao.agro@exemplo.com` / `password123`).
2. No feed, toque no ícone **💬** de qualquer postagem → abre o modal de comentários com os comentários existentes (ou o estado vazio).
3. Escreva um comentário e toque em **Enviar** → o comentário aparece na lista com seu nome/papel e o contador do post é incrementado imediatamente.
4. Feche o modal, saia da conta e entre com **outra** conta → abra o mesmo post: o comentário continua lá, atribuído à conta que o criou.
5. Verifique que o número exibido no ícone 💬 corresponde à quantidade real de comentários do post.

## Vídeo de demonstração

[link do vídeo aqui]