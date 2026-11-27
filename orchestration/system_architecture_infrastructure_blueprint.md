# 01. System Architecture & Infrastructure Blueprint

**Status:** Draft for Engineering Review  
**Target Stack:** FastAPI (Python 3.11+), Celery 5.4+, Redis 7.2+, PostgreSQL 16+, Vite + React 18/19 (TypeScript 5.x)  
**Adopted Open Protocols:** Model Context Protocol (MCP), Agent Skills (`SKILL.md`), Agent-User Interaction Protocol (AG-UI), optional Agent2Agent (A2A)

---

## 1. Purpose, Scope, and Architectural Tenets

This document defines the production architecture for a **business-agnostic Agentic Harness SDK**. The harness provides standardized runtime infrastructure—orchestration, durable state, streaming transport, plugin/skill loading, tool execution, human-in-the-loop (HITL) pausing, and frontend UI integration—so product developers only write domain-specific **Plugins, Skills, Tools, and React Artifact/Action Handlers**.

### 1.1 Architectural Tenets (Non-Negotiable)

1. **Zero Business Domain Leakage:** Core packages MUST NOT import host application models, business entities, authentication implementations, or UI themes. All host integration happens via explicit dependency-injection interfaces and registries.
2. **Protocol-First Interoperability:** Internal contracts MUST align with open specifications:
   * **MCP** for tool schemas, invocation semantics, and external tool federation.
   * **Agent Skills (`SKILL.md`)** for progressive-disclosure procedural workflows.
   * **AG-UI** for backend-to-frontend streaming, shared state patches, frontend tools, and interrupts.
3. **Never Block Workers on Waiting:** Celery workers MUST NOT block or sleep while awaiting human approval or frontend tool execution. State MUST checkpoint to PostgreSQL, release the worker slot, and resume via a new Celery task upon input.
4. **Durable Streaming Over Ephemeral Pub/Sub:** Real-time events MUST flow through **Redis Streams** (with PostgreSQL archive fallback) rather than raw Redis Pub/Sub so browser reloads, mobile network drops, and multi-replica FastAPI deployments never lose events.
5. **Swappable Execution Engine:** The LLM reasoning loop MUST sit behind an `AgentRunner` protocol so the host can run a lightweight native loop, PydanticAI, or LangGraph without rewriting plugins, skills, or frontend code.
6. **Strict Multi-Tenancy & Least Privilege:** Every execution is bound to an immutable `ExecutionPrincipal` (tenant ID, actor ID, roles, scopes). Plugins never access raw environment variables or unscoped database connections.

---

## 2. Package & Monorepo Distribution Architecture

The SDK is structured as modular packages so host applications only install what each runtime tier needs.

```text
agent-harness/
├── python/
│   ├── agent-harness-core/        # Zero web/worker deps: Protocols, Plugin/Skill/Tool SDK, AG-UI models, MCP bridge
│   ├── agent-harness-storage/     # SQLAlchemy 2.0 async models, Alembic migration env, Postgres repositories, Redis Streams bus
│   ├── agent-harness-fastapi/     # Mountable APIRouter, SSE streamer, DI hooks, Auth/Tenant middleware adapters
│   ├── agent-harness-celery/      # Celery app integration, persistent asyncio loop runner, tasks, beat cleanup jobs
│   └── agent-harness-runners/     # Swappable LLM loop adapters (native-openai/anthropic/gemini, pydantic-ai, langgraph)
└── typescript/
    ├── @harness/client/           # Framework-agnostic AG-UI SSE client, reconnect/replay engine, JSON Patch state store
    └── @harness/react/            # React Provider, Artifact Registry, Frontend Tool Registry, HITL handlers, hooks
```

### 2.1 Host Application Integration Boundary

A host application embeds the harness with **three explicit wiring points** and zero fork requirements:

1. **FastAPI Process:** Calls `harness.mount(app, prefix="/api/v1/agents")` passing `AuthProvider`, `DbSessionFactory`, and plugin discovery config.
2. **Celery Worker Process:** Calls `harness.register_celery_tasks(celery_app)` and attaches the worker lifecycle hooks (`worker_process_init`, `worker_process_shutdown`).
3. **Vite + React App:** Wraps the application (or feature subtree) in `<HarnessProvider client={client} registries={registries}>` and registers domain artifact renderers and frontend tools.

---

## 3. High-Level System Topology

