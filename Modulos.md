<html><body>
<!--StartFragment--><html><head></head><body><h1>📦 Módulos</h1>
<blockquote>
<p>Detalhamento de cada subsistema do IAgroplant — responsabilidades, padrões de projeto e fluxos principais.</p>
</blockquote>
<hr>
<h2>Índice</h2>
<ul>
<li><a href="#-m%C3%B3dulo-auth">Auth</a></li>
<li><a href="#-m%C3%B3dulo-feed">Feed</a></li>
<li><a href="#-m%C3%B3dulo-chat">Chat</a></li>
<li><a href="#-m%C3%B3dulo-ia--diagn%C3%B3stico">IA / Diagnóstico</a></li>
<li><a href="#-m%C3%B3dulo-oportunidades">Oportunidades</a></li>
<li><a href="#-m%C3%B3dulo-notifica%C3%A7%C3%B5es">Notificações</a></li>
<li><a href="#-m%C3%B3dulo-perfil">Perfil</a></li>
</ul>
<hr>
<h2>🔐 Módulo Auth</h2>
<blockquote>
<p>Responsável por registro, autenticação e autorização de usuários no IAgroplant.</p>
</blockquote>
<h3>Funcionalidades</h3>
<ul>
<li>Cadastro com perfil (<strong>agrônomo</strong>, <strong>produtor</strong>, <strong>estudante</strong>, <strong>técnico</strong>)</li>
<li>Login via e-mail/senha e OAuth (Google)</li>
<li>Geração e validação de tokens <strong>JWT</strong></li>
<li>Controle de permissões por tipo de usuário</li>
</ul>
<h3>Padrão de Projeto: Observer</h3>
<p>O módulo Auth utiliza o padrão <strong>Observer</strong> para propagar eventos de autenticação aos demais módulos do sistema. O <code>AuthService</code> atua como <strong>Subject</strong>: mantém uma lista de observadores registrados e os notifica sempre que o estado de sessão muda (login, logout, expiração de token).</p>
<p>Isso elimina o acoplamento direto entre Auth e os módulos que dependem do estado de sessão — cada módulo implementa a interface <code>AuthObserver</code> e reage de forma independente ao evento recebido.</p>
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
<h3>Diagrama de Sequência — Login</h3>
<pre><code>Usuário → App (UI) → AuthController → AuthService → FirebaseAuth
                                                   ← Token JWT
                     AuthService → notify(observers)
                         → FeedModule.onAuthStateChanged()
                         → NotificationModule.onAuthStateChanged()
                         → ProfileModule.onAuthStateChanged()
               ← Redireciona para Feed
</code></pre>
<h3>Tipos de Usuário e Permissões</h3>

Tipo | Pode publicar | Badge verificado | Cadastrar vagas | Diagnóstico IA
-- | -- | -- | -- | --
Agrônomo | ✅ | ✅ | ❌ | ✅
Técnico Agrícola | ✅ | ✅ | ❌ | ✅
Produtor Rural | ✅ | ❌ | ✅ | ✅
Estudante | ✅ | ❌ | ❌ | ✅


<hr>
<p><em>← <a>Arquitetura</a> · <a>Home</a></em></p></body></html><!--EndFragment-->
</body>
</html># 📦 Módulos

> Detalhamento de cada subsistema do IAgroplant — responsabilidades, padrões de projeto e fluxos principais.

---

## Índice

