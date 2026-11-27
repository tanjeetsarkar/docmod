# 03. Frontend SDK (Vite/React) & AG-UI Integration Specification

**Status:** Draft for Engineering Review  
**Scope:** AG-UI Wire Protocol, `@harness/client` Transport & State Engine, `@harness/react` Developer Extension Registries, Non-Chat Integration Patterns, Vite Bundling, and Frontend Security.

---

## 1. AG-UI Wire Protocol Specification

All server-to-client real-time communication uses Server-Sent Events (`text/event-stream`) formatted strictly to the **AG-UI** event model.

### 1.1 SSE Frame Envelope

Every event sent over `GET /runs/{run_id}/events` uses this exact wire framing:

```text
id: 42
event: TOOL_CALL_START
data: {"type":"TOOL_CALL_START","seq":42,"runId":"...","threadId":"...","timestamp":"2026-11-27T04:16:00.123Z","toolCallId":"tc_01","toolCallName":"billing.forecast_revenue","parentMessageId":"msg_09"}

```

* **`id`:** Matches `seq` (strictly monotonic integer per run). Enables lossless replay via `Last-Event-ID`.
* **Heartbeats:** Every `15s` of stream inactivity, FastAPI emits an SSE comment `: keep-alive\n\n` (ignored by event parsers, resets proxy and client watchdog timers).

### 1.2 Supported AG-UI Event Catalog

| Event Type | Purpose | Frontend SDK Action |
| :--- | :--- | :--- |
| `RUN_STARTED` | Worker began execution | Transitions run state to `running`. |
| `STEP_STARTED` / `STEP_FINISHED` | Logical phase or skill activation | Updates progress indicators / step stepper UI. |
| `TEXT_MESSAGE_START` / `CONTENT` / `END` | Streamed assistant prose | Appends delta tokens into normalized message store by `messageId`. |
| `TOOL_CALL_START` / `ARGS` / `END` | Tool invocation lifecycle | Displays live tool activity badge; buffers streamed args if needed. |
| `TOOL_CALL_RESULT` | Completed backend tool output | Updates tool call record with status and summary. |
| `STATE_SNAPSHOT` | Full synchronized state object | Replaces local synchronized run state (sent on initial attach or reset). |
| `STATE_DELTA` | **RFC 6902 JSON Patch** array | Applies atomic immutable patches (`add`, `replace`, `remove`) to local state. |
| `CUSTOM` (`name: "harness.artifact"`) | Typed domain outcome emitted by a tool | Looks up `schemaId` in **Artifact Registry**, validates via Zod, renders component or fallback. |
| `CUSTOM` (`name: "harness.interrupt"`) | Pause for HITL approval or Frontend Tool | Dispatches to **Frontend Tool Registry** (auto-execute) OR **Interrupt Handler Registry** (render approval UI). |
| `CUSTOM` (`name: "harness.cache_invalidate"`) | Backend tool mutated domain data | Invokes host cache invalidation bridge (e.g., TanStack Query `invalidateQueries`). |
| `RUN_FINISHED` | Clean terminal completion | Closes SSE stream, fires `onFinish(outcome)` callbacks. |
| `RUN_ERROR` | Terminal failure with `errorCode` | Closes SSE stream, surfaces structured error & retry affordance. |

---

## 2. Headless Transport Engine (`@harness/client`)

Native browser `EventSource` **MUST NOT** be used because it cannot send custom `Authorization: Bearer <token>` headers, cannot read custom HTTP error bodies (`401`/`403`/`429`), and offers no control over retry backoff.

### 2.1 Transport Requirements

`@harness/client` implements a `fetch()`-based `ReadableStream` SSE parser with the following production guarantees:

1. **Dynamic Auth Injection:** Accepts an async `getAccessToken: () => Promise<string>` callback invoked on initial connect and every reconnect (transparently handling JWT refresh mid-long-running stream).
2. **Idempotency Keys:** Automatically generates a UUIDv4 `Idempotency-Key` per user submission and reuses it across network retries of the same POST request.
3. **Resilient Reconnection:** On unexpected EOF or network error (excluding terminal `4xx` errors), reconnects using exponential backoff with full jitter:
   $$\text{delay} = \text{random}\left(0, \min\left(30000,\; 500 \cdot 2^{\text{attempt}}\right)\right)\text{ ms}$$
   sending `Last-Event-ID: <highestAppliedSeq>`.
