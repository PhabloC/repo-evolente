# Task 807 - Alinhar status da conta na lista de responsáveis do admin web

## Status

done

## Tipo

front

## Stacks envolvidos

- front-end

## Perfil do projeto

- stack web escolhida: front-end (React/Vite)
- mobile: sim

## Contrato

- N/A (sem mudança de contrato; reutiliza `AdminUser.status` já retornado em `guardian`)

## Modo de execucao

single-stack

## Slice vertical

- Slice 072 — `tasks/slices/072-gestao-operacional-usuarios-master.md`

## Objetivo

Na aba Pacientes/Responsáveis do admin master, o badge e o filtro "Ativo/Inativo" devem refletir o status da conta (`users.status` / `guardian.status`), igual ao modal do olho — e não `subscriptionActive`.

## Dependências

- Task 611 — done
- Task 801 — done

## Contexto mínimo

- esta task
- `front-end/evolente-front/src/pages/Main/AdminUsers/index.tsx`
- `front-end/evolente-front/src/pages/Main/AdminUsers/index.test.tsx`
- `front-end/evolente-front/src/types/admin.ts`

## Contexto sob demanda

| Gatilho | Fonte | Uso |
|---|---|---|
| Confirmar origem de `subscriptionActive` | `backend/evolente-back/src/modules/admin/admin.service.ts` | só se precisar validar semântica; sem mudança de API |

## Orçamento de contexto

- baixo
- estrategia de reducao: alterar apenas badge/filtro da aba Pacientes e teste correspondente

## Fora de escopo

- mudar cálculo de `subscriptionActive` no backend
- badge separado de assinatura
- mobile

## Critérios de aceite

- [x] Lista de responsáveis mostra Ativo/Inativo com base em `guardian.status`
- [x] Filtro Ativo/Inativo da aba Pacientes filtra por `guardian.status`
- [x] Modal do olho continua mostrando `user.status` (já alinhado)
- [x] Conta `active` sem assinatura aparece como Ativo na lista
- [x] Teste cobre o caso `status=active` + `subscriptionActive=false`

## Entrega verificavel

Responsável com conta ativa e sem assinatura aparece como **Ativo** na lista e no modal do olho.
