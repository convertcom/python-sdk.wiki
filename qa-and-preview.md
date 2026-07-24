# QA & Preview

Full Stack projects give you two tools for validating experiments — before and after they go live — without touching production visitors:

- A **debug token** that lets your SDK load the full QA configuration, including draft and paused experiences, so you can build and test against experiments that aren't serving yet.
- **Preview links** that render one specific variation of one experiment for a stakeholder — including draft or paused experiments, with **no debug token required** — bypassing targeting and bucketing entirely and leaving **zero trace**: no tracking events, no visitor-state writes.

Both are opt-in. Keep the debug token itself out of production builds (see the warning below); preview links are safe to leave wired up anywhere.

## Debug Token

By default the SDK receives only the experiences that are actively serving. A **debug token** widens that: while it is set, the config fetch returns every non-archived experience — drafts and paused ones included — and bypasses the server-side config cache so you always see the latest state.

Generate a debug token from a variation's **Preview** panel in the Convert app. A token is valid for **24 hours**, then expires automatically. Pass it as a configuration option when you create the SDK:

```python Python
from convert_sdk import Core, SDKConfig

core = Core(SDKConfig(sdk_key="your-sdk-key", debug_token="your-debug-token")).initialize()
```

While the token is set, the SDK also lowers its config cache level so QA changes appear quickly. The token is only ever sent on config requests — **never** to the tracking endpoint — so treat it as a secret and keep it out of your own logs.

> **Never ship a debug token to production.** It exposes unreleased experiments in the config. Keep it in a QA/staging build or behind an environment variable, and remove it before release.

**One behavior to keep in mind:** a debug config simply contains *more* experiences — running semantics are unchanged. Calling `runExperience` with a specific draft key runs that draft with normal bucketing and rules. But a run-all call (`runExperiences`) will now also evaluate the drafts and paused experiences the token exposed. In QA, run experiences by explicit key so a run-all call doesn't evaluate every draft — and disable tracking (or use a preview link) when you don't want events recorded against the draft you *are* running.

## Preview Links

A preview link renders **one specific variation of one experiment** for whoever opens it — a designer, a PM, a client — regardless of targeting, status, or traffic. It is the Full Stack equivalent of previewing a draft page.

A preview link needs **no debug token**, even for an experiment that isn't serving yet. When the previewed experience isn't in the config the SDK already holds, the SDK fetches just that one experience on demand, so a preview link works on a normal production build for any experiment, whatever its status. The debug token is a separate tool for the broader case — loading *every* draft and paused experience into the config at once for in-code QA (see above).

A preview link carries a single parameter:

```
?convert_preview={experienceId}.{variationId}
```

where `{experienceId}` and `{variationId}` are the numeric IDs of the experience and the variation you want to show. Convert generates the link for you — copy it from the variation's menu, or render it as a QR code for mobile. Opening that link:

- **Forces the requested variation** when you run that experiment by key (`runExperience`) — skipping audiences, locations, environment, experiment and variation status, bucketing, and any stored decision. Other experiments you run on the same context still render normally but record nothing (see below).
- **Leaves zero trace.** No bucketing or conversion events are tracked, and no visitor state is written, for the entire preview session. Every *other* experiment on the page still evaluates and renders normally — the page stays coherent — but nothing from the preview is recorded.
- **Is inert on bad input.** An unknown experience or variation ID is ignored (with a warning) and the visitor sees the normal experience.

### Wire it up once

Your application reads the `convert_preview` value from the incoming request or link, and hands it to the SDK before the experience renders. Each SDK ships a helper that parses the `{experienceId}.{variationId}` value plus a `setPreview` method on the context — set it up once and every future preview link works with no further changes. The parser returns nothing (`null` / `None` / `nil`) for a missing or malformed value, so the guard falls straight through to normal behavior. (The `convert_preview` parameter name is a convention your app reads; the SDK parses only the value.)

**On the server** — read it from the request. Query parameters don't survive navigation, so back them with a short-lived cookie: when the parameter is present, set the cookie; on every request, read the parameter *or* the cookie and pass whichever exists to `setPreview`.

```python Python
# Flask-style
from convert_sdk import parse_preview_param

raw = request.args.get("convert_preview") or request.cookies.get("convert_preview") or ""
pair = parse_preview_param(raw)
if pair:
    context.set_preview(pair[0], pair[1])
# Persist across navigation: when the param is present, set a ~30-min cookie on the
# response — e.g. resp.set_cookie("convert_preview", request.args["convert_preview"], max_age=1800)
```

