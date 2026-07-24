# Rule Evaluation & Targeting

In [Bucketing Algorithm](https://github.com/convertcom/python-sdk/wiki/bucketing-algorithm), we learned how the SDK uses a "Sorting Hat" approach (hashing) to consistently assign visitors to different variations based on traffic percentages, *after* they've already qualified for an experiment.

But how does the SDK decide if a visitor qualifies in the first place? What if you only want to run your headline A/B test for visitors from Canada who are using the Chrome browser? How does the SDK check these conditions?

## The Problem: Are You on the List?

Imagine you're running a special promotion on your website, but only for visitors who meet specific criteria:

*   They must be visiting from Canada.
*   They must be using a desktop device.
*   They must have visited your pricing page before (maybe indicated by a cookie).

When a visitor arrives, the SDK needs a way to check if they satisfy *all* these conditions before even considering showing them the promotion (or bucketing them into an experiment variation). How does it perform this check against potentially complex sets of rules?

## What is `RuleManager`? The Club Bouncer

Think of the `RuleManager` as the **bouncer at an exclusive club**. Before anyone gets in (i.e., qualifies for an experiment or feature), the bouncer checks their credentials against the entry rules.

*   **The Rules:** The bouncer has a list of requirements (the targeting rules you set up in your Convert project, like "Location: Canada", "Device: Desktop", "Cookie 'visited_pricing': exists").
*   **The Visitor's ID:** The bouncer looks at the visitor's details (the visitor attributes and location properties provided to the SDK, such as country, device, and cookie values).
*   **The Check:** The bouncer compares the visitor's details against the rules one by one. Do they match?
*   **The Decision:** The bouncer decides: "Yes, this visitor meets all the criteria, let them in!" or "No, they don't meet the criteria, they can't enter."

The `RuleManager` does exactly this: it takes visitor data and compares it against a set of predefined rules (often called Audience conditions or Segment rules) using various comparison methods (like "equals", "contains", "less than"). It then returns whether the visitor is a "match" or "no match".

> **Not every rule reads caller-supplied data.** A few rule types resolve their value from state the SDK already maintains rather than from the attributes you pass — for example `bucketed_into_experience_key` (the basis of [Mutually Exclusive Experiments](https://github.com/convertcom/python-sdk/wiki/mutual-exclusion)) and `bucketed_into_segment` read the visitor's stored bucketing and segment decisions. They need no visitor properties from your code; everything else in this guide about matching and combination still applies.

## How it's Used (The Bouncer Reports to the Manager)

Just like the bouncer doesn't decide the club's *overall* admission policy but just enforces the rules given, the `RuleManager` doesn't act alone. You, as the SDK user, rarely interact with it directly.

Instead, the `RuleManager` is called by the [DataManager](https://github.com/convertcom/python-sdk/wiki/data-management). Remember the `getBucketing` flow?

1.  [DataManager](https://github.com/convertcom/python-sdk/wiki/data-management) checks its cache/store for a prior decision.
2.  If none exists, it retrieves the experiment/feature details, including the targeting rules.
3.  **Crucially, it asks the `RuleManager`: "Hey, does this visitor (with these properties) match these targeting rules?"** by calling `ruleManager.isRuleMatched(visitorData, targetingRules)`.
4.  The `RuleManager` (the bouncer) performs the checks and reports back: `true` (match), `false` (no match), or a `RuleError` value if data is missing.
5.  If the `RuleManager` reports `true`, *then* the [DataManager](https://github.com/convertcom/python-sdk/wiki/data-management) proceeds to ask the [BucketingManager](https://github.com/convertcom/python-sdk/wiki/bucketing-algorithm) to assign a variation. If `false`, the process stops, and the visitor doesn't see the experiment.

So, `RuleManager` is the specialist that `DataManager` consults to verify visitor eligibility based on targeting rules.

## Under the Hood: How the Rules are Checked

How does the "bouncer" actually read the rules and check the visitor's ID?

**1. The Rule Structure (JSON)**

The targeting rules you define in Convert are represented inside the SDK as a hierarchical object. This object has a specific structure using `OR` and `AND` logic, allowing for complex conditions.

Imagine rules like: "(Country is Canada AND Device is Desktop) OR (User is logged in)".

A simplified JSON representation might look like this:

```json
{
  "OR": [
    {
      "AND": [
        {
          "OR_WHEN": [
            {
              "rule_type": "location",
              "key": "country",
              "matching": {
                "match_type": "equals",
                "negated": false
              },
              "value": "Canada"
            }
          ]
        },
        {
          "OR_WHEN": [
            {
              "rule_type": "visitor",
              "key": "device",
              "matching": { "match_type": "equals", "negated": false },
              "value": "desktop"
            }
          ]
        }
      ]
    },
    {
      "AND": [
        {
          "OR_WHEN": [
            {
              "rule_type": "visitor",
              "key": "isLoggedIn",
              "matching": { "match_type": "equals", "negated": false },
              "value": true
            }
          ]
        }
      ]
    }
  ]
}
```

The SDK evaluates this through a **4-level nesting hierarchy**:

*   `OR`: An array of conditions where *at least one* `AND` block must be true.
*   `AND`: An array of conditions where *all* `OR_WHEN` blocks must be true.
*   `OR_WHEN`: An array of individual rule checks where *at least one* must be true. (Often contains just one rule.)
*   `RuleElement` (the innermost object): Defines a single check (`rule_type`, `key`, `matching` method, `value`).

**2. The Evaluation Process (`isRuleMatched`)**

When `DataManager` calls `ruleManager.isRuleMatched(visitorData, rules)`, the `RuleManager` navigates this hierarchy:

1.  It starts at the top `OR` level. It processes each `AND` block within the `OR` array.
2.  For an `AND` block, it processes each `OR_WHEN` block inside. *All* of these must evaluate to `true` for the `AND` block to be `true`. If *any* `OR_WHEN` block is `false`, the `RuleManager` stops processing this `AND` block and moves to the next one in the parent `OR` array.
3.  For an `OR_WHEN` block, it processes each individual `RuleElement` inside. *At least one* of these must evaluate to `true` for the `OR_WHEN` block to be `true`. If it finds one `true` rule, it stops processing this `OR_WHEN` block and considers it `true`.
4.  For a single `RuleElement`:
    *   It identifies the `rule_type` (e.g., 'location', 'visitor', 'cookie').
    *   It looks up the corresponding value from the visitor data provided (matching by key, with optional case-insensitive comparison).
    *   It finds the comparison method specified in `matching.match_type` (e.g., 'equals', 'contains', 'less').
    *   It calls that comparison method, passing the visitor's value, the rule's `value`, and the `negated` flag.
    *   It considers `matching.negated` (e.g., "does *not* equal").
    *   It returns `true` or `false` for this single rule check, or a `RuleError` if data is missing.

If the `RuleManager` finds any top-level `AND` block that evaluates to `true` (meaning all its conditions passed), the entire `isRuleMatched` call returns `true`. If it goes through all the `AND` blocks and none evaluate to `true`, it returns `false`.

**3. The Comparison Methods (`Comparisons` utility)**

The actual checking ("equals", "contains", "less than", etc.) happens using helper functions in a `Comparisons` utility.

These methods take the visitor's data value, the rule's target value, and a negation flag, then perform the check. The comparison is generally case-insensitive for string values. If negation is enabled, the result is inverted (e.g., "does NOT contain").

Available comparison methods include: `equals`, `contains`, `less`, `lessEqual`, `startsWith`, `endsWith`, `regexMatches`, and others.

The `RuleManager` uses these comparison methods when processing each individual `RuleElement`. The comparison processor is pluggable -- you can provide a custom implementation to the constructor.

**4. The `RuleError` Values**

When a rule cannot be evaluated because the visitor data is missing or incomplete, the `RuleManager` returns a `RuleError` value instead of a boolean. This allows the caller to distinguish between "the visitor doesn't match" (`false`) and "we can't tell yet because data is missing" (`RuleError: NeedMoreData`).

The two error states are:

*   `NoDataFound` -- No data was provided at all.
*   `NeedMoreData` -- Some data was provided but the specific key required by the rule is missing.

**Simplified Sequence Diagram:**

```mermaid
sequenceDiagram
    participant DM as DataManager
    participant RM as RuleManager
    participant Comp as Comparisons

    DM->>+RM: isRuleMatched(visitorData, rules)
    Note over RM: Start processing rule hierarchy...
    RM->>RM: processAND(data, OR[0])
    RM->>RM: processORWHEN(data, AND[0])
    RM->>RM: processRuleItem(data, OR_WHEN[0]) — Check Country
    RM->>Comp: equals(visitorData['country'], 'Canada', false)
    Comp-->>RM: true
    RM->>RM: processORWHEN(data, AND[1])
    RM->>RM: processRuleItem(data, OR_WHEN[0]) — Check Device
    RM->>Comp: equals(visitorData['device'], 'desktop', false)
    Comp-->>RM: true
    Note over RM: AND block is true. OR block is true.
    RM-->>-DM: true (Visitor matches)
```

## Implementation Details

**The Constructor**

The `RuleManager` is initialized with:

*   A reference to the comparison processor (which contains methods like `equals`, `contains`). This is pluggable, allowing customization of the comparison logic.
*   A `keys_case_sensitive` setting that controls whether rule keys like `'country'` are matched case-sensitively against visitor data keys. Defaults to `true`.
*   An optional logger for tracing rule evaluation.

**The Main Entry Point (`isRuleMatched`)**

This method starts the processing of the rule hierarchy:

*   It expects the top level of the rule set to be an `OR` array.
*   It iterates through the items in the `OR` array (which should be `AND` blocks).
*   It calls `processAND` for each `AND` block.
*   If *any* call to `processAND` returns `true`, this method immediately returns `true`.
*   If the loop finishes and the last result was a `RuleError`, that error is propagated to the caller.
*   Otherwise it returns `false`.

**Processing AND Blocks (`processAND`)**

This helper checks if *all* conditions within an AND block are met:

*   It expects an `AND` array containing `OR_WHEN` blocks.
*   It iterates through the `OR_WHEN` blocks, calling `processORWHEN` for each.
*   If *any* call to `processORWHEN` returns something other than `true` (either `false` or a `RuleError`), this method immediately returns that value.
*   If the loop completes (meaning all `OR_WHEN` blocks were `true`), it returns `true`.

**Processing OR_WHEN Blocks (`processORWHEN`)**

This helper checks if *at least one* condition within an OR_WHEN block is met:

*   It expects an `OR_WHEN` array containing individual `RuleElement` objects.
*   It iterates through the `RuleElement`s, calling `processRuleItem` for each.
*   If *any* call to `processRuleItem` returns `true`, this method immediately returns `true`.
*   If the loop completes with a `RuleError` as the last result, that error is propagated.
*   Otherwise it returns `false`.

**Processing a Single Rule (`processRuleItem`)**

This is where the actual comparison happens using the visitor data:

*   It extracts the details from the rule object (`match_type`, `key`, `value`, `negated`).
*   It retrieves the corresponding value from the visitor data, matching keys with optional case-insensitivity based on the `keys_case_sensitive` setting.
*   It calls the appropriate comparison method from the comparison processor (e.g., `equals`, `contains`), passing the visitor's value, the rule's target value, and the negation flag.
*   It returns the boolean result of the comparison, or `false` if anything goes wrong.

## Conclusion

The `RuleManager` is the SDK's engine for evaluating complex targeting rules. Like a diligent bouncer, it checks if a visitor's attributes (location, device, cookies, custom properties) match the conditions defined for an experiment, audience, or feature flag.

Key takeaways:

1.  Why rule evaluation is necessary for targeted experiences.
2.  The "bouncer" analogy for `RuleManager`.
3.  How rules are structured using the 4-level `OR`/`AND`/`OR_WHEN`/`RuleElement` hierarchy in JSON.
4.  How `RuleManager` processes these rules through `isRuleMatched`, `processAND`, `processORWHEN`, and `processRuleItem`.
5.  How it uses comparison methods (like `equals`, `contains`, `regexMatches`) from the `Comparisons` utility to perform individual checks.
6.  How the `RuleError` values (`NoDataFound`, `NeedMoreData`) communicate data issues back to the caller.
7.  That it's primarily used internally by the [DataManager](https://github.com/convertcom/python-sdk/wiki/data-management) to determine visitor eligibility before bucketing.

Now we understand how the SDK gets configuration data ([Core](https://github.com/convertcom/python-sdk/wiki/architecture-overview)), manages individual visitor sessions ([Context](https://github.com/convertcom/python-sdk/wiki/visitor-context)), handles experiences ([Experiences and Variations](https://github.com/convertcom/python-sdk/wiki/experiences-and-variations)) and features ([Feature Management](https://github.com/convertcom/python-sdk/wiki/feature-flags)), stores data and orchestrates decisions ([Data Management](https://github.com/convertcom/python-sdk/wiki/data-management)), allocates traffic fairly ([Bucketing Algorithm](https://github.com/convertcom/python-sdk/wiki/bucketing-algorithm)), and evaluates targeting rules (Rule Evaluation & Targeting).

But how does the SDK actually *get* the project configuration data (including those rules) from the Convert servers in the first place? And how does it send tracking data back? That's the job of the communicator module.

Let's explore how the SDK interacts with external APIs next: [API Management](https://github.com/convertcom/python-sdk/wiki/api-communication)!
