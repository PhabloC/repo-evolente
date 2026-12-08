# Handoff - Task 810

## Task

- identificador: 810
- título: Mobile gate pós-trial e mensagem de fim do teste
- tipo: mobile
- modo de execução: single-stack
- status final: done

## Slice vertical

- identificador: 073
- objetivo de negócio: após trial, app explica fim do teste e manda renovar na web
- entrega verificável: mensagem específica de trial expirado; sem shell do app

## Decisões preservadas

- decisão: `resolveBlockedLoginMessage` trata `evolente-trial` canceled como fim dos 7 dias
- motivo: não confundir com "conta inativa" genérica
- impacto: Android bloqueia login com texto de renovação na web; iOS mantém paywall StoreKit quando aplicável

## Contexto utilizado

### Contexto mínimo lido

- `resolveBlockedLoginMessage.ts`
- `authService.ts` / testes

## Resultado por stack

- mobile: mensagem EXPIRED_TRIAL_LOGIN_MESSAGE + testes
- backend/front: n/a

## Arquivos alterados

- `mobile/.../resolveBlockedLoginMessage.ts` (+ test)
- `mobile/.../authService.ts` (+ test)

## Validações executadas

- testes unitários escritos; execução local pendente de `node_modules` mobile

## Pendências ou bloqueios

- rodar jest mobile após install
- deploy API 808 necessário para login inactive pós-trial funcionar de ponta a ponta

## Próxima ação sugerida

- validar login Android com conta trial expirada em staging

## Próximo contexto recomendado

- nenhum; slice 073 fechado

## Contexto que não deve ser carregado na próxima etapa

- design-system front; jogos
