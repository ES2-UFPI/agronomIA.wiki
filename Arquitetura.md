# Arquitetura

## Padrão Arquitetural: MVC + Clean Architecture (por camadas)

O padrão arquitetural escolhido inicialmente foi o **MVC**, tanto pelo tamanho da equipe quanto pela sua simplicidade de implementação. No entanto, o MVC puro apresentou dois problemas concretos no contexto do IAgroplant:

- O `Controller` tenderia a crescer de forma descontrolada, acumulando responsabilidades de autenticação, validação, regras de negócio, websocket e banco de dados em um único lugar.
- O alto acoplamento entre camadas tornaria difícil trocar tecnologias (banco de dados, frontend) sem impacto em cascata.

A solução foi adotar **MVC + Clean Architecture**, separando o sistema em camadas bem definidas onde cada uma depende apenas das camadas abaixo dela — nunca ao contrário.

---

## Diagrama

```mermaid
graph TD

    A["Camada de Apresentação<br/>React Native"]
    B["Camada de Aplicação<br/>Controllers · UseCases · ViewModels"]
    C["Camada de Domínio<br/>Entidades · Regras de Negócio"]
    D["Camada de Infraestrutura<br/>API REST · Firebase · BD · IA · Socket.io"]

    A --> B
    B --> C
    C --> D
```

---

## Camadas

| Camada | Componentes | Responsabilidade |
|---|---|---|
| Apresentação | React Native | Interface com o usuário |
| Aplicação | Controllers, UseCases, ViewModels | Orquestração das regras de negócio |
| Domínio | Entidades, Regras de Negócio | Núcleo independente da tecnologia |
| Infraestrutura | API REST, Firebase, BD, IA, Socket.io | Comunicação com serviços externos |

---

*← [Home](./Home) · [Módulos](./Modulos) →*