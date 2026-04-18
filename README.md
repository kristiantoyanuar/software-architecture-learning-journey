# Software Architecture Learning Journey

A personal, public knowledge base on software architecture — from the fundamentals to the advanced. Each topic is a short, cross-linked note that captures what it is, why it matters, the trade-offs, and **whether I've actually implemented it in one of my projects**.

> Goal: learn by writing, and end up with a reference I (and others) can come back to.

## How this repo is organized

Articles are grouped by **topic**, not by difficulty — real architecture work rarely respects neat beginner/advanced boundaries. Instead, every article carries its own difficulty tag and an "implemented in my projects" checklist.

### Categories

| Category | What's in it |
| --- | --- |
| [Fundamentals](./fundamentals/) | What architecture is, how architects think, how decisions are documented |
| [Quality Attributes](./quality-attributes/) | Performance, scalability, availability, security, maintainability, etc. |
| [Design Principles](./design-principles/) | SOLID, cohesion/coupling, separation of concerns, composition over inheritance |
| [Patterns](./patterns/) | GoF, DI, repository, CQRS, event sourcing, saga, circuit breaker, sidecar, … |
| [Architectural Styles](./architectural-styles/) | Monolith, layered, hexagonal, clean, microservices, EDA, serverless, … |
| [Domain-Driven Design](./domain-driven-design/) | Bounded contexts, aggregates, ubiquitous language, event storming |
| [Distributed Systems](./distributed-systems/) | CAP, consistency models, consensus, idempotency, clocks |
| [Data](./data/) | Database types, indexing, sharding, replication, ACID/BASE, CDC, caching |
| [Integration](./integration/) | REST, GraphQL, gRPC, messaging, API gateway, service mesh |
| [Scalability & Performance](./scalability-performance/) | Scaling strategies, caching, CDN, load balancing, backpressure |
| [Security](./security/) | AuthN/AuthZ, OAuth2/OIDC, JWT, RBAC/ABAC, zero trust, OWASP |
| [Observability](./observability/) | Logs, metrics, traces, SLI/SLO/SLA, OpenTelemetry |
| [Reliability & Resilience](./reliability-resilience/) | Fault tolerance, retries, chaos engineering, blue/green, canary, feature flags |
| [Deployment & DevOps](./deployment-devops/) | CI/CD, IaC, containers, Kubernetes, GitOps |
| [Cloud](./cloud/) | Service models, cloud-native, 12-factor, well-architected frameworks |
| [Frontend Architecture](./frontend-architecture/) | SPA/MPA, rendering strategies, micro-frontends, design systems |
| [Testing](./testing/) | Test pyramid, contract tests, TDD/BDD, property-based, performance |
| [AI/ML Architecture](./ai-ml-architecture/) | LLM application patterns, RAG, vector DBs, agentic patterns |
| [Anti-patterns](./anti-patterns/) | Things to avoid (and why I might have committed some of them) |

See [CONTENTS.md](./CONTENTS.md) for the full flat index of every article.

## Conventions

Every article follows the same structure — see [`_template.md`](./_template.md).

### Legend

**Difficulty**

- 🟢 Beginner — fundamentals, single-component concepts
- 🟡 Intermediate — requires some production experience to appreciate
- 🔴 Advanced — usually only encountered at scale or in specialized systems

**Status**

- `stub` — placeholder, no content yet
- `drafting` — notes in progress
- `complete` — I'd hand this to a teammate as a reference
- `revisit` — complete once, but outdated or my thinking changed

**Implemented in my projects**

Each article has a checklist referencing my own projects:

- [ ] Accel ERP — Java 23 / Spring Boot / React / Vaadin / Spring AI / GCP
- [ ] Pertamina Dashboard — Python / BigQuery / GCP Cloud Functions / SAP
- [ ] rf-board — Next.js / Firestore / Firebase / FCM / Eventarc
- [ ] Not yet implemented

The point isn't to check every box — it's to be honest about which ideas I've actually shipped vs. only read about.

## How to use this repo

- **Learning mode:** start from [Fundamentals](./fundamentals/) and follow cross-links.
- **Reference mode:** jump straight to a topic from [CONTENTS.md](./CONTENTS.md).
- **Glossary:** [GLOSSARY.md](./GLOSSARY.md) for quick definitions.
- **Further reading:** [REFERENCES.md](./REFERENCES.md) for books, papers, blogs I trust.

## Status

This is a living document. Most articles start as stubs and are filled in as I revisit topics in real work. PRs, corrections, and better examples are welcome.
