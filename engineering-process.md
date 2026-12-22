# Engineering process

**English** · [Português](pt/engineering-process.md) · [Back to the case study](README.md)

The product is built with AI coding agents working inside a spec-driven development (SDD)
process. The agents write most of the code; the process decides what they build, proves that
what they built matches the specification, and measures where the process itself leaks.

## From idea to production

```mermaid
flowchart LR
  I[Idea] --> D[Domain document<br/>requirements, model,<br/>acceptance criteria]
  D --> Q[Open questions<br/>resolved as<br/>recorded decisions]
  Q --> B[Issue breakdown<br/>sized, with dependencies]
  B --> W[Agents implement in<br/>parallel worktrees]
  W --> R[Two independent<br/>AI review rounds]
  R --> C{CI green?}
  C -->|yes| M[Merge]
  C -->|no| W
  M --> P[Promote to production]
```

Each step is a reusable agent skill with a defined input and output:

| Step | Skill | What it does |
|---|---|---|
| 1 | Domain doc | Turns a feature description into a draft spec, explores the code for touchpoints and moves every ambiguity into Open Questions |
| 2 | Solve gaps | Interviews the product owner one theme at a time; each answer becomes a numbered Decision |
| 3 | Create issues | Turns the breakdown into sized GitHub issues with acceptance criteria, dependencies and verification commands |
| 4 | Implement issue | Branches, implements to the acceptance criteria, runs the verification, opens a PR that maps each criterion to how it is met |
| 5 | Revise doc | Records a change to shipped behaviour as a numbered revision, never a silent rewrite |
| 6 | Implement feature | Drives a whole milestone: up to 3 issues in parallel worktrees, merges only on green checks, parks spec holes instead of guessing |
| — | Triage bug | Confirms a bug against the code, classifies it (code violates spec, spec gap, pure defect) and routes it into the spec before any fix |
| — | Initiative, roadmap | The layer above features: ideas that span product, marketing, legal and operations, with success signals |

The same flow runs on GitHub Issues and Projects here; it maps directly to Jira and
Confluence.

## Requirements traced to tests

Every functional requirement ends as acceptance criteria in its domain document, and every test
that proves one **cites it by id**. A generated **spec mirror** puts each criterion, quoted from
the spec, beside the tests that prove it.

```mermaid
flowchart LR
  AC["Acceptance criterion<br/>AC3: a booking cancelled before<br/>the reminder time never sends it"] --> T["Test cites it<br/>it('skips cancelled bookings (AC3)')"]
  T --> SM[Spec mirror<br/>generated page]
  SM --> CK{Every criterion<br/>proven?}
  CK -->|no| F[Commit hook and CI fail]
```

| Pilot scope (current) | |
|---|---|
| Acceptance criteria and journeys in scope | 424 |
| Proven by a citing test | 388 (92%) |
| Domain documents fully enforced in CI | 4 of 9 |
| Test files read | 665 |

- A test that cites an id the spec does not define fails the build.
- In an enforced document, an unproven criterion fails the build. Documents not yet enforced sit
  on a list that can only shrink.
- End-to-end journeys count only when proven at the layer the spec declares (browser journeys in
  Playwright, API journeys in backend end-to-end tests).
- A bug fix names the test that reproduces it, and the PR shows that test red on the old code
  and green on the fix.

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

Before a PR opens, two reviewer agents running on different models review the same diff in
parallel, without seeing each other's findings. Each checks the acceptance criteria and the
repository rules, and classifies every finding as **blocking** or **non-blocking**. Blocking
findings are fixed and both rounds run again, up to 3 times before escalating to a human.
Non-blocking findings are recorded in the PR and never gate the merge.

## Measuring the process

The process is measured like the product. Four counts decide where process work goes next:

1. **Escapes:** defects found after the PR merged, each traced to the PR it escaped from.
2. **Blocking review findings per PR.**
3. **Parks:** work an agent stopped instead of guessing, with the reason.
4. **Promotion failures by cause.**

Each PR also records the size of the issue it implements, so the data shows whether larger
issues bring more defects before a size limit becomes a rule.
