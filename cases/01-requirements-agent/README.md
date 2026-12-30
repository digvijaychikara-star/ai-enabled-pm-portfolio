# 01 · Requirements Agent

**Status: Core workflow verified · walkthrough pending**

[Back to portfolio](../../README.md)

## The delivery problem

Stakeholder requests often arrive by email with incomplete detail, overlapping scope, or unclear priority. Turning each into actionable sprint work requires manual triage, clarification, acceptance criteria and backlog entry.

## Workflow

```mermaid
flowchart LR
    A[Stakeholder email] --> B[Agent analyzes request]
    B --> C{Actionable and unique?}
    C -->|Yes| D[Developer-ready draft]
    C -->|Ambiguous| E[Clarification needed]
    C -->|Duplicate or overlap| F[Link to existing scope]
    D --> G[PM reviews in the Command Center and Notion]
    G --> H[PM selects sprint or backlog]
    H --> I[Notion board updates]
```

The agent extracts the business need, user story, scenario-level acceptance criteria, assumptions, dependencies and a provisional estimate. The PM reviews the source and assigns the sprint in Notion. No sprint assignment occurs automatically.

## Verified simulation evidence

A five-email intake batch sent between dedicated demonstration inboxes produced:

| Outcome | Count |
| --- | ---: |
| Actionable new stories | 2 |
| Required clarification | 1 |
| Duplicate or already-covered scope | 2 |

The expanded nine-email demonstration has six structured new stories, one clarification request and two duplicate or overlapping requests identified. Three additional stories (photo upload, private provider photo access, and acceptance notification) were approved to the product backlog, and then used as inputs to the [cross-agent rehearsal](../06-cross-agent-rehearsal/README.md).

Two initial PM decisions were tested through the approval workflows; the native Notion handoff placed the approved record into the selected sprint. The Command Center uses periodic reconciliation, not instantaneous synchronization with Notion. Notion remains the source of truth; a later placement change after prior approval may require manual reconciliation. These results are from a controlled simulation, not a production service-level claim.

## Decision and guardrails

- No duplicate tickets for known or overlapping requests.
- Ambiguous details become questions, not invented requirements.
- Story-point estimates remain provisional.
- The PM controls placement and prioritization; external clarification messages require approval.

## Walkthrough

1. Show the fictional request in the email inbox.
2. Show the corresponding sprint board before the decision.
3. Review the agent's structured story and acceptance criteria in the Command Center.
4. Open the exact Notion draft and assign the sprint.
5. Show the same story now in the sprint board.

**Video:** walkthrough pending.

## Impact measurement

Compare manual triage time with agent-assisted review for identical staged requests, track duplicates and missing requirements, and measure approval-to-board time. No time-savings percentage is claimed until measured.
