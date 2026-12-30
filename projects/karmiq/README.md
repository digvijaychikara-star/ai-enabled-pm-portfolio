# Karmiq — local services marketplace

**Independent product initiative | Owner-led product management and AI-assisted MVP development | In progress**

[Back to portfolio](../../README.md) · [Product & UX brief](product-and-ux.md) · [QA and release readiness](qa-and-release.md)

## Overview

Karmiq is a local service-discovery and connection platform designed to help customers find relevant service providers, understand their availability and send structured requests. Customers and providers agree scope, price and timing directly. The MVP is not a payment intermediary or a guarantee of service completion.

I conceived the product, defined the MVP, made decisions about its scope and customer/provider journeys, prioritized features, and directed AI-assisted implementation and validation using Lovable and OpenAI. My contribution includes product design, requirements, delivery oversight, sprint/backlog governance, QA and release planning. I do not present the AI-assisted implementation as independently handwritten production code.

## Problem and product hypothesis

Finding a nearby electrician, plumber, tutor or home-help provider can involve fragmented listings and inconsistent information about availability, locality and services. Providers also need a clear way to describe what they offer, when they work and whether they can accept a request.

Hypothesis: a simpler, locality-first directory with structured provider profiles and request status can make discovery and coordination more transparent, especially in a neighborhood-level pilot. Demand, conversion and retention are not yet validated.

## Features and scope

| Area | MVP design / implementation evidence |
| --- | --- |
| Customer discovery | Search, category suggestions, provider profiles, location/service coverage; search intent aliases and category suggestion logic implemented in preview |
| Provider onboarding | One active service category, category-specific services, required profile/location fields and structured weekday/time-range availability |
| Service requests | Select an offered service, describe need, choose preferred scheduling or flexible timing, provider accepts/declines, visible request reference and status; isolated staging acceptance completed |
| Profile and settings | Explicit read/save interaction, language preferences and normalized provider data; some acceptance checks remain open |
| Communication | Request/chat workflow with mobile layouts; mocked message geometry verified, hosted send acceptance pending |
| Trust and privacy | Account verification, controlled contact and location disclosure, provider review and participant access rules; additional verification and completion/rating gates remain open |

Core categories: electricians, plumbers, AC/appliance repair, home cleaning, home tutors and house help. Expanded categories, map-based discovery, payments and final pricing are not required for the initial pilot.

## Customer and provider journey

```mermaid
flowchart TD
    A[Customer searches category and locality] --> B[Compare provider services and availability]
    B --> C[Select provider and create structured request]
    C --> D{Provider accepts?}
    D -->|Declines| E[Customer sees status and may continue search]
    D -->|Accepts| F[Both see accepted request and scope details]
    F --> G[Customer and provider agree timing and price directly]
    G --> H[Service coordination]
```

A request submission is not a confirmed booking. Contact and location disclosure must respect the applicable access rules.

## Technical and delivery approach

| Layer | Role |
| --- | --- |
| Lovable | AI-assisted full-stack application development and staging previews |
| TypeScript web application | UI and business workflows |
| PostgreSQL-backed data and auth/access controls | Persistent profiles, requests, service coverage, validation and authorized access |
| Notion | Requirements, acceptance criteria, priorities, dependencies, status, QA evidence and release decisions |
| OpenAI agents / Codex | Product planning, iterative build guidance, test design and verification assistance |

Conceptual system boundaries:

```mermaid
flowchart LR
    C[Customer UI] --> A[Application and validation]
    P[Provider UI] --> A
    M[Admin review] --> A
    A --> D[Authorized data access]
    D --> DB[(Database)]
    B[Notion backlog and QA] --> F[AI-assisted development]
    F --> S[Isolated staging]
    S --> Q{Acceptance and owner approval}
    Q -->|Pass| R[Release candidate]
    Q -->|Fail or blocked| B
```

This repository documents the product, not its private source repository. The diagram is conceptual; it is not a deployment topology or an assertion that all represented paths are production-ready.

## Pilot and business approach

- Start with a geographically concentrated pilot; build a useful supply of providers before attempting broad customer acquisition.
- Onboard providers directly, validate category/service/locality coverage and guide users through request and acceptance.
- Keep the initial experience free to use; pricing and payment agreements remain between the parties.
- Validate demand, response rate, completed coordination, repeat usage and provider retention before deciding any monetization. Paid promotion or subscriptions are potential future experiments, not confirmed revenue or launch commitments.

## Release status

Selected features have implementation and test evidence in preview or isolated staging. An existing preview/published shell does not establish that the latest changes are live. The current release candidate still requires hosted acceptance, verification and approval. No customer-count, revenue or production reliability claim is made.

[Read the QA evidence and release gate](qa-and-release.md).

## My role

Product concept and positioning · customer/provider journey · feature prioritization · acceptance criteria · AI-assisted delivery coordination · test strategy and evidence review · prioritization under a constrained build budget · release governance.

**Demo:** private development/staging; a sanitized walkthrough can be added after review. No real user accounts, private implementation details or secrets are shared.
