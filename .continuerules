# Sentinel-RAG — Project & Architectural Guidelines

You are assisting on **Sentinel-RAG**, a production-grade Java 21 / Spring Boot 3.4+ / Spring AI 1.0.0 backend microservice that performs incident triage using Retrieval-Augmented Generation (RAG) over `pgvector`, read-only diagnostic `@Tool` calling, and Resilience4j cloud-to-local LLM fallback.

## 1. Core Java 21 & Spring Boot Conventions
- **Immutable Data Models:** Always use Java `record` types for DTOs, API request/response payloads, structured LLM outputs (`BeanOutputConverter`), and configuration properties (`@ConfigurationProperties`). Validate record components with Jakarta Bean Validation (`@NotBlank`, `@NotNull`, `@Positive`) in compact constructors or field annotations.
- **Dependency Injection:** Strictly use **constructor injection** (via `private final` fields and a single constructor). Never use field-level `@Autowired` or setter injection.
- **Logging:** Always declare `private static final Logger log = LoggerFactory.getLogger(ClassName.class);` using SLF4J (`org.slf4j.Logger`). Never use `System.out.println`, `e.printStackTrace()`, or Lombok `@Slf4j` unless Lombok is explicitly present in `pom.xml`.
- **Null Safety & Control Flow:** Return `Optional<T>` from repository/lookup methods that may not find a match, rather than returning `null`. Prefer `switch` expressions, pattern matching (`instanceof`), and Java Streams over mutable accumulator loops where readability is preserved.

## 2. Spring AI 1.0.0 Specific Rules
- **ChatClient API:** Use the fluent `ChatClient` API (`chatClient.prompt().user(...).advisors(...).call().entity(MyRecord.class)`). Do not use deprecated `PromptTemplate` or legacy `ChatClient` methods from Spring AI milestone releases.
- **Dual-Model Routing:** Respect the dual-provider setup:
  - Primary `ChatClient` (`@Qualifier("primaryChatClient")`) targets Google Gemini (`OpenAiChatModel` pointed at Google's OpenAI-compatible endpoint).
  - Fallback `ChatClient` (`@Qualifier("fallbackChatClient")`) targets local Ollama (`OllamaChatModel` running `qwen2.5-coder:3b`).
  - Embeddings always use local `OllamaEmbeddingModel` (`nomic-embed-text`, 768 dimensions) wired to `PgVectorStore`.
- **RAG & Metadata Filtering:** Always scope `SearchRequest` queries with metadata filter expressions (e.g., `service_name`) via `FilterExpressionBuilder` to prevent cross-service retrieval bleed.
- **Pluggable Telemetry & Tool Calling Safety:** Methods annotated with `@Tool` must delegate to the `TelemetryProvider` port (supporting live `localhost` Spring Boot Actuator endpoints with simulated fallback) and remain strictly **read-only** diagnostic operations (fetching metrics, recent deployments, or error logs). Never expose state-mutating or destructive operations as LLM tools.
- **Grounding & Escalation:** System prompts for incident triage must instruct the model to cite `document_id` metadata from retrieved chunks and set `requiresHumanEscalation = true` if evidence is insufficient.

## 3. Resilience, Observability & Error Handling
- **External LLM Calls:** Wrap primary cloud LLM invocations with Resilience4j `@Retry` and `@CircuitBreaker` falling back to `fallbackChatClient` on HTTP `429` (rate limit), `503`, or timeout exceptions.
- **HTTP Error Responses:** Handle exceptions centrally in a `@RestControllerAdvice` returning RFC 9457 `ProblemDetail` responses with appropriate HTTP status codes (`400`, `429`, `502`, `503`).
- **Secrets:** Never hardcode API keys or database credentials. Reference environment variables (`${GEMINI_API_KEY}`) via `application.yml`.

## 4. Testing Standards
- **Unit Tests:** Use JUnit 5 (`org.junit.jupiter.api.*`), AssertJ (`assertThat(...)`), and Mockito. Test deterministic logic, metadata filter builders, and tool execution independently of live LLM APIs.
- **Integration Tests:** Use Testcontainers (`PostgreSQLContainer` with `pgvector/pgvector:pg16`) for repository and vector-store tests.
- **Evaluation Tests:** Tag LLM quality/faithfulness tests with `@Tag("eval")` so standard `mvn test` runs stay fast and deterministic.