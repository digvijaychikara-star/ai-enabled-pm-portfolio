# 02 · Standup Agent

**Status: Core snapshot verified · walkthrough pending**

[Back to portfolio](../../README.md)

## The delivery problem

Round-robin standups can consume time restating healthy progress while unclear updates and blockers get too little attention.

## Workflow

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

The agent compares dated ticket status and comment evidence from the fictional sprint, prioritize blockers, surface active items needing a progress update, and omit routine progress unless a handoff requires intervention.

## Human decision and guardrails

- Lack of a ticket update is not proof of inactivity or poor performance.
- Planned work with no missed commitment should not create a false alert.
- Every exception cites the ticket and evidence.
- Incomplete or conflicting evidence must be labeled; no automated status changes.

## Verified simulation evidence

The agent read six fictional Current Sprint tickets from Notion and compared an actual saved baseline with subsequent staged comments and status changes. It surfaced **two discussion items**: an explicit booking retry blocker and an active ticket with no visible progress update. Four tickets required no discussion, including completed QA, routine progress and planned work. The private Relay report was saved and read back. This is a point-in-time simulation, not an automatic live sprint monitor.

## Walkthrough

Inspect the prior/current sprint evidence, open the generated exception-based agenda, investigate the linked blocker, and explain the PM's next action.

**Video:** walkthrough pending.

## Impact measurement

Compare standup preparation time, meeting duration, number of actionable issues surfaced, and false alerts for equivalent scenarios. Results pending.