```text
+----------------------------------------------------------------------------------------+
|                                 CLIENT TIER (Browser)                                  |
|  Vite + React Host Application                                                         |
|  +----------------------------------------------------------------------------------+  |
|  | @harness/react                                                                   |  |
|  |  - HarnessProvider & @harness/client (Fetch SSE + Last-Event-ID + JSON Patch)    |  |
|  |  - Artifact Registry (Typed schema -> React Component + Zod + ErrorBoundary)     |  |
|  |  - Frontend Tool Registry (Agent-invoked UI actions -> POST /resume)             |  |
|  |  - Headless Outcome Hooks (useAgentRun -> TanStack Query / Store invalidation)   |  |
|  +----------------------------------------------------------------------------------+  |
+-------------------------------------------+--------------------------------------------+
                                            | HTTPS: REST (JSON) + AG-UI SSE Stream
                                            v
+----------------------------------------------------------------------------------------+
|                          API / CONTROL PLANE (FastAPI Replicas)                        |
|  Stateless Horizontal Scale behind L7 Load Balancer (SSE buffering disabled)           |
|  +----------------------------------------------------------------------------------+  |
|  | agent-harness-fastapi (Mounted APIRouter)                                        |  |
|  |  - Auth & Tenant Principal Resolver (via Host FastAPI Depends)                   |  |
|  |  - Idempotency Guard & Rate Limiter (Redis Lua scripts)                          |  |
|  |  - Run Control Endpoints: POST /runs, POST /runs/{id}/resume, POST /cancel       |  |
|  |  - SSE Streamer: Reads Redis Stream (XREAD BLOCK) -> falls back to Postgres      |  |
|  |  - Optional MCP Server Endpoint (/mcp) & A2A Card (/.well-known/agent.json)      |  |
|  +----------------------------------------------------------------------------------+  |
+-------------------+---------------------------------------------+----------------------+
                    | Enqueue Tasks / Read Streams / Locks        | Durable CRUD / Fallback
                    v                                             v
+-------------------------------------------+   +----------------------------------------+
|           REDIS 7.2+ CLUSTER / HA         |   |         POSTGRESQL 16+ (Primary)       |
|  - Celery Broker (DB 0 / Prefix: celery)  |   |  Schema: `agent_harness` (Isolated)    |
|  - AG-UI Event Streams (`ah:stream:{id}`) |   |  - ah_threads, ah_runs                 |
|  - Cancellation Flags (`ah:cancel:{id}`)  |   |  - ah_checkpoints (JSONB + version)    |
|  - Distributed Run Locks (`ah:lock:{id}`) |   |  - ah_run_events (cold archive)        |
|  - Sliding Window Rate Limits             |   |  - ah_interrupts (HITL / FE Tools)     |
+-------------------+-----------------------+   |  - ah_artifacts (typed outputs)        |
                    | Dequeue Tasks / XADD      |  - ah_tool_audit_logs (compliance)     |
                    v                           +-------------------+--------------------+
+-------------------------------------------+                       ^
|     EXECUTION PLANE (Celery Workers)      |                       |
|  Isolated Queues & Autoscale Pools:       |                       |
|  1. `ah.interactive` (Low-latency, high   |                       |
|     priority, soft timeout 120s)          |                       |
|  2. `ah.background` (Batch/scheduled,     |   Checkpoint Write,   |
|     soft timeout 900s)                    |   Audit Log Write,    |
|  3. `ah.maintenance` (Event archival,     |   Artifact Persist    |
|     expired interrupt sweep, pruning)     |                       |
|  +-------------------------------------+  |                       |
|  | Per-Worker Persistent AsyncIO Loop  |--+-----------------------+
|  |  - Plugin & Skill Registry (SKILL.md)|
|  |  - Swappable AgentRunner Engine     |-----> External / Internal LLM APIs
|  |  - Tool Executor (Local + Remote MCP)|-----> Remote MCP Servers / Host Services
|  +-------------------------------------+  |
+-------------------------------------------+
```

---

## 4. End-to-End Runtime Lifecycles

### 4.1 Lifecycle A: Standard Streaming Run

