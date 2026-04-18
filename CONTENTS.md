# Contents

Flat index of every article in this repo. Grouped by category; within each, alphabetical-ish by concept.

> Difficulty legend: 🟢 Beginner · 🟡 Intermediate · 🔴 Advanced

---

## Fundamentals

- [What is software architecture?](./fundamentals/what-is-software-architecture.md) 🟢
- [Architecture vs. design](./fundamentals/architecture-vs-design.md) 🟢
- [Architectural thinking](./fundamentals/architectural-thinking.md) 🟢
- [Architectural Decision Records (ADRs)](./fundamentals/architectural-decision-records.md) 🟢
- [The C4 model](./fundamentals/c4-model.md) 🟢
- [Conway's Law](./fundamentals/conway-law.md) 🟡
- [Trade-off analysis](./fundamentals/trade-off-analysis.md) 🟢
- [Evolutionary architecture](./fundamentals/evolutionary-architecture.md) 🟡

## Quality Attributes

- [Overview](./quality-attributes/overview.md) 🟢
- [Performance](./quality-attributes/performance.md) 🟢
- [Scalability](./quality-attributes/scalability.md) 🟡
- [Availability](./quality-attributes/availability.md) 🟡
- [Reliability](./quality-attributes/reliability.md) 🟡
- [Maintainability](./quality-attributes/maintainability.md) 🟢
- [Testability](./quality-attributes/testability.md) 🟢
- [Security](./quality-attributes/security.md) 🟡
- [Observability](./quality-attributes/observability.md) 🟡
- [Modifiability](./quality-attributes/modifiability.md) 🟡
- [Deployability](./quality-attributes/deployability.md) 🟡
- [Elasticity](./quality-attributes/elasticity.md) 🟡

## Design Principles

- [SOLID](./design-principles/solid.md) 🟢
- [DRY, KISS, YAGNI](./design-principles/dry-kiss-yagni.md) 🟢
- [Separation of concerns](./design-principles/separation-of-concerns.md) 🟢
- [Cohesion & coupling](./design-principles/cohesion-coupling.md) 🟢
- [Law of Demeter](./design-principles/law-of-demeter.md) 🟢
- [Composition over inheritance](./design-principles/composition-over-inheritance.md) 🟢
- [Information hiding](./design-principles/information-hiding.md) 🟢

## Patterns

- [GoF overview](./patterns/gof-overview.md) 🟢
- [Dependency Injection](./patterns/dependency-injection.md) 🟢
- [Repository pattern](./patterns/repository-pattern.md) 🟢
- [Unit of Work](./patterns/unit-of-work.md) 🟡
- [Specification pattern](./patterns/specification-pattern.md) 🟡
- [CQRS](./patterns/cqrs.md) 🔴
- [Event Sourcing](./patterns/event-sourcing.md) 🔴
- [Saga pattern](./patterns/saga-pattern.md) 🔴
- [Outbox pattern](./patterns/outbox-pattern.md) 🟡
- [Idempotent consumer](./patterns/idempotent-consumer.md) 🟡
- [Retry with backoff](./patterns/retry-with-backoff.md) 🟢
- [Circuit breaker](./patterns/circuit-breaker.md) 🟡
- [Bulkhead](./patterns/bulkhead.md) 🟡
- [Sidecar](./patterns/sidecar.md) 🟡
- [Ambassador](./patterns/ambassador.md) 🟡
- [Anti-corruption layer](./patterns/anti-corruption-layer.md) 🟡
- [Backends for Frontends (BFF)](./patterns/backends-for-frontends.md) 🟡
- [Strangler Fig](./patterns/strangler-fig.md) 🟡

## Architectural Styles

- [Monolithic](./architectural-styles/monolithic.md) 🟢
- [Modular monolith](./architectural-styles/modular-monolith.md) 🟡
- [Layered (n-tier)](./architectural-styles/layered-architecture.md) 🟢
- [Hexagonal (ports & adapters)](./architectural-styles/hexagonal-architecture.md) 🟡
- [Onion](./architectural-styles/onion-architecture.md) 🟡
- [Clean](./architectural-styles/clean-architecture.md) 🟡
- [Microservices](./architectural-styles/microservices.md) 🔴
- [Service-oriented (SOA)](./architectural-styles/service-oriented-architecture.md) 🟡
- [Event-driven](./architectural-styles/event-driven-architecture.md) 🔴
- [Serverless](./architectural-styles/serverless-architecture.md) 🟡
- [Space-based](./architectural-styles/space-based-architecture.md) 🔴
- [Pipes and filters](./architectural-styles/pipes-and-filters.md) 🟢
- [Microkernel](./architectural-styles/microkernel.md) 🟡
- [Peer-to-peer](./architectural-styles/peer-to-peer.md) 🔴

## Domain-Driven Design

- [DDD overview](./domain-driven-design/ddd-overview.md) 🟡
- [Strategic vs tactical DDD](./domain-driven-design/strategic-vs-tactical.md) 🟡
- [Ubiquitous language](./domain-driven-design/ubiquitous-language.md) 🟢
- [Bounded Context](./domain-driven-design/bounded-context.md) 🟡
- [Context mapping](./domain-driven-design/context-mapping.md) 🟡
- [Aggregate](./domain-driven-design/aggregate.md) 🟡
- [Entity & Value Object](./domain-driven-design/entity-value-object.md) 🟢
- [Domain events](./domain-driven-design/domain-events.md) 🟡
- [Event storming](./domain-driven-design/event-storming.md) 🟡

## Distributed Systems

- [Fallacies of distributed computing](./distributed-systems/fallacies.md) 🟢
- [CAP theorem](./distributed-systems/cap-theorem.md) 🟡
- [PACELC theorem](./distributed-systems/pacelc-theorem.md) 🔴
- [Consistency models](./distributed-systems/consistency-models.md) 🔴
- [Consensus algorithms](./distributed-systems/consensus-algorithms.md) 🔴
- [Distributed transactions](./distributed-systems/distributed-transactions.md) 🔴
- [Eventual consistency](./distributed-systems/eventual-consistency.md) 🟡
- [Idempotency](./distributed-systems/idempotency.md) 🟡
- [Clocks and ordering](./distributed-systems/clocks-and-ordering.md) 🔴
- [Service discovery](./distributed-systems/service-discovery.md) 🟡
- [Leader election](./distributed-systems/leader-election.md) 🔴

## Data

- [Database types](./data/database-types.md) 🟢
- [Normalization & denormalization](./data/normalization-denormalization.md) 🟢
- [Indexing](./data/indexing.md) 🟡
- [Sharding](./data/sharding.md) 🔴
- [Replication](./data/replication.md) 🟡
- [Partitioning](./data/partitioning.md) 🟡
- [ACID vs BASE](./data/acid-vs-base.md) 🟡
- [Isolation levels](./data/isolation-levels.md) 🔴
- [Database per service](./data/database-per-service.md) 🟡
- [Polyglot persistence](./data/polyglot-persistence.md) 🟡
- [OLAP vs OLTP](./data/olap-vs-oltp.md) 🟢
- [Change Data Capture (CDC)](./data/change-data-capture.md) 🔴
- [Caching strategies](./data/caching-strategies.md) 🟡
- [Materialized views](./data/materialized-views.md) 🟡

## Integration

- [REST](./integration/rest.md) 🟢
- [GraphQL](./integration/graphql.md) 🟡
- [gRPC](./integration/grpc.md) 🟡
- [Webhooks](./integration/webhooks.md) 🟢
- [WebSockets](./integration/websockets.md) 🟡
- [Server-Sent Events](./integration/server-sent-events.md) 🟢
- [Message queues](./integration/message-queues.md) 🟡
- [Pub/Sub](./integration/pub-sub.md) 🟡
- [Event streaming](./integration/event-streaming.md) 🔴
- [API gateway](./integration/api-gateway.md) 🟡
- [Service mesh](./integration/service-mesh.md) 🔴
- [Synchronous vs asynchronous](./integration/sync-vs-async.md) 🟢
- [Orchestration vs choreography](./integration/orchestration-vs-choreography.md) 🟡

## Scalability & Performance

- [Scaling strategies](./scalability-performance/scaling-strategies.md) 🟢
- [Stateless vs stateful](./scalability-performance/stateless-vs-stateful.md) 🟢
- [Caching](./scalability-performance/caching.md) 🟡
- [CDN](./scalability-performance/cdn.md) 🟢
- [Load balancing](./scalability-performance/load-balancing.md) 🟡
- [Rate limiting](./scalability-performance/rate-limiting.md) 🟡
- [Backpressure](./scalability-performance/backpressure.md) 🔴
- [Async processing](./scalability-performance/async-processing.md) 🟡
- [Stream processing](./scalability-performance/stream-processing.md) 🔴

## Security

- [AuthN vs AuthZ](./security/authn-vs-authz.md) 🟢
- [OAuth 2 & OIDC](./security/oauth2-oidc.md) 🟡
- [JWT](./security/jwt.md) 🟡
- [SSO & SAML](./security/sso-saml.md) 🟡
- [RBAC vs ABAC](./security/rbac-abac.md) 🟡
- [Zero Trust](./security/zero-trust.md) 🟡
- [Encryption](./security/encryption.md) 🟡
- [Secrets management](./security/secrets-management.md) 🟡
- [OWASP Top 10](./security/owasp-top-10.md) 🟢
- [Threat modeling](./security/threat-modeling.md) 🟡
- [API security](./security/api-security.md) 🟡

## Observability

- [Three pillars (logs/metrics/traces)](./observability/three-pillars.md) 🟢
- [Logging](./observability/logging.md) 🟢
- [Metrics](./observability/metrics.md) 🟡
- [Distributed tracing](./observability/distributed-tracing.md) 🟡
- [Monitoring vs observability](./observability/monitoring-vs-observability.md) 🟡
- [SLI / SLO / SLA](./observability/sli-slo-sla.md) 🟡
- [OpenTelemetry](./observability/opentelemetry.md) 🟡

## Reliability & Resilience

- [Fault tolerance](./reliability-resilience/fault-tolerance.md) 🟡
- [Graceful degradation](./reliability-resilience/graceful-degradation.md) 🟡
- [Chaos engineering](./reliability-resilience/chaos-engineering.md) 🔴
- [Retries, backoff, jitter](./reliability-resilience/retries-backoff-jitter.md) 🟡
- [Timeouts](./reliability-resilience/timeouts.md) 🟢
- [Disaster recovery](./reliability-resilience/disaster-recovery.md) 🟡
- [RTO / RPO](./reliability-resilience/rto-rpo.md) 🟡
- [Blue/green deployment](./reliability-resilience/blue-green-deployment.md) 🟡
- [Canary deployment](./reliability-resilience/canary-deployment.md) 🟡
- [Feature flags](./reliability-resilience/feature-flags.md) 🟡

## Deployment & DevOps

- [CI/CD](./deployment-devops/ci-cd.md) 🟢
- [Infrastructure as Code](./deployment-devops/infrastructure-as-code.md) 🟡
- [Containers](./deployment-devops/containers.md) 🟢
- [Kubernetes](./deployment-devops/kubernetes.md) 🔴
- [GitOps](./deployment-devops/gitops.md) 🟡
- [Immutable infrastructure](./deployment-devops/immutable-infrastructure.md) 🟡
- [Configuration management](./deployment-devops/configuration-management.md) 🟢
- [Environment parity](./deployment-devops/environment-parity.md) 🟢

## Cloud

- [Service models (IaaS / PaaS / SaaS / FaaS)](./cloud/service-models.md) 🟢
- [Cloud-native principles](./cloud/cloud-native.md) 🟡
- [The Twelve-Factor App](./cloud/12-factor-app.md) 🟢
- [Well-architected frameworks](./cloud/well-architected-framework.md) 🟡
- [Auto-scaling](./cloud/auto-scaling.md) 🟡
- [Multi-cloud vs hybrid](./cloud/multi-cloud-vs-hybrid.md) 🔴
- [Serverless trade-offs](./cloud/serverless-trade-offs.md) 🟡

## Frontend Architecture

- [SPA vs MPA](./frontend-architecture/spa-vs-mpa.md) 🟢
- [Rendering strategies (CSR / SSR / SSG / ISR)](./frontend-architecture/rendering-strategies.md) 🟡
- [Micro-frontends](./frontend-architecture/micro-frontends.md) 🔴
- [State management](./frontend-architecture/state-management.md) 🟡
- [Component architecture](./frontend-architecture/component-architecture.md) 🟡
- [Design systems](./frontend-architecture/design-systems.md) 🟡
- [JAMstack](./frontend-architecture/jamstack.md) 🟢

## Testing

- [Test pyramid](./testing/test-pyramid.md) 🟢
- [Unit testing](./testing/unit-testing.md) 🟢
- [Integration testing](./testing/integration-testing.md) 🟡
- [Contract testing](./testing/contract-testing.md) 🔴
- [End-to-end testing](./testing/e2e-testing.md) 🟡
- [Performance testing](./testing/performance-testing.md) 🟡
- [Test doubles](./testing/test-doubles.md) 🟡
- [TDD / BDD](./testing/tdd-bdd.md) 🟡
- [Property-based testing](./testing/property-based-testing.md) 🔴

## AI / ML Architecture

- [LLM application patterns](./ai-ml-architecture/llm-application-patterns.md) 🟡
- [RAG](./ai-ml-architecture/rag.md) 🟡
- [Vector databases](./ai-ml-architecture/vector-databases.md) 🟡
- [Prompt engineering](./ai-ml-architecture/prompt-engineering.md) 🟢
- [Agentic patterns](./ai-ml-architecture/agentic-patterns.md) 🔴
- [Model serving](./ai-ml-architecture/model-serving.md) 🟡
- [ML pipelines](./ai-ml-architecture/ml-pipelines.md) 🔴

## Anti-patterns

- [Big ball of mud](./anti-patterns/big-ball-of-mud.md) 🟢
- [God object](./anti-patterns/god-object.md) 🟢
- [Distributed monolith](./anti-patterns/distributed-monolith.md) 🟡
- [Death Star architecture](./anti-patterns/death-star.md) 🟡
- [Golden hammer](./anti-patterns/golden-hammer.md) 🟢
- [Vendor lock-in](./anti-patterns/vendor-lock-in.md) 🟡
- [Premature optimization](./anti-patterns/premature-optimization.md) 🟢

---

## Root files

- [README](./README.md)
- [Glossary](./GLOSSARY.md)
- [References](./REFERENCES.md)
- [Article template](./_template.md)
