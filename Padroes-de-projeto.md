<html><body>
<!--StartFragment--><html><head></head><body><h1>🧩 Padrões de Projeto</h1>
<blockquote>
<p>Padrões GoF aplicados no IAgroplant — um por módulo, escolhidos a partir do problema concreto de cada contexto.</p>
</blockquote>
<hr>
<h2>Resumo</h2>

Padrão | Módulo | Problema resolvido
-- | -- | --
Observer | Auth | Propagar eventos de autenticação a múltiplos módulos sem acoplamento
Factory Method | Feed | Criar diferentes tipos de post sem que o cliente conheça a classe concreta
Facade | IA / Diagnóstico | Esconder a complexidade do pipeline de diagnóstico atrás de uma interface simples


<hr>
<h2>Observer — Módulo Auth</h2>
<h3>O problema</h3>
<p>Quando o usuário faz login ou logout, vários módulos precisam reagir: o Feed precisa recarregar, o módulo de Notificações precisa registrar o token FCM, o Perfil precisa carregar os dados do usuário. Sem o Observer, o <code>AuthService</code> teria que chamar cada um desses módulos diretamente — criando acoplamento forte e um código que cresce a cada novo módulo adicionado.</p>
<h3>A solução</h3>
<p>O <code>AuthService</code> atua como <strong>Subject</strong>: mantém uma lista de observadores e os notifica quando o estado de sessão muda. Cada módulo implementa a interface <code>AuthObserver</code> e decide por conta própria como reagir ao evento — o Auth não precisa saber quem escuta.</p>
<h3>Por que Observer e não os outros padrões do projeto?</h3>
<ul>
<li><strong>Factory Method</strong> cria objetos — não resolve o problema de comunicação entre módulos.</li>
<li><strong>Facade</strong> simplifica chamadas — mas o Auth ainda precisaria conhecer cada módulo para chamá-los manualmente.</li>
<li><strong>Observer</strong> inverte a dependência: quem quer saber do evento se registra. Adicionar um novo módulo não toca uma linha do <code>AuthService</code>.</li>
</ul>
<h3>Diagrama de Classes</h3>
<pre><code class="language-mermaid">classDiagram
    class AuthService {
        &lt;&lt;Subject&gt;&gt;
        -observers: List~AuthObserver~
        +login(email, password): User
        +logout(): void
        +subscribe(observer): void
        +unsubscribe(observer): void
        -notify(event): void
    }
    class AuthObserver {
        &lt;&lt;interface&gt;&gt;
        +onAuthStateChanged(event): void
    }
    class FeedModule {
        +onAuthStateChanged(event): void
    }
    class NotificationModule {
        +onAuthStateChanged(event): void
    }
    class ProfileModule {
        +onAuthStateChanged(event): void
    }
    class FirebaseAuth {
        +signIn(email, password): User
        +signOut(): void
        +oAuthGoogle(): User
    }

    AuthService --&gt; AuthObserver : notifica
    AuthService --&gt; FirebaseAuth : delega autenticação
    FeedModule ..|&gt; AuthObserver : implementa
    NotificationModule ..|&gt; AuthObserver : implementa
    ProfileModule ..|&gt; AuthObserver : implementa
</code></pre>
<hr>
<h2>Factory Method — Módulo Feed</h2>
<h3>O problema</h3>
<p>O Feed precisa criar diferentes tipos de publicação: um post simples de texto, um post de diagnóstico com patógeno e manejo, e um post de oportunidade de estágio. Sem o padrão, o código de criação ficaria cheio de <code>if/else</code> espalhado, e adicionar um novo tipo de post exigiria alterar múltiplos pontos do sistema.</p>
<h3>A solução</h3>
<p>Cada tipo de post tem sua própria <strong>fábrica concreta</strong> que estende <code>PostFactory</code>. O código cliente chama <code>createPost(data)</code> sem precisar saber qual classe concreta está sendo instanciada. Para adicionar um novo tipo de post, basta criar uma nova fábrica — nenhum código existente é modificado.</p>
<h3>Diagrama de Classes</h3>
<pre><code class="language-mermaid">classDiagram
    class PostFactory {
        &lt;&lt;abstract&gt;&gt;
        +createPost(data): Post*
    }
    class SimplePostFactory {
        +createPost(data): SimplePost
    }
    class DiagnosticPostFactory {
        +createPost(data): DiagnosticPost
    }
    class OpportunityPostFactory {
        +createPost(data): OpportunityPost
    }
    class Post {
        &lt;&lt;abstract&gt;&gt;
        +id: string
        +authorId: string
        +content: string
        +tags: List~string~
        +createdAt: Date
    }
    class SimplePost
    class DiagnosticPost {
        +pathogen: string
        +manejo: string
        +imageUrl: string
    }
    class OpportunityPost {
        +vagaId: string
        +regiao: string
        +cultura: string
    }

    SimplePostFactory --|&gt; PostFactory
    DiagnosticPostFactory --|&gt; PostFactory
    OpportunityPostFactory --|&gt; PostFactory
    SimplePost --|&gt; Post
    DiagnosticPost --|&gt; Post
    OpportunityPost --|&gt; Post
    SimplePostFactory ..&gt; SimplePost : cria
    DiagnosticPostFactory ..&gt; DiagnosticPost : cria
    OpportunityPostFactory ..&gt; OpportunityPost : cria
</code></pre>
<hr>
<h2>Facade — Módulo IA / Diagnóstico</h2>
<h3>O problema</h3>
<p>O pipeline de diagnóstico envolve várias etapas independentes: comprimir e validar a imagem, montar um prompt com vocabulário agronômico, chamar a API externa e formatar a resposta bruta em um resultado estruturado. Expor toda essa complexidade ao código cliente tornaria o módulo difícil de usar e de manter.</p>
<h3>A solução</h3>
<p>A <code>DiagnosticFacade</code> expõe um único método — <code>diagnose(image, description)</code> — que orquestra internamente todas as etapas. O cliente não precisa conhecer <code>ImageProcessor</code>, <code>AIApiClient</code> ou <code>ResponseFormatter</code>. Se a API externa mudar, ou o formato da resposta mudar, apenas a Facade e suas dependências precisam ser ajustadas.</p>
<h3>Diagrama de Classes</h3>
<pre><code class="language-mermaid">classDiagram
    class DiagnosticFacade {
        &lt;&lt;Facade&gt;&gt;
        -processor: ImageProcessor
        -client: AIApiClient
        -formatter: ResponseFormatter
        +diagnose(image, description): DiagnosticResult
    }
    class ImageProcessor {
        +compress(image): File
        +validate(image): bool
    }
    class AIApiClient {
        -apiKey: string
        +send(prompt): string
    }
    class ResponseFormatter {
        +format(raw): DiagnosticResult
    }
    class DiagnosticResult {
        +pathogen: string
        +severity: string
        +manejo: string
        +confidence: float
        +timestamp: Date
    }

    DiagnosticFacade --&gt; ImageProcessor
    DiagnosticFacade --&gt; AIApiClient
    DiagnosticFacade --&gt; ResponseFormatter
    ResponseFormatter ..&gt; DiagnosticResult : retorna
</code></pre>
<hr>
<p><em>← <a>Módulos</a> · <a>Home</a></em></p></body></html><!--EndFragment-->
</body>
</html>