```text
React Client                 FastAPI API                  Redis                      Postgres                   Celery Worker
     |                            |                         |                           |                             |
     |-- POST /runs ------------->|                         |                           |                             |
     |   (Idempotency-Key, input) |                         |                           |                             |
     |                            |-- Check Idempotency --->|                           |                             |
     |                            |-- INSERT ah_runs (QUEUED) ------------------------->|                             |
     |                            |-- Enqueue execute_run ->|                           |                             |
     |<-- 202 {run_id, stream} ---|                         |                           |                             |
     |                            |                         |                           |                             |
     |-- GET /runs/{id}/events -->|                         |                           |                             |
     |   (Accept: text/event-str) |-- XREAD BLOCK --------->|                           |                             |
     |                            |                         |--- Dequeue execute_run ------------------------------>|
     |                            |                         |<-- Acquire ah:lock:{id} ------------------------------|
     |                            |                         |                           |<-- UPDATE ah_runs (RUNNING)-|
     |                            |                         |<-- XADD RUN_STARTED ----------------------------------|
     |<-- SSE: RUN_STARTED -------|<-- Stream Entry --------|                           |                             |
     |                            |                         |                           |    [Load Skills + LLM Call] |
     |                            |                         |<-- XADD TEXT_DELTA -----------------------------------|
     |<-- SSE: TEXT_DELTA --------|<-- Stream Entry --------|                           |                             |
     |                            |                         |                           |    [Execute Backend Tool]   |
     |                            |                         |                           |<-- INSERT ah_tool_audit_log-|
     |                            |                         |                           |<-- INSERT ah_artifacts -----|
     |                            |                         |<-- XADD CUSTOM(artifact) -----------------------------|
     |<-- SSE: CUSTOM(artifact) --|<-- Stream Entry --------|                           |                             |
     |                            |                         |                           |<-- UPSERT ah_checkpoints ---|
     |                            |                         |                           |<-- INSERT ah_run_events ----|
     |                            |                         |                           |<-- UPDATE ah_runs(COMPLETE)-|
     |                            |                         |<-- XADD RUN_FINISHED ---------------------------------|
     |<-- SSE: RUN_FINISHED ------|<-- Stream Entry --------|                           |                             |
     |   (Client closes SSE)      |                         |<-- Release ah:lock:{id} ------------------------------|
```

### 4.2 Lifecycle B: Pause & Resume (HITL Approval or Frontend-Executed Tool)

This flow prevents worker starvation. When a tool requires human approval (`requires_approval=True`) or is declared as a frontend tool (`execution_target="frontend"`), the worker checkpoints and terminates cleanly.

```text
Celery Worker (Task 1)       Postgres                   Redis                      FastAPI API                React Client
     |                          |                         |                             |                          |
     | [LLM emits tool_call     |                         |                             |                          |
     |  requiring approval or   |                         |                             |                          |
     |  frontend execution]     |                         |                             |                          |
     |-- INSERT ah_interrupts ->|                         |                             |                          |
     |   (status=PENDING, TTL)  |                         |                             |                          |
     |-- UPSERT ah_checkpoints->|                         |                             |                          |
     |-- UPDATE ah_runs --------|                         |                             |                          |
     |   (WAITING_FOR_INPUT)    |                         |                             |                          |
     |-- XADD INTERRUPT_REQ ----------------------------->|-- SSE: CUSTOM(interrupt) ----------------------------->|
     |   + Release Lock         |                         |                             |                          |
     |   [Task 1 EXITS]         |                         |                             |  [User clicks Approve   |
     |                          |                         |                             |   OR Frontend Tool runs] |
     |                          |                         |                             |<-- POST /runs/{id}/resume|
     |                          |                         |                             |    (interrupt_id, result)|
     |                          |<-- Validate & UPDATE ah_interrupts (RESOLVED) --------|                          |
     |                          |<-- UPDATE ah_runs (QUEUED, optimistic version check) -|                          |
     |                          |                         |<-- Enqueue resume_run ------|                          |
     |                          |                         |                             |--- 202 Accepted -------->|
     |                          |                         |                             |                          |
Celery Worker (Task 2)          |                         |                             |                          |
     |<-- Dequeue resume_run -----------------------------|                             |                          |
     |-- Acquire Lock ----------------------------------->|                             |                          |
     |-- Load ah_checkpoints -->|                         |                             |                          |
     |   [Inject approval/tool  |                         |                             |                          |
     |    result, continue LLM] |                         |                             |                          |
```

### 4.3 Lifecycle C: Client Reconnection & Lossless Replay

