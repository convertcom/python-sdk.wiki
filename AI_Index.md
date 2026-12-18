# Python SDK Wiki — AI Agent Index

This index helps AI agents find the right documentation page without reading the entire wiki. **Read this file first, then load only the specific pages relevant to your task.**

## Page Origin

This wiki contains two types of pages:

- **Shared docs** (lowercase-hyphenated filenames) — Synced from the canonical source in the backend repo at `backend/public/js/tracking/full-stack-docs/` (`concepts/` and `guides/` subdirs). These cover cross-SDK concepts and are identical across the JS, PHP, and Python SDK wikis. Do not edit them here — edits will be overwritten on the next sync.
- **Python-specific docs** (CamelCase filenames) — Written for this SDK only: quickstart, installation, configuration, type hints, code examples, diagnostics, extending, testing, async design, migration, roadmap, release process.

## Getting Started

| Page | When to read |
|------|-------------|
| [How Convert Works](how-convert-works) | High-level overview of the Convert platform and SDKs |
| [Architecture Overview](architecture-overview) | System architecture, module relationships, data flow |
| [Data Model Reference](data-model) | Entity relationships: Experience, Variation, Feature, Variable, Goal, Audience, Location |
| [Quickstart Overview](quickstart-overview) | Cross-SDK quickstart concepts before diving into Python-specific setup |
| [Requirements & Constraints](fullstack-constraints) | SDK limitations, environment requirements, known constraints |

## Python SDK Reference

| Page | When to read |
|------|-------------|
| [Quickstart](Quickstart) | 5-minute Python setup and first experiment |
| [Installation](Installation) | Install via pip, uv, or Poetry — Python 3.9+ required |
| [Initialization](Initialization) | SDK Key vs. direct config, sync init, opt-in `RefreshConfig` |
| [Configuration](Configuration) | Field-by-field reference for `SDKConfig`, `TransportConfig`, `RefreshConfig`; queue settings (`batch_size`, `auto_flush_interval_ms`) on `SDKConfig`. The bundled transport's config-fetch retry policy |
| [Code Examples](CodeExamples) | Complete examples for every public method on `Core` and `Context` |
| [Type Hints](TypeHints) | Frozen dataclasses, Protocols, enums, error hierarchy |
| [Diagnostics](Diagnostics) | Logging, error codes, `diagnose_*` methods, support workflows |
| [Extending](Extending) | Custom `Transport`, `DataStore`, `EventBus` Protocols |
| [Testing](https://github.com/convertcom/python-sdk/blob/main/TESTING.md) | pytest patterns, parity fixtures, mypy, CI gates (lives in the repo as TESTING.md) |
| [Async and Framework Integrations](AsyncAndFrameworks) | Phase 3 design intent — `AsyncCore`, Django/FastAPI/Flask helpers |

## Migration

| Page | When to read |
|------|-------------|
| [From JavaScript SDK](MigrationFromJavascript) | Concept map, side-by-side examples, refresh-default differences |
| [From Raw REST](MigrationFromRest) | Replacing manual `httpx` calls; bucketing, batching, dedup wins |

## Core Concepts (Shared)

| Page | When to read |
|------|-------------|
| [Experiences & Variations](experiences-and-variations) | A/B test structure, variation assignment, activation |
| [Feature Flags](feature-flags) | Feature flag evaluation, variable values, feature status |
| [Bucketing Algorithm](bucketing-algorithm) | Hash-based visitor assignment, traffic allocation, deterministic bucketing |
| [Rule Evaluation & Targeting](rule-evaluation) | Audience matching, location matching, scheduling rules |
| [Segments](segments) | Visitor segmentation logic and custom segments |
| [Data Management](data-management) | Data access layer, project config, entity lookups |
| [Event System](event-system) | Event pub/sub, lifecycle hooks, custom events |
| [API Communication & Tracking](api-communication) | HTTP communication, config fetching, event tracking, queue management |

## How-To Guides (Shared)

| Page | When to read |
|------|-------------|
| [Running Experiences](running-experiences) | End-to-end guide: activate experiments, get variations for a visitor |
| [Running Features](running-features) | Feature flag usage: evaluate flags, get variable values |
| [Tracking Conversions](tracking-conversions) | Goal tracking, conversion events, revenue tracking |
| [Visitor Context & Properties](visitor-context) | Visitor identification, custom properties, cross-session persistence |
| [Persistent DataStore](persistent-datastore) | Custom data store integration for visitor state persistence |
| [QA & Preview](qa-and-preview) | Debug tokens and preview links — validating an experiment before it serves, with zero trace |
| [Mutually Exclusive Experiments](mutual-exclusion) | The `bucketed_into_experience_key` audience rule, ordering, and cross-request persistence |
| [Direct Tracking Endpoint](direct-tracking-endpoint) | Posting tracking events without an SDK |
| [Server-Side Experimentation](server-side-experimentation) | Patterns for running experiments on the server |
| [From Tracking Script to SDK](from-tracking-script-to-sdk) | Moving from the web tracking script to a Full Stack SDK |
| [Troubleshooting](troubleshooting) | Common cross-SDK issues, debugging techniques |

## Edge & Integrations (Shared)

| Page | When to read |
|------|-------------|
| [LLM / AI Testing](llm-testing) | Server-side A/B testing for LLM prompts and responses via llms.txt |

## Maintainers

| Page | When to read |
|------|-------------|
| [Release Process](ReleaseProcess) | CI gates, dependency bounds, tag-driven publish to PyPI via OIDC |

## Module Dependency Map

```
Core
  ├── creates → Context
  ├── fetches config via → Transport
  ├── owns → TrackingQueue
  ├── fires events via → EventBus
  └── (opt-in) spawns → ConfigRefresher
ConfigRefresher
  ├── refreshes via → Transport
  └── swaps → ConfigSnapshot
Context
  ├── runs experiments via → evaluation.experiences
  ├── runs features via → evaluation.features
  ├── reads/writes via → DataStore
  └── releases via → TrackingQueue
evaluation.experiences / evaluation.features
  ├── buckets via → evaluation.bucketing (MurmurHash3 32-bit, seed 9999)
  └── matches rules via → evaluation.rules
TrackingQueue
  ├── delivers via → Transport
  └── fires events via → EventBus
```
