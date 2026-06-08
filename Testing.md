# Testing

The Python SDK is exhaustively tested with `pytest`, `mypy --strict`, `ruff`,
and a cross-SDK parity suite that pins bucketing/feature behavior against
JavaScript SDK output. This page covers (a) how the SDK is tested internally
and (b) how to write tests against the SDK in your own codebase.

## Running the SDK's own test suite

From a clone of the python-sdk repository:

```bash
UV_CACHE_DIR=/tmp/uv-cache uv sync --group dev
UV_CACHE_DIR=/tmp/uv-cache uv run ruff check .
UV_CACHE_DIR=/tmp/uv-cache uv run mypy --strict
UV_CACHE_DIR=/tmp/uv-cache uv run pytest -p no:cacheprovider
```

To reproduce every release gate locally:

```bash
UV_CACHE_DIR=/tmp/uv-cache uv run python scripts/verify_release.py
```

This wraps lint, type-check, the full test run with both coverage gates,
the parity suite, and `uv build`. It exits non-zero on the first failure.

## CI matrix

| Axis | Values |
|------|--------|
| Python | `3.9`, `3.10`, `3.11`, `3.12`, `3.13` |
| Operating system | `ubuntu-latest`, `macos-latest`, `windows-latest` |
| Dependency bounds | declared range *and* lower-bounds-overrides |

`pytest` is pinned to the `8.4.x` line because pytest 9.x drops Python 3.9
support.

## Coverage gates

Two independent gates, both enforced in CI:

| Gate | Threshold |
|------|-----------|
| Project total | `>= 85%` |
| `evaluation/` package | `>= 95%` |

The `evaluation/` gate is independent because that package implements the
deterministic bucketing/rules/feature logic that is contractually
identical to the JavaScript SDK. Regressions there break parity.

## Cross-SDK parity tests

The parity suite at `tests/parity/` verifies that for the same input,
the Python and JavaScript SDKs produce identical output. It covers:

- Bucketing (visitor → bucket value)
- Variation selection
- Rule evaluation
- Feature variable resolution
- State persistence semantics

Fixtures are checked in, so CI does not require a Node.js runtime at
test time. To regenerate:

```bash
# With the sibling javascript-sdk repo checked out at ../javascript-sdk
UV_CACHE_DIR=/tmp/uv-cache uv run python scripts/generate_parity_fixtures.py
```

Inspect `git diff tests/parity/fixtures/` and land the changes in a
focused PR. See [Release Process — Refreshing parity fixtures](ReleaseProcess#refreshing-parity-fixtures).

## Testing your code against the SDK

### Pattern 1: direct config (no network)

The fastest way to test code that uses the SDK is to construct `Core` with
`data` instead of `sdk_key`. No network call, no stubbing required.

```python
from convert_sdk import Core, SDKConfig

def make_test_core():
    return Core(SDKConfig(data={
        "account_id": "1001",
        "project": {"id": "2002", "name": "Test"},
        "experiences": [
            {
                "id": "exp-checkout",
                "key": "checkout-flow",
                "status": "active",
                "type": "a/b_fullstack",
                "variations": [
                    {"id": "var-control",   "key": "control",   "traffic_allocation": 50, "status": "active"},
                    {"id": "var-treatment", "key": "treatment", "traffic_allocation": 50, "status": "active"},
                ],
                "audiences": [],
                "site_areas": [],
                "environments": ["production"],
            },
        ],
        "features": [],
        "goals": [],
    })).initialize()

def test_visitor_is_bucketed():
    core = make_test_core()
    context = core.create_context("visitor-1")
    result = context.run_experience("checkout-flow")
    assert result is not None
    assert result.variation_key in {"control", "treatment"}
```

### Pattern 2: stub transport

When you also want to exercise the tracking POST without network calls, swap
in a stub `Transport`:

```python
import pytest
from convert_sdk import Core, SDKConfig, InMemoryDataStore


class CannedTransport:
    def __init__(self, payload):
        self._payload = payload
        self.tracking_calls = []

    def fetch_config(self, config):
        return self._payload

    def send_tracking(self, payload, *, sdk_key):
        self.tracking_calls.append(payload)

    def close(self):
        pass

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        return False


@pytest.fixture
def core_with_stub():
    transport = CannedTransport({
        "account_id": "1001",
        "project": {"id": "2002", "name": "Test"},
        "experiences": [],
        "features": [],
        "goals": [{"id": "goal-purchase", "key": "purchase", "name": "Purchase"}],
    })
    core = Core(
        SDKConfig(sdk_key="test-key"),
        transport=transport,
    ).initialize()
    return core, transport


def test_track_conversion_posts_one_batch(core_with_stub):
    core, transport = core_with_stub
    context = core.create_context("visitor-1")
    context.track_conversion("purchase", revenue=49.99)
    core.flush()
    assert len(transport.tracking_calls) == 1
```

### Pattern 3: deterministic bucket assertions

Bucketing is deterministic per `(experience_id, visitor_id)`. Assert specific
bucket placement to guard against algorithm regressions:

```python
def test_visitor_bucket_is_stable():
    core = make_test_core()
    context = core.create_context("known-visitor-1")
    result = context.run_experience("checkout-flow")
    assert result is not None
    # bucket_value is in 0–9999; the exact value is deterministic per visitor+experience
    # assert result.variation_key == "control"  # assert the expected variation
```

If a future change to the algorithm shifts the bucket value, tests fail — which
is the desired outcome, since shifting bucket values for existing visitors
invalidates ongoing experiments.

### Pattern 4: lifecycle event assertions

Subscribe to `LifecycleEvent` to assert that a code path enqueued / flushed /
deduplicated as expected:

```python
from convert_sdk import LifecycleEvent, ConversionStatus

def test_dedup_suppresses_second_event(core_with_stub):
    core, _ = core_with_stub
    context = core.create_context("visitor-1")

    first = context.track_conversion("purchase")
    assert first.status is ConversionStatus.QUEUED

    second = context.track_conversion("purchase")  # duplicate
    assert second.status is ConversionStatus.DEDUPLICATED
    assert second.tracked is False
    assert second.reason == "deduplicated"
```

### Pattern 5: isolating data-store state per test

Use a fresh `InMemoryDataStore` per test (or per core) so deduplication and
visitor-state don't leak between tests. Pass it via `SDKConfig.data_store`:

```python
@pytest.fixture
def fresh_core():
    from convert_sdk import InMemoryDataStore
    return Core(
        SDKConfig(data=test_config, data_store=InMemoryDataStore()),
    ).initialize()
```

## Type-checking your integration

The SDK ships with full type hints (`py.typed` marker). Add it to your `mypy`
config or run ad-hoc:

```bash
mypy --strict your_app/
```

`Core`, `Context`, `SDKConfig`, all result/diagnostic types, all errors, and
all enums are typed. `Transport` and `DataStore` are `Protocol`s — your custom
adapters can be checked structurally without inheriting.

## What to read next

- [Release Process](ReleaseProcess) — CI gates, parity fixtures, dependency bounds
- [Extending](Extending) — Protocol-based extension points used in tests
- [Code Examples](CodeExamples) — patterns to mirror in test fixtures
- [Type Hints](TypeHints) — the dataclasses your tests will assert against
