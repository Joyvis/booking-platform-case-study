# Arquitetura

[English](../architecture.md) · **Português** · [Voltar ao estudo de caso](README.md)

## Visão geral do sistema

```mermaid
flowchart LR
  Customer[Cliente<br/>página pública de agendamento] --> FE
  Owner[Dono e equipe<br/>painel] --> FE
  FE[Frontend Next.js] -->|cliente tipado gerado<br/>do contrato OpenAPI| BE
  BE[API NestJS<br/>CQRS + eventos de domínio] --> DB[(PostgreSQL)]
  BE --> WA[WhatsApp Business<br/>Platform]
  BE --> PAY[Stripe]
  BE --> ST[Armazenamento de arquivos]
  BE -.->|OpenTelemetry| OBS[Grafana]
  FE -.->|RUM e analytics| OBS
```

- **Um backend, um frontend, um banco.** Um monólito modular: as fronteiras vivem dentro do
  código, garantidas por regras e por lint, sem o custo de operar muitos serviços.
- **Multi-tenant.** Cada negócio é um tenant, com configuração, equipe, papéis e fuso horário
  próprios. Os dados são gravados em UTC e convertidos nas pontas com o fuso do tenant.
- **O backend é dono do comportamento.** Preços, totais, cálculo de fuso, validações e regras de
  reembolso são calculados uma vez, no backend. Endpoints que alteram estado devolvem o estado
  recalculado, então o frontend exibe e nunca recalcula.

## Contextos delimitados

```mermaid
flowchart TB
  tenancy[tenancy<br/>tenants, usuários, papéis, auth]
  catalog[catalog<br/>serviços, produtos, combos]
  scheduling[scheduling<br/>agenda da equipe, disponibilidade]
  commerce[commerce<br/>agendamentos, carrinhos, séries, reembolsos]
  payments[payments<br/>políticas de pagamento, provedor]
  subscription[subscription<br/>planos, ciclos, benefícios]
  packages[packages<br/>créditos do cliente]
  inventory[inventory<br/>razão de estoque]
  notifications[notifications<br/>confirmações e lembretes no WhatsApp]
  shop[shop<br/>vitrine pública, só leitura]

  catalog --> tenancy
  scheduling --> catalog
  commerce --> scheduling
  commerce --> payments
  commerce --> subscription
  commerce --> packages
  subscription --> payments
  packages --> payments
  shop --> scheduling
  shop --> subscription
  shop --> packages
  commerce -. SaleOrderConfirmed / Rescheduled / Cancelled .-> notifications
  commerce -. SaleOrderCompleted .-> inventory
  payments -. SubscriptionActivated .-> subscription
```

Setas contínuas são dependências de código; setas pontilhadas são eventos de domínio. Os
contextos de apoio (busca de endereço, geolocalização, armazenamento) e o núcleo `shared` ficaram
de fora para facilitar a leitura.

Regras que mantêm o mapa fiel:

- **Direção.** `tenancy` e `shared` ficam acima de todos. `shop` é um compositor só de leitura,
  na ponta: nada importa dele. `commerce` é o centro transacional.
- **Toda dependência nova é uma decisão.** Uma ligação nova entre contextos atualiza o mapa na
  mesma mudança; ciclos são expostos e resolvidos, nunca commitados.
- **Camadas anticorrupção.** Stripe, WhatsApp e armazenamento ficam atrás de interfaces de
  provedor, para que a instabilidade externa fique na borda, e cada provedor tem um stub para
  testes.
- **Linguagem ubíqua.** Um glossário compartilhado e um documento de domínio por capacidade
  (agendamentos, séries recorrentes, pacotes, assinaturas, estoque, notificações, papéis e
  permissões, políticas de pagamento) descrevem o comportamento antes de qualquer código.

## Contrato entre frontend e backend

```mermaid
flowchart LR
  C[Controllers e DTOs] -->|geram| O[openapi.json]
  O -->|gera| T[Tipos e cliente do frontend]
  O -->|verificação no CI| G{Contrato bate<br/>com o código?}
  G -->|não| F[Build falha]
```

- O contrato da API é gerado a partir do código do backend, nunca escrito à mão.
- O frontend gera seus tipos a partir desse contrato, então uma mudança incompatível quebra no
  build, não em produção.
- Cada operação declara os erros que pode devolver, e cada erro declarado é provado por um teste
  end-to-end.
