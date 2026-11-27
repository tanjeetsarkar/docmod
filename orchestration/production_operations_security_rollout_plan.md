# 04. Production Operations, Security, Testing & Rollout Plan

**Status:** Draft for Engineering Review  
**Scope:** Threat Model (OWASP LLM Top 10), Observability & SLOs, Testing Strategy, Database Migration & Upgrade Policy, and Phased Implementation Roadmap.

---

## 1. Production Threat Model & Security Controls

| Threat Vector | Concrete Attack Scenario | Mandatory Harness Mitigation |
| :--- | :--- | :--- |
| **Prompt Injection → Unauthorized Tool Call** | Malicious text inside a document tricks the LLM into calling `billing.issue_refund`. | 1. RBAC/ABAC scope enforcement runs in Python *outside* the LLM (`ToolPolicy.required_scopes`).<br>2. High-risk mutating tools require `requires_approval=True` (cannot be bypassed by LLM output).<br>3. Tool arguments validated strictly against Pydantic schemas. |
| **Cross-Tenant Data Leakage** | Tenant A's run reads Tenant B's checkpoint, artifact, or SSE stream by guessing a UUID. | 1. Every UUID is UUIDv4/v7.<br>2. Every SQL query and FastAPI endpoint enforces `WHERE tenant_id = :principal_tenant_id`.<br>3. Optional Postgres RLS policies as defense-in-depth. |
| **Skill Path Traversal / Arbitrary Execution** | A crafted prompt calls `read_skill_reference("../../../../etc/passwd")`. | Canonical path check (`resolved.is_relative_to(skill_dir / "references")`); symlinks rejected; `SKILL.md` scripts disabled unless sandboxed. |
| **Secret & PII Exfiltration** | A tool logs an API key or customer SSN into `ah_tool_audit_logs` or streams it in `TOOL_CALL_RESULT`. | `PluginContext.get_secret()` never logs secret values; mandatory redaction pipeline strips `redact_input_fields` and regex PII patterns before persisting audit logs or checkpoints. |
| **Resource Exhaustion / Infinite Agent Loops** | Prompt causes recursive tool calling burning LLM credits and Celery workers. | Hard caps enforced per run: `max_steps_per_run` (default 25), `max_tokens_per_run`, per-tool `timeout_ms`, Celery `soft_time_limit`, and Redis per-tenant concurrency & RPM rate limits. |
| **SSRF via Remote MCP / Plugin HTTP Calls** | Plugin or remote MCP URL resolves to cloud metadata IP (`169.254.169.254`) or internal cluster service. | Shared `httpx` transport validates resolved IPs against a private-CIDR denylist unless explicitly allowlisted in host configuration. |

---

## 2. Observability, Tracing & SLOs

### 2.1 Distributed OpenTelemetry Trace Hierarchy

W3C `traceparent` headers propagate seamlessly across the entire async boundary:

```text
[React Client: user_action]
  └── [FastAPI: POST /runs]  (injects traceparent into Celery headers)
        └── [Celery: execute_run]  (extracts traceparent, links parent)
              ├── [harness.skill.activate]       (attrs: skill.name)
              ├── [gen_ai.chat]                  (OpenTelemetry GenAI Semantic Conventions: model, tokens, finish_reason)
              ├── [harness.tool.execute]         (attrs: plugin, tool, target=BACKEND_LOCAL|MCP_REMOTE, status)
              │     └── [mcp.client.call_tool]   (propagates traceparent to remote MCP server)
              └── [harness.checkpoint.commit]    (attrs: step_index, bytes)
```

### 2.2 Mandatory Prometheus Metrics

| Metric Name | Type | Labels | Alert Threshold (Baseline) |
| :--- | :--- | :--- | :--- |
| `ah_runs_total` | Counter | `agent_id`, `queue`, `status` | Error rate (`FAILED`/`TIMED_OUT`) `> 5%` over 5m |
| `ah_run_duration_seconds` | Histogram | `agent_id`, `queue`, `status` | `p95 > 45s` on `ah.interactive` |
| `ah_sse_active_connections` | Gauge | `pod` | `> 80%` of configured pod FD/connection limit |
| `ah_time_to_first_token_seconds` | Histogram | `agent_id`, `queue` | `p95 > 4.0s` on `ah.interactive` |
| `ah_tool_execution_duration_seconds` | Histogram | `plugin`, `tool`, `target`, `status` | `p95 > 0.8 * timeout_ms` |
| `ah_celery_queue_depth` | Gauge | `queue` | `ah.interactive > 50` sustained for 2m (triggers KEDA/HPA scale-out) |
| `ah_llm_tokens_total` | Counter | `tenant_id`, `model`, `direction` | Anomaly spike alert for cost protection |
| `ah_interrupts_expired_total` | Counter | `tool_name`, `kind` | Spike indicates frontend resume integration breakage |

### 2.3 Target Service Level Objectives (SLOs)

* **Control Plane Availability:** `99.95%` of valid `POST /runs`, `/resume`, and `/events` requests succeed without `5xx`.
* **Interactive Queue Dispatch Latency:** `p95 < 250ms` from `POST /runs` acceptance to Celery `RUN_STARTED` emission.
* **Event Delivery Loss Rate:** `0%` dropped events for any run reconnecting within 24 hours (`Last-Event-ID` + cold archive).

---

## 3. Comprehensive Testing Strategy

Every release of the SDK packages MUST pass a 4-tier automated test pyramid:

