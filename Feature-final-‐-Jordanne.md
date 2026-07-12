<html><body>
<!--StartFragment--><html><head></head><body><h1>Feature #63 — Filtragem e Navegabilidade Real de Posts por #Hashtags</h1>
<blockquote>
<p><strong>User Story #2:</strong> Como agrônomo, quero filtrar posts por #tag de cultura ou praga específica.</p>
</blockquote>
<p>Esta página documenta o processo de desenvolvimento da funcionalidade de filtragem de posts por hashtags, seguindo TDD, uso de issues e Integração Contínua, conforme metodologia adotada na disciplina de Engenharia de Software II.</p>
<hr>
<h2>1. Visão Geral</h2>
<p>A funcionalidade permite que o usuário filtre postagens por tags (ex: <code>#soja</code>, <code>#irrigação</code>), tanto clicando diretamente em uma hashtag exibida no feed quanto pela barra de categorias. A filtragem funciona tanto no repositório de produção (Supabase) quanto no repositório mock local, garantindo funcionamento offline.</p>
<p><strong>Branch principal da feature:</strong> <code>filtroporhashtag</code>
<strong>Issue principal:</strong> <a href="https://github.com/ES2-UFPI/IAgroplant/issues/63">#63 — Filtragem e Navegabilidade de Posts por #Hashtags</a></p>
<hr>
<h2>2. Por que essa foi a funcionalidade escolhida</h2>
<p>Dentre os itens de maior prioridade no <em>product backlog</em>, a filtragem por hashtags (User Story #2) foi selecionada pelos seguintes motivos:</p>
<ul>
<li><strong>Valor direto para o usuário-chave da persona (agrônomo):</strong> a proposta central do aplicativo é conectar agrônomos e produtores em torno de temas técnicos (cultura, praga, manejo). Sem uma forma real de filtrar por tag, o feed se torna um mural genérico, e o valor diferencial do produto — encontrar rapidamente conteúdo relevante para uma cultura ou praga específica — não é entregue.</li>
<li><strong>Funcionalidade ausente, não apenas incompleta:</strong> o app já possuía separação de posts por <strong>categoria</strong> (Manejo, Pragas, Irrigação), mas não existia filtragem real por <strong>tag</strong> — o backend exibia todas as postagens do tipo <code>simple</code> sem aplicar esse filtro. A hashtag aparecia visualmente no card, mas não tinha nenhuma função de navegação por trás. Essa é a lacuna que a User Story #2 fecha: transformar as hashtags de elemento decorativo em mecanismo de busca funcional.</li>
<li><strong>Baixo acoplamento e escopo bem definido:</strong> a funcionalidade toca uma quantidade limitada e clara de camadas (domínio, dois repositórios, um endpoint, dois componentes de frontend), o que permite implementação incremental e testável dentro do prazo do exame, sem introduzir dependências externas novas (ex: não exige nova integração de terceiros).</li>
<li><strong>Compatível com os dois ambientes de dados do projeto:</strong> por afetar tanto o repositório mock local quanto o Supabase, a funcionalidade também serve como validação de que a camada de domínio está corretamente desacoplada da infraestrutura — reforçando a arquitetura em camadas trabalhada na disciplina.</li>
<li><strong>Alto valor de demonstração:</strong> é uma funcionalidade de fácil visualização em vídeo e fácil validação manual (clicar em uma tag e ver o feed mudar), o que atende bem ao critério de "Funcionamento correto da funcionalidade desenvolvida" da avaliação.</li>
</ul>
<hr>
<h2>3. Fluxo de Desenvolvimento (TDD)</h2>
<p>O desenvolvimento seguiu o ciclo <strong>Red → Green → Refactor</strong>:</p>
<ol>
<li><strong>🔴 Red:</strong> Os testes unitários da filtragem por tag foram escritos <strong>antes</strong> de qualquer implementação (issue #64), validando o comportamento esperado do <code>ListPostsUseCase</code>. Rodar a suíte nesse momento resultava em falha, pois o parâmetro <code>tag</code> ainda não existia no domínio.</li>
<li><strong>🟢 Green:</strong> A implementação foi construída de forma incremental (issues #65, #66, #67) até que o teste de #64 passasse a rodar com sucesso.</li>
<li><strong>Interface (Frontend):</strong> Com o backend validado e testado, a camada de interação foi implementada (issues #68, #69), tornando as hashtags clicáveis e conectando o clique ao estado de filtro do feed.</li>
</ol>
<hr>
<h2>4. Sub-issues e Atividades Desenvolvidas</h2>

Issue | Título | Camada | Descrição
-- | -- | -- | --
#64 | Implementar testes unitários para filtragem por tag | Backend (Testes) | Testes unitários em test_posts_use_cases.py cobrindo o comportamento do ListPostsUseCase ao receber filtro por tag. Escritos antes da implementação (TDD).
#65 | Adaptar assinaturas e contratos de repositório de posts | Backend (Domain) | Atualização da interface PostRepository e da classe ListPostsInput para aceitar o parâmetro opcional tag.
#66 | Atualizar repositórios Mock e Supabase com filtros de tags | Backend (Infra) | Implementação da busca por tag em PostgresPostRepository (mock local) e uso do operador .cs() do Postgrest em SupabasePostRepository.
#67 | Expor o parâmetro de consulta 'tag' na rota de posts | Backend (API) | Modificação do posts_controller.py para aceitar GET /api/posts/?tag=nome_da_tag e repassar ao caso de uso.
#68 | Tornar as hashtags clicáveis no card de postagens | Frontend (UI) | Alteração do componente TagList em PostCard.tsx, substituindo <View> estáticas por <TouchableOpacity> com callback onTagPress.
#69 | Conectar clique nas tags com o estado do FeedScreen | Frontend (VM) | Atualização de FeedScreen.tsx para propagar setActiveFilter ao PostCard, recarregando o feed dinamicamente ao clicar em uma tag.


<hr>
<h2>5. Rastreabilidade — Commits, Issues e Pull Requests</h2>
<p>Cada commit referenciou o número da issue correspondente, permitindo rastrear exatamente em qual atividade cada mudança de código foi feita. Exemplo:</p>
<pre><code>test: adiciona teste de filtragem por tag em ListPostsUseCase (#64)
</code></pre>
<p>Os Pull Requests utilizaram as palavras-chave do GitHub (<code>Refs</code>, <code>Closes</code>) e o vínculo manual na seção <strong>Development</strong> da barra lateral, garantindo o link entre PR ↔ Issue mesmo quando o merge não ocorria diretamente na branch <em>default</em> do repositório.</p>
<p><strong>Print sugerido aqui:</strong> issue #63 mostrando o checklist de sub-issues concluído (<code>6/6</code>), com os links de cada uma.</p>
<p><code>[<img width="742" height="613" alt="image" src="https://github.com/user-attachments/assets/7e259aa6-e950-46c4-a1e2-6bded61c4837" />]</code></p>
<p><strong>Print sugerido aqui:</strong> um dos Pull Requests (ex: #65) mostrando a seção "Development" da barra lateral linkada à issue correspondente.</p>
<p><code>[ <img width="1026" height="625" alt="image" src="https://github.com/user-attachments/assets/54ac1699-9571-48db-8432-5deff8ca288b" />]</code></p>
<hr>
<h2>6. Integração Contínua (CI)</h2>
<p>Foi configurado um workflow de <strong>GitHub Actions</strong> (<code>.github/workflows/ci.yml</code>), disparado automaticamente em todo push e Pull Request nas branches <code>dev</code>, <code>main</code>, <code>master</code> e qualquer branch <code>feature/**</code>. O pipeline contempla dois jobs:</p>
<ul>
<li><strong><code>backend-tests</code></strong>: instala dependências Python e executa a suíte de testes unitários com <code>pytest</code>.</li>
<li><strong><code>frontend-checks</code></strong>: instala dependências Node.js e executa verificação de tipos com <code>tsc --noEmit</code>.</li>
</ul>
<p>Isso garante que nenhuma sub-issue foi integrada à branch da feature sem que os testes automatizados passassem, servindo como <em>quality gate</em> do fluxo de desenvolvimento.</p>
<p><strong>Print sugerido aqui:</strong> aba <strong>Actions</strong> do repositório, mostrando os runs de CI das branches das sub-issues (#64 a #69), com status ✅.</p>
<p><code>[ INSERIR PRINT: aba Actions — runs de CI passando ]</code></p>
<hr>
<h2>7. Verificação Manual</h2>
<p>Após a implementação completa, a funcionalidade foi validada manualmente:</p>
<ol>
<li>Criação de posts com tags distintas (<code>Soja</code>, <code>Irrigação</code>).</li>
<li>Clique na hashtag <code>#Soja</code> exibida em um card do feed → confirmação de que apenas posts com essa tag são exibidos.</li>
<li>Clique no chip de categoria correspondente na barra de filtros → confirmação de que o filtro reflete corretamente na listagem.</li>
</ol>
<hr>
<h2>8. Demonstração em Vídeo</h2>
<p><code>[ INSERIR LINK DO VÍDEO: demonstração da funcionalidade de filtragem por hashtags ]</code></p>
<p>O vídeo demonstra, em sequência: navegação até o feed, clique em uma hashtag, atualização do filtro e da listagem de posts, e clique alternativo via barra de categorias.</p></body></html><!--EndFragment-->
</body>
</html># Feature #63 — Filtragem e Navegabilidade Real de Posts por #Hashtags

> **User Story #2:** Como agrônomo, quero filtrar posts por #tag de cultura ou praga específica.

Esta página documenta o processo de desenvolvimento da funcionalidade de filtragem de posts por hashtags, seguindo TDD, uso de issues e Integração Contínua, conforme metodologia adotada na disciplina de Engenharia de Software II.

---

## 1. Visão Geral

A funcionalidade permite que o usuário filtre postagens por tags (ex: `#soja`, `#irrigação`), tanto clicando diretamente em uma hashtag exibida no feed quanto pela barra de categorias. A filtragem funciona tanto no repositório de produção (Supabase) quanto no repositório mock local, garantindo funcionamento offline.

**Branch principal da feature:** `filtroporhashtag`
**Issue principal:** [[#63 — Filtragem e Navegabilidade de Posts por #Hashtags](https://github.com/ES2-UFPI/IAgroplant/issues/63)](https://github.com/ES2-UFPI/IAgroplant/issues/63)

---

## 2. Por que essa foi a funcionalidade escolhida

Dentre os itens de maior prioridade no *product backlog*, a filtragem por hashtags (User Story #2) foi selecionada pelos seguintes motivos:

- **Valor direto para o usuário-chave da persona (agrônomo):** a proposta central do aplicativo é conectar agrônomos e produtores em torno de temas técnicos (cultura, praga, manejo). Sem uma forma real de filtrar por tag, o feed se torna um mural genérico, e o valor diferencial do produto — encontrar rapidamente conteúdo relevante para uma cultura ou praga específica — não é entregue.
- **Funcionalidade ausente, não apenas incompleta:** o app já possuía separação de posts por **categoria** (Manejo, Pragas, Irrigação), mas não existia filtragem real por **tag** — o backend exibia todas as postagens do tipo `simple` sem aplicar esse filtro. A hashtag aparecia visualmente no card, mas não tinha nenhuma função de navegação por trás. Essa é a lacuna que a User Story #2 fecha: transformar as hashtags de elemento decorativo em mecanismo de busca funcional.
- **Baixo acoplamento e escopo bem definido:** a funcionalidade toca uma quantidade limitada e clara de camadas (domínio, dois repositórios, um endpoint, dois componentes de frontend), o que permite implementação incremental e testável dentro do prazo do exame, sem introduzir dependências externas novas (ex: não exige nova integração de terceiros).
- **Compatível com os dois ambientes de dados do projeto:** por afetar tanto o repositório mock local quanto o Supabase, a funcionalidade também serve como validação de que a camada de domínio está corretamente desacoplada da infraestrutura — reforçando a arquitetura em camadas trabalhada na disciplina.
- **Alto valor de demonstração:** é uma funcionalidade de fácil visualização em vídeo e fácil validação manual (clicar em uma tag e ver o feed mudar), o que atende bem ao critério de "Funcionamento correto da funcionalidade desenvolvida" da avaliação.

---

## 3. Fluxo de Desenvolvimento (TDD)

O desenvolvimento seguiu o ciclo **Red → Green → Refactor**:

1. **🔴 Red:** Os testes unitários da filtragem por tag foram escritos **antes** de qualquer implementação (issue #64), validando o comportamento esperado do `ListPostsUseCase`. Rodar a suíte nesse momento resultava em falha, pois o parâmetro `tag` ainda não existia no domínio.
2. **🟢 Green:** A implementação foi construída de forma incremental (issues #65, #66, #67) até que o teste de #64 passasse a rodar com sucesso.
3. **Interface (Frontend):** Com o backend validado e testado, a camada de interação foi implementada (issues #68, #69), tornando as hashtags clicáveis e conectando o clique ao estado de filtro do feed.

---

## 4. Sub-issues e Atividades Desenvolvidas

| Issue | Título | Camada | Descrição |
|---|---|---|---|
| [[#64](https://github.com/ES2-UFPI/IAgroplant/issues/64)](https://github.com/ES2-UFPI/IAgroplant/issues/64) | Implementar testes unitários para filtragem por tag | Backend (Testes) | Testes unitários em `test_posts_use_cases.py` cobrindo o comportamento do `ListPostsUseCase` ao receber filtro por tag. Escritos antes da implementação (TDD). |
| [[#65](https://github.com/ES2-UFPI/IAgroplant/issues/65)](https://github.com/ES2-UFPI/IAgroplant/issues/65) | Adaptar assinaturas e contratos de repositório de posts | Backend (Domain) | Atualização da interface `PostRepository` e da classe `ListPostsInput` para aceitar o parâmetro opcional `tag`. |
| [[#66](https://github.com/ES2-UFPI/IAgroplant/issues/66)](https://github.com/ES2-UFPI/IAgroplant/issues/66) | Atualizar repositórios Mock e Supabase com filtros de tags | Backend (Infra) | Implementação da busca por tag em `PostgresPostRepository` (mock local) e uso do operador `.cs()` do Postgrest em `SupabasePostRepository`. |
| [[#67](https://github.com/ES2-UFPI/IAgroplant/issues/67)](https://github.com/ES2-UFPI/IAgroplant/issues/67) | Expor o parâmetro de consulta 'tag' na rota de posts | Backend (API) | Modificação do `posts_controller.py` para aceitar `GET /api/posts/?tag=nome_da_tag` e repassar ao caso de uso. |
| [[#68](https://github.com/ES2-UFPI/IAgroplant/issues/68)](https://github.com/ES2-UFPI/IAgroplant/issues/68) | Tornar as hashtags clicáveis no card de postagens | Frontend (UI) | Alteração do componente `TagList` em `PostCard.tsx`, substituindo `<View>` estáticas por `<TouchableOpacity>` com callback `onTagPress`. |
| [[#69](https://github.com/ES2-UFPI/IAgroplant/issues/69)](https://github.com/ES2-UFPI/IAgroplant/issues/69) | Conectar clique nas tags com o estado do FeedScreen | Frontend (VM) | Atualização de `FeedScreen.tsx` para propagar `setActiveFilter` ao `PostCard`, recarregando o feed dinamicamente ao clicar em uma tag. |

Todas as sub-issues foram desenvolvidas em branches próprias, partindo de `filtroporhashtag`, e integradas via Pull Request com referência explícita à issue correspondente no corpo da descrição (`Refs #XX` / `Closes #XX`).

### Branches, Pull Requests e Issues

| Branch / Commits | PR | Issue(s) resolvida(s) | Observação |
|---|---|---|---|
| `filtroporhashtag` | — | #63 (feature principal) | Branch principal da feature, base para todas as sub-branches |
| `feature/2.1-tdd-testes-filtro` | [[#70](https://github.com/ES2-UFPI/IAgroplant/pull/70)](https://github.com/ES2-UFPI/IAgroplant/pull/70) | #64 | Testes unitários TDD (fase *red*) escritos antes da implementação |
| `feature/64-implementacao-filtro` | [[#71](https://github.com/ES2-UFPI/IAgroplant/pull/71)](https://github.com/ES2-UFPI/IAgroplant/pull/71) | #65 | Implementação de domínio/repositório, referenciada como `Refs #65` na descrição do PR. |
| `feature/65-domain-tag-input` | [[#78](https://github.com/ES2-UFPI/IAgroplant/pull/78)](https://github.com/ES2-UFPI/IAgroplant/pull/78) | #65 (fechada), e escopo de #66 e #67 | PR ampliou o escopo original: os commits implementam busca por tag nos repositórios (Mock + Supabase) e no controller da API — atividades correspondentes às issues #66 e #67. |
| Commits em `filtroporhashtag` (`6809b30`, `24f549d`, `0a07468`) | — | #66, #67, #68, #69 | Ajustes finais de integração entre backend e frontend, commitados na branch principal da feature. Issues fechadas manualmente com referência a esses commits. |

---

## 5. Rastreabilidade — Commits, Issues e Pull Requests

Cada commit referenciou o número da issue correspondente, permitindo rastrear exatamente em qual atividade cada mudança de código foi feita. Exemplo:

```
test: adiciona teste de filtragem por tag em ListPostsUseCase (#64)
```

Os Pull Requests utilizaram as palavras-chave do GitHub (`Refs`, `Closes`) e o vínculo manual na seção **Development** da barra lateral, garantindo o link entre PR ↔ Issue mesmo quando o merge não ocorria diretamente na branch *default* do repositório.

**Print sugerido aqui:** issue #63 mostrando o checklist de sub-issues concluído (`6/6`), com os links de cada uma.

`[ INSERIR PRINT: issue #63 — checklist 6/6 ]`

**Print sugerido aqui:** um dos Pull Requests (ex: #65) mostrando a seção "Development" da barra lateral linkada à issue correspondente.

`[ INSERIR PRINT: PR #65 — vínculo com issue na barra lateral ]`

---

## 6. Integração Contínua (CI)

Foi configurado um workflow de **GitHub Actions** (`.github/workflows/ci.yml`), disparado automaticamente em todo push e Pull Request nas branches `dev`, `main`, `master` e qualquer branch `feature/**`. O pipeline contempla dois jobs:

- **`backend-tests`**: instala dependências Python e executa a suíte de testes unitários com `pytest`.
- **`frontend-checks`**: instala dependências Node.js e executa verificação de tipos com `tsc --noEmit`.

Isso garante que nenhuma sub-issue foi integrada à branch da feature sem que os testes automatizados passassem, servindo como *quality gate* do fluxo de desenvolvimento.

<img width="1036" height="557" alt="image" src="https://github.com/user-attachments/assets/ad81ba1c-153e-4b12-a5a2-aae6d5601431" />
---

## 7. Verificação Manual

Após a implementação completa, a funcionalidade foi validada manualmente:

1. Criação de posts com tags distintas (`Soja`, `Irrigação`).
2. Clique na hashtag `#Soja` exibida em um card do feed → confirmação de que apenas posts com essa tag são exibidos.
3. Clique no chip de categoria correspondente na barra de filtros → confirmação de que o filtro reflete corretamente na listagem.

---

## 8. Demonstração em Vídeo

`[(https://drive.google.com/file/d/1_x5yzklO0P23Jzx3nlYRwL7ZPRj-9rxs/view?usp=sharing) ]`

O vídeo demonstra, em sequência: navegação até o feed, clique em uma hashtag, atualização do filtro e da listagem de posts, e clique alternativo via barra de categorias.