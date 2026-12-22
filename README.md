# Booking & commerce platform for service businesses

**English** · [Português](pt/README.md)

A case study of a multi-tenant SaaS for appointment-based businesses (barbershops, beauty
studios, clinics), designed, built and operated end to end by one engineer working with AI
coding agents. The source code is private; this repository explains what was built, how, and
what it achieved.

## The problem

Small service businesses run on WhatsApp and spreadsheets. The owner confirms every booking by
hand, chases customers who forget, and loses revenue to no-shows. Stock, packages and
subscriptions live in notebooks, so nobody knows what a customer has already paid for.

## The solution

One platform with two faces:

- **A public booking page per business.** Customers see services, prices and real availability,
  then book, reschedule or cancel on their own.
- **A back office for the owner and staff.** Agenda, sales and checkout, combos, packages and
  subscriptions, payment policies, inventory driven by completed sales, and automated WhatsApp
  confirmations and reminders.

## Results

In the pilot with appointment-based businesses:

| | |
|---|---|
| No-shows | **20% fewer** |
| Owner time on spreadsheets and WhatsApp | **about 12 hours a week saved** |

## Scale of the system

| | |
|---|---|
| Bounded contexts (domain modules) | 13, plus shared and 3 scaffolds |
| HTTP API endpoints | 129, contract generated from code (OpenAPI) |
| Backend code | ~49k lines of TypeScript, 66 database migrations |
| Tests | 530+ test files (unit, integration, component), 52 end-to-end suites |
| History | 1,080+ commits, 930+ issues and pull requests |

## How it is built

- **Architecture:** domain-driven design with explicit bounded contexts and a context map,
  CQRS, event-driven integration between contexts, and an API contract that the frontend
  consumes as generated types. → [architecture.md](architecture.md)
- **Engineering process:** spec-driven development with AI agents. Every feature starts as a
  domain document, its open questions are resolved as recorded decisions, and only then is it
  split into issues that agents implement in parallel, merged only on green checks. Every
  acceptance criterion is traced to the tests that prove it (388 of 424 today), and
  non-functional requirements are verified by metrics or by executable guards in CI.
  → [engineering-process.md](engineering-process.md)
- **Data and metrics:** one definition per metric across the platform and each business, a
  north star of completed bookings per week, features shipped as hypotheses with success
  signals and kill/adjust thresholds, baselines before change, and a weekly, monthly and
  quarterly review rhythm. → [data-and-metrics.md](data-and-metrics.md)
- **Operations:** containerised deploy with CI/CD and environment promotion, OpenTelemetry
  traces and metrics in Grafana, product analytics, and backups with rehearsed restores.
  → [operations.md](operations.md)

## Stack

TypeScript · NestJS · MikroORM · PostgreSQL · Next.js · React · TanStack Query · Playwright ·
Vitest · Stripe · WhatsApp Business Platform · OpenTelemetry · Grafana · PostHog · Docker ·
Caddy · GitHub Actions

## About

Built by [Joyvis Santana](https://www.linkedin.com/in/joyvis), senior software engineer.
Questions about the design are welcome: open an issue or reach out on LinkedIn.
