# Task 811 - Iniciar trial de 7 dias no botão da tela de checkout

## Status

done

## Tipo

shared

## Stacks envolvidos

- backend
- front-end

## Contrato

- `POST /subscriptions/trial`
- `GET /subscriptions/me` (`trialAvailable`)

## Modo de execucao

cross-stack

## Slice vertical

- Slice 073 — `tasks/slices/073-trial-interno-responsavel-sem-pagamento.md`

## Objetivo

Depois do cadastro, o responsável continua na tela de checkout. Em vez de pagamento, vê que ganhou 7 dias grátis e o botão "Iniciar o período de teste". A contagem só começa nesse clique.

## Contexto mínimo

- esta task
- `guardians.service.ts` register
- `subscriptions.service.ts` / controller
- `SubscriptionGate` e `RegisterGuardian`

## Critérios de aceite

- [x] Cadastro não cria trial nem libera acesso
- [x] Checkout do responsável sem assinatura mostra o aviso e o botão
- [x] Clique chama `POST /subscriptions/trial` e libera acesso por 7 dias
- [x] Trial já usado segue para pagamento (cartão ou PIX)

## Entrega verificavel

A pessoa sabe que está no fluxo de teste e a contagem só começa quando ela confirma.
