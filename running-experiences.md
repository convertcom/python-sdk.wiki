# Running Experiences

Running an experience evaluates a visitor against the experience's targeting rules (audiences and locations) and deterministically assigns them to a variation. The SDK uses the visitor's unique ID and a MurmurHash-based bucketing algorithm to ensure the same visitor always sees the same variation. On new experiments you can also ramp total traffic up or down without reshuffling anyone (see [Bucketing Algorithm](bucketing-algorithm)); re-weighting the split between variations is the change that moves visitors.

Once bucketed, the returned `BucketedVariation` object tells you which variation the visitor was assigned to and what changes (feature flags, variables) are associated with it.

## Run a Single Experience

Evaluate a single experience by its unique key. Returns the bucketed variation if the visitor qualifies, or `null`/`undefined` if they do not.

```python Python
result = context.run_experience("experience-key")

# Per-call overlays are keyword-only and ephemeral — the context's stored
# attributes are untouched. Visitor audiences via attributes=, location rules
# via location_attributes=:
targeted = context.run_experience(
    "experience-key",
    attributes={"country": "US"},
    location_attributes={"url": "/"},
)

# A successful bucket enqueues a bucketing/activation event; pass enable_tracking=False
# (keyword-only, default True) to bucket without reporting it on the wire:
untracked = context.run_experience("experience-key", enable_tracking=False)

# Suppress the sticky-bucketing persist for this call only; the returned result
# is unchanged, and unrelated persistence (set_attributes / set_segments) is untouched:
unstored = context.run_experience("experience-key", enable_storage=False)
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| experienceKey | string | Yes | The experience's unique key |
| attributes | object | No | See [BucketingAttributes](#bucketingattributes) below |

**Returns:** `BucketedVariation` -- the assigned variation, or `null` if the visitor was not bucketed (rule mismatch, inactive experience, etc.). See [BucketedVariation](#bucketedvariation) below.

## Run All Active Experiences

Loop through every active experience in the project, evaluate targeting rules for each, and return the selected variation for every experience the visitor qualifies for.

Experiences are evaluated in configuration (creation) order — which matters when one experiment excludes another; see [Mutually Exclusive Experiments](mutual-exclusion). With a debug token set, this call also evaluates draft and paused experiences; see [QA & Preview](qa-and-preview).

```python Python
variations = context.run_experiences()

# Per-call overlays apply identically to run_experiences():
targeted = context.run_experiences(
    attributes={"plan": "pro"},
    location_attributes={"url": "/pricing"},
)

# Evaluate without reporting the bucketing events:
untracked = context.run_experiences(enable_tracking=False)

# Suppress the sticky-bucketing persist for this call only; the returned result
# is unchanged, and unrelated persistence (set_attributes / set_segments) is untouched:
unstored = context.run_experiences(enable_storage=False)
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| attributes | object | No | See [BucketingAttributes](#bucketingattributes) below |

**Returns:** `Array<BucketedVariation>` -- one entry per experience the visitor was bucketed into.

## BucketingAttributes

Every context method that runs experiences or features accepts an optional attributes object. In PHP this is a `BucketingAttributes` DTO; in JavaScript it is a plain object.

| Property | Type | Description |
|----------|------|-------------|
| `locationProperties` | object | Key-value pairs used for evaluating experience locations |
| `visitorProperties` | object | Key-value pairs used for evaluating experience audiences (overwrites same keys from context creation) |
| `updateVisitorProperties` | boolean | Whether to permanently update in-memory visitor properties |
| `enableTracking` | boolean | Whether to track bucketing events immediately (default: `true`) |
| `environment` | string | Override environment for this call |

See [creating a user context](visitor-context) for the full attributes reference.

## BucketedVariation

The object returned when a visitor is successfully bucketed into an experience variation.

| Property | Type | Description |
|----------|------|-------------|
| `experienceId` | string | The experience ID |
| `experienceKey` | string | The experience key |
| `variationId` | string | The variation ID |
| `variationKey` | string | The variation key |
| `changes` | array | The variation changes (feature change data) |

See the [Data Model](data-model) for the full type definition and how changes map to features.

## Complete Example

A full flow: initialize the SDK, create a user context, run an experience, and use the result.

```python Python
from convert_sdk import Core, SDKConfig

# initialize() blocks until config is loaded — no async/ready gate needed:
core = Core(SDKConfig(sdk_key="your-sdk-key")).initialize()

context = core.create_context("user-unique-id")
result = context.run_experience("experience-key")

# A miss returns None — one branch handles both hit and miss:
variation_key = result.variation_key if result else None
if variation_key == "treatment":
    render_treatment()
else:
    render_control()  # control, not bucketed, or experience absent

core.close()
```