1. Every AG-UI event emitted to Redis Stream `ah:stream:{run_id}` receives a monotonically increasing application sequence number `seq` (starting at `1`) alongside the Redis Stream ID (`<ms>-<n>`).
2. FastAPI formats each SSE frame with `id: <seq>\nevent: <ag_ui_type>\ndata: <json>\n\n`.
3. On network drop or browser refresh, `@harness/client` reconnects to `GET /runs/{run_id}/events` passing `Last-Event-ID: <last_seen_seq>`.
4. FastAPI checks if `ah:stream:{run_id}` exists in Redis and whether its earliest retained `seq` is `<= last_seen_seq + 1`:
   * **Hot Path (Redis):** FastAPI streams entries with `seq > last_seen_seq`, then transitions seamlessly to `XREAD BLOCK` for live events.
   * **Cold Path (Postgres Fallback):** If Redis evicted the stream (or the run finished hours ago), FastAPI queries `ah_run_events WHERE run_id = :id AND seq > :last_seen_seq ORDER BY seq ASC`, streams those rows, and—if the run is still active—switches to Redis `XREAD` deduplicating on `seq`.

### 4.4 Lifecycle D: Cooperative Cancellation & Hard Timeouts

1. User calls `POST /runs/{run_id}/cancel`.
2. FastAPI sets Redis key `ah:cancel:{run_id} = "1"` (TTL 1h) and updates `ah_runs.status = 'CANCELLING'` (only if currently `QUEUED`, `RUNNING`, or `WAITING_FOR_INPUT`).
3. **If `QUEUED`:** Worker checks `ah:cancel:{run_id}` immediately upon dequeue, marks `CANCELLED`, emits `RUN_FINISHED` (with `cancel_reason`), and exits without calling the LLM.
4. **If `RUNNING`:** The worker's `CancellationToken` polls Redis (or listens to a lightweight cancel pub/sub notification channel) between steps and passes an `asyncio.Event` into active HTTP/LLM/MCP tool calls to abort in-flight requests cleanly.
5. **If `WAITING_FOR_INPUT`:** FastAPI directly marks pending interrupts `CANCELLED`, updates `ah_runs.status = 'CANCELLED'`, and pushes a terminal `RUN_ERROR` / `RUN_FINISHED` event to Redis Stream without needing a worker.
6. **Hard Timeout:** Celery `soft_time_limit` triggers graceful checkpoint + `TIMED_OUT` status emission. If a worker is SIGKILLed (`OOMKilled`), a periodic Beat reconciliation task detects stale locks (`ah_runs.status = 'RUNNING'` with expired heartbeat) and transitions the run to `FAILED` (or retries if idempotent).

---

## 5. AsyncIO-in-Celery Execution Model (Critical Production Pattern)

Standard Celery `prefork` workers execute synchronous Python functions, whereas FastAPI, `asyncpg`, `httpx`, `mcp`, and modern LLM SDKs are `asyncio`-native. Calling `asyncio.run()` inside every Celery task destroys connection pools and causes `RuntimeError: Event loop is closed`.

### 5.1 Mandated Worker Architecture

Each Celery worker process MUST initialize **one persistent `asyncio` event loop** running in a dedicated background daemon thread (or via `gevent`/single-loop bridge) tied to the worker process lifecycle:

* **`worker_process_init` signal:**
  1. Creates a dedicated `asyncio.AbstractEventLoop` and starts `loop.run_forever()` on a worker-scoped daemon thread.
  2. Initializes process-scoped async singletons on that loop: SQLAlchemy `AsyncEngine` (`pool_size=5, max_overflow=5` per worker process), `redis.asyncio.Redis` pool, shared `httpx.AsyncClient`, and loaded Plugin/MCP clients.
* **Task Execution:**
  * The Celery task calls `future = asyncio.run_coroutine_threadsafe(execute_run_coro(...), worker_loop)` and blocks on `future.result()`.
  * On Celery `SoftTimeLimitExceeded`, the task triggers the run's `CancellationToken` on `worker_loop`, waits up to 5 seconds for graceful checkpointing and terminal event emission, then raises.
* **`worker_process_shutdown` signal:**
  1. Gracefully closes MCP client sessions, `httpx.AsyncClient`, Redis pool, and SQLAlchemy `AsyncEngine` on `worker_loop`.
  2. Stops and closes `worker_loop`.

### 5.2 Queue Topology & Concurrency Sizing

