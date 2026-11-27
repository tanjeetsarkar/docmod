# 02. Backend SDK, Data Model & Protocol Specification

**Status:** Draft for Engineering Review  
**Scope:** PostgreSQL Schema, Redis Keyspace, FastAPI Control Plane API, Plugin/Skill/Tool SDK Contracts, MCP Integration, and Runner Adapter Interface.

---

## 1. PostgreSQL Data Model Specification

All harness tables reside in a dedicated PostgreSQL schema (`agent_harness`, configurable) with an independent Alembic version table (`agent_harness.alembic_version`) so migrations never collide with host application migrations.

### 1.1 Run State Machine (Strict Transitions)

```text
                +----------+
                |  QUEUED  |<--------------------+
                +----+-----+                     |
                     | (worker acquires lock)    | (POST /resume resolves interrupt)
                     v                           |
                +----------+     (HITL / FE)  +--+----------------+
                | RUNNING  |----------------->| WAITING_FOR_INPUT |
                +----+-----+                  +--+----------------+
                     |                           |
       +-------------+-------------+-------------+
       |             |             |             | (cancel / expire)
       v             v             v             v
+-----------+  +----------+  +-----------+  +-----------+
| COMPLETED |  |  FAILED  |  | TIMED_OUT |  | CANCELLED |
+-----------+  +----------+  +-----------+  +-----------+
```

*`CANCELLING` is an intermediate transient state between `RUNNING` and `CANCELLED` while an active worker aborts cleanly.*

### 1.2 Complete DDL Specification

