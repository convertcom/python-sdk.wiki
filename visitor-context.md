# Visitor Context & Properties

A `Context` ties all SDK actions to a specific visitor. A unique visitor ID is required for deterministic bucketing -- as long as the ID stays the same, bucketing is consistent. On new experiments, ramping total traffic up or down keeps everyone in place too (see [Bucketing Algorithm](bucketing-algorithm)); a [persistent DataStore](persistent-datastore) preserves assignments across the config changes that *do* move visitors, such as re-weighting variations.

## Visitor ID Format

A visitor ID must be a non-empty string that uses only these characters:

- letters `a-z` and `A-Z`
- digits `0-9`
- dot `.`, hyphen `-` and underscore `_`

As a regular expression, the rule is `^[0-9a-zA-Z._-]+$`.

Keep the ID to 64 characters or fewer. One longer ID can stop reports from using visitor-level revenue statistics for its whole variation. An ID over 256 characters may not be tracked at all.

The Convert tracking server enforces this rule. It drops every event for a visitor whose ID breaks it. It still answers `200 OK`, so the request looks successful. The events never reach your reports or Live Logs. In a request that carries several visitors, only the visitor with the invalid ID is dropped.

Bucketing still works on an invalid ID, so the variation renders as normal. Only the tracking is lost, which makes the problem easy to miss.

IDs from identity providers and user tables break the rule most often. An Auth0 user ID such as `auth0|64f1c2…` contains `|`, and an email address contains `@`. URL-encoding does not help, because `%` is not allowed either. Pass the SHA-256 hex digest of such an ID instead, which is exactly 64 characters. Do not use a longer digest such as SHA-512. A hex string uses only allowed characters, and the same input always gives the same ID.

## Creating a User Context

```python Python
# visitor_attributes are copied defensively — later caller mutations don't leak in:
context = core.create_context(
    "user-unique-id",
    visitor_attributes={"country": "US", "language": "en"},
)
```

The first argument is the visitor's unique ID. The second is an optional object of initial visitor properties used for audience and segment evaluation.

## Bucketing Attributes

Every context method that runs experiences or features accepts an optional attributes object. This table lists all supported properties:

| Property | Type | Description |
|----------|------|-------------|
| `locationProperties` | object / array | Key-value pairs used for evaluating experience locations |
| `visitorProperties` | object / array | Key-value pairs used for evaluating experience audiences (overwrites same keys from context creation) |
| `updateVisitorProperties` | boolean | Whether to permanently update in-memory visitor properties |
| `enableTracking` | boolean | Whether to track bucketing events immediately (default: `true`) |
| `environment` | string | Override environment for this call |
| `typeCasting` | boolean | Auto-convert feature variable values to the variable's defined type (default: `true`) |
| `experienceKeys` | string[] | Limit feature evaluation to specific experiences only |

```python Python
# Per-call overlays are keyword-only and ephemeral. Visitor audiences via
# attributes=, location rules via location_attributes=. enable_tracking (default
# True) is also keyword-only — set it False to bucket without reporting the
# bucketing event. There is no inline updateVisitorProperties flag — use
# set_attributes() to persist visitor properties:
variation = context.run_experience(
    "experience-key",
    attributes={"plan": "pro"},
    location_attributes={"url": "/pricing"},
    enable_tracking=True,
)
```

## Visitor Properties

Visitor properties are key-value pairs used in audience evaluation and segment matching. They can be set at context creation, updated later, or passed inline with any experience/feature call.

### Update Visitor Properties

Permanently merges new properties into the visitor's existing properties.

### Inline Update

Visitor properties can also be updated inline when calling any experience or feature method by setting `updateVisitorProperties` to `true` in the attributes:

> The Ruby SDK has no inline `updateVisitorProperties` flag — pass per-call visitor properties for matching only, and call `update_visitor_properties` (above) when you want them persisted.

> The iOS SDK has no mutable visitor-property API — attributes are fixed when the context is created (immutable for its lifetime). To change them, create a new context with the new `attributes`.

## Custom Segments

Custom segments represent audiences of type `segmentation`. Use `runCustomSegments` to evaluate segment rules against the current visitor context.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| segmentKeys | string[] | Yes | List of segment keys to evaluate |
| attributes | object / array | No | Key-value pairs used for segment matching (PHP wraps these under a `ruleData` key) |

In Fullstack projects, segments do not persist unless you provide a [DataStore](persistent-datastore). See the [segments concept](segments) for more detail on how segmentation works.

## Default Segments

Default segments are used for Convert reporting. Use `setDefaultSegments` to permanently update the visitor's default segments. Only the following properties are included in Convert Reports:

- `browser`
- `devices`
- `source`
- `campaign`
- `visitorType`
- `country`

```python Python
# The method is set_segments(); each call shallow-merges into the stored default
# segments, kept strictly separate from visitor attributes:
context.set_segments({
    "country": "US",
    "browser": "chrome",
    "devices": "desktop",
})
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| segments | object / array | Yes | Key-value pairs merged with the initial visitor properties |

## Config Entity Lookup

You can look up any entity in the project configuration by its key or numeric ID.

### Get Entity by Key

```python Python
# entity_type comes FIRST (opposite of the JS/PHP/Ruby order) and is a plain
# string — one of "experiences", "features", "goals", "audiences", "segments".
# Returns the entity mapping, or None on a normal miss (never raises):
experience = context.get_config_entity("experiences", "experience-key")
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| key | string | Yes | Entity key |
| entityType | EntityType / string | Yes | One of: `AUDIENCE`, `LOCATION`, `SEGMENT`, `FEATURE`, `GOAL`, `EXPERIENCE`, `VARIATION` |

### Get Entity by ID

```python Python
# get_config_entity_by_id also takes entity_type first, then the id. Returns the
# entity mapping, or None on a normal miss (never raises):
feature = context.get_config_entity_by_id("features", "feature-id")
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | number / string | Yes | Entity numeric ID (PHP passes it as a string) |
| entityType | EntityType / string | Yes | Same values as `getConfigEntity` above |

Both methods return the matching entity object (or array in PHP), or `null` if not found.

> The Ruby SDK resolves config entities by **key** only (`get_config_entity(key, entity_type)` with `entity_type` one of `:experience`, `:feature`, `:goal`); it has no by-ID variant.
