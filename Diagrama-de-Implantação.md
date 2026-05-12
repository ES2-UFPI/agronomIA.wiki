<html><body>
<!--StartFragment--><html><head></head><body><h1>🚀 Diagrama de Implantação</h1>
<blockquote>
<p>Visão geral da infraestrutura do IAgroplant — como os componentes se distribuem e se comunicam em produção.</p>
</blockquote>
<hr>
<h2>Diagrama</h2>
<pre><code class="language-mermaid">graph TD
    subgraph CLIENTE
        APP[App Mobile\nReact Native\nAndroid / iOS]
    end

    subgraph SERVIDOR_CLOUD[Servidor - Cloud]
        API[API REST\nNode.js + Express]
        WS[WebSocket Server\nSocket.io]
        DB[PostgreSQL\nSupabase]
        FB[Firebase\nAuth + FCM]
        MEDIA[Armazenamento de Mídia\nCloudinary]
    end

    subgraph SERVICOS_EXTERNOS[Serviços Externos]
        IA[API de IA\nOpenAI / Gemini]
        MAPS[Google Maps API]
    end

    APP --&gt;|HTTPS| API
    APP --&gt;|WSS| WS
    API --&gt; DB
    API --&gt; FB
    API --&gt; MEDIA
    WS --&gt; DB
    API --&gt;|HTTPS| IA
    API --&gt;|HTTPS| MAPS
</code></pre>
<hr>
<h2>Descrição</h2>
<p>O <strong>App Mobile</strong> (React Native) é o cliente principal, rodando em Android e iOS. Toda comunicação com o servidor é feita via <strong>HTTPS</strong> para operações de dados e via <strong>WebSocket (WSS)</strong> para o chat em tempo real.</p>
<p>O <strong>servidor backend</strong> é implementado em Node.js + Express, hospedado em cloud (Railway ou Render). Ele centraliza toda a lógica de negócio e é o único ponto que se comunica com serviços externos — o cliente mobile nunca acessa APIs externas diretamente.</p>
<hr>
<h2>Componentes</h2>

Componente | Tecnologia | Responsabilidade
-- | -- | --
App Mobile | React Native | Interface do usuário — Android e iOS
API REST | Node.js + Express | Lógica de negócio, autenticação, CRUD
WebSocket Server | Socket.io | Chat em tempo real
Banco de Dados | PostgreSQL via Supabase | Persistência relacional principal
Autenticação / Push | Firebase Auth + FCM | Login social e notificações push
Mídia | Cloudinary | Upload, CDN e redimensionamento de imagens
IA | OpenAI / Gemini | Diagnóstico de pragas e patógenos
Mapas | Google Maps API | Geolocalização de vagas e produtores


<hr>
<h2>Decisões de Segurança</h2>
<ul>
<li>A chave da API de IA fica <strong>exclusivamente no servidor</strong> — nunca exposta no cliente mobile.</li>
<li>Toda comunicação usa <strong>HTTPS / WSS</strong> (criptografada).</li>
<li>Tokens JWT são validados pelo servidor a cada requisição autenticada.</li>
<li>O Firebase Auth gerencia o fluxo OAuth sem que o servidor precise armazenar senhas.</li>
</ul>
<hr>
<p><em>← <a>Módulos</a> · <a>Home</a></em></p></body></html><!--EndFragment-->
</body>
</html>