```sql
CREATE SCHEMA IF NOT EXISTS agent_harness;

-- 1. Conversation / Workflow Threads
CREATE TABLE agent_harness.ah_threads (
    id              UUID PRIMARY KEY,
    tenant_id       TEXT NOT NULL,
    created_by      TEXT NOT NULL,
    agent_id        TEXT NOT NULL,
    title           TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);
CREATE INDEX idx_ah_threads_tenant_created ON agent_harness.ah_threads (tenant_id, created_at DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_ah_threads_tenant_actor   ON agent_harness.ah_threads (tenant_id, created_by, updated_at DESC);

-- 2. Individual Agent Executions (Runs)
CREATE TABLE agent_harness.ah_runs (
    id                  UUID PRIMARY KEY,
    thread_id           UUID NOT NULL REFERENCES agent_harness.ah_threads(id) ON DELETE CASCADE,
    tenant_id           TEXT NOT NULL,
    actor_id            TEXT NOT NULL,
    agent_id            TEXT NOT NULL,
    queue_name          TEXT NOT NULL DEFAULT 'ah.interactive',
    status              TEXT NOT NULL CHECK (status IN (
                            'QUEUED','RUNNING','WAITING_FOR_INPUT',
                            'CANCELLING','CANCELLED','COMPLETED','FAILED','TIMED_OUT'
                        )),
    version             INTEGER NOT NULL DEFAULT 1, -- Optimistic locking counter
    input_payload       JSONB NOT NULL,             -- User prompt, app context, frontend tool schemas
    output_summary      JSONB,                      -- Final structured result or error object
    error_code          TEXT,
    error_message       TEXT,
    celery_task_id      TEXT,
    token_usage         JSONB NOT NULL DEFAULT '{"prompt":0,"completion":0,"cached":0,"cost_usd":0}'::jsonb,
    last_event_seq      BIGINT NOT NULL DEFAULT 0,
    heartbeat_at        TIMESTAMPTZ,
    started_at          TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_ah_runs_thread_created ON agent_harness.ah_runs (thread_id, created_at DESC);
CREATE INDEX idx_ah_runs_tenant_status  ON agent_harness.ah_runs (tenant_id, status, updated_at DESC);
CREATE INDEX idx_ah_runs_stale_reaper   ON agent_harness.ah_runs (status, heartbeat_at) WHERE status = 'RUNNING';

-- 3. Execution Checkpoints (Durable Pause/Resume & Crash Recovery)
CREATE TABLE agent_harness.ah_checkpoints (
    id                  UUID PRIMARY KEY,
    run_id              UUID NOT NULL REFERENCES agent_harness.ah_runs(id) ON DELETE CASCADE,
    thread_id           UUID NOT NULL,
    tenant_id           TEXT NOT NULL,
    step_index          INTEGER NOT NULL,
    schema_version      INTEGER NOT NULL DEFAULT 1, -- Allows zero-downtime runner upgrades
    runner_name         TEXT NOT NULL,
    messages            JSONB NOT NULL,             -- Canonical normalized message history
    shared_state        JSONB NOT NULL DEFAULT '{}'::jsonb, -- AG-UI synchronized state snapshot
    active_skills       TEXT[] NOT NULL DEFAULT '{}',
    runner_metadata     JSONB NOT NULL DEFAULT '{}'::jsonb, -- Opaque runner-specific state
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (run_id, step_index)
);
CREATE INDEX idx_ah_checkpoints_thread_latest ON agent_harness.ah_checkpoints (thread_id, created_at DESC);

-- 4. Pending & Resolved Interrupts (HITL Approvals + Frontend Tools)
CREATE TABLE agent_harness.ah_interrupts (
    id                  UUID PRIMARY KEY,
    run_id              UUID NOT NULL REFERENCES agent_harness.ah_runs(id) ON DELETE CASCADE,
    tenant_id           TEXT NOT NULL,
    kind                TEXT NOT NULL CHECK (kind IN ('APPROVAL', 'FRONTEND_TOOL', 'USER_INPUT')),
    tool_call_id        TEXT NOT NULL,
    tool_name           TEXT NOT NULL,
    payload             JSONB NOT NULL,             -- Args, risk level, UI prompt metadata
    status              TEXT NOT NULL CHECK (status IN ('PENDING','RESOLVED','REJECTED','EXPIRED','CANCELLED')),
    resolution_payload  JSONB,                      -- Approved/denied decision or frontend tool output
    resolved_by         TEXT,
    expires_at          TIMESTAMPTZ NOT NULL,
    resolved_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_ah_interrupts_run_pending ON agent_harness.ah_interrupts (run_id, status) WHERE status = 'PENDING';
CREATE INDEX idx_ah_interrupts_expiry      ON agent_harness.ah_interrupts (expires_at) WHERE status = 'PENDING';

-- 5. Typed Artifacts (Structured Outcomes Bound to Frontend Renderers)
CREATE TABLE agent_harness.ah_artifacts (
    id                  UUID PRIMARY KEY,
    run_id              UUID NOT NULL REFERENCES agent_harness.ah_runs(id) ON DELETE CASCADE,
    thread_id           UUID NOT NULL,
    tenant_id           TEXT NOT NULL,
    schema_id           TEXT NOT NULL,              -- e.g. "billing.invoice_draft.v1"
    title               TEXT,
    payload             JSONB,                      -- Inline JSON for payloads <= 256 KB
    blob_uri            TEXT,                       -- S3/GCS URI for large binaries/datasets
    checksum_sha256     TEXT,
    source_tool         TEXT,
    metadata            JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_ah_artifacts_run_id       ON agent_harness.ah_artifacts (run_id, created_at ASC);
CREATE INDEX idx_ah_artifacts_thread_id    ON agent_harness.ah_artifacts (thread_id, created_at DESC);
CREATE INDEX idx_ah_artifacts_tenant_schema ON agent_harness.ah_artifacts (tenant_id, schema_id);

-- 6. Cold Archive of AG-UI Events (Durable Replay After Redis TTL)
-- Recommend native PostgreSQL monthly RANGE partitioning on `created_at` in high-volume production.
CREATE TABLE agent_harness.ah_run_events (
    run_id              UUID NOT NULL REFERENCES agent_harness.ah_runs(id) ON DELETE CASCADE,
    seq                 BIGINT NOT NULL,
    event_type          TEXT NOT NULL,
    payload             JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (run_id, seq)
);

-- 7. Immutable Tool & Skill Audit Log (Compliance, Cost, Debugging)
CREATE TABLE agent_harness.ah_tool_audit_logs (
    id                  UUID PRIMARY KEY,
    run_id              UUID NOT NULL,
    thread_id           UUID NOT NULL,
    tenant_id           TEXT NOT NULL,
    actor_id            TEXT NOT NULL,
    plugin_name         TEXT NOT NULL,
    tool_name           TEXT NOT NULL,
    execution_target    TEXT NOT NULL CHECK (execution_target IN ('BACKEND_LOCAL','MCP_REMOTE','FRONTEND')),
    tool_call_id        TEXT NOT NULL,
    input_args_redacted JSONB NOT NULL,             -- PII/secret redacted before persistence
    output_summary      JSONB,
    status              TEXT NOT NULL CHECK (status IN ('SUCCESS','ERROR','DENIED','TIMEOUT','CANCELLED')),
    error_code          TEXT,
    duration_ms         INTEGER NOT NULL,
    trace_id            TEXT,                       -- OpenTelemetry Trace ID
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_ah_audit_tenant_time ON agent_harness.ah_tool_audit_logs (tenant_id, created_at DESC);
CREATE INDEX idx_ah_audit_run_id      ON agent_harness.ah_tool_audit_logs (run_id, created_at ASC);

-- 8. API Idempotency Ledger
CREATE TABLE agent_harness.ah_idempotency_keys (
    tenant_id           TEXT NOT NULL,
    idempotency_key     TEXT NOT NULL,
    request_hash        TEXT NOT NULL,
    http_status         INTEGER NOT NULL,
    response_body       JSONB NOT NULL,
    expires_at          TIMESTAMPTZ NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (tenant_id, idempotency_key)
);
CREATE INDEX idx_ah_idempotency_expiry ON agent_harness.ah_idempotency_keys (expires_at);
```

