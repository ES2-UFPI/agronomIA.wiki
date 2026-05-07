#  Arquitetura

## Padrão Arquitetural: MVC + Clean Architecture (por camadas)

A arquitetura é organizada em camadas bem definidas, inspirada nos princípios de **Clean Architecture**, adaptada para o contexto mobile. Cada camada depende apenas das camadas abaixo dela, nunca ao contrário.

<img width="1601" height="1153" alt="arch_diagram" src="https://github.com/user-attachments/assets/c3bdb6d2-f4ac-42cf-86c3-e91edec681f1" />

| Camada | Componentes | Responsabilidade |
|--------|-------------|-----------------|
| **Apresentação** | Flutter / React Native | Interface com o usuário |
| **Aplicação** | Controllers, UseCases, ViewModels | Orquestração das regras de negócio |
| **Domínio** | Entidades, Regras de Negócio | Núcleo independente da tecnologia |
| **Infraestrutura** | API REST, Firebase, BD, Módulo IA | Comunicação com serviços externos |

---

## Divisão em Módulos / Subsistemas

| Módulo | Responsabilidade |
|--------|-----------------|
| **Auth** | Cadastro, login, autenticação JWT |
| **Feed** | Publicação e visualização de conteúdo técnico |
| **Chat** | Comunicação entre usuários por #tags de especialidade |
| **IA / Diagnóstico** | Identificação de pragas e patógenos via IA |
| **Oportunidades** | Listagem de estágios e vagas em fazendas |
| **Notificações** | Alertas de novas postagens, conexões e oportunidades |
| **Perfil** | Gestão de dados, reputação e histórico do usuário |

---

## Comunicação entre Módulos

- Módulos se comunicam via **interfaces (contratos)**, nunca diretamente entre implementações.
- A camada de apresentação consome apenas **ViewModels** expostos pelos UseCases.
- O módulo de IA se comunica exclusivamente via chamada HTTP para a API externa (OpenAI / Gemini), sem acoplamento direto com outros módulos.
- O módulo de Notificações é acionado como **evento assíncrono** (pub/sub) pelos demais módulos.

---

## Comunicação com Sistemas Externos


| Sistema Externo | Finalidade |
|-----------------|------------|
| **API de IA (OpenAI / Gemini)** | Diagnóstico de pragas e patógenos |
| **Firebase Cloud Messaging** | Notificações push |
| **Firebase Auth** | Autenticação social (Google/Apple) |
| **Cloudinary / S3** | Armazenamento de imagens do feed |
| **PostgreSQL / Supabase** | Banco de dados relacional principal |

---

*← [Home](./Home)*

