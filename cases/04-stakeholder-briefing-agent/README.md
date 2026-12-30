# 04 · Stakeholder Briefing Agent

**Status: Weekly dashboard and request-specific workflow verified · walkthrough pending**

[Back to portfolio](../../README.md)

## The delivery problem

Project managers report the same delivery facts repeatedly to different audiences. Executives need decisions and overall health, delivery leaders need recovery actions, and operations teams need readiness and customer impact. A generic status email is rarely enough.

## Workflow

```mermaid
flowchart LR
    A[Notion board and checkpoint evidence] --> B[Common verified snapshot]
    C[Communication plan] --> D[Audience-specific brief]
    E[Tagged stakeholder email request] --> F[Scheduled inbox check]
    F --> D
    B --> D
    B --> W[Weekly status dashboard]
    D --> H{PM reviews exact draft}
    H -->|Approved| I[Threaded reply]
    H -->|Hold or clarify| J[No send]
```

The common report includes sprint goal and day, planned versus actual milestones, progress by story points, QA readiness, outstanding risks, decisions and actions. The audience determines the message:

| Audience | Typical need | Format / proposed cadence |
| --- | --- | --- |
| Executive sponsor | Outcome, milestone confidence, major decision | One-page weekly report |
| Execution director | Affected tickets, owners, dependencies, recovery | Daily or exception-based decision brief |
| Customer operations | Pilot readiness, customer-facing impact | Weekly or release checkpoint |
| Delivery team | Work completed, open items and actions | Weekly sprint status |

The private dashboard provides a printable report and tailored request previews. Scheduled inbox checks detect only explicitly tagged demo requests from an authorized test sender. A draft is generated from evidence and awaits PM review; no unattended external sending.

## Verified demonstration

In the initial three-audience test, three real test requests and three approved responses were delivered between two owner-controlled demo inboxes. A subsequent fresh director request asked for missed QA handoffs, remaining QA hours and release decisions.

- The scheduled inbox check automatically found the new request, verified its sender and produced a linked draft.
- The draft identified two late QA handoffs (eight development points), nine estimated test hours against eight available, and recovery decisions without inventing a completion date.
- The PM approved the exact draft; the threaded Gmail reply was sent and observed in the receiving demo inbox.

The instant email trigger did not fire in this test; reliable scheduled polling replaced it. The new draft and delivery audit were preserved in Notion rather than overwriting the prior dashboard snapshot. The weekly dashboard is based on a dated fictional checkpoint; no artificial burndown history or budget figure is shown.

## Governance

- Verify the reporting period, source evidence and intended audience.
- Keep estimates separate from agreed milestones and observed outcomes.
- Hold drafting if inputs conflict or evidence is unavailable.
- Require approval of the exact recipient and content; deduplicate requests by message ID.
- Record sent and received evidence separately from draft generation.

## Walkthrough

Start with the weekly dashboard, switch from executive to engineering or operations, then follow a new director email through automatic draft generation, PM review and the approved reply.

**Video:** walkthrough pending.

## Measurement

Compare manual and AI-assisted report preparation, evidence accuracy, audience relevance, duplicate notifications and approval-to-delivery time, using identical test inputs. No unmeasured savings claimed.