- [[Auth](https://github.com/ES2-UFPI/agronomIA/wiki/Modulos/_edit#-m%C3%B3dulo-auth)](#-módulo-auth)
- [[Feed](https://github.com/ES2-UFPI/agronomIA/wiki/Modulos/_edit#-m%C3%B3dulo-feed)](#-módulo-feed)
- [[Chat](https://github.com/ES2-UFPI/agronomIA/wiki/Modulos/_edit#-m%C3%B3dulo-chat)](#-módulo-chat)
- [[IA / Diagnóstico](https://github.com/ES2-UFPI/agronomIA/wiki/Modulos/_edit#-m%C3%B3dulo-ia--diagn%C3%B3stico)](#-módulo-ia--diagnóstico)
- [[Oportunidades](https://github.com/ES2-UFPI/agronomIA/wiki/Modulos/_edit#-m%C3%B3dulo-oportunidades)](#-módulo-oportunidades)
- [[Notificações](https://github.com/ES2-UFPI/agronomIA/wiki/Modulos/_edit#-m%C3%B3dulo-notifica%C3%A7%C3%B5es)](#-módulo-notificações)
- [[Perfil](https://github.com/ES2-UFPI/agronomIA/wiki/Modulos/_edit#-m%C3%B3dulo-perfil)](#-módulo-perfil)

---

## 🔐 Módulo Auth

> Responsável por registro, autenticação e autorização de usuários no IAgroplant.

### Funcionalidades

- Cadastro com perfil (**agrônomo**, **produtor**, **estudante**, **técnico**)
- Login via e-mail/senha e OAuth (Google)
- Geração e validação de tokens **JWT**
- Controle de permissões por tipo de usuário

### Padrão de Projeto: Observer

O módulo Auth utiliza o padrão **Observer** para propagar eventos de autenticação aos demais módulos do sistema. O `AuthService` atua como **Subject**: mantém uma lista de observadores registrados e os notifica sempre que o estado de sessão muda (login, logout, expiração de token).

Isso elimina o acoplamento direto entre Auth e os módulos que dependem do estado de sessão — cada módulo implementa a interface `AuthObserver` e reage de forma independente ao evento recebido.

### Diagrama de Classes

```mermaid
classDiagram
    class AuthService {
        <<Subject>>
        -observers: List~AuthObserver~
        +login(email, password): User
        +logout(): void
        +subscribe(observer): void
        +unsubscribe(observer): void
        -notify(event): void
    }
    class AuthObserver {
        <<interface>>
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

    AuthService --> AuthObserver : notifica
    AuthService --> FirebaseAuth : delega autenticação
    FeedModule ..|> AuthObserver : implementa
    NotificationModule ..|> AuthObserver : implementa
    ProfileModule ..|> AuthObserver : implementa
```

### Diagrama de Sequência — Login

```
Usuário → App (UI) → AuthController → AuthService → FirebaseAuth
                                                   ← Token JWT
                     AuthService → notify(observers)
                         → FeedModule.onAuthStateChanged()
                         → NotificationModule.onAuthStateChanged()
                         → ProfileModule.onAuthStateChanged()
               ← Redireciona para Feed
```

### Tipos de Usuário e Permissões

| Tipo | Pode publicar | Badge verificado | Cadastrar vagas | Diagnóstico IA |
|------|:---:|:---:|:---:|:---:|
| Agrônomo | ✅ | ✅ | ❌ | ✅ |
| Técnico Agrícola | ✅ | ✅ | ❌ | ✅ |
| Produtor Rural | ✅ | ❌ | ✅ | ✅ |
| Estudante | ✅ | ❌ | ❌ | ✅ |

### Sistemas Externos

| Serviço | Uso |
|---------|-----|
| **Firebase Auth** | Autenticação social (Google / Apple) |
| **JWT** | Geração e validação de tokens de sessão |

---

## 📰 Módulo Feed

> Núcleo de conteúdo do IAgroplant. Permite publicação, visualização e interação com posts técnicos verificados.

### Funcionalidades

- Publicar posts com texto, imagem e **tags de cultura/praga**
- Filtrar feed por categoria, região ou tipo de usuário
- Curtir, comentar e compartilhar publicações
- Exibir badge de **"conteúdo verificado"** para posts de profissionais certificados

### Padrão de Projeto: Factory Method

O módulo Feed utiliza o padrão **Factory Method** para criação de diferentes tipos de publicação. Cada tipo de post — simples, diagnóstico ou oportunidade de estágio — tem sua própria fábrica concreta, sem que o código cliente precise conhecer a classe concreta instanciada.

Isso permite adicionar novos tipos de post no futuro sem modificar o código existente, seguindo o **Princípio Aberto/Fechado**.

### Diagrama de Classes

```mermaid
classDiagram
    class FeedView {
        +render(): void
        +onPostTap(postId): void
        +onRefresh(): void
    }
    class FeedViewModel {
        -posts: List~Post~
        +loadFeed(): void
        +publishPost(data): void
    }
    class GetFeedUseCase {
        +execute(): List~Post~
    }
    class FeedRepository {
        +getAll(): List~Post~
        +save(post): void
    }
    class PostFactory {
        <<abstract>>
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
        <<abstract>>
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

    FeedView --> FeedViewModel
    FeedViewModel --> GetFeedUseCase
    GetFeedUseCase --> FeedRepository
    PostFactory <|-- SimplePostFactory
    PostFactory <|-- DiagnosticPostFactory
    PostFactory <|-- OpportunityPostFactory
    Post <|-- SimplePost
    Post <|-- DiagnosticPost
    Post <|-- OpportunityPost
    SimplePostFactory ..> SimplePost : cria
    DiagnosticPostFactory ..> DiagnosticPost : cria
    OpportunityPostFactory ..> OpportunityPost : cria
```

### Tipos de Post

| Tipo | Descrição | Indicador |
|------|-----------|-----------|
| **SimplePost** | Texto e imagem sobre cultivo, manejo ou dúvida técnica | — |
| **DiagnosticPost** | Resultado de diagnóstico IA com patógeno e manejo sugerido | 🤖 IA |
| **OpportunityPost** | Vaga de estágio ou trabalho em fazenda | 💼 Vaga |

### Regras de Negócio

- Apenas usuários com perfil **agrônomo** ou **técnico** recebem o badge de conteúdo verificado.
- Posts do tipo `DiagnosticPost` exibem aviso explícito de que o resultado é auxiliar e não substitui laudo técnico.
- O feed é paginado e ordenado por relevância (recência + tipo de usuário + tags seguidas).

### Sistemas Externos

| Serviço | Uso |
|---------|-----|
| **API REST / Supabase** | Persistência e listagem de posts |
| **Cloudinary / S3** | Upload e CDN de imagens anexadas aos posts |

---

## 💬 Módulo Chat

> Comunicação direta entre usuários do IAgroplant, com filtro por especialidade agrícola via **#tags**.

### Funcionalidades

- Chat em tempo real via **WebSocket**
- Filtro de conversas por #tag (ex: `#citrus`, `#soja`, `#manejo-integrado`)
- Histórico de mensagens persistido
- Indicador de **profissional verificado** no chat

### Diagrama de Classes

```mermaid
classDiagram
    class ChatView {
        +renderMessages(): void
        +onSend(msg): void
        +onTagFilter(tag): void
    }
    class ChatViewModel {
        -messages: List~Message~
        -activeTag: string
        +sendMessage(msg): void
        +filterByTag(tag): void
    }
    class WebSocketClient {
        +connect(roomId): void
        +send(payload): void
        +onMessage(cb): void
    }
    class ChatRepository {
        +getHistory(): List~Message~
        +saveMessage(msg): void
    }
    class Message {
        +id: string
        +text: string
        +sender: string
        +tag: string
        +timestamp: Date
    }

    ChatView --> ChatViewModel
    ChatViewModel --> WebSocketClient
    ChatViewModel --> ChatRepository
    ChatRepository --> Message
```

### Canais por #tag

| #tag | Tema |
|------|------|
| `#soja` | Cultivo e manejo de soja |
| `#citrus` | Citricultura |
| `#manejo-integrado` | Manejo integrado de pragas |
| `#macaxeira` | Cultivo de macaxeira / mandioca |
| `#reflorestamento` | Projetos ambientais e recuperação de áreas |

### Fluxo de Mensagem

```
Usuário A digita e envia
  → ChatView.onSend(msg)
  → ChatViewModel.sendMessage(msg)
  → WebSocketClient.send(payload)       ← tempo real
  → Servidor Socket.io
  → broadcast para sala / tag
  → WebSocketClient.onMessage(cb)       → Usuário B recebe
  → ChatRepository.saveMessage(msg)     ← histórico persistido
```

### Sistemas Externos

| Serviço | Uso |
|---------|-----|
| **Socket.io** | WebSocket em tempo real |
| **Supabase / PostgreSQL** | Histórico de mensagens |

---

## 🤖 Módulo IA / Diagnóstico

> Permite ao usuário enviar foto ou descrição de um problema na lavoura e receber indicação de patógeno e possíveis manejos — auxiliado por inteligência artificial.

### Funcionalidades

- Upload de imagem da planta ou praga
- Envio para API de IA com **contexto agronômico** embutido no prompt
- Exibição do diagnóstico com **sugestão de manejo**
- ⚠️ Aviso explícito de que o resultado é **auxiliar** e não substitui laudo técnico

### Padrão de Projeto: Facade

O módulo utiliza o padrão **Facade** para expor uma interface simples (`DiagnosticFacade`) que encapsula toda a complexidade do pipeline de diagnóstico:

1. **Pré-processar** a imagem (compressão e validação)
2. **Montar o prompt** contextualizado com vocabulário agronômico
3. **Chamar a API externa** (OpenAI GPT-4o Vision ou Google Gemini)
4. **Formatar a resposta** em um `DiagnosticResult` estruturado

O código cliente não precisa conhecer nenhum desses passos — apenas chama `diagnose(image, description)`.

### Diagrama de Classes

```mermaid
classDiagram
    class DiagnosticFacade {
        <<Facade>>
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

    DiagnosticFacade --> ImageProcessor
    DiagnosticFacade --> AIApiClient
    DiagnosticFacade --> ResponseFormatter
    ResponseFormatter ..> DiagnosticResult : retorna
```

### Fluxo de Diagnóstico

```
Usuário tira foto / descreve problema
  → DiagnosticView.onSubmit(image, description)
  → DiagnosticFacade.diagnose(image, description)
      → ImageProcessor.compress(image)
      → _buildPrompt(processed, description)
      → AIApiClient.send(prompt)          ← HTTPS para OpenAI / Gemini
      ← resposta bruta
      → ResponseFormatter.format(raw)
  ← DiagnosticResult { patogeno, severidade, manejo }
  → DiagnosticView exibe resultado + aviso de laudo técnico
```

> **Segurança:** a chamada à API de IA é feita **sempre pelo servidor backend**, nunca diretamente pelo cliente mobile, protegendo a chave de API e permitindo controle centralizado de uso.

### Sistemas Externos

| Serviço | Uso |
|---------|-----|
| **OpenAI GPT-4o Vision** | Análise de imagem com contexto textual |
| **Google Gemini** | Alternativa com tier gratuito generoso |
| **Cloudinary** | Armazenamento temporário das imagens enviadas |

---

## 💼 Módulo Oportunidades

> Conecta estudantes e profissionais a vagas de estágio e trabalho em fazendas, com busca por localização e tipo de cultivo.

### Funcionalidades

- Cadastro de oportunidades por **produtores rurais**
- Busca por **região**, **cultura** e **tipo de vaga**
- Notificação automática de novas vagas para estudantes cadastrados
- Histórico de candidaturas do usuário

### Diagrama de Classes

```mermaid
classDiagram
    class OportunidadesView {
        +renderList(): void
        +onSearch(filters): void
        +onApply(vagaId): void
    }
    class OportunidadesViewModel {
        -vagas: List~Vaga~
        +searchByRegion(filters): void
        +applyToVaga(vagaId): void
    }
    class OportunidadesRepository {
        +getAll(filters): List~Vaga~
        +apply(vagaId, userId): Candidatura
        +save(vaga): void
    }
    class Vaga {
        +id: string
        +titulo: string
        +regiao: string
        +cultura: string
        +tipo: TipoVaga
        +produtorId: string
        +dataExpiracao: Date
    }
    class Candidatura {
        +vagaId: string
        +userId: string
        +status: string
        +dataHora: Date
    }

    OportunidadesView --> OportunidadesViewModel
    OportunidadesViewModel --> OportunidadesRepository
    OportunidadesRepository --> Vaga
    OportunidadesRepository --> Candidatura
```

### Tipos de Vaga

| Tipo | Descrição |
|------|-----------|
| **Estágio** | Para estudantes de agronomia e áreas correlatas |
| **Emprego** | Contratação de técnicos e profissionais formados |
| **Freelance** | Serviços pontuais, como vistorias e consultorias |

### Regras de Negócio

- Somente usuários com perfil **Produtor** podem cadastrar vagas.
- Somente usuários com perfil **Estudante** ou **Técnico** podem se candidatar.
- Vagas expiradas são ocultadas automaticamente do feed de oportunidades.
- O produtor recebe notificação push para cada nova candidatura recebida.

### Fluxo de Candidatura

```
Estudante busca vagas por região / cultura
  → OportunidadesViewModel.searchByRegion(filters)
  → OportunidadesRepository.getAll(filters)
  ← List<Vaga> filtrada

Estudante se candidata
  → OportunidadesViewModel.applyToVaga(vagaId)
  → OportunidadesRepository.apply(vagaId, userId)
  → NotificationModule.publish(NOVA_CANDIDATURA)
  ← Produtor recebe notificação push
```

### Sistemas Externos

| Serviço | Uso |
|---------|-----|
| **Supabase / PostgreSQL** | Persistência de vagas e candidaturas |
| **Firebase Cloud Messaging** | Notificação push ao produtor sobre novas candidaturas |
| **Google Maps API** | Exibição de vagas no mapa por geolocalização |

---

## 🔔 Módulo Notificações

> Sistema de alertas assíncrono que conecta eventos do app ao usuário em tempo real, via push notification e feed interno.

### Funcionalidades

- Alertas de **novas postagens** no feed por tags seguidas
- Notificação de **novas mensagens** no chat
- Alerta de **novas oportunidades** de estágio e trabalho para estudantes
- Suporte a **preferências por tipo de notificação**

### Arquitetura: Pub/Sub Assíncrono

O módulo de Notificações é acionado como **evento assíncrono** pelos demais módulos. Nenhum módulo chama diretamente o serviço de notificação — eles publicam um `AppEvent`, e o `NotificationService` decide o que fazer com ele.

Isso garante **desacoplamento total**: o Feed, por exemplo, não sabe que existe um sistema de notificações — apenas publica que uma nova postagem foi criada.

### Diagrama de Classes

```mermaid
classDiagram
    class NotificationPublisher {
        <<interface>>
        +publish(event): void
    }
    class NotificationService {
        -handlers: Map~EventType, List~Handler~~
        +subscribe(type, handler): void
        +unsubscribe(type): void
        +publish(event): void
    }
    class FCMAdapter {
        +sendPush(userId, msg): void
        +registerDevice(token): void
    }
    class AppEvent {
        +type: EventType
        +payload: Map
        +timestamp: Date
    }
    class NotificationPreference {
        +userId: string
        +enabledTypes: List~EventType~
        +quietHoursStart: string
        +quietHoursEnd: string
    }

    NotificationService ..|> NotificationPublisher : implementa
    NotificationService --> FCMAdapter
    NotificationService --> AppEvent : consome
    NotificationService --> NotificationPreference : consulta
```

### Mapeamento de Eventos

| Evento | Publicado por | Notifica |
|--------|--------------|---------|
| `NOVO_POST` | Feed | Seguidores das #tags do post |
| `NOVA_CANDIDATURA` | Oportunidades | Produtor dono da vaga |
| `NOVA_MENSAGEM` | Chat | Destinatário da mensagem |
| `NOVA_CONEXAO` | Perfil | Usuário que recebeu a conexão |
| `NOVA_VAGA` | Oportunidades | Estudantes da região e cultura |

### Sistemas Externos

| Serviço | Uso |
|---------|-----|
| **Firebase Cloud Messaging (FCM)** | Entrega de push notifications em Android e iOS |

---

## 👤 Módulo Perfil

> Gestão de identidade, reputação e histórico do usuário dentro do ecossistema IAgroplant.

### Funcionalidades

- Visualização e edição de dados pessoais e profissionais
- Sistema de **reputação** baseado em contribuições verificadas
- Badge de **profissional certificado** para agrônomos e técnicos
- Histórico completo de **diagnósticos realizados**
- Histórico de **candidaturas** a oportunidades

### Diagrama de Classes

```mermaid
classDiagram
    class PerfilView {
        +renderProfile(): void
        +onEdit(): void
        +onViewHistory(): void
    }
    class PerfilViewModel {
        -user: User
        -historico: List~DiagnosticoHistorico~
        +loadProfile(): void
        +updateProfile(data): void
        +loadHistory(): void
    }
    class PerfilRepository {
        +getById(id): User
        +update(user): void
        +getHistory(userId): List~DiagnosticoHistorico~
    }
    class User {
        +id: string
        +nome: string
        +email: string
        +tipo: UserType
        +regiao: string
        +reputacao: int
        +certificado: bool
        +especialidades: List~string~
    }
    class DiagnosticoHistorico {
        +userId: string
        +pathogen: string
        +manejo: string
        +dataHora: Date
    }

    PerfilView --> PerfilViewModel
    PerfilViewModel --> PerfilRepository
    PerfilRepository --> User
    PerfilRepository --> DiagnosticoHistorico
```

### Sistema de Reputação

A reputação é exibida publicamente no perfil e influencia a ordenação do feed.

| Ação | Pontos |
|------|:------:|
| Post marcado como "conteúdo verificado" | +10 |
| Diagnóstico confirmado por agrônomo | +15 |
| Resposta útil no chat | +5 |
| Conexão aceita por profissional | +3 |
| Post removido por violação | −20 |

### Badge de Certificação

O badge **✅ Profissional Verificado** é concedido a agrônomos e técnicos que passam por validação via CREA/CFO pela equipe IAgroplant. Posts de usuários certificados recebem destaque no feed e no chat.

### Fluxo de Edição de Perfil

```
Usuário acessa tela de perfil
  → PerfilViewModel.loadProfile()
  → PerfilRepository.getById(userId)
  ← User

Usuário edita e salva
  → PerfilViewModel.updateProfile(data)
  → PerfilRepository.update(user)
  ← Perfil atualizado
```

### Sistemas Externos

| Serviço | Uso |
|---------|-----|
| **Supabase / PostgreSQL** | Persistência dos dados de perfil e histórico |
| **Cloudinary** | Armazenamento da foto de perfil |

---

*← [Arquitetura](./Arquitetura) · [Home](./Home)*