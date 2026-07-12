# Funcionalidade: Busca de Especialistas por Tema

**Exame Final — Engenharia de Software II**

**Aluno:** Emmanuel David de Almeida Santos ([@Emmanul-SR](https://github.com/Emmanul-SR))

**Disciplina:** Engenharia de Software II — Prof. Guilherme Amaral Avelino

## Contexto e justificativa

Item do Product Backlog (#8): *"Como agrônomo, quero saber mais sobre plantio
de macaxeira com especialistas"*. Até então o app não tinha nenhuma forma de
o usuário descobrir profissionais certificados por área de conhecimento —
só era possível conectar com alguém já sabendo o ID do perfil. Essa
funcionalidade foi escolhida por resolver uma lacuna real no fluxo de
Conexões/Chat e por ser uma peça de tamanho adequado para ser desenvolvida
de ponta a ponta (domínio → caso de uso → endpoint → testes → mobile) dentro
do prazo do exame.

## Metodologia de desenvolvimento

O desenvolvimento foi dividido em etapas sequenciais, cada uma isolada em
sua própria branch e amarrada a uma issue específica, seguindo o mesmo
padrão de organização já usado pelo grupo nas demais funcionalidades do
projeto (ex.: filtragem por tag, módulo de notificações).

| # | Etapa | Branch | Issue | Commit |
|---|-------|--------|-------|--------|
| 1 | Domínio — contrato de busca no repositório | `A-dominio-search-specialists` | [#73](../../issues/73) | `f4f4847` |
| 2 | Caso de uso da busca | `B-usecase-search-specialists` | [#74](../../issues/74) | `9f57a5f` |
| 3 | Endpoint HTTP | `C-endpoint-search-specialists` | [#75](../../issues/75) | `02df9b9` |
| 4 | Testes unitários (TDD) | `D-testes-search-specialists` | [#76](../../issues/76) | `bca29b8` |
| 5 | Integração no app mobile | `D-testes-search-specialists` | [#77](../../issues/77) | `d95635f` |

Todas as etapas foram integradas à `dev` através do [PR #80](../../pull/80).

## Detalhamento por etapa

### 1. Domínio — `search_specialists` no `UserRepository` (#73)
Adicionado o método abstrato `search_specialists(topic, region=None)` na
interface `UserRepository`, seguido pela implementação concreta em duas
infraestruturas diferentes, para manter a Clean Architecture (o domínio não
conhece detalhes de persistência):
- `PostgresUserRepository` (repositório em memória usado localmente): filtra
  usuários certificados cuja lista de `especialidades` contenha o tema
  buscado (comparação case-insensitive por substring) e, opcionalmente, pela
  região.
- `SupabaseUserRepository` (produção): monta a mesma busca como uma query
  contra a tabela `users` no Supabase.

### 2. Caso de uso — `SearchSpecialistsUseCase` (#74)
Criado em `domains/users/application/use_cases/search_specialists_use_case.py`.
Responsabilidades:
- Validar que o tema de busca não veio vazio (lança `ValueError` caso
  contrário).
- Delegar a busca ao `UserRepository`.
- Calcular a reputação de cada especialista encontrado (somando os pontos
  do `ReputationRepository`, quando disponível) e ordenar o resultado por
  reputação decrescente, para que o especialista mais relevante apareça
  primeiro.

### 3. Endpoint — `GET /api/specialists/search` (#75)
Exposto em `SpecialistSearchView` (`domains/users/presentation/controllers/users_controller.py`)
e registrado em `backend/api/routes/users_urls.py`. Recebe `topic` (obrigatório)
e `region` (opcional) como query params, exige usuário autenticado e devolve
a lista de especialistas serializada (`SpecialistResultSerializer`).

### 4. Testes unitários — TDD (#76)
5 testes em `tests/unit/test_specialists_use_cases.py`, escritos para validar
o caso de uso de forma isolada (com `UserRepository` e `ReputationRepository`
mockados):
- busca encontra especialista por tema, case-insensitive;
- filtro por região é repassado corretamente ao repositório;
- tema vazio levanta `ValueError` e não chega a consultar o repositório;
- resultado é ordenado por reputação decrescente;
- caso de uso funciona normalmente mesmo sem `reputation_repository` injetado
  (reputação assume 0).

### 5. Integração no mobile (#77)
Camada de apresentação no app React Native, seguindo a mesma separação de
responsabilidades usada nas demais telas do projeto:
- `domain/entities/specialist.types.ts` — tipo `Specialist`.
- `application/services/specialistService.ts` — chamada HTTP ao endpoint.
- `presentation/specialists/useSpecialistSearch.ts` — hook com estado de
  busca (`loading`, `error`, `results`, `hasSearched`).
- `presentation/specialists/SpecialistsScreen.tsx` — tela de busca (campo de
  texto, lista de resultados, estado vazio e de erro).
- Botão de acesso adicionado em `ConnectionsScreen.tsx` ("🔍 Buscar
  especialistas por tema") e rota registrada em `AppNavigator.tsx`.

## Integração Contínua

O pipeline definido em `.github/workflows/ci.yml` validou automaticamente o
[PR #80](../../pull/80) antes do merge, com os seguintes checks:
- ✅ **Continuous Integration / Backend Test Suite (Pytest)**
- ✅ **Continuous Integration / Frontend Typecheck (TypeScript)**

O merge só foi liberado após os dois checks passarem, sem conflitos com a
branch base (`dev`).

## Como rodar o projeto localmente

Passos para subir o ambiente do zero e testar a funcionalidade (backend +
app mobile via Expo Go).

### 1. Backend
```bash
cd IAgroplant-project/IAgroplant-back
python manage.py runserver 0.0.0.0:8000
```
Em outro terminal, popule o banco com os usuários/dados de teste (só precisa
rodar uma vez):
```bash
python seed_users.py
```
Isso cria, entre outros, o usuário **Cláudio** (`tecnico.agro@exemplo.com` /
`password123`), certificado, com especialidades `Manejo integrado` e
`Consultoria` — é ele que aparece na busca de exemplo abaixo.

### 2. App mobile
```bash
cd IAgroplant-project/IAgroplant-Mobile
npm install
```

**⚠️ Importante — endereço do backend:** o app se conecta ao backend pelo
endereço IP configurado em
`mobile/infrastructure/api/api.ts` (constante `API_URL`). Esse endereço é o
IP da máquina que está rodando o Django na rede local — **cada pessoa que for
testar precisa trocar esse valor pelo IP da própria máquina** antes de
rodar, senão o app não consegue conectar. Para descobrir o IP:
- Windows: `ipconfig` (campo "Endereço IPv4" da rede Wi-Fi/Ethernet ativa)
- macOS/Linux: `ifconfig` ou `ip a`

Depois de ajustar o IP e salvar o arquivo:
```bash
npx expo start -c
```
(o `-c` limpa o cache do bundler — evita que o app continue usando um IP
antigo em cache)

Escaneie o QR code exibido no terminal com o app **Expo Go** (Android/iOS),
com o celular conectado **na mesma rede Wi-Fi** da máquina rodando o backend.

## Como testar manualmente

1. Login com um usuário certificado do seed (`tecnico.agro@exemplo.com` /
   `password123`).
2. Ir em **Perfil → Conexões → "🔍 Buscar especialistas por tema"**.
3. Buscar por `manejo` ou `consultoria` → retorna o especialista certificado
   correspondente, com nome, região, especialidades e reputação.
4. Buscar por um tema sem correspondência → mensagem "Nenhum especialista
   certificado encontrado para esse tema.".
5. Confirmar que usuários **não certificados** com especialidades
   compatíveis (ex.: Arthur, especialista em "Soja"/"Milho" mas
   `certificado: false`) não aparecem no resultado — só profissionais
   certificados são retornados.

## Vídeo de demonstração

[https://drive.google.com/file/d/1EQZVocgOB-tWh6gQFrBsSZDUwNI2NXWh/view?usp=drive_link]