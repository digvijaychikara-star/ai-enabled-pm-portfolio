# 03 · Delivery Risk Agent

**Status: In development · walkthrough pending**

[Back to portfolio](../../README.md)

## The delivery problem

Routine status reports can hide the few threats that matter: a critical dependency slipping, insufficient QA capacity, or unplanned scope displacing a must-have commitment.

## Intended workflow

```mermaid
flowchart LR
    A[Sprint commitments] --> D[Agent assesses evidence]
    B[Dependency forecasts] --> D
    C[QA capacity and urgent scope] --> D
    D --> E{Intervention needed?}
    E -->|Yes| F[Ranked decision brief]
    E -->|No| G[No intervention needed]
    F --> H[PM chooses recovery action]
```

The agent will examine confirmed commitments, dated dependency forecasts and real capacity evidence instead of simply counting statuses. Each exception explains the threatened outcome, evidence, intervention owner and decision deadline.

## Human decision and guardrails

- Distinguish a concrete issue from the risk to a future commitment.
- Story points are not converted into hours.
- Avoid automatically escalating ordinary progress or uncommitted backlog.
- Do not change scope, capacity or delivery dates without the PM.
- Missing or conflicting evidence is labeled for verification.

## Validation plan

Use a simulated dependency chain, constrained mandatory QA coverage, and an urgent uncommitted scope request. Include a healthy control scenario and check whether the agent suppresses noncritical noise. No results are claimed before tests.

## Walkthrough

Planned: show the sprint goal, inspect the ranked risks and their evidence, choose a recovery action, and show a healthy control scenario.

**Video:** walkthrough pending.

## Impact measurement

Measure actionable threats identified before a decision deadline, time to formulate interventions, missed risks, and false positives. Results pending.
