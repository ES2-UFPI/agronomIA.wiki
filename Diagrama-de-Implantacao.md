# 🚀 Diagrama de Implantação

> Visão geral da infraestrutura do IAgroplant — como os componentes se distribuem e se comunicam em produção.

---

## Diagrama

```mermaid
graph TD

    subgraph CLIENTE
        APP["App Mobile<br/>React Native<br/>Android / iOS"]
    end

    subgraph SERVIDOR_CLOUD["Servidor - Cloud"]
        API["API REST<br/>Node.js + Express"]
        WS["WebSocket Server<br/>Socket.io"]
        DB["PostgreSQL<br/>Supabase"]
        FB["Firebase<br/>Auth + FCM"]
        MEDIA["Armazenamento de Mídia<br/>Cloudinary"]
    end

    subgraph SERVICOS_EXTERNOS["Serviços Externos"]
        IA["API de IA<br/>OpenAI / Gemini"]
        MAPS["Google Maps API"]
    end

    APP -->|HTTPS| API
    APP -->|WSS| WS

    API --> DB
    API --> FB
    API --> MEDIA

    WS --> DB

    API -->|HTTPS| IA
    API -->|HTTPS| MAPS
```

---

## Descrição

O **App Mobile** (React Native) é o cliente principal, rodando em Android e iOS. Toda comunicação com o servidor é feita via **HTTPS** para operações de dados e via **WebSocket (WSS)** para o chat em tempo real.

O **servidor backend** é implementado em Node.js + Express, hospedado em cloud (Railway ou Render). Ele centraliza toda a lógica de negócio e é o único ponto que se comunica com serviços externos — o cliente mobile nunca acessa APIs externas diretamente.

---

## Componentes

| Componente | Tecnologia | Responsabilidade |
|---|---|---|
| App Mobile | React Native | Interface do usuário — Android e iOS |
| API REST | Node.js + Express | Lógica de negócio, autenticação e CRUD |
| WebSocket Server | Socket.io | Chat em tempo real |
| Banco de Dados | PostgreSQL via Supabase | Persistência relacional principal |
| Autenticação / Push | Firebase Auth + FCM | Login social e notificações push |
| Mídia | Cloudinary | Upload, CDN e redimensionamento de imagens |
| IA | OpenAI / Gemini | Diagnóstico de pragas e patógenos |
| Mapas | Google Maps API | Geolocalização de vagas e produtores |

---

## Decisões de Segurança

- A chave da API de IA fica **exclusivamente no servidor** — nunca exposta no cliente mobile.
- Toda comunicação usa **HTTPS / WSS** (criptografada).
- Tokens JWT são validados pelo servidor a cada requisição autenticada.
- O Firebase Auth gerencia o fluxo OAuth sem que o servidor precise armazenar senhas.

---

*← [Módulos](./Modulos) · [Home](./Home)*