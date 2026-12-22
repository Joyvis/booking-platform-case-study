# Engineering process

**English** · [Português](pt/engineering-process.md) · [Back to the case study](README.md)

The product is built with AI coding agents working inside a spec-driven development (SDD)
process. The agents write most of the code; the process decides what they build, proves that
what they built matches the specification, and measures where the process itself leaks.

## From idea to production

```mermaid
flowchart TB
  I["&nbsp;&nbsp;Idea&nbsp;&nbsp;"] --> D["&nbsp;&nbsp;Domain document&nbsp;&nbsp;"]
  D --> Q["&nbsp;&nbsp;Questions become decisions&nbsp;&nbsp;"]
  Q --> B["&nbsp;&nbsp;Sized issues&nbsp;&nbsp;"]
  B --> W["&nbsp;&nbsp;Agents implement&nbsp;&nbsp;"]
  W --> R["&nbsp;&nbsp;Two AI reviews&nbsp;&nbsp;"]
  R --> C{"&nbsp;&nbsp;CI green?&nbsp;&nbsp;"}
  C -->|yes| M["&nbsp;&nbsp;Merge&nbsp;&nbsp;"]
  C -->|no| W
  M --> P["&nbsp;&nbsp;Promote to production&nbsp;&nbsp;"]
```

Each stage has a defined input and output. A feature starts as a domain document, every
ambiguity becomes a question answered by the product owner and recorded as a decision, and only
then is the work split into sized issues with acceptance criteria. Agents implement those issues,
and when the spec has a gap they stop and ask instead of guessing. Bugs are routed back into the
spec before they are fixed, and changes to shipped behaviour are recorded as revisions, never as
silent rewrites. Above features, initiatives and a roadmap connect product, marketing, legal and
operations.

The same flow runs on GitHub Issues and Projects here; it maps directly to Jira and
Confluence.

## Requirements traced to tests

Every functional requirement ends as acceptance criteria in its domain document, and every test
that proves one **cites it by id**. A generated **spec mirror** puts each criterion, quoted from
the spec, beside the tests that prove it.

```mermaid
flowchart LR
  AC["&nbsp;&nbsp;Criterion AC3 in the spec&nbsp;&nbsp;"] --> T["&nbsp;&nbsp;Test title cites AC3&nbsp;&nbsp;"]
  T --> SM["&nbsp;&nbsp;Spec mirror&nbsp;&nbsp;"]
  SM --> CK{"&nbsp;&nbsp;All proven?&nbsp;&nbsp;"}
  CK -->|no| F["&nbsp;&nbsp;CI fails&nbsp;&nbsp;"]
```

| Pilot scope (current) | |
|---|---|
| Acceptance criteria and journeys in scope | 424 |
| Proven by a citing test | 388 (92%) |
| Domain documents fully enforced in CI | 4 of 9 |
| Test files read | 665 |

The build fails when a criterion is left unproven, and the share of the spec under that rule only
grows. A bug fix comes with the test that reproduces it.

## Non-functional requirements with a number

Non-functional requirements are written as **quality attribute scenarios**, tied to the
functional requirement they qualify: *when [stimulus] occurs, under [condition], the system
must [response] within [measure]*. Every number has a source (a measured baseline, a
go-to-market expectation or a confirmed target); an unsourced number stays an open question.

They come in two classes, each with its own verifier:

| Class | Examples | Verified by |
|---|---|---|
| Runtime | Latency, availability, scale during a campaign | A metric and an alert |
| Development time | Module boundaries, single ownership, swapping a provider | An executable guard in CI (lint boundary rules, architecture tests) |

Example: *when the billing provider must change, the swap touches one adapter module and zero
consumers*, verified by a lint rule on the billing boundary. Because the guard and the decision
travel together, changing the requirement forces changing the guard in the same PR.

## Review by independent agents

Before a PR opens, two independent reviewer agents check the same change against the acceptance
criteria and the repository rules, without seeing each other's findings. Blocking findings are
fixed before the merge; anything the agents cannot settle goes to a person.

## Measuring the process

The process is measured like the product. Four counts decide where process work goes next:

1. **Escapes:** defects found after the PR merged, each traced to the PR it escaped from.
2. **Blocking review findings per PR.**
3. **Parks:** work an agent stopped instead of guessing, with the reason.
4. **Promotion failures by cause.**

Each PR also records the size of the issue it implements, so the data shows whether larger
issues bring more defects before a size limit becomes a rule.
