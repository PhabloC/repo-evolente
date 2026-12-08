# Task 812 - Mobile iOS: trial interno e StoreKit somente pós-expiração

## Status

in_progress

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

- [ ] Conta elegível vê mensagem de 7 dias e botão "Iniciar teste gratuito"
- [ ] Esse botão chama `/subscriptions/trial`, sem StoreKit
- [ ] Trial ativo libera uso normal do app
- [ ] Trial expirado remove sessão persistida ao reabrir
- [ ] Novo login pós-trial chega à tela de teste encerrado
- [ ] StoreKit só abre ao tocar em "Assinar plano"
- [ ] Compra confirmada libera o app

## Status final

in_progress
