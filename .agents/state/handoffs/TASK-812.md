# Handoff - Task 812

## Task

- identificador: 812
- slice: 073
- status final: done

## Decisões preservadas

- O iOS usa o trial interno da API; o CTA inicial não toca no StoreKit.
- `trial_available` mostra "Iniciar teste gratuito".
- Sessão restaurada com `trial_expired` é removida ao abrir o app.
- Login manual pós-trial é aceito em modo limitado e mostra "Seu período de teste acabou".
- StoreKit só é inicializado no estado de pagamento e aberto em "Assinar plano".

## Contexto utilizado

- Task 812, Slice 073 e handoff 811.
- Auth mobile, `RootNavigator`, store/hook/tela IAP.
- OpenAPI de status, trial e confirmação Apple.
- Design system mobile.

## Arquivos alterados

- `mobile/evolente-app/src/features/auth/services/authService.ts`
- `mobile/evolente-app/src/features/auth/services/authService.test.ts`
- `mobile/evolente-app/src/features/iap/store/useSubscriptionAccessStore.ts`
- `mobile/evolente-app/src/features/iap/hooks/useSubscribeScreen.ts`
- `mobile/evolente-app/src/features/iap/hooks/useSubscribeScreen.test.tsx`
- `mobile/evolente-app/src/features/iap/screens/SubscribeScreen.tsx`
- `mobile/evolente-app/src/features/iap/services/subscriptionTrialApi.ts`

## Validações

- ReadLints: sem erros.
- Checks npm pendentes: instalação mobile travou com pacotes incompletos; `node_modules` parcial foi removido.

## Pendências

- Rodar testes/typecheck/lint com registry estável.
- Smoke test iPhone/Sandbox.
- Desabilitar oferta introdutória no App Store Connect caso ainda esteja ativa, evitando segundo trial Apple.

## Próximo contexto recomendado

- Somente configuração App Store Connect e teste Sandbox; não reabrir backend/web.
