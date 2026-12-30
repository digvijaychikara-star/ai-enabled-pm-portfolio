# Digvijay Chikara | AI-Enabled Project Manager

**PMP® · 11+ years of professional experience · Product delivery, analytics and AI-enabled governance**

I use AI to structure project work, surface exceptions and improve the quality of delivery decisions. My focus is product thinking, requirements, stakeholder alignment, execution governance, testing and responsible human oversight.

## Projects

| Project | What it demonstrates | Status |
| :--- | :--- | :--- |
| [AI-enabled PM Command Center](#agentic-delivery-portfolio) | Five agent-assisted workflows supporting the project lifecycle | Private working demo, verified test cases |
| [Karmiq — local services marketplace](projects/karmiq/README.md) | Independent product discovery, MVP scope, UX, prioritized backlog, AI-assisted implementation, staging and release governance | MVP in development; staged QA evidence |

## Agentic delivery portfolio

Five workflows in **Fieldlane**, a fictional home-services marketplace. The demonstrations use OpenAI Dot and Codex, Gmail, Notion and a purpose-built private Command Center.

| Workflow | Delivery problem | Evidence |
| :--- | :--- | :--- |
| [01 · Requirements Agent](cases/01-requirements-agent/README.md) | Unstructured requests and manual story preparation | Real test email intake and PM-approved Notion placement |
| [02 · Standup Agent](cases/02-standup-agent/README.md) | Routine updates obscure blockers | Evidence-led exceptions in a saved sprint snapshot |
| [03 · Delivery Risk Agent](cases/03-delivery-risk-agent/README.md) | Late QA handoffs and rework threaten commitments | Stage-based risks, owners and recovery decisions |
| [04 · Stakeholder Briefing Agent](cases/04-stakeholder-briefing-agent/README.md) | Repetitive reports and different stakeholder needs | Weekly dashboard, audience-specific drafts, approved test reply |
| [05 · Project Records Agent](cases/05-project-records-agent/README.md) | Decisions, actions and delivery evidence are scattered | Provisional retrospective, closure-readiness and rehearsal records |

[Cross-agent rehearsal](cases/06-cross-agent-rehearsal/README.md) shows how a shared fictional delivery scenario flows through all five workflows. The real intake and approval are separated from simulated development and QA events.

```mermaid
flowchart LR
    E[Stakeholder requests] --> R[Requirements Agent]
    R --> P{PM approval}
    P --> N[Notion project board]
    N --> S[Standup Agent]
    N --> D[Delivery Risk Agent]
    S --> B[Stakeholder Briefing Agent]
    D --> B
    N --> L[Project Records Agent]
    S --> L
    D --> L
    B --> L
```

## My approach

- **Automate administration, not accountability.** AI assists with evidence, analysis and drafting; the PM decides the scope, commitments and communications.
- **Design for users.** Start from a real business problem, translate it into testable requirements, and iterate on UX.
- **Focus on exceptions.** Highlight blockers, missing evidence and threatened milestones rather than flooding stakeholders with information.
- **Validate before claiming impact.** Test edge cases, retain source traceability and distinguish staging from launch.

## Portfolio boundaries

Fieldlane uses fictional project data, real controlled test email exchanges and explicitly staged delivery events. It is a sanitized demonstration, not an employer system or a production performance claim.

Karmiq is my independent product initiative; the public repository documents the product and delivery approach, not its private source code, real user data or credentials. Staging results do not establish production release readiness. Video walkthroughs and measured outcomes will be added after verification.

[Measurement approach](methodology/measurement.md)
