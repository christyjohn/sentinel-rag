# Sentinel-RAG

**Automated Production Incident Triage & Runbook Assistant** built with **Java 21**, **Spring Boot 3.4+**, **Spring AI 1.0.0**, **PostgreSQL (`pgvector`)**, and **Resilience4j**.

Sentinel-RAG ingests engineering runbooks, Architecture Decision Records (ADRs), and historical post-mortems, then diagnoses incoming production alerts by combining **metadata-scoped Retrieval-Augmented Generation (RAG)** with **read-only diagnostic tool calling (`@Tool`)**—outputting deterministic, schema-validated JSON triage reports with automatic cloud-to-local LLM failover.

---

## Why This Project Exists

When an on-call engineer gets paged with an alert (e.g., `HikariPool-1 - Connection is not available` or Kafka consumer lag spikes), they lose critical minutes searching runbooks, checking recent deployments, and inspecting database or log metrics before acting.

Generic "chat with your PDF" demos fail in production because they hallucinate across services, return unstructured prose, and break when external LLM APIs hit rate limits. **Sentinel-RAG** solves those production engineering challenges:

1. **Service-Isolated Retrieval (`pgvector` Metadata Filtering):** Restricts similarity search strictly to the affected `service_name` so remediation steps from `order-service` never bleed into `payment-service`.
2. **Bounded Agentic Diagnostics (`@Tool` Calling):** Allows the LLM to invoke strictly **read-only** diagnostic tools (connection pool stats, recent deployments, error logs) before forming a hypothesis.
3. **Deterministic Structured Outputs:** Uses Spring AI's `BeanOutputConverter` to bind LLM responses to strict Java 21 `record` schemas (`TriageReport`) ready for PagerDuty, Slack, or Jira webhooks.
4. **Confidence-Based Escalation Guardrails:** Enforces grounding rules requiring explicit `document_id` citations and flipping `requiresHumanEscalation = true` when evidence falls below similarity thresholds.
5. **Cloud-to-Local LLM Resilience:** Routes primary inference to **Google Gemini (`gemini-2.5-flash`)** and automatically fails over to a local **Ollama (`qwen2.5-coder:7b`)** model via **Resilience4j** `@Retry` and `@CircuitBreaker` on HTTP `429`/timeout errors.

---

## Architecture Overview

```text
Incoming Alert (Webhook / REST / SSE)
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│                    Sentinel-RAG Service                     │
│                                                             │
│  1. Metadata-Filtered RAG ──► PostgreSQL + pgvector (HNSW)  │
│     (service_name, doc_type)   ▲ (nomic-embed-text, 768d)   │
│                                │                            │
│  2. Resilience4j Router ───────┼──► Primary: Gemini Flash   │
│     (@Retry + @CircuitBreaker) └──► Fallback: Ollama Qwen   │
│                                                             │
│  3. Read-Only @Tool Loop ─────► TelemetryProvider Port      │
│                                     ├── Live Actuator /     │
│                                     │   Prometheus / Loki   │
│                                     └── Dev Incident Sim    │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
Validated TriageReport (Java 21 Record / SSE Stream)