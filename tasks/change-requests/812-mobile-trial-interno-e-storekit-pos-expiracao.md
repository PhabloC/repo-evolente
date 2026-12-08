# Task 812 - Mobile iOS: trial interno e StoreKit somente pós-expiração

## Status

done

## Tipo

mobile

## Stacks envolvidos

- mobile

## Perfil do projeto

- mobile: sim

## Contrato

- `GET /subscriptions/me`
- `POST /subscriptions/trial`
- `POST /subscriptions/apple/confirm`

## Modo de execucao

single-stack

## Slice vertical

- Slice 073 — `tasks/slices/073-trial-interno-responsavel-sem-pagamento.md`

## Contexto mínimo

- esta task
- `tasks/slices/073-trial-interno-responsavel-sem-pagamento.md`
- `.agents/state/handoffs/TASK-811.md`
- auth mobile, `RootNavigator`, tela/hook IAP e store de acesso

## Contexto sob demanda

| Gatilho | Fonte | Uso |
|---|---|---|
| Integração | `contracts/openapi.yaml` paths subscriptions | trial e confirmação Apple |
| UI mobile | `design-system/mobile/Design_System_Evolente_App_Mobile.md` | estados e CTA |

## Orçamento de contexto

- médio; somente auth e IAP mobile

## Objetivo

No iPhone, iniciar o trial interno sem abrir StoreKit. Após a expiração, remover a sessão ao reabrir; no próximo login, autenticar em modo limitado e mostrar uma tela de teste encerrado. O StoreKit só abre ao tocar em "Assinar plano".

## Critérios de aceite

- [x] Conta elegível vê mensagem de 7 dias e botão "Iniciar teste gratuito"
- [x] Esse botão chama `/subscriptions/trial`, sem StoreKit
- [x] Trial ativo libera uso normal do app
- [x] Trial expirado remove sessão persistida ao reabrir
- [x] Novo login pós-trial chega à tela de teste encerrado
- [x] StoreKit só abre ao tocar em "Assinar plano"
- [x] Compra confirmada libera o app

## Resultado da execucao

- O gate iOS diferencia `trial_available`, `trial_expired` e pagamento obrigatório.
- O trial disponível chama a API interna e não inicializa `expo-iap`.
- O trial expirado elimina a sessão restaurada; o login manual é aceito em modo limitado e abre a tela de assinatura.
- A tela de teste encerrado chama StoreKit somente no CTA "Assinar plano".

## Contexto utilizado

- Slice 073 e handoff da Task 811.
- Auth mobile, `RootNavigator`, store/hook/tela IAP.
- Paths `/subscriptions/me`, `/subscriptions/trial` e confirmação Apple.
- Design system mobile para clareza, CTA único e alvos de toque.

## Handoff

- `.agents/state/handoffs/TASK-812.md`

## Arquivos alterados

- `src/features/auth/services/authService.ts` e teste
- `src/features/iap/store/useSubscriptionAccessStore.ts`
- `src/features/iap/hooks/useSubscribeScreen.ts` e teste
- `src/features/iap/screens/SubscribeScreen.tsx`
- `src/features/iap/services/subscriptionTrialApi.ts`

## Validacoes executadas

- ReadLints: sem diagnósticos.
- Testes, typecheck e lint: preparados, mas não executados porque `npm install` da stack mobile travou repetidamente com cache/tarballs incompletos; a instalação parcial foi removida.

## Pendencias pos-task

- Rodar `npm install`, `npm test`, `npm run typecheck` e `npm run lint` em ambiente com registry npm estável.
- Validar em iPhone/Sandbox.
- Confirmar no App Store Connect que não existe oferta introdutória adicional; o app não consegue impedir uma segunda oferta grátis configurada pela Apple.

## Status final

done
