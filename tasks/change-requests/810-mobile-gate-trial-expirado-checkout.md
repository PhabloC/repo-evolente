# Task 810 - Mobile: acesso pós-trial e mensagem de fim do teste

## Status

done

## Tipo

mobile

## Stacks envolvidos

- mobile

## Contrato

- `/subscriptions/me`
- login com conta inactive pós-trial (Task 808)

## Modo de execucao

single-stack

## Slice vertical

- Slice 073 — `tasks/slices/073-trial-interno-responsavel-sem-pagamento.md`

## Objetivo

Garantir que responsável com trial expirado consiga autenticar para ir ao fluxo de pagamento (web ou tela de assinatura do app, conforme o produto atual), com mensagem clara de fim dos 7 dias — sem liberar o app.

## Dependências

- Task 808

## Contexto mínimo

- esta task
- `mobile/.../RootNavigator.tsx`
- `mobile/.../resolveBlockedLoginMessage.ts`
- subscription/profile services

## Critérios de aceite

- [x] Conta só com trial expirado não é bloqueada com mensagem genérica de "conta inativa" sem caminho de renovação
- [x] Mensagem de fim do período de teste de 7 dias
- [x] Sem acesso ao app até pagamento

## Entrega verificavel

Após o trial, o app orienta a renovação/pagamento em vez de só barrar o login.
