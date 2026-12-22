# Data and metrics

**English** · [Português](pt/data-and-metrics.md) · [Back to the case study](README.md)

Every product, marketing and investment decision is tied to a metric and a goal, so the mood of
the moment never decides alone. Features are treated as hypotheses: they ship with a success
signal and a deadline, and the data decides whether they continue, change or stop.

## One definition per metric

A **metric dictionary** is the single home of every business metric: id, formula, level and
data source. Dashboards, reviews and landing-page claims refer to a metric by its id and never
restate the formula. A metric that cannot produce data yet is listed as "joins later", never
given an empty formula.

Most metrics have two readings, the platform over its businesses and each business over its
customers:

| Metric | Platform reading | Business reading |
|---|---|---|
| `active` | Businesses with a booking created or completed in the week | Customers with a booking created or completed in the week |
| `retention` | % of last month's active businesses still active this month | % of customers who come back within each service's natural return interval |
| `activation` | A business's first completed booking with a real customer | A customer's first completed visit |

**North star:** completed bookings per week. It measures the value delivered to businesses and
their customers, not sign-ups or page views.

## From idea to measured outcome

```mermaid
flowchart TB
  H["&nbsp;&nbsp;Hypothesis with metric and deadline&nbsp;&nbsp;"] --> S["&nbsp;&nbsp;Success signals and thresholds&nbsp;&nbsp;"]
  S --> B["&nbsp;&nbsp;Baseline before the change&nbsp;&nbsp;"]
  B --> SH["&nbsp;&nbsp;Ship&nbsp;&nbsp;"]
  SH --> M["&nbsp;&nbsp;Measure: analytics and database&nbsp;&nbsp;"]
  M --> R{"&nbsp;&nbsp;Review&nbsp;&nbsp;"}
  R -->|on target| C["&nbsp;&nbsp;Continue&nbsp;&nbsp;"]
  R -->|partly| A["&nbsp;&nbsp;Adjust&nbsp;&nbsp;"]
  R -->|off target| X["&nbsp;&nbsp;Stop&nbsp;&nbsp;"]
```

- **Success signals with numbers.** Each initiative declares its primary signal, funnel
  targets, guardrails and a kill/adjust rule. Example from the launch plan: sign-up completion
  of at least 80%, activation of at least 40% within 30 days, and any acquisition channel with
  activation below 20% is paused until its funnel is fixed.
- **Baselines before change.** In the pilots, the baseline is recorded before the product goes
  in, so the before and after can be proved. That is how the 20% drop in no-shows is measured.
- **Two sources of truth.** Funnels and behaviour come from product analytics (PostHog, with
  per-channel campaign tags); backend truths such as sign-ups, activations and completed
  bookings come from database counts.
- **Missing data is said, never filled.** An estimate is never shown as data; when an estimate
  is useful it is labelled as one, with its basis.

## Operating rhythm

| Cadence | Delivers | Can lead to |
|---|---|---|
| Weekly | Dashboard refreshed: 3 highlights, 1 alert, 1 recommendation | Small course corrections |
| Monthly | Competitor report and a review of every shipped item against its hypothesis | Continue, adjust or stop; roadmap reorder |
| Quarterly | Strategy review: where to double down, where to stop | Strategy revision |

Every recommendation has five parts: the proposed decision, the supporting data with source
and date, the alternatives considered, the cost of being wrong and how to revert, and the
success metric with its deadline. Decisions taken on intuition are allowed, and recorded as
hypotheses that the next review checks.
