# Non-Functional Requirements

## Performance & Scalability
- **Latency**: API endpoint 95th percentile latency must be under 200ms for deterministic routes. AI-orchestrated endpoints must return initial token stream chunks within 800ms.
- **Throughput**: System architecture must handle a minimum of 500 concurrent active agent sessions per tenant.

## Observability & Tracing
- Every execution of an Agent, Skill, or Graph node must log spans to OpenTelemetry / Langfuse.
- Distributed tracing must preserve context across boundary hops (`trace_id`, `span_id`).
- Each unique skill execution must emit an explicit telemetry footprint containing: `trace_id`, `latency_ms`, `io_logs`, `token_usage`, and calculated `cost_usd`.

## Latency Budgets
- Multi-Agent Orchestration cycles (Planner -> Executor) must stay below 2500ms.
- Vector database semantic lookup queries must return sub-50ms at P99.
- Graph database relationship traversal hops must complete within 30ms.

## Platform & Multi-Tenancy
- **Isolation Layout**: Discriminator-key-based multi-tenant database row isolation within PostgreSQL. Distinct graph spaces or metadata filtering schemas within Neo4j and Qdrant.
- **APaaS Model**: APaaS (Agent Platform as a Service) design leveraging declarative YAML/UI-based agent creation with fully decoupled, stateless dynamic tool injection.

## Reliability & Fallback Strategies
- **Retry Thresholds**: Linear backoff max 3 retries for network-bound dependencies. No blind write retries on database mutations.
- **Fallback Chain**: Primary LLM (GPT-4o) → Fallback LLM (Local Open-Source Module) → Deterministic Static Hardcoded Business Rule Zone.
- **Failures**: Critical system exceptions must pause state compilation, trigger manual administrator intervention alerts, block financial retries, and flag failures with a valid `trace_id`.