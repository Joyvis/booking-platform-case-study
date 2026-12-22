# Architecture

**English** · [Português](pt/architecture.md) · [Back to the case study](README.md)

## System overview

```mermaid
flowchart LR
  C["&nbsp;&nbsp;Customers&nbsp;&nbsp;"] --> FE["&nbsp;&nbsp;Next.js frontend&nbsp;&nbsp;"]
  O["&nbsp;&nbsp;Owners and staff&nbsp;&nbsp;"] --> FE
  FE -->|typed client| BE["&nbsp;&nbsp;NestJS API&nbsp;&nbsp;"]
  BE --> DB[(PostgreSQL)]
  BE --> WA["&nbsp;&nbsp;WhatsApp&nbsp;&nbsp;"]
  BE --> PAY["&nbsp;&nbsp;Stripe&nbsp;&nbsp;"]
  BE --> ST["&nbsp;&nbsp;File storage&nbsp;&nbsp;"]
  BE -.->|telemetry| OBS["&nbsp;&nbsp;Grafana&nbsp;&nbsp;"]
  FE -.->|telemetry| OBS
```

- **One backend, one frontend, one database.** A modular monolith: the boundaries live inside
  the code, enforced by rules and lint guards, without the cost of running many services.
- **Multi-tenant.** Every business is a tenant with its own configuration, staff, roles and
  time zone. Data is stored in UTC and converted at the edges with the tenant's time zone.
- **The backend owns behaviour.** Prices, totals, time-zone math, validation and refund rules
  are computed once, in the backend. Mutating endpoints return the recomputed state, so the
  frontend renders and never recalculates.

## Bounded contexts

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
  commerce -. booking events .-> notifications
  commerce -. sale completed .-> inventory
  payments -. subscription activated .-> subscription
```

| Context | Owns |
|---|---|
| tenancy | Businesses, users, roles, authentication |
| catalog | Services, products, combos |
| scheduling | Staff schedules, availability |
| commerce | Bookings, carts, recurring series, refunds |
| payments | Payment policies, provider interface |
| subscription | Plans, billing cycles, entitlements |
| packages | Customer credits |
| inventory | Stock ledger driven by completed sales |
| notifications | WhatsApp confirmations and reminders |
| shop | Public storefront, read-only |


Solid arrows are code dependencies; dotted arrows are domain events. Supporting contexts
(address lookup, geocoding, storage) and the `shared` kernel are left out for clarity.

Rules that keep the map honest:

- **Direction.** `tenancy` and `shared` are upstream of everything. `shop` is a read-only
  composer downstream: nothing imports from it. `commerce` is the transactional hub.
- **Every new dependency is a decision.** A new edge between contexts updates the context map in
  the same change; cycles are surfaced and resolved, never committed.
- **Anti-corruption layers.** Stripe, WhatsApp and storage sit behind provider interfaces, so
  external volatility stays at the edge and each provider has a stub for tests.
- **Ubiquitous language.** A shared glossary and one domain document per capability (bookings,
  recurring series, packages, subscriptions, inventory, notifications, roles and permissions,
  payment policies) describe the behaviour before any code is written.

## Contract between frontend and backend

```mermaid
flowchart LR
  C["&nbsp;&nbsp;Backend code&nbsp;&nbsp;"] -->|emits| O["&nbsp;&nbsp;openapi.json&nbsp;&nbsp;"]
  O -->|generates| T["&nbsp;&nbsp;Frontend types&nbsp;&nbsp;"]
  O --> G{"&nbsp;&nbsp;Matches code?&nbsp;&nbsp;"}
  G -->|no| F["&nbsp;&nbsp;CI fails&nbsp;&nbsp;"]
```

- The API contract is generated from the backend code, never written by hand.
- The frontend generates its types from that contract, so a breaking change fails at build
  time, not in production.
- Every operation declares the errors it can return, and each declared error is proven by an
  end-to-end test.
