# Operations

**English** · [Português](pt/operations.md) · [Back to the case study](README.md)

Sized for the stage of the business: a fixed-size production host that cannot run up a surprise
bill, with the delivery pipeline, observability and recovery of a larger system.

## Production

```mermaid
flowchart LR
  U["&nbsp;&nbsp;Users&nbsp;&nbsp;"] --> CF["&nbsp;&nbsp;Cloudflare&nbsp;&nbsp;"]
  CF --> CA["&nbsp;&nbsp;Caddy&nbsp;&nbsp;"]
  subgraph Host["&nbsp;&nbsp;Fixed-size host&nbsp;&nbsp;"]
    CA --> FE["&nbsp;&nbsp;Frontend&nbsp;&nbsp;"]
    CA --> BE["&nbsp;&nbsp;Backend API&nbsp;&nbsp;"]
    BE --> DB[(PostgreSQL)]
    AL["&nbsp;&nbsp;Grafana Alloy&nbsp;&nbsp;"]
  end
  BE -.->|telemetry| AL
  AL -.-> GR["&nbsp;&nbsp;Grafana&nbsp;&nbsp;"]
  FE -.->|RUM| GR
  FE -.->|analytics| PH["&nbsp;&nbsp;PostHog&nbsp;&nbsp;"]
  DB -->|daily dump| S3[(Backups)]
```

- **Fixed size on purpose.** No autoscaling: volumetric attacks stop at the edge, and per-IP rate
  limits protect the API, with stricter caps on public endpoints. A traffic spike cannot become
  a cost spike.
- **Fail closed at boot.** The backend refuses to start without its security secrets, or with a
  placeholder or test payment provider configured in production.

## From commit to production

```mermaid
flowchart TB
  PR["&nbsp;&nbsp;Pull request&nbsp;&nbsp;"] --> CI["&nbsp;&nbsp;CI checks&nbsp;&nbsp;"]
  CI --> MG["&nbsp;&nbsp;Merge to main&nbsp;&nbsp;"]
  MG --> IMG["&nbsp;&nbsp;Image per commit&nbsp;&nbsp;"]
  IMG --> PRO["&nbsp;&nbsp;Promote a frontend + backend pair&nbsp;&nbsp;"]
  PRO --> J{"&nbsp;&nbsp;Full suites and browser journeys&nbsp;&nbsp;"}
  J -->|green| DEP["&nbsp;&nbsp;Deploy by commit SHA&nbsp;&nbsp;"]
  J -->|red| EV["&nbsp;&nbsp;Failure evidence saved&nbsp;&nbsp;"]
```

**Every pull request** runs lint, the build, the tests the change affects, the API contract
check and the spec mirror, among other guards.

**Promotion** takes a specific pair of frontend and backend commits, starts the stack from those
exact images and runs the frontend, backend and API suites plus the browser journeys before
anything reaches production. Deploys go by commit SHA, never by "latest".

**Migrations are rollback-safe.** A rollback re-deploys the previous image and never reverts a
migration, so every migration must keep the previous image working: add before use, stop using
before removing, never rename in place.

## Observability

- **Backend:** OpenTelemetry traces and metrics (HTTP, Express and PostgreSQL instrumentation),
  shipped through Grafana Alloy.
- **Frontend:** real-user monitoring with Grafana Faro and product analytics with PostHog.
- **Alerts:** few and actionable — cost over budget, error spike, failed health check.

## Backup and recovery

- A daily database dump streams straight to object storage, written by a credential that can
  write backups but cannot read or list them. A host snapshot runs every day as a second layer.
- **Restores are rehearsed**, not assumed: a script restores a dump into a throwaway database and
  checks it.
- The schedule lives in the repository; every deploy puts it back exactly as written.

## Runbooks

Written procedures for backup and restore, frontend deploys, migration rehearsals and onboarding
a new business, including a validated data template for importing a shop's services, staff and
schedules.