### 1.3 Row-Level Security (Optional Defense-in-Depth)

Every repository query MUST filter by `tenant_id = principal.tenant_id`. Hosts requiring database-enforced isolation can enable Postgres RLS on all `ah_*` tables using `SET LOCAL agent_harness.tenant_id = :tenant_id` inside the transaction boundary.

---

## 2. Redis Keyspace & Streaming Specification

All Redis keys use a configurable namespace prefix (default `ah:`).

| Key Pattern | Redis Type | TTL | Purpose & Rules |
| :--- | :--- | :--- | :--- |
| `ah:stream:{run_id}` | Stream | 24h after terminal event | Ordered AG-UI event stream. Written via `XADD ... MAXLEN ~ 5000` with fields `seq`, `type`, `data` (JSON). |
| `ah:seq:{run_id}` | String (Int) | 24h | Atomic monotonic counter (`INCR`) ensuring strictly sequential `seq` IDs across multiple Celery tasks (initial run + resumes). |
| `ah:lock:{run_id}` | String | 60s (renewed every 15s) | Distributed mutex (`SET NX PX 60000`) preventing concurrent Celery workers from executing the same run simultaneously. Value = unique worker token; released via Lua compare-and-delete. |
| `ah:cancel:{run_id}` | String | 1h | Set to `"1"` on `POST /cancel`. Checked cooperatively by active workers. |
| `ah:cancel_ch:{run_id}` | Pub/Sub Channel | Ephemeral | Instant wake-up signal accompanying `ah:cancel:{run_id}` so workers abort in-flight LLM/MCP awaits in `<50ms` rather than waiting for polling. |
| `ah:rl:{tenant_id}:{bucket}` | ZSET / Lua | Window size | Sliding-window rate limit for concurrent runs and requests per minute. |

### 2.1 Event Dual-Write Guarantee

To balance sub-10ms streaming latency with durability:
1. During execution, the worker buffers emitted AG-UI events in memory while immediately calling `XADD` to Redis Streams.
2. At every **step boundary** (checkpoint commit) and on **terminal completion/failure**, the worker bulk-inserts all buffered events into `agent_harness.ah_run_events` inside the same database transaction as the checkpoint/status update.
3. This guarantees that even if Redis restarts after a run completes (or pauses), the complete event log exists in PostgreSQL.

---

## 3. FastAPI Control Plane Specification

### 3.1 Host Mounting Contract

```python
from typing import Protocol, AsyncContextManager
from fastapi import FastAPI, Request
from sqlalchemy.ext.asyncio import AsyncSession

class ExecutionPrincipal(BaseModel):
    tenant_id: str
    actor_id: str
    roles: frozenset[str] = frozenset()
    scopes: frozenset[str] = frozenset()
    attributes: dict[str, Any] = {}  # ABAC attributes (e.g., department, tier)

class AuthProvider(Protocol):
    async def resolve_principal(self, request: Request) -> ExecutionPrincipal:
        """Validate JWT/session cookie and return verified principal or raise HTTPException(401)."""
        ...

class SecretResolver(Protocol):
    async def get_secret(self, tenant_id: str, key: str) -> str:
        """Fetch tenant- or app-scoped secrets (Vault, AWS Secrets Manager, KMS)."""
        ...

class HarnessConfig(BaseModel):
    database_url: str
    redis_url: str
    schema_name: str = "agent_harness"
    default_queue: str = "ah.interactive"
    sse_heartbeat_seconds: int = 15
    interrupt_default_ttl_seconds: int = 1800
    max_steps_per_run: int = 25
    max_concurrent_runs_per_tenant: int = 20
    enable_mcp_server_endpoint: bool = False
    enable_a2a_agent_card: bool = False
```

