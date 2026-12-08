# Slice 073 - Trial interno do responsável sem pagamento antecipado

## Status

done

## Objetivo de negocio

Oferecer 7 dias de teste ao responsável sem coletar dados de pagamento no início. Cartão e PIX só entram depois do trial. Ao terminar, a conta é inativada e a pessoa é direcionada ao checkout com aviso de fim do período de teste. No admin, contas em trial aparecem com a tag "Trial 7 dias".

## Entrega verificavel

- Cadastro de responsável não cobra e não inicia a contagem.
- Na tela de checkout, o responsável vê o aviso do teste grátis e o botão "Iniciar o período de teste".
- O clique inicia os 7 dias e libera o acesso, sem cartão ou PIX.
- PIX e cartão só são pedidos após o trial.
- Fim do trial: assinatura de trial encerrada, acesso revogado, conta `inactive`, gate de checkout com mensagem de fim do teste.
- Login após o trial permite chegar ao checkout (sem liberar o app).
- Admin lista responsáveis em trial com badge azul "Trial 7 dias".

## Fora de escopo

- Trial para profissional
- Mudança de preços

## Regra mobile iOS

- O trial de 7 dias é o mesmo trial interno da API; o botão inicial não abre StoreKit.
- Após a expiração, o próximo login abre o gate de assinatura.
- StoreKit só é acionado pelo botão "Assinar plano".

## Perfil do projeto

- stack web escolhida: front-end (React/Vite)
- mobile: sim

## Stacks envolvidas

- backend
- front-end
- mobile

## Contrato

- `contracts/openapi.yaml` — status de assinatura / guardians-tree (campos de trial)

## Tasks relacionadas

- Task 808 — backend trial interno
- Task 809 — admin badge + gate web
- Task 810 — gate mobile / mensagens de trial expirado
- Task 811 — início do trial no botão da tela de checkout
- Task 812 — trial interno no iOS e StoreKit somente pós-expiração

## Contexto mínimo

- este slice
- `backend/.../subscriptions.service.ts`
- `backend/.../guardians.service.ts`
- `front-end/.../AdminUsers`
- `front-end/.../SubscriptionGate`

## Contexto sob demanda

| Gatilho | Fonte |
|---|---|
| OpenAPI | `contracts/openapi.yaml` |
| Mobile gate | `mobile/evolente-app/src/routes/RootNavigator.tsx` e auth login |

## Orçamento de contexto

- médio
- fatiar por stack; não carregar jogos/biblioteca

## Risco de contexto

- médio: auth + subscriptions + admin + gate web/mobile
