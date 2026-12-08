# Handoff - Task 813

## Task

- identificador: 813
- título: Login mobile só com a logo no topo
- tipo: mobile
- modo de execução: single-stack
- status final: done

## Slice vertical

- identificador: 002
- objetivo de negócio: autenticação e recuperação de senha
- entrega verificável: login sem textos de boas-vindas; só a logo

## Decisões preservadas

- decisão: remover "Bem-vindo(a)!" e "Faça o login para continuar." no telefone e no tablet
- motivo: pedido explícito após validação do OTA do suporte
- impacto: hero mais baixo (`heroOpenHeight` 160/96); CTAs e formulário intactos

## Contexto utilizado

### Contexto mínimo lido

- `AGENTS.md`
- `GUIDE.md`
- `.agents/context-map.md`
- `tasks/000-index.md`
- `tasks/change-requests/813-login-mobile-somente-logo.md`
- `mobile/src/features/auth/screens/SignInScreen.tsx`

### Contexto sob demanda lido

- nenhum

## Arquivos alterados

- `mobile/src/features/auth/screens/SignInScreen.tsx`
- `tasks/change-requests/813-login-mobile-somente-logo.md`
- `tasks/slices/002-autenticacao.md`
- `tasks/000-index.md`

## Validações

- Layout: logo permanece; copy de boas-vindas removida
- OTA produção iOS `e8c4b2fa-0374-4056-9e9e-560dcc5150f1` e Android `4a2c2246-fa87-481b-a570-3429a49d76c0` (runtime 1.0.6)

## Pendências

- Fechar o app duas vezes no device para aplicar o OTA

## Próximo contexto recomendado

- Nenhum; se precisar de commit/PR, seguir `docs/COMMIT_PARAMETERS.md`
