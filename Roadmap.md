# Roadmap

`convert-python-sdk` ships in phases that match the architecture's deliberate-deferral discipline. The MVP is the sync-first surface; later phases are strictly **additive** — they layer on top without changing what the MVP gives you today. Capabilities are listed as **planned** until the code that implements them actually ships, at which point they flip to **shipped**.

> **Status legend** — shipped · in progress · planned (gated)

| Phase | Theme | Status |
|-------|-------|--------|
| **Phase 1** | MVP — sync-first SDK | shipped |
| **Phase 2** | Long-running service support | partially shipped |
| **Phase 3** | Enterprise extension points (async + frameworks + observability) | planned (gated) |

---

## Phase 1 — MVP (shipped)

A framework-agnostic, sync-first SDK for backend Python 3.9+ services. Everything below ships in `convert-python-sdk` 0.1.0 and is covered by the test suite and the JavaScript-parity fixtures (Story 3.5).

| Capability | Status | Reference |
|------------|--------|-----------|
| `Core` + `SDKConfig` initialization (remote `sdk_key` / direct `data`) | shipped | [Initialization](Initialization) |
| Context-manager lifecycle (`with Core(...).initialize() as core:`) | shipped | [Initialization](Initialization) |
| Experience evaluation (`run_experience` / `run_experiences`) | shipped | [Code Examples](CodeExamples) |
| Feature evaluation (`run_feature` / `run_features`) with typed variable casting | shipped | [Code Examples](CodeExamples) |
| Custom and default segments (`set_segments`, `run_custom_segments`) | shipped | [Code Examples](CodeExamples) |
| Conversion tracking (`track_conversion`, batching, dedup, revenue) | shipped | [Code Examples — Tracking](CodeExamples#tracking) |
| Queue control (`flush`, `batch_size`, opt-in periodic timer, `atexit`) | shipped | [Code Examples — Queue Control](CodeExamples#queue-control) |
| Cross-SDK diagnostics (`diagnose_experience` / `_feature` / `_goal` / `_entity`) | shipped | [Diagnostics](Diagnostics) |
| Extension Protocols (`Transport`, `DataStore`, `EventBus`) — `@runtime_checkable`, injectable | shipped | [Extending](Extending) |
| Lifecycle events via `Core.on(LifecycleEvent.X, handler)` | shipped | [Code Examples](CodeExamples) |
| Maintainer release workflow (CI matrix, OIDC publish, towncrier) | shipped | [Release Process](ReleaseProcess) |

The bucketing algorithm is a pure-Python MurmurHash3-32 implementation — no third-party hashing dependency. It is byte-identical to the JavaScript SDK (seed `9999`, UTF-8 byte encoding via `value.encode("utf-8")`) and enforced by shared cross-SDK parity fixtures. See [Bucketing Algorithm](bucketing-algorithm).

---

## Phase 2 — Long-running service support (partially shipped)

Phase 2 hardens the SDK for long-lived server processes (gunicorn/uvicorn workers, Celery, daemons) where a single `Core` instance lives across many requests. The architecture deferred four decisions to Phase 2; the first has shipped.

| Capability | Status | Notes |
|------------|--------|-------|
| **Automatic config refresh (opt-in)** | shipped | `SDKConfig(refresh=RefreshConfig(interval_seconds=...))` (Story 5.2, FR31). A daemon thread periodically re-fetches config through the `Transport` Protocol and atomically swaps the immutable snapshot, with exponential backoff and a `LifecycleEvent.CONFIG_UPDATED` event. **Off by default** — `refresh=None` preserves MVP behavior byte-for-byte. See [Initialization § automatic config refresh](Initialization#automatic-config-refresh-opt-in). |
| Bundled durable storage adapters (SQLite / Redis) | planned | The `DataStore` Protocol is frozen to four methods (`get` / `set` / `has` / `delete`) so a durable adapter is a swap, not a protocol change. No core change required when these land. |
| Retry / backoff policy surface at the transport boundary | planned | MVP logs and surfaces tracking delivery failures via `API_QUEUE_RELEASED`; it does not automatically retry. Config-refresh backoff is already implemented (ADR 0001); a generalized transport retry policy is the remaining Phase 2 item. |
| Structured logging integration guide | planned | The `SDKConfig.logger` seam accepting a stdlib `logging.Logger` is already the extension point. This is a documentation deliverable, not a code change. |

Auto-refresh is strictly opt-in. Omitting `refresh=` (the default) means no daemon thread, no background I/O, and zero added cost. This is the architecture's prescribed shape for Phase 2/3 additions: additive, non-forking, transparent to existing users.

---

## Phase 3 — Enterprise extension points (planned, gated)

Phase 3 is the expansion tier: a native async public API, framework-specific integration helpers, and richer observability. **None of this is implemented.** The design intent is recorded in [Async and Framework Integrations](AsyncAndFrameworks) so the MVP code does not foreclose these surfaces. Opening any of them for implementation requires explicit Phase 3 sign-off.

| Capability | Status | Notes |
|------------|--------|-------|
| **Async public API** (`AsyncCore` / `AsyncContext`) | planned | Parallel API sharing the sync evaluation core; async transport adapter on `httpx.AsyncClient`. The SDK never owns the event loop. See [Async and Framework Integrations](AsyncAndFrameworks). |
| **Async `Transport` Protocol** (`AsyncTransport`) | planned | Async sibling to the sync `Transport` Protocol; the sync adapter keeps working unchanged. |
| **Async `DataStore` Protocol** (`AsyncDataStore`) | planned | Async sibling to the sync `DataStore` Protocol. |
| **Django integration** (`convert-sdk-django`) | planned | Separate distribution layered on the framework-free core. Request-scoped context, middleware, DI wiring. |
| **FastAPI integration** (`convert-sdk-fastapi`) | planned | Separate distribution. Dependency injection, lifespan wiring. |
| **Flask integration** (`convert-sdk-flask`) | planned | Separate distribution. App context, request hooks. |
| **OpenTelemetry integration** | planned | Traces and metrics around evaluation and tracking decisions, built on the existing lifecycle-event and logging seams. |

### What does not change between phases

**The sync API is permanent.** The async surface is additive; sync remains a fully supported, first-class product. Adopting async is opt-in, never required.

**The evaluation core is shared.** Bucketing, rule matching, segment evaluation, feature resolution, and config-snapshot logic are pure synchronous compute. Both sync and async surfaces use the same evaluation modules unchanged — Story 3.5 parity vectors apply to the async surface without modification.

**The cross-SDK diagnostic contract is shared.** `DiagnosticReason` codes, diagnostic field names, and redaction rules are identical across sync and async surfaces. See [Diagnostics](Diagnostics).

**Extension Protocols generalize.** The sync `Transport` and `DataStore` Protocols keep working. Async equivalents are added as parallel siblings, not replacements. Code that already implements the sync Protocols does not change.

**Framework helpers ship as separate distributions.** The core `convert-python-sdk` distribution stays framework-free (NFR13 requirement). Framework-specific code ships as `convert-sdk-{framework}` and layers on top of the core SDK with a documented deprecation policy.

### Forward compatibility

The MVP was designed so Phase 3 lands as siblings and extensions, never a rewrite. The pure evaluation core is reusable directly, the tracking queue is already thread-safe, and the extension Protocols gain async siblings rather than being re-shaped. See [Async and Framework Integrations](AsyncAndFrameworks) for the detailed module-by-module forward-compatibility notes.

---

## Related pages

- [Async and Framework Integrations](AsyncAndFrameworks) — Phase 3 design intent and forward-compatibility notes
- [Initialization § automatic config refresh](Initialization#automatic-config-refresh-opt-in) — Phase 2 shipped capability
- [Release Process](ReleaseProcess) — how capabilities ship and how quality gates work
- [Testing](Testing) — parity fixtures and the cross-SDK behavioral contract
