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

The agent compares agreed per-story milestone dates against actual handoffs, QA results, fixes and release readiness, using story points to represent planned scope without converting them into hours. The decision-first dashboard shows the simulated sprint day, next milestone and only the risks requiring intervention. Each exception explains the threatened outcome, evidence, intervention owner and decision deadline.

## Human decision and guardrails

- Distinguish a concrete issue from the risk to a future commitment.
- Story points are not converted into hours.
- Avoid automatically escalating ordinary progress or uncommitted backlog.
- Do not change scope, capacity or delivery dates without the PM.
- Missing or conflicting evidence is labeled for verification.

## Verified simulation evidence

A simulated Day 7 assessment used five development stories totaling 19 points and one separate two-point QA-only regression task. The agent read a baseline plan and six tagged fictional ticket updates, then published a consistent point-based pipeline: 11/19 points handed to QA, 11/19 first-round QA attempted (including three points that failed), and 8/19 release-ready. The three stage-based exceptions were:

- 8 points overdue for QA handoff, with a dependency linking the two affected stories.
- 5 points overdue for first-round QA and another 3 due that day, not yet overdue.
- 3 points awaiting a bug fix and retest before release; fix deadline upcoming.

Points overlap across stages and must not be added. Mandatory QA work required nine hours against eight confirmed in the fixture. The separate QA-only task is excluded from the development-point denominator. The PM receives specific actions, owners, deadlines and source evidence; developer workload and individual ticket details are available on demand.

An earlier, separately dated simulated gate was also assessed against six actual sandbox records and four tagged fictional updates, with the following exceptions:

- A critical API handoff forecast one hour before the gate, with six hours of downstream integration and QA still needed.
- Six mandatory QA hours against four confirmed capacity hours: at least two hours short, with timing constraints.
- A five-point optional request on top of 21 committed points would exceed 24-point planned capacity by two; the request remains uncommitted.

The report was saved and read back from the private Command Center interface. A healthy control was documented and interface behavior tested; the separate control was not used to replace the saved demonstration snapshot. These are fictional test inputs, not an actual employer delivery forecast.

## Walkthrough

Show Day 7 of 10, the next milestone and the point pipeline in the Command Center. Inspect the three stage risks, then expand evidence to show a healthy developer’s single larger story and the overdue or failed cases. Choose a recovery action as PM. Explain that the dashboard displays a saved agent-generated report, not continuous live synchronization.

**Video:** walkthrough pending.

## Impact measurement

Measure actionable threats identified before a decision deadline, time to formulate interventions, missed risks, and false positives. Results pending.
