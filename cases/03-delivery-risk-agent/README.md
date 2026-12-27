# 03 · Delivery Risk Agent

**Status: Core snapshot verified · walkthrough pending**

[Back to portfolio](../../README.md)

## The delivery problem

Routine status reports can hide the few threats that matter: a critical dependency slipping, insufficient QA capacity, or unplanned scope displacing a must-have commitment.

## Workflow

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

The agent examines confirmed commitments, dated dependency forecasts and real capacity evidence instead of simply counting statuses. Each exception explains the threatened outcome, evidence, intervention owner and decision deadline.

## Human decision and guardrails

- Distinguish a concrete issue from the risk to a future commitment.
- Story points are not converted into hours.
- Avoid automatically escalating ordinary progress or uncommitted backlog.
- Do not change scope, capacity or delivery dates without the PM.
- Missing or conflicting evidence is labeled for verification.

## Verified simulation evidence

A simulated future sprint gate was assessed against six actual sandbox ticket records and four tagged fictional updates. The agent published three decision-needed exceptions:

- A critical API handoff forecast one hour before the gate, with six hours of downstream integration and QA still needed.
- Six mandatory QA hours against four confirmed capacity hours: at least two hours short, with timing constraints.
- A five-point optional request on top of 21 committed points would exceed 24-point planned capacity by two; the request remains uncommitted.

The report was saved and read back from the private Relay interface. A healthy control was documented and interface behavior tested; the separate control was not used to replace the saved demonstration snapshot. These are fictional test inputs, not an actual employer delivery forecast.

## Walkthrough

Show the sprint goal, inspect the ranked risks and their evidence, choose a recovery action, and show a healthy control scenario.

**Video:** walkthrough pending.

## Impact measurement

Measure actionable threats identified before a decision deadline, time to formulate interventions, missed risks, and false positives. Results pending.