Host wiring:
```python
harness = AgentHarness(
    config=config,
    auth_provider=MyAppAuthProvider(),
    secret_resolver=MyVaultSecretResolver(),
    runner_factory=PydanticAIRunnerFactory(...),
)
harness.discover_plugins()  # Loads pyproject.toml entry_points
harness.register_plugin(custom_in_repo_plugin)

app.include_router(harness.create_router(), prefix="/api/v1/agents", tags=["Agents"])
```

### 3.2 REST & SSE Endpoint Reference

All endpoints require authentication via `AuthProvider` and enforce `tenant_id` scoping.

| Method & Path | Headers | Request Body / Params | Response |
| :--- | :--- | :--- | :--- |
| `GET /capabilities` | `Authorization` | — | `200 OK`: List of agents, enabled skills metadata, and version info authorized for the caller's roles. |
| `POST /threads` | `Authorization` | `{ "agent_id": str, "title"?: str, "metadata"?: obj }` | `201 Created`: Thread object (`id`, `created_at`, ...). |
| `GET /threads/{thread_id}` | `Authorization` | — | `200 OK`: Thread metadata, recent runs, latest shared state snapshot, and persisted artifacts. |
| `POST /runs` | `Authorization`, `Idempotency-Key` (req) | `{ "thread_id"?: uuid, "agent_id": str, "input": { "messages": [...], "state"?: obj, "context"?: obj, "frontend_tools"?: ToolSchema[] }, "queue"?: "interactive"\|"background" }` | `202 Accepted`: `{ "run_id": uuid, "thread_id": uuid, "status": "QUEUED", "stream_url": "/.../runs/{id}/events" }` |
| `GET /runs/{run_id}` | `Authorization` | — | `200 OK`: Current run status, token usage, pending interrupts, and artifact references. |
| `GET /runs/{run_id}/events` | `Authorization`, `Last-Event-ID` (opt) | `Accept: text/event-stream` | `200 OK` (`text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`): AG-UI event stream. |
| `POST /runs/{run_id}/resume` | `Authorization`, `Idempotency-Key` (req) | `{ "interrupt_id": uuid, "decision"?: "approve"\|"reject", "payload": obj }` | `202 Accepted`: `{ "run_id": uuid, "status": "QUEUED" }`. Returns `409 Conflict` if interrupt already resolved or expired. |
| `POST /runs/{run_id}/cancel` | `Authorization` | `{ "reason"?: str }` | `200 OK`: `{ "run_id": uuid, "status": "CANCELLING"\|"CANCELLED" }`. |
| `GET /artifacts/{artifact_id}` | `Authorization` | — | `200 OK`: Full artifact payload (or short-lived presigned download URL if `blob_uri` is set). |

---

## 4. Plugin, Skill, and Tool SDK Specification

### 4.1 `PluginContext` (The Sandboxed Execution Boundary)

Every backend tool receives `ctx: PluginContext` injected by the harness. Tools MUST NOT read `os.environ` directly or open unmanaged database pools.

```python
@dataclass(frozen=True)
class PluginContext:
    run_id: UUID
    thread_id: UUID
    principal: ExecutionPrincipal
    trace_id: str
    cancellation_token: CancellationToken
    # Scoped capabilities:
    emit_event: Callable[[AGUIEvent], Awaitable[None]]
    emit_artifact: Callable[[str, BaseModel | dict, str | None], Awaitable[UUID]]
    update_state: Callable[[list[JsonPatchOp]], Awaitable[None]]
    get_secret: Callable[[str], Awaitable[str]]
    get_service: Callable[[type[T]], T]  # Typed access to host-registered read/write services
    logger: structlog.BoundLogger        # Pre-bound with run_id, tenant_id, tool_name
```

### 4.2 Tool Contract (MCP-Aligned)

