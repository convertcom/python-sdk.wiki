# Convert Python SDK

The Convert Python SDK allows developers to integrate **A/B testing**, **feature
flags**, and *personalization* into their Python applications. It manages
different user *experiences* and *features* based on visitor data and defined
rules, while tracking visitor interactions and *conversions*.

**Source Repository:** [python-sdk](https://github.com/convertcom/python-sdk)

```mermaid
flowchart TD
    A0["Core (ConvertSDK entry point)"]
    A1["Context"]
    A2["DataStore (visitor + dedup state)"]
    A3["evaluation.rules"]
    A4["evaluation.bucketing"]
    A5["Transport (config + tracking I/O)"]
    A6["evaluation.experiences"]
    A7["evaluation.features"]
    A8["TrackingQueue"]
    A9["EventBus / LifecycleEvent"]
    A10["ConfigSnapshot / SDKConfig"]
    A11["ConfigRefresher (opt-in daemon)"]
    A0 -- "Creates" --> A1
    A0 -- "Fetches config via" --> A5
    A0 -- "Owns" --> A8
    A0 -- "Fires events via" --> A9
    A0 -- "Spawns (opt-in)" --> A11
    A11 -- "Refreshes via" --> A5
    A11 -- "Swaps" --> A10
    A1 -- "Runs experiments via" --> A6
    A1 -- "Runs features via" --> A7
    A1 -- "Reads/writes via" --> A2
    A1 -- "Releases via" --> A8
    A6 -- "Buckets via" --> A4
    A6 -- "Matches rules via" --> A3
    A7 -- "Buckets via" --> A4
    A7 -- "Matches rules via" --> A3
    A8 -- "Delivers via" --> A5
    A8 -- "Fires events via" --> A9
    A0 -- "Holds" --> A10
```

## Key Differences from the JavaScript SDK

The Python SDK shares the same architecture and bucketing algorithm as the
[JavaScript SDK](https://github.com/convertcom/javascript-sdk/wiki) and
[PHP SDK](https://github.com/convertcom/php-sdk/wiki), ensuring cross-SDK
deterministic variation assignment. However, it is adapted for Python's
idioms and the dominant Python backend shape (Django/Flask/FastAPI request
handlers, scripts, batch jobs):

- **Synchronous execution** — No Promises or `async/await`. `Core(SDKConfig(...))`
  blocks until the SDK is ready and returns. An `AsyncCore` surface is planned
  for Phase 3 (see [Async and Framework Integrations](AsyncAndFrameworks)).
- **Typed dataclasses** — `ExperienceResult`, `FeatureResult`, and every
  `*Diagnostic` are frozen dataclasses with field-level type hints. Errors
  carry structured `.code` and `.context`.
- **`SDKConfig` instead of dicts** — initialization options are a typed
  dataclass (`SDKConfig`, `TransportConfig`, `RefreshConfig`). Queue and
  tracking settings (`batch_size`, `auto_flush_interval_ms`) are fields
  directly on `SDKConfig` — there is no separate `TrackingConfig`.
- **`Protocol`-based extension** — `Transport`, `DataStore`, and `EventBus` use
  structural typing (PEP 544). No subclassing needed.
- **Opt-in background refresh** — Long-running services pass
  `SDKConfig(refresh=RefreshConfig(...))`. By default no daemon thread runs.
- **Sync conversion queue** — `core.flush()` is synchronous. Call it at
  end-of-request, in a `finally` block, or via middleware. Auto-flush on a
  timer is opt-in via `SDKConfig.auto_flush_interval_ms`.

## Getting Started

- [How Convert Works](https://github.com/convertcom/python-sdk/wiki/how-convert-works)
- [Architecture Overview](https://github.com/convertcom/python-sdk/wiki/architecture-overview)
- [Data Model Reference](https://github.com/convertcom/python-sdk/wiki/data-model)
- [Quickstart Overview](https://github.com/convertcom/python-sdk/wiki/quickstart-overview)
- [Requirements & Constraints](https://github.com/convertcom/python-sdk/wiki/fullstack-constraints)

## Python SDK

- [Quickstart](https://github.com/convertcom/python-sdk/wiki/Quickstart)
- [Installation](https://github.com/convertcom/python-sdk/wiki/Installation)
- [Initialization](https://github.com/convertcom/python-sdk/wiki/Initialization)
- [Configuration Options](https://github.com/convertcom/python-sdk/wiki/Configuration)
- [Code Examples](https://github.com/convertcom/python-sdk/wiki/CodeExamples)
- [Type Hints](https://github.com/convertcom/python-sdk/wiki/TypeHints)
- [Diagnostics & Support](https://github.com/convertcom/python-sdk/wiki/Diagnostics)
- [Extending](https://github.com/convertcom/python-sdk/wiki/Extending)
- [Testing](https://github.com/convertcom/python-sdk/wiki/Testing)
- [Async and Framework Integrations](https://github.com/convertcom/python-sdk/wiki/AsyncAndFrameworks)

## Migration Guides

- [Migrating from the JavaScript SDK](https://github.com/convertcom/python-sdk/wiki/MigrationFromJavascript)
- [Migrating from Raw REST](https://github.com/convertcom/python-sdk/wiki/MigrationFromRest)

## Core Concepts

- [Experiences & Variations](https://github.com/convertcom/python-sdk/wiki/experiences-and-variations)
- [Feature Flags](https://github.com/convertcom/python-sdk/wiki/feature-flags)
- [Bucketing Algorithm](https://github.com/convertcom/python-sdk/wiki/bucketing-algorithm)
- [Rule Evaluation & Targeting](https://github.com/convertcom/python-sdk/wiki/rule-evaluation)
- [Segments](https://github.com/convertcom/python-sdk/wiki/segments)
- [Data Management](https://github.com/convertcom/python-sdk/wiki/data-management)
- [Event System](https://github.com/convertcom/python-sdk/wiki/event-system)
- [API Communication & Tracking](https://github.com/convertcom/python-sdk/wiki/api-communication)

## How-To Guides

- [Running Experiences](https://github.com/convertcom/python-sdk/wiki/running-experiences)
- [Running Features](https://github.com/convertcom/python-sdk/wiki/running-features)
- [Tracking Conversions](https://github.com/convertcom/python-sdk/wiki/tracking-conversions)
- [Visitor Context & Properties](https://github.com/convertcom/python-sdk/wiki/visitor-context)
- [Persistent DataStore](https://github.com/convertcom/python-sdk/wiki/persistent-datastore)
- [Troubleshooting](https://github.com/convertcom/python-sdk/wiki/troubleshooting)

## Edge & Integrations

- [LLM / AI Testing (llms.txt)](https://github.com/convertcom/python-sdk/wiki/llm-testing)

## Maintainers

- [Roadmap](https://github.com/convertcom/python-sdk/wiki/Roadmap)
- [Release Process](https://github.com/convertcom/python-sdk/wiki/ReleaseProcess)
