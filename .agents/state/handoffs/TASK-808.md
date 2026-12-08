# Handoff - Task 808

## Task

- identificador: 808
- título: API trial interno de 7 dias do responsável sem pagamento
- tipo: back
- modo de execução: single-stack
- status final: done

## Slice vertical

- identificador: 073
- objetivo de negócio: trial de 7 dias sem pagamento antecipado
- entrega verificável: cadastro libera trial interno; pós-expiry inativa e checkout sem trialDays

## Decisões preservadas

- decisão: trial interno `provider=evolente-trial` no cadastro, sem Asaas
- motivo: cliente não quer dados de pagamento para ativar o trial; PIX também tem trial
- impacto: checkout Asaas só após expiry; Apple IAP pode substituir trial aberto

## Contexto utilizado

### Contexto mínimo lido

- `tasks/change-requests/808-api-trial-interno-responsavel-sem-pagamento.md`
- `backend/.../subscriptions.service.ts`
- `backend/.../guardians.service.ts`
- `backend/.../auth.service.ts`
- `backend/.../admin.service.ts`
- `contracts/openapi.yaml`

### Contexto sob demanda carregado

| Fonte | Gatilho | Uso |
|---|---|---|
| `contracts/openapi.yaml` | campos `inTrial` | documentar `/subscriptions/me` e guardians-tree |

### Contexto evitado

| Fonte | Motivo |
|---|---|
| design-system | não UI |
| mobile shell completo | só auth message na 810 |

## Resultado por stack

- backend: trial no register, expiry→inactive, checkout sem trialDays, `inTrial`/`trialExpired` nas APIs
- front-end: n/a nesta task
- mobile: n/a nesta task

## Arquivos alterados

- `backend/evolente-back/src/modules/subscriptions/subscriptions.service.ts`
- `backend/evolente-back/src/modules/subscriptions/subscriptions.service.spec.ts`
- `backend/evolente-back/src/modules/guardians/guardians.service.ts`
- `backend/evolente-back/src/modules/auth/auth.service.ts`
- `backend/evolente-back/src/modules/admin/admin.service.ts`
- `backend/evolente-back/src/modules/users/users.service.ts`
- `contracts/openapi.yaml`

## Validações executadas

- validação: specs Jest atualizados (trial interno + pós-trial cartão/PIX); execução local pendente de `npm install` no backend

## Pendências ou bloqueios

- rodar `npm test -- subscriptions.service.spec.ts` após deps no backend
- deploy backend para ambiente real

## Próxima ação sugerida

- validar em staging: cadastro → 7 dias → expiry → login checkout

## Próximo contexto recomendado

- handoffs 809/810 já cobrem UI/mobile

## Contexto que não deve ser carregado na próxima etapa

- jogos/biblioteca/design-system mobile completo