Tools are declared with Pydantic v2 input/output models. The harness derives JSON Schema automatically and validates inputs/outputs at runtime.

```python
class ToolPolicy(BaseModel):
    required_scopes: frozenset[str] = frozenset()
    requires_approval: bool = False
    approval_risk_level: Literal["low", "medium", "high"] = "low"
    timeout_ms: int = 30_000
    idempotent: bool = False
    max_retries: int = 0
    redact_input_fields: frozenset[str] = frozenset()
    output_artifact_schema_id: str | None = None  # Links output directly to a React renderer

# Developer authoring example:
plugin = HarnessPlugin(
    name="billing",
    version="1.2.0",
    description="Invoice analysis and draft creation capabilities.",
)

class ForecastInput(BaseModel):
    customer_id: str = Field(..., description="Internal customer identifier")
    horizon_days: int = Field(30, ge=1, le=365)

class ForecastOutput(BaseModel):
    projected_mrr_usd: float
    confidence: float
    line_items: list[dict[str, Any]]

@plugin.tool(
    name="billing.forecast_revenue",
    description="Projects recurring revenue for a customer over N days.",
    policy=ToolPolicy(
        required_scopes=frozenset({"billing:read"}),
        idempotent=True,
        timeout_ms=15_000,
        output_artifact_schema_id="billing.revenue_forecast.v1",
    ),
)
async def forecast_revenue(ctx: PluginContext, params: ForecastInput) -> ForecastOutput:
    billing_svc = ctx.get_service(BillingServiceProtocol)
    result = await billing_svc.compute_forecast(ctx.principal.tenant_id, params.customer_id, params.horizon_days)
    # Automatically persisted to ah_artifacts and streamed to React because output_artifact_schema_id is set
    return ForecastOutput(**result)
```

### 4.3 Agent Skills (`SKILL.md`) Specification

Plugins bundle domain workflows following the open Agent Skills directory layout:

```text
my_billing_plugin/
├── plugin.py
└── skills/
    └── reconcile-overdue-invoices/
        ├── SKILL.md              # Required: YAML frontmatter + Markdown workflow
        ├── references/           # Optional: Policy docs loaded on demand
        │   └── dunning-rules.md
        └── assets/               # Optional: JSON templates / schemas
            └── email-template.json
```

**`SKILL.md` Frontmatter Contract:**
```yaml
---
name: reconcile-overdue-invoices
description: Investigates overdue customer invoices, cross-checks payment ledger discrepancies, and prepares dunning drafts.
version: 1.0.0
required_scopes:
  - billing:read
  - billing:write
allowed_tools:
  - billing.forecast_revenue
  - billing.fetch_ledger
  - ui.open_dunning_modal
---
# Reconcile Overdue Invoices
1. Call `billing.fetch_ledger` for the target account...
```

**3-Stage Progressive Disclosure Runtime:**
1. **Stage 1 (Catalog — Startup):** Harness parses YAML frontmatter only. At run start, only skills authorized for `principal.scopes` are injected into the system prompt catalog (`name` + `description`, ~80 tokens per skill).
2. **Stage 2 (Activation — On Demand):** The harness provides a built-in meta-tool `harness.activate_skill(skill_name)`. When invoked by the LLM, the harness loads the Markdown body into context, records the skill in `ah_checkpoints.active_skills`, and unlocks any `allowed_tools` scoped to that skill.
3. **Stage 3 (Resources — Sandboxed Read):** A built-in read-only tool `harness.read_skill_reference(skill_name, relative_path)` reads files strictly inside `references/` or `assets/` after resolving canonical paths (`Path.resolve().is_relative_to(skill_root)`) to block path-traversal attacks. Arbitrary script execution from `scripts/` is **disabled by default** unless explicitly routed to an isolated sandbox container.

### 4.4 Plugin Discovery & Lifecycle

Plugins register via standard Python entry points in `pyproject.toml`:

```toml
[project.entry-points."agent_harness.plugins"]
billing = "my_billing_plugin:plugin"
```

Startup validation rules (fail-fast on boot):
* Duplicate plugin names or duplicate fully-qualified tool names (`{plugin}.{tool}`) MUST abort startup with `PluginConflictError`.
* Every tool's Pydantic schema MUST serialize cleanly to JSON Schema Draft 2020-12.
* Every `SKILL.md` `allowed_tools` reference MUST resolve to a known backend tool, remote MCP tool, or declared frontend tool pattern (`ui.*`).

