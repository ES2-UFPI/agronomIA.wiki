````markdown
# 🧩 Padrões de Projeto

> Padrões GoF aplicados no IAgroplant — um por módulo, escolhidos a partir do problema concreto de cada contexto.

---

## Resumo

| Padrão | Módulo | Problema resolvido |
|--------|--------|--------------------|
| **Observer** | Auth | Propagar eventos de autenticação a múltiplos módulos sem acoplamento |
| **Factory Method** | Feed | Criar diferentes tipos de post sem que o cliente conheça a classe concreta |
| **Facade** | IA / Diagnóstico | Esconder a complexidade do pipeline de diagnóstico atrás de uma interface simples |

---

# Observer — Módulo Auth

## O problema

Quando o usuário faz login ou logout, vários módulos precisam reagir: o Feed precisa recarregar, o módulo de Notificações precisa registrar o token FCM, o Perfil precisa carregar os dados do usuário. Sem o Observer, o `AuthService` teria que chamar cada um desses módulos diretamente — criando acoplamento forte e um código que cresce a cada novo módulo adicionado.

## A solução

O `AuthService` atua como **Subject**: mantém uma lista de observadores e os notifica quando o estado de sessão muda. Cada módulo implementa a interface `AuthObserver` e decide por conta própria como reagir ao evento — o Auth não precisa saber quem escuta.

## Por que Observer e não os outros padrões do projeto?

- **Factory Method** cria objetos — não resolve o problema de comunicação entre módulos.
- **Facade** simplifica chamadas — mas o Auth ainda precisaria conhecer cada módulo para chamá-los manualmente.
- **Observer** inverte a dependência: quem quer saber do evento se registra. Adicionar um novo módulo não toca uma linha do `AuthService`.

## Diagrama de Classes

```mermaid
classDiagram
    class AuthService {
        <<Subject>>
        +login(email, password)
        +logout()
        +subscribe(observer)
        +unsubscribe(observer)
        +notify(event)
    }

    class AuthObserver {
        <<interface>>
        +onAuthStateChanged(event)
    }

    class FeedModule {
        +onAuthStateChanged(event)
    }

    class NotificationModule {
        +onAuthStateChanged(event)
    }

    class ProfileModule {
        +onAuthStateChanged(event)
    }

    class FirebaseAuth {
        +signIn(email, password)
        +signOut()
        +oAuthGoogle()
    }

    AuthService --> AuthObserver : notifica
    AuthService --> FirebaseAuth : autentica

    FeedModule ..|> AuthObserver
    NotificationModule ..|> AuthObserver
    ProfileModule ..|> AuthObserver
```

---

# Factory Method — Módulo Feed

## O problema

O Feed precisa criar diferentes tipos de publicação: um post simples de texto, um post de diagnóstico com patógeno e manejo, e um post de oportunidade de estágio. Sem o padrão, o código de criação ficaria cheio de `if/else` espalhado, e adicionar um novo tipo de post exigiria alterar múltiplos pontos do sistema.

## A solução

Cada tipo de post tem sua própria **fábrica concreta** que estende `PostFactory`. O código cliente chama `createPost(data)` sem precisar saber qual classe concreta está sendo instanciada. Para adicionar um novo tipo de post, basta criar uma nova fábrica — nenhum código existente é modificado.

## Diagrama de Classes

```mermaid
classDiagram
    class PostFactory {
        <<abstract>>
        +createPost(data)
    }

    class SimplePostFactory {
        +createPost(data)
    }

    class DiagnosticPostFactory {
        +createPost(data)
    }

    class OpportunityPostFactory {
        +createPost(data)
    }

    class Post {
        <<abstract>>
        +id
        +authorId
        +content
        +createdAt
    }

    class SimplePost

    class DiagnosticPost {
        +pathogen
        +manejo
        +imageUrl
    }

    class OpportunityPost {
        +vagaId
        +regiao
        +cultura
    }

    SimplePostFactory --|> PostFactory
    DiagnosticPostFactory --|> PostFactory
    OpportunityPostFactory --|> PostFactory

    SimplePost --|> Post
    DiagnosticPost --|> Post
    OpportunityPost --|> Post

    SimplePostFactory ..> SimplePost : cria
    DiagnosticPostFactory ..> DiagnosticPost : cria
    OpportunityPostFactory ..> OpportunityPost : cria
```

---

# Facade — Módulo IA / Diagnóstico

## O problema

O pipeline de diagnóstico envolve várias etapas independentes: comprimir e validar a imagem, montar um prompt com vocabulário agronômico, chamar a API externa e formatar a resposta bruta em um resultado estruturado. Expor toda essa complexidade ao código cliente tornaria o módulo difícil de usar e de manter.

## A solução

A `DiagnosticFacade` expõe um único método — `diagnose(image, description)` — que orquestra internamente todas as etapas. O cliente não precisa conhecer `ImageProcessor`, `AIApiClient` ou `ResponseFormatter`. Se a API externa mudar, ou o formato da resposta mudar, apenas a Facade e suas dependências precisam ser ajustadas.

## Diagrama de Classes

```mermaid
classDiagram
    class DiagnosticFacade {
        <<Facade>>
        +diagnose(image, description)
    }

    class ImageProcessor {
        +compress(image)
        +validate(image)
    }

    class AIApiClient {
        +send(prompt)
    }

    class ResponseFormatter {
        +format(raw)
    }

    class DiagnosticResult {
        +pathogen
        +severity
        +manejo
        +confidence
        +timestamp
    }

    DiagnosticFacade --> ImageProcessor
    DiagnosticFacade --> AIApiClient
    DiagnosticFacade --> ResponseFormatter

    ResponseFormatter ..> DiagnosticResult : retorna
```

---

*← [Módulos](./Modulos) · [Home](./Home)*
````
