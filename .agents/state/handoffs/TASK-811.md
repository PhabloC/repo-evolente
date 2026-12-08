# Handoff - Task 811

## Task

- identificador: 811
- título: Iniciar trial de 7 dias no botão da tela de checkout
- tipo: shared
- modo de execução: cross-stack
- status final: done

## Slice vertical

- identificador: 073
- objetivo de negócio: a pessoa confirma o teste na tela de checkout; a contagem não começa no cadastro
- entrega verificável: aviso + botão "Iniciar o período de teste"

## Decisões preservadas

- decisão: `POST /subscriptions/trial` cria o trial interno; cadastro não chama mais isso
- motivo: o cliente precisa ver que está no teste e aceitar antes da contagem
- impacto: `trialAvailable=true` enquanto não houver assinatura; depois do clique, acesso por 7 dias

## Arquivos alterados

- `guardians.service.ts` / `guardians.module.ts`
- `subscriptions.service.ts` / controller / spec
- `contracts/openapi.yaml`
- `SubscriptionGate`, `RegisterGuardian`, `subscriptionService`, types
- Login: removido o atalho que pulava o checkout

## Validações executadas

- Jest subscriptions (rodar na sessão)
- Vitest RegisterGuardian + SubscriptionGate

## Pendências

- deploy backend + front juntos; o botão depende de `POST /subscriptions/trial`

## Próximo contexto recomendado

- não reabrir o fluxo Asaas de trialDays