4. **Watchdog Timer:** If no frame or `: keep-alive` comment arrives within `35s` ($2\times$ server heartbeat + buffer), aborts the `AbortController` and triggers reconnect.
5. **Deduplication & Ordering:** Ignores any event with `seq <= highestAppliedSeq`. If a gap is detected (`seq > highestAppliedSeq + 1`), forces a clean reconnect from `highestAppliedSeq` to fetch missing events.
6. **RFC 6902 Patch Resilience:** Applies `STATE_DELTA` patches via an immutable JSON Patch applier (`fast-json-patch`). If a patch fails to apply due to unexpected drift, requests a fresh `GET /threads/{threadId}` state snapshot.

---

## 3. Developer Extension Registries (`@harness/react`)

The React SDK makes agent outputs first-class citizens of the host application through **four typed registries**. Developers never write raw SSE parsing or stream state management.

### 3.1 Registry 1: Typed Artifact Renderers (`registerArtifact`)

Maps a backend `output_artifact_schema_id` (e.g., `billing.revenue_forecast.v1`) to a React component. Every renderer is wrapped by the SDK in:
* **Zod Runtime Validation** (corrupted/mismatched payloads degrade safely to the fallback renderer instead of throwing white-screen crashes).
* **React ErrorBoundary** (isolates plugin UI bugs from the host app).

```tsx
import { z } from "zod";
import { createArtifactRegistry } from "@harness/react";

const RevenueForecastSchema = z.object({
  projected_mrr_usd: z.number(),
  confidence: z.number().min(0).max(1),
  line_items: z.array(z.object({ label: z.string(), amount: z.number() })),
});

export const artifactRegistry = createArtifactRegistry();

artifactRegistry.register({
  schemaId: "billing.revenue_forecast.v1",
  schema: RevenueForecastSchema,
  // Lazy-loaded so heavy chart libraries stay out of the main Vite bundle
  component: React.lazy(() => import("./components/RevenueForecastCard")),
});
```

**Renderer Component Props Contract:**
```ts
export interface ArtifactRendererProps<TData> {
  artifactId: string;
  schemaId: string;
  data: TData;                         // Zod-validated payload
  runId: string;
  threadId: string;
  metadata: Record<string, unknown>;
  /** Triggers a follow-up agent run or invokes a registered host callback */
  dispatchAction: (actionName: string, payload?: unknown) => Promise<void>;
}
```

### 3.2 Registry 2: Frontend-Executed Tools (`registerFrontendTool`)

Allows backend agents to drive the React application (navigate pages, prefill forms, highlight table rows, open drawers) cleanly through the pause/resume protocol.

```tsx
export interface FrontendToolDefinition<TInput, TOutput> {
  name: string;                        // Convention: "ui.<domain>.<action>"
  description: string;                 // Sent to backend LLM tool catalog
  inputSchema: z.ZodType<TInput>;      // Converted to JSON Schema automatically
  outputSchema: z.ZodType<TOutput>;
  timeoutMs?: number;                  // Default: 15_000 (auto-reports error if exceeded)
  execute: (
    input: TInput,
    ctx: { runId: string; signal: AbortSignal }
  ) => Promise<TOutput>;
}

// Example: Agent prefills an invoice form on the active page
frontendToolRegistry.register({
  name: "ui.billing.prefill_invoice_form",
  description: "Populates the currently open invoice draft form with validated line items.",
  inputSchema: z.object({
    customerId: z.string(),
    dueDateIso: z.string(),
    items: z.array(z.object({ description: z.string(), amountCents: z.number() })),
  }),
  outputSchema: z.object({ applied: z.boolean(), formId: z.string() }),
  execute: async (input) => {
    const formId = invoiceFormStore.getState().applyDraft(input);
    return { applied: true, formId };
  },
});
```

**Execution Flow Inside `@harness/react`:**
1. When a run starts, `HarnessProvider` serializes JSON Schemas of all **currently mounted/active** frontend tools and includes them in `POST /runs` (`input.frontend_tools`).
2. When `CUSTOM("harness.interrupt")` arrives with `kind === "FRONTEND_TOOL"`:
   * SDK validates `payload` against `inputSchema`.
   * Executes `tool.execute(parsedInput, { runId, signal })` with timeout guard.
   * Automatically posts the validated result (or structured error) to `POST /runs/{run_id}/resume`.

### 3.3 Registry 3: HITL Approval Handlers (`registerInterruptHandler`)

Provides a default confirmation card while allowing domain teams to register rich custom approval UIs (e.g., side-by-side diff viewer before issuing a refund).

```tsx
interruptRegistry.register("billing.issue_refund", ({ interrupt, approve, reject, isSubmitting }) => (
  <RefundApprovalModal
    amount={interrupt.payload.amount_cents}
    customer={interrupt.payload.customer_id}
    riskLevel={interrupt.payload.risk_level}
    loading={isSubmitting}
    onApprove={(note) => approve({ approver_note: note })}
    onReject={(reason) => reject({ reason })}
  />
));
```

