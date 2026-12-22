# Architecture

**English** · [Português](pt/architecture.md) · [Back to the case study](README.md)

## System overview

```mermaid
flowchart LR
  Customer[Customer<br/>public booking page] --> FE
  Owner[Owner and staff<br/>back office] --> FE
  FE[Next.js frontend] -->|typed client generated<br/>from the OpenAPI contract| BE
  BE[NestJS API<br/>CQRS + domain events] --> DB[(PostgreSQL)]
  BE --> WA[WhatsApp Business<br/>Platform]
  BE --> PAY[Stripe]
  BE --> ST[Object storage]
  BE -.->|OpenTelemetry| OBS[Grafana]
  FE -.->|RUM and analytics| OBS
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
  tenancy[tenancy<br/>tenants, users, roles, auth]
  catalog[catalog<br/>services, products, combos]
  scheduling[scheduling<br/>staff schedules, availability]
  commerce[commerce<br/>bookings, carts, series, refunds]
  payments[payments<br/>payment policies, provider seam]
  subscription[subscription<br/>plans, cycles, entitlements]
  packages[packages<br/>customer credits]
  inventory[inventory<br/>stock ledger]
  notifications[notifications<br/>WhatsApp confirmations, reminders]
  shop[shop<br/>public storefront, read-only]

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
  C[Controllers and DTOs] -->|emit| O[openapi.json]
  O -->|generate| T[Frontend types and client]
  O -->|CI contract check| G{Spec matches code?}
  G -->|no| F[Build fails]
```

- The API contract is generated from the backend code, never written by hand.
- The frontend generates its types from that contract, so a breaking change fails at build
  time, not in production.
- Every operation declares the errors it can return, and each declared error is proven by an
  end-to-end test.
