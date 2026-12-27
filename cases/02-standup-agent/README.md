# 02 · Standup Agent

**Status: In development · walkthrough pending**

[Back to portfolio](../../README.md)

## The delivery problem

Round-robin standups can consume time restating healthy progress while unclear updates and blockers get too little attention.

## Intended workflow

```mermaid
flowchart LR
    A[Prior sprint snapshot] --> C[Agent compares evidence]
    B[Current status and ticket comments] --> C
    C --> D[Actionable blockers first]
    C --> E[Missing progress evidence]
    C --> F[Routine updates excluded from agenda]
    D --> G[PM facilitates decisions]
    E --> G
```

The agent will compare dated ticket status and comment evidence from the fictional sprint, prioritize blockers, surface active items needing a progress update, and omit routine progress unless a handoff requires intervention.

## Human decision and guardrails

- Lack of a ticket update is not proof of inactivity or poor performance.
- Planned work with no missed commitment should not create a false alert.
- Every exception cites the ticket and evidence.
- Incomplete or conflicting evidence must be labeled; no automated status changes.

## Validation plan

The staged test includes an explicit engineering blocker, an active ticket with no new evidence, a genuine status transition, completed QA and unchanged planned work. Verify classifications, ordering, coverage, and repeat-run consistency before recording.

## Walkthrough

Planned: inspect the prior/current sprint evidence, open the generated exception-based agenda, investigate the linked blocker, and explain the PM's next action.

**Video:** walkthrough pending.

## Impact measurement

Compare standup preparation time, meeting duration, number of actionable issues surfaced, and false alerts for equivalent scenarios. Results pending.
