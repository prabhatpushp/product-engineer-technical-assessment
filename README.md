# Product Engineer Technical Assessment

## AI-Powered Dental Insurance Verification Platform

This package presents a system design for automatically verifying dental insurance after an appointment is created or materially updated in a Practice Management System (PMS).

The design covers protected request intake, PMS integration, durable workflow orchestration, provider verification routes, bounded AI-assisted evidence extraction, human review, evidence-backed results, and version-safe PMS write-back.

## Start here

**Primary submission:** [`AI_Powered_Dental_Insurance_Verification_Platform.pdf`](./AI_Powered_Dental_Insurance_Verification_Platform.pdf)

This is the canonical, standalone assessment document. It contains the complete architecture, assumptions, service design, workflows, technology choices, trade-offs, failure handling, security controls, scalability approach, and delivery sequence.

## Package contents

| Document | Pages | Contents |
|---|---:|---|
| [`Technical_System_Design.pdf`](./Technical_System_Design.pdf) | 9 | Concise architecture assessment covering scope, assumptions, the high-level architecture, core services, correctness, technology choices, reliability, security, failure scenarios, and trade-offs. |
| [`Service_Architecture_and_Responsibilities.pdf`](./Service_Architecture_and_Responsibilities.pdf) | 8 | Detailed internals for the API, PMS Integration, Verification Orchestrator, Provider Integration, AI Evidence, and Human Operations services, plus PostgreSQL topology, routing policy, and initial deployment boundaries. |
| [`Workflows_and_Diagrams.pdf`](./Workflows_and_Diagrams.pdf) | 7 | Visual reference containing the high-level architecture, verification route decision tree, lifecycle, service orchestration, and PMS OAuth connection flow. |
| [`Architecture_Decisions_and_Failure_Handling.pdf`](./Architecture_Decisions_and_Failure_Handling.pdf) | 6 | Focused review of assumptions, technology decisions, architectural trade-offs, failure scenarios, safe recovery behavior, and non-functional requirements. |
| [`AI_Powered_Dental_Insurance_Verification_Platform.pdf`](./AI_Powered_Dental_Insurance_Verification_Platform.pdf) | 14 | Complete standalone submission combining the architecture, six-service design, five diagrams, data and scaling strategy, consistency controls, security, observability, failure handling, and phased delivery plan. |

All PDF contents pages contain clickable links to their corresponding sections.

## Diagram assets

- [`final images/`](./final%20images/) contains the finalized SVG diagrams embedded in the PDFs.
- [`excalidraw/`](./excalidraw/) contains the editable diagram source files.

The five diagrams cover:

1. High-level system architecture
2. Verification route selection
3. Verification lifecycle
4. Service orchestration
5. PMS OAuth 2.0 connection

## Suggested review order

1. Read `AI_Powered_Dental_Insurance_Verification_Platform.pdf` for the complete proposal.
2. Use `Workflows_and_Diagrams.pdf` for a quick visual walkthrough.
3. Consult `Service_Architecture_and_Responsibilities.pdf` for service-level implementation details.
4. Consult `Architecture_Decisions_and_Failure_Handling.pdf` for risks and decision rationale.
5. Use `Technical_System_Design.pdf` as the concise architecture summary.

## Core design principles

- Durable asynchronous orchestration for long-running verification work
- PostgreSQL as the authoritative business ledger
- Evidence-backed results with explicit provenance and freshness
- Version fencing and reconciliation for uncertain external effects
- Electronic-first provider routing with approved portal, phone, and human fallbacks
- Bounded AI that cannot authorize access, qualify final results, or write directly to the PMS
- Tenant-scoped authorization, encrypted credentials, auditability, and privacy-safe observability
- Simple initial deployment boundaries with scaling and sharding introduced only after measured need

---

**Submission date:** July 29, 2026