### 3.4 Registry 4: Application Context & Outcome Sync Bridge

**Injecting Live Page Context (`useAgentContext`):**
Components expose read-only, sanitized page context (e.g., currently open customer ID, active filter set) so agents understand what the user is looking at without manual copy-pasting:

```tsx
useAgentContext("active_customer", {
  customerId: customer.id,
  planTier: customer.plan,
  openTab: activeTab,
});
```

**Automatic Data Cache Synchronization (`onCacheInvalidate`):**
Configured once on `<HarnessProvider>` so backend tool mutations refresh the React UI automatically:

```tsx
<HarnessProvider
  client={harnessClient}
  artifacts={artifactRegistry}
  frontendTools={frontendToolRegistry}
  interrupts={interruptRegistry}
  onCacheInvalidate={(keys) => {
    keys.forEach((key) => queryClient.invalidateQueries({ queryKey: [key] }));
  }}
>
  <App />
</HarnessProvider>
```

---

## 4. Integration Patterns (Beyond Chat)

The SDK exposes **headless hooks** so developers can embed agentic capabilities directly into standard SaaS workflows without rendering a chat sidebar.

### 4.1 Pattern A: Headless Trigger Button (Action-Oriented UI)

```tsx
function ReconcileButton({ invoiceId }: { invoiceId: string }) {
  const { start, status, steps, artifacts, error, cancel } = useAgentRun({
    agentId: "billing-reconciler",
    onArtifact: (artifact) => {
      if (artifact.schemaId === "billing.reconciliation_report.v1") {
        openReportDrawer(artifact.id);
      }
    },
    onFinish: () => toast.success("Reconciliation complete"),
  });

  return (
    <Button
      loading={status === "running" || status === "queued"}
      onClick={() => start({ prompt: `Reconcile invoice ${invoiceId}` })}
    >
      {status === "running" ? steps.at(-1)?.label ?? "Analyzing..." : "Auto-Reconcile"}
    </Button>
  );
}
```

### 4.2 Pattern B: Background Run Tracker

Runs submitted with `queue: "background"` return immediately and register in a global `useBackgroundRuns()` store persisted in `sessionStorage` (run IDs only, never secrets). Users can navigate freely across Vite routes while a subtle status tray tracks progress and opens persisted artifacts when ready.

### 4.3 Pattern C: Embedded Conversational Copilot

`<AgentThreadView threadId={id} />` (optional headless/unstyled compound component) composes message streaming, inline `<ArtifactSlot />` rendering, and `<InterruptSlot />` approval cards while letting the host supply its own design system (Tailwind, MUI, Radix, shadcn/ui).

---

## 5. Vite Build, Performance & Frontend Security

### 5.1 Vite Bundle & Performance Rules

* **Zero Forced UI Library Dependencies:** `@harness/react` depends only on `react` (peer dependency), `zod`, and `@harness/client`. Zero CSS frameworks or component libraries bundled.
* **Code-Splitting Artifact Renderers:** Artifact components SHOULD be registered with `React.lazy` so heavy visualization dependencies (Recharts, Monaco, PDF viewers) load only when an agent actually emits that `schemaId`.
* **Streaming Render Throttling:** High-frequency `TEXT_MESSAGE_CONTENT` deltas MUST be batched via `requestAnimationFrame` (max 60 updates/sec) inside `@harness/client`'s external store (`useSyncExternalStore`) to prevent React reconciliation jank during 100+ token/sec LLM streaming.

### 5.2 Frontend Security Controls

1. **No Arbitrary Code Execution:** Backend events NEVER send executable JS, raw HTML, or `eval`-able component definitions. Backend sends only `(schemaId, JSON payload)` matched against developer-compiled React components in `artifactRegistry`.
2. **Markdown Sanitization:** Built-in text renderers MUST sanitize Markdown output (blocking `javascript:` URLs, raw `<script>`/`<iframe>` tags, and external tracking images unless allowlisted).
3. **Frontend Tool Allowlisting:** A backend agent can ONLY invoke frontend tools explicitly registered and mounted for the active view; unknown tool names are immediately rejected with `TOOL_NOT_REGISTERED` without executing anything.
4. **Sensitive Context Scrubbing:** `useAgentContext` MUST enforce a max byte size (default `16 KB`) and strip disallowed keys (`password`, `token`, `secret`, `ssn`, `creditCard`) before attaching context to `POST /runs`.