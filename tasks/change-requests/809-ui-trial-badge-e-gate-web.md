# Task 809 - UI web: badge Trial 7 dias e gate pós-trial

## Status

done

## Tipo

front

## Stacks envolvidos

- front-end

## Contrato

- guardians-tree (`inTrial`)
- `/subscriptions/me` (trial ativo/expirado)

## Modo de execucao

single-stack

## Slice vertical

- Slice 073 — `tasks/slices/073-trial-interno-responsavel-sem-pagamento.md`

## Objetivo

No admin, mostrar badge azul "Trial 7 dias" para responsáveis em trial (conta ativa). No SubscriptionGate, não prometer trial só no cartão; após fim do trial, informar que o período de teste acabou e pedir pagamento (cartão ou PIX).

## Dependências

- Task 808

## Contexto mínimo

- esta task
- `front-end/.../AdminUsers/index.tsx`
- `front-end/.../Admin/styles.module.css`
- `front-end/.../SubscriptionGate/`
- types admin/subscription

## Critérios de aceite

- [x] Lista de responsáveis: em trial → "Trial 7 dias" (azul); senão Ativo/Inativo pela conta
- [x] Modal do olho alinhado (mesma regra de trial se aplicável)
- [x] Hints de PIX/cartão no gate sem "PIX sem período grátis"
- [x] Mensagem explícita quando trial expirou
- [x] Cadastro de responsável não força checkout se trial já liberou acesso

## Entrega verificavel

Admin distingue trial; gate web cobre fim do teste e cobrança igual para PIX e cartão.