1. **Tier 1 — Unit & Schema Contract Tests (Fast, `<30s`):**
   * Python (`pytest`): Pydantic tool schema generation, `SKILL.md` parser + path traversal rejection, state machine transition guards, PII redactor, RFC 6902 patch generation.
   * TypeScript (`vitest`): `@harness/client` SSE frame parser (chunked UTF-8 splits, reconnects, deduplication, `Last-Event-ID`), Zod artifact validation, ErrorBoundary fallback rendering.
2. **Tier 2 — Real-Stack Integration Tests (`Testcontainers`):**
   * Spins up real PostgreSQL 16, Redis 7.2, FastAPI (`TestClient`/`httpx.AsyncClient`), and a live Celery worker with a deterministic `MockAgentRunner`.
   * Verifies: full streaming run, HITL pause/resume across two distinct worker invocations, mid-stream SSE disconnect + replay from Redis and Postgres cold archive, cooperative cancellation, and double-submit idempotency.
3. **Tier 3 — Protocol Conformance Tests:**
   * Validates AG-UI wire payloads against official AG-UI TypeScript/Python schemas.
   * Validates MCP server/client handshakes against the official MCP Inspector / conformance suite.
4. **Tier 4 — Chaos & Load Testing (`Locust` / `k6`):**
   * Simulates `500` concurrent SSE streams across 3 FastAPI replicas while killing a FastAPI pod and a Celery worker mid-run.
   * Confirms zero orphaned `RUNNING` rows after reaper sweep and zero memory leaks in persistent Celery worker event loops over 10,000 tasks.

---

## 4. Database Migrations & Zero-Downtime Upgrades

1. **Isolated Migration CLI:** Package ships `agent-harness db upgrade --url $DATABASE_URL` wrapping Alembic scoped exclusively to schema `agent_harness` and version table `agent_harness.alembic_version`.
2. **Expand-and-Contract Rule:** All schema migrations MUST be backward-compatible with the previous minor version of FastAPI and Celery workers so rolling Kubernetes deployments never fail mid-rollout.
3. **Checkpoint Schema Versioning:** `ah_checkpoints.schema_version` enables zero-downtime runner upgrades. If a run pauses on v1 and resumes after deploying v2, the loader executes a pure migration function `migrate_checkpoint_v1_to_v2(data)` before feeding state to the runner.
4. **Data Retention Jobs (`ah.maintenance` Beat Schedule):**
   * Every 60s: Expire `ah_interrupts` past `expires_at`; reap stale `RUNNING` runs with expired heartbeats.
   * Daily: Prune expired `ah_idempotency_keys`; drop/archive `ah_run_events` partitions older than host retention policy (default 90 days).

---

## 5. Phased Implementation Roadmap

### Phase 1: Core Runtime & Streaming Skeleton (Weeks 1–2)
* **Deliverables:**
  * `agent-harness-core` (Plugin, Tool, `PluginContext`, `AgentRunner` protocol, AG-UI event models).
  * `agent-harness-storage` (Postgres DDL + Alembic migrations + Redis Streams bus + distributed locks).
  * `agent-harness-fastapi` (`POST /runs`, `GET /runs/{id}/events` with `Last-Event-ID`, `POST /cancel`, Auth DI).
  * `agent-harness-celery` (persistent asyncio loop runner + `ah.interactive` queue + deterministic `MockAgentRunner` + 1 real LLM runner).
* **Exit Criteria:** End-to-end streaming run survives a forced browser refresh and FastAPI restart with 0 dropped tokens.

### Phase 2: Pause/Resume, Skills & Frontend SDK (Weeks 3–4)
* **Deliverables:**
  * `ah_checkpoints` + `ah_interrupts` + `POST /runs/{id}/resume` lifecycle.
  * `SKILL.md` progressive disclosure loader + sandboxed reference reader.
  * `@harness/client` (fetch SSE transport, jittered reconnect, JSON Patch state engine).
  * `@harness/react` (`HarnessProvider`, Artifact Registry with Zod + ErrorBoundary, Frontend Tool Registry, HITL Approval Registry, `useAgentRun`, `useAgentContext`).
* **Exit Criteria:** A sample plugin executes a backend tool, emits a typed React chart artifact, pauses for a HITL approval modal, triggers a frontend form-prefill tool, and completes cleanly across two separate Celery tasks.

### Phase 3: MCP Federation, Security Hardening & Observability (Weeks 5–6)
* **Deliverables:**
  * Remote MCP client integration (Streamable HTTP + tool schema caching + circuit breaker) and optional `/mcp` server endpoint.
  * RBAC/ABAC scope enforcement, PII/secret redaction pipeline, SSRF guard, per-tenant Redis rate limiter.
  * OpenTelemetry trace propagation (React → FastAPI → Celery → LLM/MCP) and Prometheus `/metrics` instrumentation.
  * `ah.maintenance` Beat tasks (interrupt expiration, stale run reaper, partition/idempotency pruning).
* **Exit Criteria:** Passes full 4-tier test suite including chaos kill tests and 500-stream load test.

### Phase 4: Host App Pilot & Developer Experience Polish (Weeks 7–8)
* **Deliverables:**
  * Plugin template scaffolding CLI (`agent-harness init-plugin my-domain`).
  * Storybook / Mock Event Stream harness for frontend developers to test Artifact Renderers without running Celery/LLMs locally.
  * Pilot deployment of 2 real domain plugins in the target web application.
* **Exit Criteria:** A product engineer unfamiliar with harness internals can author and ship a new backend tool + `SKILL.md` + React artifact renderer in under half a day without modifying any core harness code.