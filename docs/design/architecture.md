# System Architecture 

## 1. Architectural approach

Use a **modular monolith**: one React web application, one Express backend with clearly separated feature modules, and one relational database.

A separate, pure TypeScript tournament engine contains bracket and scoring logic. This keeps the core algorithms independently testable without a database or web server. A single backend deployment avoids distributed transactions and microservice infrastructure for the initial collegiate workload.

## 2. System overview

```mermaid
flowchart TD
    O[Organizer] --> W[React web application]
    V[Player or spectator] --> W
    W -->|HTTPS, JSON REST| A[Express API]
    subgraph Backend
        A --> M[Authentication, authorization and validation]
        A --> B[Better Auth]
        M --> S[Domain services]
        S --> E[Pure tournament engine]
        S --> P[Prisma data access]
        B --> P
    end
    P --> D[(PostgreSQL)]
    B -->|Verification and recovery| X[Email delivery provider]
```

Public pages and the organizer dashboard are routes within the same frontend. Express controls access to private data; public reads use a separate, restricted API projection. PostgreSQL is the authoritative source of tournament state.

## 3. Technology stack

| Layer | Technology | Rationale |
| --- | --- | --- |
| Language | TypeScript | Typed contracts and shared domain types |
| Frontend | React + Vite | Component-based web UI and development tooling |
| Styling | Tailwind CSS + shadcn/ui | Responsive layouts and reusable UI primitives |
| Server state | TanStack Query | Fetching, cache invalidation and periodic public refresh |
| Backend | Node.js + Express | Straightforward REST API and middleware composition |
| Authentication | Better Auth | Reusable credential and session handling |
| Validation | Zod | Runtime validation at application boundaries |
| Persistence | Prisma ORM 7 + PostgreSQL | Typed database access, relational integrity and migrations |
| Testing | Vitest, Supertest, Playwright | Unit, API integration and browser workflow coverage |
| Development and CI | Docker (local PostgreSQL), GitHub Actions | Repeatable development and automated checks |

Frontend routing (React Router versus TanStack Router) remains open. TanStack Table is recommended when data tables are needed, not a prerequisite for the first release. Pin compatible dependency versions during repository setup.

## 4. Component boundaries

| Component | Responsibility |
| --- | --- |
| Web client | Organizer forms and dashboards; public brackets and scores; local UI and server-state cache. Shared organizer/public bracket rendering with division tabs, explicit pending/bye/no-contest states and simplified public controls; match operations board/table, court panel and shared score-entry/confirmation dialog. No authoritative routing, scoring or access-control decisions. |
| Routes and middleware | HTTP routing, trusted session extraction, request validation and cross-cutting request controls. |
| Controllers | Translate accepted HTTP requests into service calls and serialize results or safe errors. |
| Domain services | Enforce permissions, compute authoritative match eligibility/queue order, coordinate court start/release and execute transactions. |
| Tournament engine | Pure format-specific graph generation, seeding, round-based winner/loser routing, recursive bye/no-contest resolution, score validation and per-bracket/event completion logic. No dependency on Express, Prisma or network I/O. |
| Persistence | Prisma queries, migrations and PostgreSQL constraints. Use focused repository functions where they add value rather than wrapping every CRUD operation. |
| Shared contracts | Platform-independent DTOs, schemas and types; no database client, server credentials or auth secrets. |

Group backend modules by feature (identity/membership, tournaments/events, participants/entries, brackets/matches, public views, courts and audit). The API/backend design owns detailed endpoints and module responsibilities.

**Dependency direction:** routes/middleware → controllers → services → persistence. Services also invoke the pure engine. The engine must not depend on any outer application layer.

### Bracket engine strategy

```mermaid
flowchart TD
    S[Domain service] --> G[Select format generator]
    G --> SE[Single elimination generator]
    G --> DF[Drop Flight generator]
    SE --> V[Validate immutable event graph]
    DF --> V
    V --> R[Shared outcome propagation engine]
    S -->|Accepted result or correction| R
    R --> O[State changes + affected brackets]
    O --> S
    S --> P[Persist one transaction]
```

The two generators produce the same graph model with immutable ENTRY/BYE/WINNER_OF_MATCH/LOSER_OF_MATCH slot sources. Drop Flight builds all four linked brackets from the event registration pool before publication; subsequent advancement resolves slots, not structural edits. The shared engine consumes a graph snapshot, propagates outcome resolutions in topological order and returns a deterministic change set without I/O. A result may affect both winner and loser branches across brackets; BYE creates only a winner and NO_CONTEST neither. Services own authorization, locks, persistence, auditing and version conflict handling. Do not implement Drop Flight by counting wins/losses or creating new brackets asynchronously upon a result.

See [bracket-engine.md](bracket-engine.md) for the exact routing template, generation rules and acceptance cases.

## 5. Key runtime decisions

- **Authentication and authorization:** Use Better Auth sessions; enforce tournament-specific membership and role checks in the application. Session presence alone does not grant access to a tournament.
- **Consistency:** Coordinate writes to the same tournament using the common transaction/locking strategy specified in the backend design. Persist assignments, start/reset transitions, score outcomes, both downstream paths, recursively resolved BYE/NO_CONTEST matches, court release, champions, availability timestamps, versions and derived statuses together; reject stale updates. PostgreSQL constraints provide an additional integrity boundary.
- **Public refresh:** Use HTTP polling through TanStack Query initially (proposed interval: 10–15 seconds), avoiding WebSockets/SSE until justified. Refresh organizer court, queue, match and bracket queries after successful mutations; periodically refresh board/availability for collaboration.
- **Error handling and observability:** Centralize safe HTTP error mapping, structured logs and request correlation. Never disclose secrets or internal errors to clients.
- **Testing boundaries:** Test each pure generator, the shared propagation engine (including both branch routes, byes, empty/singleton brackets and order independence) independently, test queue ranking and court/participant conflict detection (including concurrent assignment/result operations), exercise backend workflows with isolated PostgreSQL databases and verify core journeys through the browser.

## 6. Repository and deployment topology (proposed)

Use a small monorepo with separate web and API applications and shared packages:

```text
apps/
  web/       React frontend
  api/       Express backend
packages/
  engine/    Pure tournament engine
  shared/    Shared contracts and types
docs/        Planning and technical specifications
```

For the initial release, serve the web application and API under one HTTPS origin (either through a reverse proxy or the backend serving built web assets). Keep PostgreSQL on a private network with persistent storage, backups and environment-specific credentials. Use separate development, test and production databases; apply reviewed migrations through a controlled release step.

Start with one backend instance. No dedicated cache, message broker, microservices or separate scheduling service is required. Revisit scale-out only after measuring actual workload and validating shared session and concurrency behavior.

Hosting, email delivery provider, build tooling/workspace manager, backup/recovery targets and exact deployment configuration remain to be selected before release.

## 7. Documentation ownership

- PRD and SRS: product scope and observable behavior.
- Database design: models, relationships, constraints and migrations.
- API/backend design: contracts, data projections and transactional use cases.
- [Bracket engine design](bracket-engine.md): format generators, immutable graph, round-based bye qualification, propagation and acceptance cases.
- [Match operations](match-operations.md): court lifecycle, eligibility, queue ordering and operational acceptance cases.
- [UI/UX design](ui-ux-design.md): layout, interactions, responsive behavior and Figma handoff.
- Business logic and security design: other domain rules and threat controls.
- Testing strategy and roadmap: verification and implementation milestones.

This document defines system structure and boundaries, not implementation files or a deployed architecture.