### 4.5 Bi-Directional MCP Integration

1. **Harness as MCP Client (Consuming External Tools):**
   * Host configures remote MCP servers (`Streamable HTTP` transport with OAuth/Bearer token via `SecretResolver`, or isolated `stdio` for local dev).
   * Tools discovered via `tools/list` are namespaced as `mcp.{server_alias}.{tool_name}` and wrapped with the same `ToolPolicy` (timeouts, RBAC scopes, audit logging, circuit breaker).
   * Tool schema snapshots are cached in Redis (`TTL 300s`) with background refresh to avoid adding MCP handshake latency to every run.
2. **Harness as MCP Server (Exposing Plugins Externally, Optional):**
   * When `enable_mcp_server_endpoint=True`, FastAPI mounts an authenticated Streamable HTTP MCP endpoint (`/mcp`) exposing authorized plugin tools to external MCP clients (e.g., IDE copilots or Claude/Gemini desktop clients) using the exact same `AuthProvider` and audit pipeline.

---

## 5. Swappable `AgentRunner` Engine Contract

To avoid vendor/framework lock-in, the Celery execution engine delegates reasoning turns to an implementation of `AgentRunner`:

```python
class RunnerTurnResult(BaseModel):
    status: Literal["CONTINUE", "COMPLETED", "INTERRUPT", "ERROR"]
    messages: list[CanonicalMessage]
    tool_calls: list[ToolCallRequest] = []
    interrupts: list[InterruptRequest] = []
    usage: TokenUsage
    runner_metadata: dict[str, Any] = {}

class AgentRunner(Protocol):
    name: str

    async def step(
        self,
        *,
        messages: list[CanonicalMessage],
        system_prompt: str,
        tools: list[CanonicalToolSchema],
        shared_state: dict[str, Any],
        runner_metadata: dict[str, Any],
        emit: Callable[[AGUIEvent], Awaitable[None]],
        cancel_token: CancellationToken,
    ) -> RunnerTurnResult:
        """Execute a single LLM reasoning turn, streaming text/tool-arg deltas via `emit`."""
        ...
```

**Why Single-Step Turn Control Lives in the Harness (Not Inside the LLM Framework):**
By making the harness own the outer `while step < max_steps` loop:
* Checkpointing to `ah_checkpoints` happens consistently after every turn regardless of whether the runner is raw OpenAI/Anthropic/Gemini, PydanticAI, or LangGraph.
* Token budgets, step limits, cancellation checks, HITL interrupts, and frontend tool routing work identically across all runners.
* Tool execution, RBAC checks, PII redaction, and `ah_tool_audit_logs` cannot be bypassed by an underlying framework.

---

## 6. Standardized Error Taxonomy

All backend and tool failures map to deterministic machine-readable error codes emitted in `RUN_ERROR` and HTTP responses:

| Error Code | HTTP / Retryable | Meaning |
| :--- | :--- | :--- |
| `AUTH_UNAUTHORIZED` | `401` / No | Invalid or missing credentials |
| `AUTH_FORBIDDEN_SCOPE` | `403` / No | Principal lacks required scope for agent, skill, or tool |
| `RATE_LIMIT_EXCEEDED` | `429` / Yes (Backoff) | Tenant concurrency or RPM quota exceeded |
| `IDEMPOTENCY_CONFLICT` | `409` / No | Same `Idempotency-Key` reused with a different request payload |
| `INTERRUPT_EXPIRED` | `409` / No | Resume attempted after `expires_at` or on already-resolved interrupt |
| `TOOL_VALIDATION_ERROR` | Tool Error / LLM Retry | LLM supplied arguments failing Pydantic/JSON Schema validation |
| `TOOL_TIMEOUT` | Tool Error / Configurable | Tool exceeded `policy.timeout_ms` |
| `TOOL_EXECUTION_ERROR` | Tool Error / Configurable | Unhandled exception inside plugin tool (sanitized before sending to client) |
| `LLM_PROVIDER_ERROR` | `502` / Auto-retried | Upstream model API failure after retry budget exhausted |
| `RUN_MAX_STEPS_EXCEEDED` | Terminal / No | Agent exceeded `max_steps_per_run` safeguard |
| `RUN_CANCELLED` | Terminal / No | Cancelled by user or system policy |