| Queue Name | Workload Profile | Concurrency & Pool | Soft / Hard Timeout | Retry Policy |
| :--- | :--- | :--- | :--- | :--- |
| `ah.interactive` | User-facing chat, UI actions, synchronous button triggers | `prefork` (or `threads` for high I/O) with `worker_prefetch_multiplier=1` | 120s / 150s | Only on transient infra errors before first side-effecting tool |
| `ah.background` | Scheduled workflows, bulk document analysis, webhooks | Dedicated worker group, `worker_prefetch_multiplier=1` | 900s / 960s | Exponential backoff, max 3 retries |
| `ah.maintenance` | Expired interrupt sweeper, stale run reaper, cold stream archival | 1-2 workers (Celery Beat scheduled) | 60s / 90s | Max 2 retries |

**Mandatory Broker Settings:**
* `task_acks_late = True` (never drop a task if a pod crashes mid-execution).
* `task_reject_on_worker_lost = True` (requeue on SIGKILL, combined with distributed run locking so duplicate executions abort safely).
* `worker_prefetch_multiplier = 1` (prevents a slow LLM task from hogging queued interactive runs behind it).

---

## 6. Infrastructure & Load Balancer Requirements

Production deployments using SSE over FastAPI MUST configure proxies explicitly; default proxy configs break streaming:

* **Nginx / Ingress / Envoy:**
  * Disable proxy buffering on `/events` routes (`X-Accel-Buffering: no` emitted by FastAPI).
  * Set upstream read timeout `>= 3600s` (or rely on FastAPI SSE heartbeat comments `: ping\n\n` every `15s`).
  * Enable HTTP/2 between Browser and Load Balancer to eliminate the HTTP/1.1 6-connection-per-origin limit when users open multiple browser tabs.
* **PostgreSQL Connection Pooling:**
  * Deploy **PgBouncer** in `transaction` pooling mode in front of PostgreSQL when running `> 10` FastAPI/Celery worker processes.
  * Configure SQLAlchemy `asyncpg` with `statement_cache_size=0` when using PgBouncer transaction mode.
* **Redis Persistence & Eviction:**
  * Separate Redis instances (or dedicated Redis logical isolation) for **Broker + Streams** (`noeviction` policy—never silently drop Celery queues or active AG-UI streams) versus **Cache** (`allkeys-lru`).
  * Enable AOF (`appendonly yes`, `appendfsync everysec`) on the Broker/Streams Redis instance.

---

## 7. Failure Mode & Recovery Matrix

| Failure Scenario | Detection Mechanism | Automated Recovery Behavior | User Experience |
| :--- | :--- | :--- | :--- |
| **Browser tab refresh / Wi-Fi drop** | Browser closes SSE; client reconnects with `Last-Event-ID` | FastAPI replays missed events from Redis Stream (or Postgres fallback) and resumes live tailing | Seamless continuity; zero missing tokens or artifacts |
| **FastAPI pod crashes mid-stream** | Load balancer drops SSE connection | `@harness/client` backs off with jitter and reconnects to a healthy FastAPI replica with `Last-Event-ID` | Brief `<1s` reconnect indicator; full event replay |
| **Celery worker OOMKilled mid-run** | `ah_runs.heartbeat_at` expires (>45s) while status=`RUNNING`; `ah:lock:{id}` TTL expires | Reaper marks run `FAILED` (if non-idempotent tool ran) or requeues from last `ah_checkpoints` snapshot; emits `RUN_ERROR` | Clear retry button; partial artifacts preserved |
| **LLM Provider 429 / 503 outage** | HTTP status / provider SDK error | Runner retries with exponential backoff + jitter (respecting `Retry-After`) up to configured budget; emits `STEP_STATUS` update | "Model busy, retrying..." status; succeeds transparently or fails gracefully |
| **Remote MCP server hangs** | Per-tool `timeout_ms` deadline & circuit breaker | Cancels tool coroutine, records `TIMEOUT` in `ah_tool_audit_logs`, returns structured MCP error to LLM so it can recover or inform user | Agent gracefully handles tool failure without crashing run |
| **User never approves HITL interrupt** | `ah_interrupts.expires_at < NOW()` detected by `ah.maintenance` Beat task | Marks interrupt `EXPIRED`, updates `ah_runs.status = 'TIMED_OUT'`, emits terminal AG-UI event | Run cleanly closes; frees pending state |
| **Double-click on Submit / Resume** | Duplicate `Idempotency-Key` header or resolved `interrupt_id` | FastAPI returns original `202` response (`ah_idempotency_keys`) without enqueuing a second task | Zero duplicate runs or double tool executions |