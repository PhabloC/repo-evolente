# Task 813 - Login mobile só com a logo no topo

## Status

done

## Tipo

mobile

## Stacks envolvidos

- mobile

## Perfil do projeto

- stack web escolhida: front-end (React/Vite)
- mobile: sim

## Contrato

- nao se aplica

## Modo de execucao

single-stack

## Slice vertical

- Slice 002 - Autenticacao e recuperacao de senha
- `tasks/slices/002-autenticacao.md`

## Objetivo

Na tela de login do app mobile, remover o texto "Bem-vindo(a)!" e "Faça o login para continuar.", mantendo apenas a logo no topo (telefone e tablet).

## Escopo

- Remover copy de boas-vindas em `SignInScreen` (telefone e tablet)
- Preservar logo, formulário, CTAs (Criar conta, Falar com o suporte, Esqueci minha senha) e versão
- Publicar OTA de produção após a alteração

## Fora de escopo

- Front-end web
- Backend / OpenAPI
- Redesign do formulário ou ilustração

## Referencia de design system

### Stack de referencia visual

mobile

### Tipo de referencia visual

pedido direto + layout atual

### Fonte primaria visual

- Layout atual do login mobile (Task 812)

### Regra de aderencia visual

- Manter hierarquia visual da logo; sem substituir por outro headline

## Origem da solicitacao

Pedido direto após validação do OTA do botão de suporte: tirar o texto de boas-vindas e deixar só a logo.

## Comportamento esperado

- Login exibe a logo sem os textos de boas-vindas
- Demais elementos do login permanecem iguais

## Criterios de aceite

- [x] Textos "Bem-vindo(a)!" e "Faça o login para continuar." removidos no telefone e no tablet
- [x] Logo permanece visível
- [x] OTA de produção publicado (iOS e Android, runtime 1.0.6)

## Contexto mínimo

- `AGENTS.md`, `GUIDE.md`, `.agents/context-map.md`
- `tasks/000-index.md`
- este arquivo
- `tasks/slices/002-autenticacao.md`
- `mobile/src/features/auth/screens/SignInScreen.tsx`

## Contexto sob demanda

| Gatilho | Fonte | Decisão |
|---|---|---|
| Espaçamento do hero | `mobile/src/features/auth/screens/styles.ts` | ajustar se o vazio ficar excessivo |

## Orçamento de contexto

baixo — só UI do login mobile

## Estrategia de reducao

- Não reler requirements nem design-system completo

## Dependencias

- Task 812 — done (CTAs atuais do login)

## Resultado da execucao

- Hero do login (telefone e tablet) fica só com a logo.
- OTA produção republicado no runtime 1.0.6.

## Contexto utilizado

- Contexto mínimo + SignInScreen

## Handoff

- `.agents/state/handoffs/TASK-813.md`

## Arquivos alterados

- `mobile/src/features/auth/screens/SignInScreen.tsx`
- `tasks/change-requests/813-login-mobile-somente-logo.md`
- `tasks/slices/002-autenticacao.md`
- `tasks/000-index.md`

## Validacoes executadas

- Revisão visual do layout (logo sem copy)
- OTA iOS/Android publicados

## Pendencias pos-task

- Fechar o app duas vezes no device para aplicar o OTA

## Status final

done
