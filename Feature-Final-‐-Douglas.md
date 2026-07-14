# Funcionalidade: Direcionamento Inicial para Novos Usuários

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

História de usuário do product backlog, é a história #5 do Daniel(iniciante) "Como iniciante, quero uma tela de direcionamento inicial que me indique por onde começar"

## Metodologia de desenvolvimento

O desenvolvimento seguiu a ordem definida para a issue principal, com foco em
TDD e separação por subissues. A implementação foi organizada em quatro
commits principais na branch `Douglas#89`, cobrindo testes, persistência,
endpoints e frontend.

| # | Etapa | Branch | Issue | Commit |
|---|-------|--------|-------|--------|
| 1 | Testes unitários do direcionamento inicial | `Douglas#89` | [#90](../../issues/90) | `390b31b` |
| 2 | Persistência do status de direcionamento | `Douglas#89` | [#91](../../issues/91) | `a805aaf` |
| 3 | Endpoints do direcionamento inicial | `Douglas#89` | [#92](../../issues/92) | `853b8e8` |
| 4 | Tela mobile de direcionamento inicial | `Douglas#89` | [#93](../../issues/93) | `d60173e` |

Todas as etapas fazem parte da issue principal [#89](../../issues/89).

## Pull Request Principal

Branch enviada para o repositório remoto:

`Douglas#89`

O Pull Request deve conter:

Closes #89
Closes #90
Closes #91
Closes #92
Closes #93

## Detalhamento por etapa

### 1. Testes unitários — TDD (#90)

Criado o arquivo `tests/unit/test_initial_guidance_use_cases.py` para validar
o comportamento esperado antes da implementação da funcionalidade.

Os cenários cobertos foram:
- usuário que nunca concluiu o direcionamento inicial;
- usuário que já concluiu o direcionamento;
- atualização do status para concluído;
- usuário inexistente;
- personalização por diferentes perfis: Estudante, Produtor e
  Agrônomo/Técnico.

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
tabela `users` receba a coluna `initial_guidance_completed` quando o ambiente
for preparado com os dados de teste.

### 3. Casos de uso (#91)

Foram criados dois casos de uso na camada de aplicação:

- `GetInitialGuidanceStatusUseCase`: consulta o perfil do usuário e retorna
  se o direcionamento inicial já foi concluído.
- `CompleteInitialGuidanceUseCase`: marca o direcionamento inicial como
  concluído para o usuário autenticado.

Ambos levantam `ValueError` quando o usuário não é encontrado, mantendo a
regra de negócio fora da camada de controller.

### 4. Endpoints HTTP (#92)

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

Com isso, o backend passa a controlar se a tela deve ou não aparecer nos
próximos acessos.

### 5. Integração no mobile (#93)

Foi criada a tela `InitialGuidanceScreen` no app React Native, com conteúdo
personalizado conforme o perfil do usuário.

Arquivos principais:
- `mobile/application/services/initialGuidanceService.ts` — serviço para
  consultar e concluir o direcionamento via API;
- `mobile/presentation/initial-guidance/InitialGuidanceScreen.tsx` — tela de
  orientação inicial;
- `mobile/presentation/navigation/AppNavigator.tsx` — integração do fluxo
  pós-login;
- `mobile/presentation/auth/AuthContext.tsx` — ajuste para preservar o papel
  selecionado no login local.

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
6. O usuário é redirecionado para a Home.

## Integração Contínua (CI)

O projeto possui um workflow de GitHub Actions configurado em `.github/workflows/ci.yml`, executado automaticamente a cada `push` e Pull Request nas branches principais do projeto.

O pipeline contempla validações para backend e frontend:

- `backend-tests`: instala as dependências Python e executa a suíte de testes unitários com `pytest`.
- `frontend-checks`: instala as dependências Node.js e executa a verificação de tipos com `tsc --noEmit`.

No desenvolvimento desta funcionalidade, os mesmos checks foram executados localmente antes do push da branch `Douglas#89`:

- Backend: `python -m pytest tests/unit`
- Resultado: `107 passed`
- Frontend: `node_modules/.bin/tsc.cmd --noEmit`

Isso garante que a funcionalidade de direcionamento inicial foi integrada sem quebrar os testes existentes e sem erros de tipagem no app mobile.

## Como testar manualmente

1. Fazer login no app com uma das contas disponíveis.
2. No primeiro acesso, confirmar que a tela de direcionamento inicial aparece.
3. Verificar se o conteúdo exibido muda conforme o perfil:
   - Estudante recebe orientações voltadas a aprendizado e exploração do feed;
   - Produtor recebe orientações sobre diagnóstico, oportunidades e apoio
     técnico;
   - Agrônomo/Técnico recebe orientações sobre conexões, reputação e apoio a
     produtores.
4. Clicar no botão principal da tela.
5. Confirmar que o app registra a conclusão e navega para a Home.
6. Fazer login novamente com o mesmo usuário.
7. Confirmar que a tela de direcionamento não aparece novamente e o usuário
   vai direto para a Home.

## Vídeo de demonstração

[]
