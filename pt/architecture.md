# Arquitetura

[English](../architecture.md) · **Português** · [Voltar ao estudo de caso](README.md)

## Visão geral do sistema

```mermaid
flowchart LR
  C["&nbsp;&nbsp;Clientes&nbsp;&nbsp;"] --> FE["&nbsp;&nbsp;Next.js frontend&nbsp;&nbsp;"]
  O["&nbsp;&nbsp;Dono e equipe&nbsp;&nbsp;"] --> FE
  FE -->|cliente tipado| BE["&nbsp;&nbsp;NestJS API&nbsp;&nbsp;"]
  BE --> DB[(PostgreSQL)]
  BE --> WA["&nbsp;&nbsp;WhatsApp&nbsp;&nbsp;"]
  BE --> PAY["&nbsp;&nbsp;Stripe&nbsp;&nbsp;"]
  BE --> ST["&nbsp;&nbsp;Arquivos&nbsp;&nbsp;"]
  BE -.->|telemetria| OBS["&nbsp;&nbsp;Grafana&nbsp;&nbsp;"]
  FE -.->|telemetria| OBS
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
  commerce -. eventos de agendamento .-> notifications
  commerce -. venda concluída .-> inventory
  payments -. assinatura ativada .-> subscription
```

| Contexto | Responsável por |
|---|---|
| tenancy | Negócios, usuários, papéis, autenticação |
| catalog | Serviços, produtos, combos |
| scheduling | Agenda da equipe, disponibilidade |
| commerce | Agendamentos, carrinhos, séries recorrentes, reembolsos |
| payments | Políticas de pagamento, interface de provedor |
| subscription | Planos, ciclos de cobrança, benefícios |
| packages | Créditos do cliente |
| inventory | Razão de estoque atualizado pelas vendas concluídas |
| notifications | Confirmações e lembretes no WhatsApp |
| shop | Vitrine pública, só leitura |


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
  C["&nbsp;&nbsp;Código do backend&nbsp;&nbsp;"] -->|gera| O["&nbsp;&nbsp;openapi.json&nbsp;&nbsp;"]
  O -->|gera| T["&nbsp;&nbsp;Tipos do frontend&nbsp;&nbsp;"]
  O --> G{"&nbsp;&nbsp;Bate com o código?&nbsp;&nbsp;"}
  G -->|no| F["&nbsp;&nbsp;CI falha&nbsp;&nbsp;"]
```

- O contrato da API é gerado a partir do código do backend, nunca escrito à mão.
- O frontend gera seus tipos a partir desse contrato, então uma mudança incompatível quebra no
  build, não em produção.
- Cada operação declara os erros que pode devolver, e cada erro declarado é provado por um teste
  end-to-end.
