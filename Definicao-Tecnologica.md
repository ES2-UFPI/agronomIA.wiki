<html><body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Definição Tecnológica</h1>
<blockquote>
<p>Stack tecnológico do IAgroplant — cada escolha justificada pelo contexto do projeto.</p>
</blockquote>
<hr>
<h2>Stack Completo</h2>

Camada | Tecnologia | Motivação
-- | -- | --
Frontend / Mobile | React Native (TypeScript) | Multiplataforma (Android, iOS) com uma única codebase; ecossistema JavaScript amplo e compatível com o restante do stack
Backend | Node.js + PythonDjango| Alta concorrência — essencial para o chat em tempo real via WebSocket
Banco de Dados | PostgreSQL via Supabase | Relacional, suporta dados estruturados; Supabase oferece realtime, auth integrado e painel visual sem custo inicial
Autenticação | Firebase Auth + JWT | OAuth integrado (Google/Apple) sem precisar gerenciar senhas; JWT para autorização stateless nas requisições à API
Notificações Push | Firebase Cloud Messaging | Padrão de mercado para push em Android e iOS; integração direta com Firebase Auth
IA / Diagnóstico | OpenAI GPT-4o Vision ou Google Gemini | Suporte a análise de imagem com contexto textual; Gemini tem tier gratuito generoso para MVP
Armazenamento de Mídia | Cloudinary | Upload, redimensionamento automático e CDN de imagens — plano gratuito adequado para MVP
Chat em Tempo Real | Socket.io | WebSocket nativo, integra perfeitamente com Node.js; suporte a salas e eventos customizados
Mapas | Google Maps API | Geolocalização de vagas de estágio e produtores por região
Controle de Versão | GitHub | Wiki integrada para documentação; CI/CD via GitHub Actions
Deploy | Railway ou Render | Deploy simples com integração ao GitHub; plano gratuito disponível para MVP


<hr>
<p><em>← <a>Diagrama de Implantação</a> · <a>Home</a></em></p></body></html><!--EndFragment-->
</body>
</html>