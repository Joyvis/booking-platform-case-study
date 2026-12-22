# Operations

**English** · [Português](pt/operations.md) · [Back to the case study](README.md)

Sized for the stage of the business: a fixed-size production host that cannot run up a surprise
bill, with the delivery pipeline, observability and recovery of a larger system.

## Production

```mermaid
flowchart LR
  U[Users] --> CF[Cloudflare<br/>DDoS, WAF, cache]
  CF --> CA[Caddy<br/>TLS, reverse proxy]
  subgraph Host[Fixed-size cloud host · Docker Compose]
    CA --> FE[Frontend]
    CA --> BE[Backend API]
    BE --> DB[(PostgreSQL)]
    AL[Grafana Alloy]
  end
  BE -.->|traces and metrics| AL
  AL -.-> GR[Grafana]
  FE -.->|real-user monitoring| GR
  FE -.->|product analytics| PH[PostHog]
  DB -->|daily dump| S3[(Object storage)]
```

- **Fixed size on purpose.** No autoscaling: volumetric attacks stop at the edge, and per-IP rate
  limits protect the API, with stricter caps on public endpoints. A traffic spike cannot become
  a cost spike.
- **Fail closed at boot.** The backend refuses to start without its security secrets, or with a
  placeholder or test payment provider configured in production.

## From commit to production

```mermaid
flowchart LR
  PR[Pull request] --> CI[CI checks]
  CI --> MG[Merge to main]
  MG --> IMG[Image built and<br/>published per commit]
  IMG --> PRO[Promote<br/>frontend + backend pair]
  PRO --> J{Full suites and<br/>browser journeys<br/>on the promoted images}
  J -->|green| DEP[Deploy by commit SHA]
  J -->|red| EV[Failure evidence<br/>saved for diagnosis]
```

**Every pull request** runs, among other checks: lint and formatting, the build, unit tests
selected by what the change affects, the API contract check, the spec mirror, the error-contract
ratchet, a migration guard, a dependency audit and a check that the issue's file paths and
commands still exist.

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
