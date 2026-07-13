<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Funcionalidade: Comentários em Postagens</h1>
<h2>Contexto e justificativa</h2>
<p>O feed é o coração social do IAgroplant, mas até então a interação com postagens se limitava a curtidas: o card de post exibia um ícone de comentários puramente estático, o domínio <code>comments</code> do backend existia apenas como pasta vazia (<code>domains/comments/.gitkeep</code>) e não havia nenhuma forma de um usuário responder a um diagnóstico, tirar dúvidas sobre uma vaga ou discutir uma técnica de manejo. A funcionalidade foi escolhida por ser central ao propósito do app (troca de conhecimento entre agrônomos, produtores, técnicos e estudantes), por constar do Product Backlog do módulo Feed e por não ter sido previamente iniciada por nenhum membro da equipe — sem sobreposição com os trabalhos em andamento de filtragem por tags (#64–#69) e busca de especialistas (#73–#77).</p>
<h2>Metodologia de desenvolvimento</h2>
<p>O desenvolvimento seguiu TDD (testes escritos e commitados <strong>antes</strong> da implementação correspondente), com todas as etapas na branch <code>feature/post-comments</code> criada a partir da <code>dev</code>, cada atividade controlada por uma issue própria e todos os commits vinculados às issues, no mesmo padrão adotado pelo grupo nas demais funcionalidades.</p>

| Nº | Etapa | Camada | Issue |
| --- | --- | --- | --- |
| 1 | Entidade `Comment` + contrato `CommentRepository` (TDD) | Backend — domínio | [#81](https://github.com/ES2-UFPI/IAgroplant/issues/81) |
| 2 | `CreateCommentUseCase` e `ListCommentsUseCase` (TDD) | Backend — aplicação | [#82](https://github.com/ES2-UFPI/IAgroplant/issues/82) |
| 3 | Repositórios Postgres (in-memory) e Supabase (TDD) | Backend — infraestrutura | [#83](https://github.com/ES2-UFPI/IAgroplant/issues/83) |
| 4 | Endpoints `GET/POST /api/posts/<id>/comments` | Backend — apresentação | [#84](https://github.com/ES2-UFPI/IAgroplant/issues/84) |
| 5 | Entidade, use cases e repositórios no mobile | Mobile — domínio/aplicação | [#85](https://github.com/ES2-UFPI/IAgroplant/issues/85) |
| 6 | UI de comentários (modal no feed) | Mobile — apresentação | [#86](https://github.com/ES2-UFPI/IAgroplant/issues/86) |


<blockquote>
<p><strong>Nota:</strong> as issues foram planejadas com os codinomes C1–C6 antes de serem criadas no GitHub. Os quatro primeiros commits (<code>6a4488d</code>, <code>b3dd263</code>, <code>0e16abe</code>, <code>2c6e127</code>) referenciam os codinomes literais <code>#C1</code> e <code>#C2</code>, que correspondem respectivamente às issues <a href="https://github.com/ES2-UFPI/IAgroplant/issues/81">#81</a> e <a href="https://github.com/ES2-UFPI/IAgroplant/issues/82">#82</a>; os demais commits já referenciam os números definitivos.</p>
</blockquote>
<p>Todas as etapas foram integradas à <code>dev</code> através do <a href="https://github.com/ES2-UFPI/IAgroplant/pull/NN">PR #NN</a>.</p>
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
</ol>
<h2>Vídeo de demonstração</h2>
<p>[link do vídeo aqui]</p></body>