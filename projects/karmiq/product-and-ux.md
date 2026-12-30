# Karmiq — product and UX brief

[Back to Karmiq](README.md) · [QA and release readiness](qa-and-release.md)

## Users and value proposition

| Persona | Job to be done | Product response |
| --- | --- | --- |
| Customer | Find a nearby provider for a specific task, understand availability and connect | Locality-first discovery, relevant services, clear profiles and structured requests |
| Provider | Explain services and coverage, maintain availability and accept suitable requests | Category-specific onboarding, weekday/time slots, request accept/decline |
| Marketplace operator | Maintain reliable listings and catch incomplete or contradictory profile data | Review queue, required fields, moderation and QA controls |

## Screen-level walkthrough

These are product journeys and design requirements, not screenshots or a claim of production availability.

| Screen | Primary action | UX decision |
| --- | --- | --- |
| Home / browse | Search a service or choose a category | Clear service labels; list-first matching and understandable empty state |
| Provider card / profile | Compare relevant provider details, services, availability and coverage | Consistent source of structured service and schedule data; hide misleading empty statistics |
| Customer request | Select provider service, add a short description and scheduling preference | Required fields, visible help and errors; submit once, not an instant confirmed booking |
| Request detail | See reference/status or accept/decline as provider | Clear state transition, cancellation semantics, participant-only access |
| Chat / coordination | Coordinate after an eligible request | Responsive bubbles, readable messages; safe contact disclosure |
| Provider registration | Select one category and category-specific services, enter coverage and availability | Required profile completeness; no unverified postal mapping |
| Settings / review | View saved details; explicitly edit; manage review state | Read-only by default, Save/Cancel, clear moderation status |

```mermaid
flowchart LR
    U[Provider onboarding] --> V[Category and service menu]
    V --> W[Location coverage and schedule]
    W --> X[Submit for review]
    X --> Y{Approved and eligible?}
    Y -->|Yes| Z[Discoverable profile]
    Y -->|No| T[Correct or clarify]
    T --> V
```

## Example requirements

| Story | Acceptance focus |
| --- | --- |
| Provider selects service coverage | City and locality required, optional sub-locality/PIN, multiple areas, normalized profile/search matching, manual fallback; no inferred unverified PIN |
| Customer requests a service | Validate provider/service, description, preferred or flexible date/time and locality; provide unique reference, clear status and no payment collection |
| Provider responds to request | Only assigned provider may accept/decline; handle stale or simultaneous actions without conflicting outcomes |
| Mobile chat | Long strings, ordinary paragraphs and multiline content wrap without page overflow; verify hosted sends before release |
| Product settings | Save returns to read-only summary and Cancel preserves prior values; failure feedback is clear |

## Roadmap and scope choices

1. **Core MVP and trust:** service discovery, provider profile completeness, verified identity path, structured requests and participant permissions.
2. **Pilot readiness:** validate service-coverage picker, real-world hosted flows, availability consistency, onboarding and cleanup with disposable test accounts, documented owner release review.
3. **Learning loop:** measure search-to-request conversion, provider response time/acceptance, repeated customer use, profile completeness and reported trust issues.
4. **Later experiments:** privacy-safe map discovery, enhanced contact controls, completion and mutual ratings, potential pricing experiments after pilot evidence.

MVP exclusions are deliberate: no platform payment settlement, no fixed price guarantees, no dependence on precise home coordinates or paid maps in the initial directory flow, and no assertion that unverified locality data is authoritative.

## Success measures (to be validated)

- Time from customer search to first relevant provider and qualified request
- Provider profile completion and eligible coverage
- Provider acceptance/response rate and time to respond
- Duplicate request or notification rate
- Successful coordination and repeat usage
- Quality and trust incident rate

Use consented pilot evidence, with clear measurement definitions; no performance values or traction are asserted yet.
