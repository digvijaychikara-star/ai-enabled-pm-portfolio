# Karmiq — QA and release readiness

[Back to Karmiq](README.md) · [Product and UX brief](product-and-ux.md)

## Delivery controls

- Owner prioritizes requirements and approves scope.
- Each story has acceptance criteria, an explicit status, dependencies, evidence and release state.
- AI-assisted changes are tested against a separate staging environment using synthetic fixtures. Production changes require a distinct review and approval.
- Verify observable outcomes rather than treating code generation or a passing build as release completion.
- Work within a limited development budget; preserve partial progress, do not repeat passed tests without new evidence, and stop when a safe or funded path is unavailable.

## Selected test evidence (December 2026)

| Capability | Recorded evidence | What is not proven |
| --- | --- | --- |
| Structured request lifecycle | Dec 26 isolated staging run: 121 application tests, 76 disposable PostgreSQL assertions and 6 synthetic browser checks reported passing. Staging acceptance recorded; unpublished candidate. | Production rollout, real customer behavior and release signoff |
| Named provider coverage | Dec 28 staging continuation: build/typecheck, 129 app tests, 18 coverage DB assertions and 76 prior request-regression assertions reported passing; mocked desktop/mobile fixture checks passed. | Verified full locality catalogue and actual hosted acceptance |
| Mobile chat rendering | Dec 29: four synthetic message types passed on a mobile fixture, no horizontal overflow and no attempted network mutations. | Actual hosted chat send and final appearance with external fonts |
| Concurrent request actions | Dec 29: disposable local PostgreSQL duplicate-submit and simultaneous accept/decline tests passed five grouped assertions, with one valid outcome and no duplicate effect in the tested cases. | Hosted concurrency and other completion/rating gates |
| Completion and rating eligibility | Dec 30: recovered actual staging function definitions and saved a local test harness; runner stopped before recording a test assertion. | Fresh completion-code and mutual-rating race acceptance; not a pass |

These are recorded AI-assisted staging/local test results, not independently audited production statistics. Counts refer to specific test suites and must not be added to claim a cumulative total.

## Acceptance and release gate

```mermaid
flowchart TD
    A[Story criteria and dependency review] --> B[Isolated build and synthetic tests]
    B --> C{Acceptance evidence complete?}
    C -->|No| D[Log blocker and continue safe work]
    D --> B
    C -->|Yes| E[Owner release review]
    E --> F{Explicit publication approval?}
    F -->|No| G[Remain staging-only]
    F -->|Yes| H[Release checklist and post-publish smoke]
```

Open launch gates include safe hosted test-account lifecycle/cleanup, coverage catalogue limitations, real-user verification, completion/rating validation, and matching the reviewed release candidate to the production build. No test should modify real user records for convenience.

## Portfolio evidence boundary

Private database schemas, staging URLs, credentials, personal records, raw logs, security finding details and production deployment access are not included. This is a product-management and AI-assisted implementation case study. All acceptance claims are limited to the environment and specific test conditions described.
