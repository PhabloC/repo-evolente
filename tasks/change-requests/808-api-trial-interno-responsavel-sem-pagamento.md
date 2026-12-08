# Task 808 - API: trial interno de 7 dias do responsável sem pagamento

## Status

done

## Tipo

back

## Stacks envolvidos

- backend

## Contrato

- `contracts/openapi.yaml` — `/subscriptions/me`, checkout, admin guardians-tree

## Modo de execucao

single-stack

## Slice vertical

- Slice 073 — `tasks/slices/073-trial-interno-responsavel-sem-pagamento.md`

## Objetivo

Iniciar trial de 7 dias no cadastro do responsável sem Asaas; ao expirar, cancelar trial, revogar acesso e inativar a conta; permitir login só para checkout; checkout pós-trial sem `trialDays` (PIX e cartão iguais). Expor `inTrial` / motivo de trial expirado nas APIs necessárias.

## Dependências

- Slice 039 / fluxo Asaas atual
- Task 809 e 810 consomem esta

## Contexto mínimo

- esta task
- `src/modules/guardians/guardians.service.ts`
- `src/modules/subscriptions/subscriptions.service.ts`
- `src/modules/auth/auth.service.ts`
- `src/modules/admin/admin.service.ts`
- `src/modules/users/users.service.ts`

## Contexto sob demanda

| Gatilho | Fonte | Uso |
|---|---|---|
| Contrato | `contracts/openapi.yaml` | documentar campos novos |
| Listener de eventos | módulo guardians/subscriptions | se trial for via evento pós-register |

## Orçamento de contexto

- médio

## Critérios de aceite

- [x] Register responsável cria subscription `provider=evolente-trial`, `status=active`, `access_ends_at=+7d`, `first_paid_at=null` e `access_granted=true`
- [x] Checkout Asaas de responsável não envia mais `trialDays`
- [x] Cron/expiry de trial: status canceled, revoke access, `users.status=inactive`
- [x] Login de conta inactive pós-trial permite sessão para checkout (`accessGranted=false`)
- [x] Pagamento confirmado reativa conta e libera acesso
- [x] `guardians-tree` expõe `inTrial`
- [x] `/subscriptions/me` indica trial ativo ou trial expirado para a UI

## Entrega verificavel

Responsável novo entra com acesso por 7 dias sem informar cartão/PIX; após o prazo a conta fica inativa e só consegue pagar.
