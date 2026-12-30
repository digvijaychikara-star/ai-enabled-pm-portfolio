# 05 · Project Records Agent

**Status: Provisional records and shared-evidence rehearsal verified · walkthrough pending**

[Back to portfolio](../../README.md)

## The delivery problem

Decisions, requirements, action items, risks, lessons and release readiness can be spread across inboxes, meetings and project boards. When context is lost, the next project repeats the same mistakes or treats a draft decision as final.

## Workflow

```mermaid
flowchart LR
    A[Approved requirements and source references] --> D[Project evidence record]
    B[Standup exceptions and agreed actions] --> D
    C[Delivery risks and stakeholder communication] --> D
    D --> E[Decision and action history]
    D --> F[Provisional retrospective]
    D --> G[Release and closure readiness]
    E --> H[PM validates]
    F --> H
    G --> H
```

The goal is a living project record, not a transcript dump. Capture the decision, owner, date, status, source and open question, then reuse the record to prepare consistent sprint and project-close documents.

## Verified demonstration

- A provisional retrospective identified improvement actions based on a dated fictional sprint checkpoint. It did not claim the sprint had finished.
- A separate release and closure readiness draft described outstanding QA, acceptance gates, handover and approvals still required.
- A cross-agent rehearsal linked three real test email requests and approved Notion stories to explicitly simulated standup decisions, risks, draft stakeholder communications and a provisional project record.

No meeting transcript, actual closure approval or final benefit was invented. Automatic capture of real meetings remains a future workflow requiring authorized source notes.

## Decision and guardrails

- Retain the source and distinction between observed events, planned actions, simulated examples and approvals.
- Keep open decisions and risks visible rather than silently marking them complete.
- Draft the retrospective before closure only as provisional; require release evidence and PM signoff for final closure.
- Use fictional or sanitized evidence for public portfolio material.

## Walkthrough

Show a story's source and PM placement, follow the simulated blocker and recovery decision, then inspect the resulting action and readiness record. Demonstrate that the release remains gated until QA and approval evidence exists.

**Video:** walkthrough pending.

## Measurement

Evaluate coverage of decisions/actions, accuracy of links and status, time to prepare an auditable handover, and the number of missing or conflicting records identified. Results pending.
