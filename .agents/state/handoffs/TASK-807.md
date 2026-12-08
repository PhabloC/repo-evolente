# Handoff — Task 807

## Task

- `tasks/change-requests/807-alinhar-status-conta-lista-responsaveis-admin-web.md`
- Slice 072 — `tasks/slices/072-gestao-operacional-usuarios-master.md`
- Status final: done

## Decisões

- Badge e filtro da aba Pacientes passam a usar `guardian.guardian.status` (`users.status`), não `subscriptionActive`.
- `subscriptionActive` continua no payload da API, mas não governa mais o selo "Ativo/Inativo" dessa lista.
- Modal do olho já usava `user.status`; nenhuma mudança necessária lá.

## Contexto lido

- AdminUsers `index.tsx` / `index.test.tsx`
- `admin.service.ts` (confirmação de `subscriptionActive`)
- Sem design-system / openapi nesta execução

## Arquivos alterados

- `front-end/evolente-front/src/pages/Main/AdminUsers/index.tsx`
- `front-end/evolente-front/src/pages/Main/AdminUsers/index.test.tsx`
- `tasks/change-requests/807-alinhar-status-conta-lista-responsaveis-admin-web.md`
- `tasks/000-index.md`

## Validações

- ReadLints: sem erros nos arquivos alterados
- Testes Vitest: pendentes de `node_modules` local (install em andamento ou indisponível no momento da escrita)

## Pendências

- Rodar `npx vitest run src/pages/Main/AdminUsers/index.test.tsx` no front-end após instalar deps
- Opcional futuro: badge separado de assinatura se o PO quiser ver conta vs plano na mesma linha

## Próximo contexto recomendado

- Não carregar backend/mobile para esta correção
- Se validar visualmente: admin → Pacientes → Eliane/Kelly/Natália devem aparecer Ativo
