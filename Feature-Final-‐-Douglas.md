# Funcionalidade: Direcionamento Inicial e Onboarding Interativo para Novos Usuários

## Contexto Geral

Item principal da issue [#89](../../issues/89): implementar uma tela de
direcionamento inicial que indique por onde o usuário deve começar no
IAgroplant.

Antes dessa implementação, o usuário autenticado era levado diretamente para
a Home, sem nenhuma orientação inicial sobre quais recursos usar primeiro.
Isso criava uma barreira especialmente para novos usuários, já que o app
possui fluxos diferentes para Estudante, Produtor e Agrônomo/Técnico. O
que podia até levar o usuário desistir de usar a aplicação.

A funcionalidade foi escolhida para melhorar o primeiro acesso ao sistema,
personalizando a experiência conforme o perfil do usuário e registrando no
backend quando o direcionamento já foi concluído, para que a tela não apareça
novamente em acessos futuros.

Depois disso, na issue [#95](../../issues/95), foi adicionada uma segunda
etapa de onboarding interativo com Coach Marks. Essa etapa não substitui a
tela inicial: ela acontece logo depois, guiando o usuário dentro das telas reais
do aplicativo.

História de usuário do product backlog: história #5 do Daniel (iniciante):
"Como iniciante, quero uma tela de direcionamento inicial que me indique por onde começar".

## Visão Geral da Solução

A solução ficou dividida em duas partes complementares:

1. Tela de direcionamento inicial personalizada por perfil.
2. Onboarding interativo com Coach Marks nas telas principais do app.

No primeiro acesso, o usuário passa pela tela de direcionamento inicial. Após
concluir essa etapa, o app inicia um fluxo de Coach Marks que percorre:

- Feed;
- Vagas;
- Chat;
- Perfil.

Os Coach Marks exibem um overlay escuro, destacam componentes da interface e
mostram balões explicativos curtos, com opções de avançar, pular ou concluir.

Nos próximos acessos, o backend informa que essas etapas já foram concluídas,
e o usuário é levado diretamente para a Home.

## Metodologia de desenvolvimento

O desenvolvimento seguiu a ordem definida para as issues, com foco em TDD e
separação por etapas. A primeira parte foi implementada na branch `Douglas#89`.
A segunda parte, referente aos Coach Marks, foi implementada posteriormente na
branch `Douglas#95`.

| # | Etapa | Branch | Issue | Commit |
|---|-------|--------|-------|--------|
| 1 | Testes unitários do direcionamento inicial | `Douglas#89` | [#90](../../issues/90) | `390b31b` |
| 2 | Persistência do status de direcionamento | `Douglas#89` | [#91](../../issues/91) | `a805aaf` |
| 3 | Endpoints do direcionamento inicial | `Douglas#89` | [#92](../../issues/92) | `853b8e8` |
| 4 | Tela mobile de direcionamento inicial | `Douglas#89` | [#93](../../issues/93) | `d60173e` |
| 5 | Testes unitários do onboarding interativo | `Douglas#95` | [#95](../../issues/95) | `15aea18` |
| 6 | Persistência do status do onboarding interativo | `Douglas#95` | [#95](../../issues/95) | `5b4abbc` |
| 7 | Endpoints do onboarding interativo | `Douglas#95` | [#95](../../issues/95) | `cd94bff` |
| 8 | Coach Marks no app mobile | `Douglas#95` | [#95](../../issues/95) | `4b5633e` |

## Pull Requests

### Branch `Douglas#89`

O Pull Request da primeira etapa deve conter:

Closes #89  
Closes #90  
Closes #91  
Closes #92  
Closes #93

### Branch `Douglas#95`

O Pull Request da segunda etapa deve conter:

Closes #95

## Detalhamento por etapa

### 1. Testes unitários do direcionamento inicial — TDD (#90)

Criado o arquivo `tests/unit/test_initial_guidance_use_cases.py` para validar
o comportamento esperado antes da implementação da funcionalidade.

Os cenários cobertos foram:

- usuário que nunca concluiu o direcionamento inicial;
- usuário que já concluiu o direcionamento;
- atualização do status para concluído;
- usuário inexistente;
- personalização por diferentes perfis: Estudante, Produtor e Agrônomo/Técnico.

Os testes foram escritos de forma isolada, usando repositório mockado, para
validar os casos de uso sem depender de banco de dados ou endpoint HTTP.

### 2. Persistência do status de direcionamento (#91)

Foi adicionado o campo `initial_guidance_completed` à entidade `User`, com
valor padrão `False`.

Também foram adicionados métodos específicos no contrato `UserRepository`:

- `get_initial_guidance_status(user_id)`;
- `mark_initial_guidance_completed(user_id)`.

Esses métodos foram implementados nas duas infraestruturas já existentes:

- `PostgresUserRepository`, usado localmente com dados em memória;
- `SupabaseUserRepository`, usado quando há cliente Supabase configurado.

Além disso, o arquivo `seed_users.py` foi atualizado para garantir que a
tabela `users` receba a coluna `initial_guidance_completed`.

### 3. Casos de uso do direcionamento inicial (#91)

Foram criados dois casos de uso na camada de aplicação:

- `GetInitialGuidanceStatusUseCase`: consulta o perfil do usuário e retorna
  se o direcionamento inicial já foi concluído.
- `CompleteInitialGuidanceUseCase`: marca o direcionamento inicial como
  concluído para o usuário autenticado.

Ambos levantam `ValueError` quando o usuário não é encontrado.

### 4. Endpoints do direcionamento inicial (#92)

Foi criada a view `MeInitialGuidanceView` em
`domains/users/presentation/controllers/users_controller.py` e registrada em
`backend/api/routes/users_urls.py`.

Endpoints adicionados:

- `GET /api/users/me/onboarding`
  - consulta o status do direcionamento inicial;
  - retorna `user_id`, `role` e `completed`;
  - exige usuário autenticado.

- `PATCH /api/users/me/onboarding`
  - registra a conclusão do direcionamento inicial;
  - retorna o novo status;
  - exige usuário autenticado.

### 5. Integração mobile do direcionamento inicial (#93)

Foi criada a tela `InitialGuidanceScreen` no app React Native, com conteúdo
personalizado conforme o perfil do usuário.

Arquivos principais:

- `mobile/application/services/initialGuidanceService.ts`;
- `mobile/presentation/initial-guidance/InitialGuidanceScreen.tsx`;
- `mobile/presentation/navigation/AppNavigator.tsx`;
- `mobile/presentation/auth/AuthContext.tsx`.

A tela apresenta recomendações específicas para:

- Estudante;
- Produtor;
- Agrônomo/Técnico.

Fluxo implementado:

1. Usuário faz login.
2. App consulta `GET /api/users/me/onboarding`.
3. Se `completed = true`, navega direto para `MainTabs`.
4. Se `completed = false`, exibe a tela de direcionamento inicial.
5. Ao finalizar, o app chama `PATCH /api/users/me/onboarding`.

### 6. Testes unitários do onboarding interativo (#95)

Foi criado o arquivo `tests/unit/test_interactive_onboarding_use_cases.py`
para validar o comportamento do onboarding interativo.

Os cenários cobertos foram:

- usuário que ainda não concluiu os Coach Marks;
- usuário que já concluiu os Coach Marks;
- atualização do status para concluído;
- usuário inexistente ao consultar o status;
- usuário inexistente ao tentar concluir o onboarding.

### 7. Persistência do onboarding interativo (#95)

Foi adicionado o campo `interactive_onboarding_completed` à entidade `User`,
separado de `initial_guidance_completed`.

Cada campo controla uma etapa diferente:

- `initial_guidance_completed`: controla a tela de direcionamento inicial;
- `interactive_onboarding_completed`: controla o fluxo de Coach Marks.

Também foram adicionados métodos ao contrato `UserRepository`:

- `get_interactive_onboarding_status(user_id)`;
- `mark_interactive_onboarding_completed(user_id)`.

Esses métodos foram implementados em:

- `PostgresUserRepository`;
- `SupabaseUserRepository`.

O arquivo `seed_users.py` também foi atualizado para incluir a coluna
`interactive_onboarding_completed`.

### 8. Casos de uso do onboarding interativo (#95)

Foram criados dois casos de uso:

- `GetInteractiveOnboardingStatusUseCase`: consulta se o usuário já concluiu
  o onboarding interativo;
- `CompleteInteractiveOnboardingUseCase`: registra a conclusão do onboarding
  interativo.

Caso o usuário não seja encontrado, os casos de uso levantam `ValueError`.

### 9. Endpoints do onboarding interativo (#95)

Foi criada a view `MeInteractiveOnboardingView` em
`domains/users/presentation/controllers/users_controller.py` e registrada em
`backend/api/routes/users_urls.py`.

Endpoints adicionados:

- `GET /api/users/me/coach-marks`
  - consulta se o usuário já concluiu o onboarding interativo;
  - retorna `user_id` e `completed`;
  - exige usuário autenticado.

- `PATCH /api/users/me/coach-marks`
  - registra a conclusão do onboarding interativo;
  - retorna o novo status;
  - exige usuário autenticado.

O backend não armazena os textos dos Coach Marks. Ele apenas controla se o
usuário já concluiu essa etapa.

### 10. Integração mobile com Coach Marks (#95)

Foi adicionada a biblioteca `react-native-copilot` para implementar a
experiência de Coach Marks sem criar manualmente overlay, destaques,
animações e balões explicativos.

Arquivos principais:

- `mobile/application/services/coachMarksService.ts`;
- `mobile/presentation/coach-marks/CoachMarksTooltip.tsx`;
- `mobile/presentation/navigation/AppNavigator.tsx`;
- `mobile/presentation/feed/FeedScreen.tsx`;
- `mobile/presentation/opportunities/OpportunitiesScreen.tsx`;
- `mobile/presentation/chat/ChatScreen.tsx`;
- `mobile/presentation/profile/ProfileScreen.tsx`;
- `mobile/presentation/initial-guidance/InitialGuidanceScreen.tsx`.

O fluxo percorre as telas:

- Feed: criação de publicação, lista de posts e filtros;
- Vagas: busca por região, lista de oportunidades e candidatura;
- Chat: salas, mensagens e envio de mensagem;
- Perfil: dados principais, informações da conta e edição de perfil.

Ao clicar em "Concluir" ou "Pular", o app registra a conclusão com
`PATCH /api/users/me/coach-marks`.

## Fluxo final implementado

1. Usuário faz login.
2. App consulta o status do direcionamento inicial.
3. Se a tela inicial já foi concluída, consulta o status dos Coach Marks.
4. Se o direcionamento inicial não foi concluído, exibe a tela de boas-vindas.
5. Ao clicar em "Começar", inicia o onboarding interativo.
6. O onboarding percorre Feed, Vagas, Chat e Perfil.
7. Ao concluir ou pular os Coach Marks, o backend registra a conclusão.
8. Nos próximos acessos, o usuário é levado diretamente para a Home.

## Integração Contínua (CI)

O projeto possui um workflow de GitHub Actions configurado em `.github/workflows/ci.yml`, executado automaticamente a cada `push` e Pull Request nas branches principais do projeto.

O pipeline contempla validações para backend e frontend:

- `backend-tests`: instala as dependências Python e executa a suíte de testes unitários com `pytest`.
- `frontend-checks`: instala as dependências Node.js e executa a verificação de tipos com `tsc --noEmit`.

Na branch `Douglas#89`, os checks foram executados localmente antes do push:

- Backend: `python -m pytest tests/unit`
- Resultado: `107 passed`
- Frontend: `node_modules/.bin/tsc.cmd --noEmit`

Na branch `Douglas#95`, os checks também foram executados localmente antes do push:

- Backend: `python -m pytest tests/unit`
- Resultado: `112 passed`
- Frontend: `node_modules/.bin/tsc.cmd --noEmit`

Isso garante que as funcionalidades foram integradas sem quebrar os testes existentes e sem erros de tipagem no app mobile.

## Como testar manualmente

1. Fazer login no app com uma das contas disponíveis.
2. No primeiro acesso, confirmar que a tela de direcionamento inicial aparece.
3. Clicar no botão principal da tela.
4. Confirmar que o fluxo de Coach Marks inicia automaticamente.
5. Avançar pelos destaques em Feed, Vagas, Chat e Perfil.
6. Finalizar com "Concluir" ou interromper com "Pular".
7. Fazer login novamente com o mesmo usuário.
8. Confirmar que a tela de direcionamento e os Coach Marks não aparecem novamente.

## Vídeo de demonstração

[Vídeo de demonstração](https://drive.google.com/file/d/1pnDZUv41aw9LTiRqNU9VuMMqcgW-6ISJ/view?usp=drivesdk)