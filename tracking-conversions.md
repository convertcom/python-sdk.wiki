# Tracking Conversions

Conversion tracking lets you record goal completions for visitors bucketed into experiences. The SDK evaluates the goal's configured triggering rules and sends conversion (and optionally transaction) events to the Convert tracking API.

## Basic Conversion Tracking

Track a goal conversion by passing its unique key:

```python Python
context.track_conversion("goal-key")
```

## Conversion Attributes

You can pass additional attributes to control rule matching, attach revenue data, and configure tracking behavior:

```python Python
# Python maps the monetary amount to revenue= and any other fields to a
# conversion_data dict of JSON primitives (int/float/str). There is no separate
# ruleData argument and no typed GoalDataKey enum on this surface:
context.track_conversion(
    "goal-key",
    revenue=10.3,
    conversion_data={
        "products_count": 2,
        "transaction_id": "transaction-unique-id",
    },
)
```

### Attributes Reference

| Property | Type | Description |
|----------|------|-------------|
| `ruleData` | object / array | Key-value pairs used for goal rule matching. The conversion only fires if the rules match. |
| `conversionData` | array | Transaction data entries (see below). When present, the SDK sends both a conversion event and a transaction event. |
| `conversionSetting` | object / array | Tracking behavior overrides. Supports `forceMultipleTransactions` (boolean). |

### conversionData Keys

| Key | Type | Description |
|-----|------|-------------|
| `amount` | number | Order value |
| `productsCount` | number | Order quantity |
| `transactionId` | string or number | Unique transaction identifier |

The PHP, Ruby, and iOS SDKs also support `customDimension1` through `customDimension5` (`custom_dimension_1` … `custom_dimension_5` in Ruby) for additional custom data.

## Revenue Tracking

To report revenue, include `conversionData` with your conversion. At minimum, pass `amount` and `transactionId`:

```python Python
result = context.track_conversion(
    "purchase-completed",
    revenue=99.99,
    conversion_data={
        "products_count": 3,
        "transaction_id": "txn-abc-123",
    },
)
# track_conversion always returns a typed ConversionResult — inspect result.status
# (QUEUED / DEDUPLICATED / GOAL_NOT_FOUND) instead of catching exceptions.
```

When `conversionData` is present, the SDK sends **two events**: a conversion event and a transaction event containing the goal data. `transactionId` identifies that transaction event and belongs to it alone — it carries no meaning on the conversion event, and is only ever read from the transaction event.

## Force Multiple Transactions

By default, each goal fires **once per visitor per experience**. Subsequent calls to `trackConversion` for the same visitor and goal are silently ignored (deduplication).

For recurring transactions such as subscription renewals, override deduplication by setting `forceMultipleTransactions` to `true`:

```python Python
# Dedup is keyed by (visitor_id, goal_id) by goal identity — a differing revenue
# or conversion_data does NOT defeat it. force_multiple=True overrides dedup:
context.track_conversion(
    "subscription-renewal",
    revenue=29.99,
    conversion_data={"transaction_id": "renewal-456"},
    force_multiple=True,
)
```

### Behavior Summary

| Scenario | Conversion Event | Transaction Event |
|----------|-----------------|-------------------|
| First trigger, no goal data | Sent | Not sent |
| First trigger, with goal data | Sent | Sent |
| Repeat trigger, no force | Not sent | Not sent |
| Repeat trigger, force=true, no goal data | Not sent | Not sent |
| Repeat trigger, force=true, with goal data | Not sent | Sent |

> **Note:** When `forceMultipleTransactions` is enabled on a repeat trigger, only the transaction event is sent (revenue is accumulated). The conversion event itself is still deduplicated -- it only fires once per visitor per experience.
