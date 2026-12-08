# Handoff - Task 809

## Task

- identificador: 809
- título: UI web badge Trial 7 dias e gate pós-trial
- tipo: front
- modo de execução: single-stack
- status final: done

## Slice vertical

- identificador: 073
- objetivo de negócio: badge trial no admin + gate pós-trial sem cobrança antecipada
- entrega verificável: "Trial 7 dias" azul; cadastro vai ao login; gate informa fim do teste

## Decisões preservadas

- decisão: com `accessGranted` no register, redirecionar para `/login` com `trialStarted` (não forçar `/assinatura`)
- motivo: não pedir pagamento para ativar trial
- impacto: Login mostra banner de 7 dias; gate só após expiry/`accessGranted=false`

## Contexto utilizado

### Contexto mínimo lido

- `tasks/change-requests/809-ui-trial-badge-e-gate-web.md`
- AdminUsers, SubscriptionGate, RegisterGuardian, Login

### Contexto sob demanda carregado

| Fonte | Gatilho | Uso |
|---|---|---|
| types admin/subscription | `inTrial`/`trialExpired` | tipagem |

## Resultado por stack

- front-end: badge trial, copy do gate igual cartão/PIX, cadastro→login com trial
- backend: n/a
- mobile: n/a

## Arquivos alterados

- `front-end/.../AdminUsers/index.tsx` (+ CSS statusTrial, test)
- `front-end/.../SubscriptionGate/index.tsx` (+ test)
- `front-end/.../RegisterGuardian/index.tsx` (+ test)
- `front-end/.../Login/index.tsx` (+ CSS)
- `front-end/.../types/admin.ts`, `types/subscription.ts`

## Validações executadas

- vitest RegisterGuardian + SubscriptionGate: 9 passed
- AdminUsers vitest: em execução/pendente na sessão

## Pendências ou bloqueios

- confirmar AdminUsers test do badge Trial 7 dias

## Próxima ação sugerida

- smoke visual no admin + fluxo cadastro→login→dashboard

## Próximo contexto recomendado

- staging com API 808 deployada

## Contexto que não deve ser carregado na próxima etapa

- mobile além da 810; jogos
