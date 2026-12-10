# Sentinel-RAG

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4+-brightgreen?logo=springboot)
![Spring AI](https://img.shields.io/badge/Spring_AI-1.0.0-6DB33F?logo=spring)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16_%2B_pgvector-336791?logo=postgresql)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-black)
![License](https://img.shields.io/badge/License-MIT-blue)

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
5. **Cloud-to-Local LLM Resilience:** Routes primary inference to **Google Gemini (`gemini-2.5-flash`)** and automatically fails over to a local **Ollama (`qwen2.5-coder:3b`)** model via **Resilience4j** `@Retry` and `@CircuitBreaker` on HTTP `429`/timeout errors.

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
```

---

## Pluggable Target Microservice Architecture

Sentinel-RAG is decoupled from target microservices through a hexagonal **`TelemetryProvider`** port, allowing it to operate in two modes without changing prompts or RAG pipelines:

* **Standalone / Offline Mode (Default):** Evaluates alerts against curated Markdown runbooks and simulated incident telemetry fixtures—ideal for deterministic testing, demos, and CI evaluations.
* **Live `localhost` / Platform Mode:** Connects to any Spring Boot microservice running locally (e.g., `http://localhost:8081`) or in a cluster by querying **Spring Boot Actuator** (`/actuator/metrics`, `/actuator/health`, `/actuator/logfile`), **Prometheus**, and **Grafana Loki**.

---

## Tech Stack

| Layer | Technology                                                                            |
| :--- |:--------------------------------------------------------------------------------------|
| **Language & Core** | Java 21 (Records, Pattern Matching), Spring Boot 3.4+                                 |
| **AI Orchestration** | Spring AI 1.0.0 (`ChatClient`, `Advisors`, `BeanOutputConverter`, `@Tool`)            |
| **Primary Cloud LLM** | Google AI Studio (`gemini-2.5-flash` via OpenAI-compatible endpoint)                  |
| **Local LLM & Embeddings** | Ollama (`qwen2.5-coder:3b` for fallback chat, `nomic-embed-text` for 768d embeddings) |
| **Vector Store** | PostgreSQL 16 + `pgvector` (HNSW cosine similarity index)                             |
| **Resilience** | Resilience4j (`@Retry`, `@CircuitBreaker`)                                            |
| **Observability** | Spring Boot Actuator, Micrometer Observation, Prometheus metrics (`gen_ai.client.*`)  |
| **Testing & Evals** | JUnit 5, Testcontainers (`pgvector`), automated LLM-as-a-Judge evaluation suite       |

---

## Prerequisites & Local Setup

### 1. Required Tools
* **Java 21** (Eclipse Temurin / OpenJDK 21) & **Maven 3.9+**
* **Docker** (for PostgreSQL + `pgvector`)
* **Ollama** ([ollama.com](https://ollama.com))

### 2. Pull Local Ollama Models (Zero Cost)
```bash
ollama pull nomic-embed-text
ollama pull qwen2.5-coder:3b
```

### 3. Configure Free Google AI Studio Key
Create a free API key at [aistudio.google.com](https://aistudio.google.com) and export it:

```bash
# Linux / macOS
export GEMINI_API_KEY="your_api_key_here"

# Windows PowerShell
$env:GEMINI_API_KEY="your_api_key_here"
```

### 4. Start PostgreSQL (`pgvector`) & Boot the Application
```bash
# Start pgvector container
docker compose up -d

# Build and run Sentinel-RAG
./mvnw spring-boot:run
```

---

## Project Roadmap

- [x] **Milestone 0:** Project skeleton, `pgvector` Docker setup, dual-provider configuration (`Gemini` + `Ollama`), and AI coding rules.
- [ ] **Milestone 1:** Core domain records (`TriageRequest`, `TriageReport`) and dual-mode `TelemetryProvider` (Actuator + simulated fixtures).
- [ ] **Milestone 2:** Resilience4j `@Retry` and `@CircuitBreaker` failover between `primaryChatClient` and `fallbackChatClient`.
- [ ] **Milestone 3:** Markdown runbook ingestion pipeline with metadata enrichment and `pgvector` filtering.
- [ ] **Milestone 4:** Read-only diagnostic `@Tool` functions, synchronous triage endpoint, and SSE streaming endpoint.
- [ ] **Milestone 5:** Testcontainers integration tests and JUnit 5 `@Tag("eval")` LLM-as-a-Judge faithfulness benchmark suite.

---

## License

MIT