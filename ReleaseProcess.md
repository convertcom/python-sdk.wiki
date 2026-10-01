# Release Process

Maintainer-facing reference for cutting a `convert-python-sdk` release. The release pipeline is **commit-driven and zero-touch** (mirroring the ratified Convert SDK release standard set by `ruby-sdk`): merge a PR with a Conventional-Commit title to `main`, and once the `CI` workflow succeeds, `semantic-release` computes the next version from the commit history, builds the distributions carrying that version, publishes to PyPI via OIDC Trusted Publishing, and — **only after a successful upload** — pushes the `vX.Y.Z` tag and creates a GitHub Release whose notes **are** the changelog. There is no manual version bump, no committed `CHANGELOG.md`, and no long-lived PyPI token stored anywhere. **No commit is ever pushed to `main` by the release.**

Distribution name on PyPI: **`convert-python-sdk`**  
Import package: **`convert_sdk`**  
Version: computed by `semantic-release` and stamped into `src/convert_sdk/version.py` at build time (uncommitted). The committed value is the `0.0.0` dev placeholder.

The authoritative in-repo doc is [`RELEASE.md`](https://github.com/convertcom/python-sdk/blob/main/RELEASE.md) at the repo root; this wiki page mirrors it.

## At a glance

1. Land feature work on `main` via PRs whose **title** is a valid Conventional Commit (`feat: …`, `fix: …`, `refactor: …`, etc.). The repo squash-merges, so the PR title becomes the commit subject `semantic-release` analyzes.
2. Optionally preview locally: `yarn release:dry-run` (prints the computed version + notes without publishing).
3. Merge to `main`. The `CI` workflow runs.
4. On `CI` success, `release.yml` fires via `workflow_run`: it computes the version, builds, publishes to PyPI (OIDC), then tags + creates the GitHub Release.

There is **no** manual version bump and **no** tag push by a human.

---

## Release chain overview

```
PR (Conventional-Commit title) ──squash-merge──▶ main
        │
        ▼
   CI workflow ("CI")  ── on success (push event) ──▶  Release workflow (workflow_run)
                                                            │
   ┌────────────────────────────────────────────────────────┘
   ▼
 prepare       : semantic-release --dry-run computes the next version + notes;
                 stamps version.py (uncommitted); `uv build` → wheel + sdist artifact
   │
   ▼
 publish-pypi  : pypa/gh-action-pypi-publish uploads to PyPI via OIDC (environment: pypi)
   │            (publish-before-release — if this fails, the release job is skipped)
   ▼
 release       : @semantic-release/github pushes the vX.Y.Z tag + creates the GitHub Release
                 (notes = generated changelog). Runs LAST, after a successful upload.
```

Key guarantees:
- **Tag-only** — `semantic-release` pushes only the `vX.Y.Z` tag; nothing is committed back to `main` (no `@semantic-release/git`, no committed changelog).
- **Publish-before-release** — the `release` job `needs: [prepare, publish-pypi]`, so a failed PyPI upload skips tagging and the Release; the next qualifying merge retries the same version.
- **Fork-PR safeguard** — the release jobs are guarded by `github.event.workflow_run.event == 'push'`, so a fork PR's CI run can never trigger a release. **Do not remove this guard.**
- **Workflow-name coupling (load-bearing)** — `release.yml`'s `workflow_run.workflows` is `['CI']`, which must match `ci.yml`'s `name: CI` exactly. Renaming either side silently breaks releases.
- **Third-party actions are pinned to a commit SHA**, not a tag — `astral-sh/setup-uv` in `ci.yml` and `release.yml`, and `pypa/gh-action-pypi-publish` in `release.yml`. A tag is mutable, so `@v10.1.0` can be repointed at new code by whoever owns that repository; a SHA cannot. `gh-action-pypi-publish` is the one that matters most, because it holds the OIDC identity that uploads to PyPI. GitHub's own `actions/*` (`checkout`, `setup-node`, `upload-artifact`, `download-artifact`) stay on tags — the pinning targets third-party supply chain, not first-party. **Bumping a pinned action means changing the SHA and the trailing `# vN` comment together**; changing only the comment leaves the old code running while the workflow reads as upgraded. **Resolve that SHA with `git rev-parse <tag>^{commit}` — peel it.** Where a release carries an annotated tag, the tag object's own id is not a commit, and `pypa/gh-action-pypi-publish` turns `github.action_ref` into a GHCR image tag verbatim; no image exists under a tag-object id, so an unpeeled id fails the job with `manifest unknown` before `twine` ever runs. `.github/dependabot.yml` now raises these bumps on a weekly `github-actions` schedule and writes the peeled SHA itself — prefer reviewing and merging those PRs to hand-editing the pin.

---

## Versioning & Conventional-Commit map

Version impact is decided by `@semantic-release/commit-analyzer` (`conventionalcommits` preset). Only `feat:`, `fix:`, and `BREAKING CHANGE` bump the version; everything else is a no-release (though some types are still shown in the notes when a release is triggered by one of those three). Tag format is `v${version}`.

| Commit type | Release impact | In release notes |
|---|---|---|
| `fix:` | patch | Yes (Bug Fixes) |
| `feat:` | minor | Yes (Features) |
| `refactor:` | **no release** | Yes (Refactoring) — shown only |
| `BREAKING CHANGE:` footer / `!` marker | **major** | Yes |
| `chore:`, `docs:`, `ci:`, `test:`, `style:`, `perf:` | no release | No (hidden) |

A merge whose commits are all no-release types runs the workflow, determines no release is due, and publishes nothing — that is expected and not an error.

---

## CI quality gates

`.github/workflows/ci.yml` (workflow `name: CI`) runs on every PR and every push to `main`. The `CI` workflow's **success on `main`** is what triggers the release via `workflow_run` — all jobs must pass before anything is published.

| Gate | Tool | Threshold / rule |
|------|------|------------------|
| PR title | `pr-title` (Conventional Commits grep, PRs only) | PR title not matching `^(feat\|fix\|docs\|test\|refactor\|perf\|build\|ci\|chore)(\(.+\))?!?: .+` fails CI |
| Lint | Ruff (`E/W/F/B/SIM/RUF`, line-length 100) | Any finding on `src/`, `tests/`, `scripts/`, `demo/` blocks merge |
| Type-check | mypy `--strict` on `src/convert_sdk`, then on the `typecheck/serving_config_contract.py` probe | Any error blocks merge |
| Tests | pytest, **15-cell matrix** (Python 3.9–3.13 × ubuntu / macos / windows) | Any failing cell blocks merge |
| Coverage (project) | pytest-cov | `--cov-fail-under=85` — **fails**, not warns |
| Coverage (evaluation) | coverage report | `evaluation/` modules ≥ **95%** — fails, not warns |
| Parity | pytest `tests/parity/` | 100% pass — **release-blocking** (see below) |
| Dependency bounds | uv lower + upper | Both edges must pass (see below) |
| Build | `uv build` | Wheel + sdist must build cleanly |
| Metadata | `twine check` (pinned `twine==7.0.0`) | Distribution metadata must be acceptable to the **same twine the publish action ships** — see below |

Reproduce the local gates in one shot:

```bash
uv sync --group dev
uv run python scripts/verify_release.py
```

`verify_release.py` exits non-zero if any gate fails and prints a per-gate PASS/FAIL summary. It is the maintainer's local mirror of CI (Ruff, mypy, pytest + coverage floors, evaluation coverage, parity, `uv build`) — **but it stops at `uv build` and does not run the `twine check` metadata gate**, so an all-green local run does not by itself rule out the publish-time failure described next.

### The build backend and the uploader are version-coupled

`uv build` resolves the build backend from `[build-system] requires` in `pyproject.toml` **at build
time**, and the backend decides the wheel's `Metadata-Version`. `pypa/gh-action-pypi-publish` ships
a pinned `twine`, and `twine` hard-codes the set of metadata versions it accepts. So a backend new
enough to emit a metadata version the pinned uploader does not know **breaks the publish and only
the publish** — after the merge, on `main`, with CI already green.

That is a measured outage, not a hypothetical. The `2.1.0` publish failed with
`InvalidDistribution: Invalid distribution metadata: '2.5' is not a valid metadata version`:
hatchling 1.32.0 had begun emitting `Metadata-Version: 2.5` while the pinned publish action still
carried `twine==6.1.0`, which freezes its accepted list. No `6.x` accepts `2.5`; `twine==7.0.0`
does.

Two things keep it from recurring, and they are not interchangeable:

- **The guard** is the `twine check (same twine the publish action runs)` step in the `build` job of
  `.github/workflows/ci.yml`. Its `twine` version must stay **equal** to the one the pinned
  `pypa/gh-action-pypi-publish` in `release.yml` ships. The two move together — bumping the action
  without bumping this step re-opens the exact gap it closes.
- **The cap** is `requires = ["hatchling<2"]` in `pyproject.toml`. It is a convention, **not** a
  guard: both core-metadata bumps so far (hatchling 1.30.0 and 1.32.0) landed inside `1.x`, so the
  cap would not have caught this one.

**Do not turn the cap into a floor.** `hatchling>=1.31` is wrong here — hatchling requires Python
>=3.10 from 1.28.0, while the SDK's `requires-python` is `>=3.9`, so a floor makes
`build-system.requires` unsatisfiable on the bottom matrix row. Under `hatchling<2` the backend
resolves per interpreter instead (measured: 3.9 resolves hatchling 1.27.0, metadata 2.4; 3.13
resolves 1.32.0, metadata 2.5), and `twine==7.0.0` accepts both. The release build runs on 3.13 —
the `prepare` job in `release.yml` does `uv python install 3.13` before `uv build`.

> **A green Release run does not prove the publish path works.** With no releasable commits the
> `publish-pypi` job is *skipped* and the workflow still reports success. Two Release runs passed
> that way while the upload was already broken, so the break surfaced only on the next real
> publish — five weeks later. The `twine check` gate is what moves that signal back onto every PR.

### pytest is split on an environment marker, not pinned to one line

The `dev` dependency group in `pyproject.toml` declares pytest twice:

```toml
"pytest>=9.0.3,<10; python_version >= '3.10'",
"pytest>=8.4,<8.5; python_version < '3.10'",
```

GHSA-6w46-j5rx-g56g / CVE-2025-71176 — pytest's insecure temporary directory, where the `pytest-of-{user}` path under the system temp dir is predictable and can be pre-created or symlinked by another local user — affects every pytest release up to 9.0.2 and is fixed only in 9.0.3. pytest 9 requires Python >=3.10, while the test matrix floor is 3.9, so **no single specifier is both patched and installable across the matrix.** The marker takes the patched line everywhere it can run (3.10–3.13) and falls back to the last 3.9-compatible line on the bottom cell only.

The 3.9 cell therefore carries a moderate, local-vector, dev-only advisory that no upstream release can clear. pytest never ships: the wheel target is `src/convert_sdk` and `httpx` is the only runtime dependency, so the exposure is bounded to the runner executing the suite.

> **Do not collapse the two specifiers back into `pytest>=8.4,<8.5`** — that reintroduces the CVE on *every* cell. The correct collapse is `pytest>=9.0.3`, and only once the SDK's own `requires-python` floor moves to 3.10. `pyproject.toml` and [`TESTING.md`](https://github.com/convertcom/python-sdk/blob/main/TESTING.md) carry the same instruction next to the specifiers; keep all three in step.

---

## Coverage and parity gates

**Coverage must fail, never warn.** The project floor is 85% across `src/convert_sdk/`. The evaluation core (`evaluation/`) carries a stricter 95% floor because it contains the cross-SDK-critical bucketing, rule matching, and feature resolution engine. Both floors are enforced independently — passing the project floor while failing the evaluation floor still blocks the release.

Do not add `# pragma: no cover` to evaluation or parity code without an explicit, reviewed justification.

**Parity is release-blocking.** `tests/parity/` runs the Python SDK's real evaluation surfaces against committed JavaScript-reference golden vectors (Story 3.5 infrastructure). The suite runs JS-runtime-free against the committed `tests/parity/fixtures/*.json` — no Node.js required at CI time. A divergence on a parity-critical field (`reason`, `environment`, `bucket_value`, `variation_key`, the hashed `visitor` reference) is a release blocker, not an advisory.

---

## Updating parity fixtures when JavaScript contracts change

Parity fixtures are checked in so CI does not require a Node.js runtime. Regeneration is a maintainer action when the JavaScript SDK's bucketing or rule-matching behavior changes.

1. Ensure the sibling JavaScript SDK is checked out at `../javascript-sdk`.
2. Regenerate the golden vectors from the JS reference implementations under `scripts/js_reference/`:

   ```bash
   uv run python scripts/generate_parity_fixtures.py
   ```

   This refreshes `tests/parity/fixtures/*.json`.

3. Inspect the diff to confirm changes are intentional:

   ```bash
   git diff tests/parity/fixtures/
   ```

4. Run the parity suite to confirm the Python SDK still matches:

   ```bash
   uv run pytest tests/parity -x
   ```

5. If a parity-critical field diverged, fix the **Python implementation** (never the fixture) until the suite is green.

6. Open a PR with a `fix:`/`feat:` title describing the JS-contract change. CI re-runs the parity gate on the PR.

---

## Dependency bounds policy

`httpx` is the SDK's **only** runtime dependency. The bucketing layer ships a pure-Python MurmurHash3-32 implementation — there is no `mmh3` or other hashing dependency.

`pyproject.toml` declares a compatible-release **range** (`httpx>=0.28,<1.0`). Exact lower-bound pins live **only** in `ci/lower-bounds-overrides.txt`. Never put exact pins in `pyproject.toml`.

**`[build-system] requires` is governed separately from this policy.** The `hatchling<2` cap there bounds the *build backend*, not a runtime dependency: `bounds-check` never exercises it, `ci/lower-bounds-overrides.txt` does not cover it, and Dependabot is deliberately scoped to `github-actions` only in `.github/dependabot.yml` precisely because it cannot reason about these bounds or the matrix that checks them. What constrains the backend is the `twine check` gate — see *The build backend and the uploader are version-coupled* above.

The `bounds-check` CI job verifies both edges:

- **Lower bound** — installs `httpx==0.28.0` (from the override file) on Python 3.9 and runs the unit + integration suite. This is where age-related breakage surfaces first.
- **Upper bound** — resolves the newest compatible versions on Python 3.13 and runs the same suite.

**Widening the bounds is a deliberate maintainer action**, not an opportunistic one. When a new `httpx` version needs support: confirm the upstream changelog for breaking changes, update the range in `pyproject.toml` and the pin in `ci/lower-bounds-overrides.txt`, and open a PR with a `chore:`/`build:` title. The bounds-check job validates both edges.

---

## Changelog

There is **no committed changelog file** and **no towncrier**. The changelog is generated at release time by `@semantic-release/release-notes-generator` from the Conventional-Commit history since the previous tag, and published **as** the GitHub Release notes. The `Changelog` project URL on PyPI points at <https://github.com/convertcom/python-sdk/releases>.

To preview what the next release would contain, run a dry run (see below).

---

## Dry run

Preview the computed version and rendered notes without publishing, tagging, or creating a Release:

```bash
corepack enable
yarn install --immutable
yarn release:dry-run
```

Run off `main` (e.g. on a feature branch), `semantic-release` prints a message like *"This test run was triggered on the branch `<branch>`, while semantic-release is configured to only publish from main, therefore a new version won't be published."* — that message is **expected** off `main` and is not a failure.

If you see `Cannot find module '<preset>'`, confirm `.yarnrc.yml` contains `nodeLinker: node-modules` (the dynamic preset import must be able to walk `node_modules/`).

### The Node toolchain is pinned, and `corepack enable` alone is not the pin

`package.json` (the private `convert-python-sdk-release-tooling` manifest — dev-only; no Node artifact reaches the wheel or sdist) carries a `packageManager` field pinning `yarn@4.18.0` with its SHA-512 integrity hash. That field is what makes `corepack enable` resolve **Yarn 4**. Without it Corepack has nothing to resolve and falls through to its own default, Yarn Classic 1.x — which cannot read the Berry `__metadata`-dialect `yarn.lock`, so it re-resolves every dependency from the `package.json` semver ranges and writes its own lockfile, treats `--immutable` as an unknown no-op flag, and never reads `.yarnrc.yml` at all. The committed lockfile and the pin are written together by `corepack use yarn@<version>` and must move together: a Yarn 4 minor older than the one that wrote the lockfile rejects it as needing modification.

### Minimum release age on the Node tooling

`.yarnrc.yml` also sets `npmMinimalAgeGate: 4320` (minutes — three days), so an install refuses any dependency version published less than three days ago. It is a supply-chain guard: smash-and-grab malware in a compromised package is usually yanked within hours, so simply refusing to be first blocks most of it. The value matches the gate in the JavaScript SDK.

Unlike that repo there is **no `npmPreapprovedPackages` exemption list**, and none is needed: this project has no internal npm dependencies — the SDK ships via PyPI and the only Node packages here are release tooling — so nothing in Convert's own release chain can stall behind a freshly-published package. If `yarn install --immutable` refuses a version, that version is younger than the floor: wait it out or resolve to an older one. Do not lower the gate to unblock an install.

---

## Triggering a release

There is no manual step beyond merging:

1. Open a PR whose **title** is a valid Conventional Commit. For a releasable change use `feat:` (minor), `fix:` (patch), or include a `BREAKING CHANGE:` footer / `!` marker (major).
2. Get CI green and squash-merge to `main`. The PR title becomes the commit subject.
3. On the resulting `CI` success, `release.yml` fires automatically: compute version → build → publish to PyPI (OIDC) → push tag + create GitHub Release.
4. Verify the artifact on [PyPI](https://pypi.org/project/convert-python-sdk/) and the [GitHub Releases](https://github.com/convertcom/python-sdk/releases) page.

### First release

The first release is produced automatically. With no prior `v*` tag, `semantic-release` emits **`v1.0.0`** (its fixed first-release default — same as `ruby-sdk`). The committed `version.py` ships `0.0.0`; the build stamps the real version. **Never hand-create tags.** If a `0.x` series is desired instead, a maintainer pre-creates the initial tag before the first qualifying merge; absent that, the first release is `1.0.0`.

---

## One-time PyPI Trusted Publisher setup

PyPI publishing uses **OIDC Trusted Publishing**. There are no long-lived PyPI tokens in repository secrets. This is a one-time manual action performed on pypi.org before the first release (or when setting up a new project owner).

1. Sign in to <https://pypi.org> as an owner of the `convert-python-sdk` project (or configure a *pending* publisher for a brand-new project).
2. Go to **Settings → Publishing → Add a new publisher** (GitHub Actions).
3. Enter these values exactly:

   | Field | Value |
   |-------|-------|
   | Owner | `convertcom` |
   | Repository | `python-sdk` |
   | Workflow filename | `release.yml` |
   | Environment name | `pypi` |

4. Save. The `publish-pypi` job's `environment: pypi` and `id-token: write` permission satisfy the OIDC exchange on the next qualifying merge.

**The `pypi` GitHub Environment must have no required reviewers and no wait timer.** The entire `publish-pypi` job runs in that environment for the OIDC subject claim; a required reviewer or wait timer would block the publish (and therefore the release) indefinitely.

If the publisher entry is misconfigured, the publish step fails with an OIDC 403 error — re-check all four fields above against the live repository values.

### Branch protection — required checks

Configure the `main` branch protection to require these checks (names must match the job names): `PR title (Conventional Commits)`, `Ruff lint`, `mypy --strict`, the 15-cell `test (...)` matrix, `bounds-check (lower)` / `bounds-check (upper)`, and `build (...)`.

---

## Rollback

PyPI does not allow replacing or overwriting an already-published version. To recover from a bad release:

- **Ship a forward fix.** Merge a `fix:` PR; the pipeline publishes the next patch version.
- **Yank** the bad version on PyPI if it must not be installed by new resolutions. PyPI has no public CLI equivalent of `gem yank` — yank via the PyPI project **web UI** (project → *Manage* → *Releases* → the version → *Options* → *Yank*) or the PyPI API. Yanking leaves the file available for pinned installs but excludes it from new resolutions.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Release workflow didn't run | CI didn't succeed on `main`, or the run wasn't a `push` event | Check the `CI` run on `main`; the release only fires on a successful push-triggered CI run |
| Release ran but published nothing | Only no-release commit types (`chore`/`docs`/`ci`/`test`/`style`/`perf`/`refactor`) since the last tag | Expected — merge a `feat:`/`fix:`/`BREAKING` change to cut a release. Note `publish-pypi` is *skipped*, so a green run here proves nothing about the upload path |
| OIDC 403 on publish | Trusted Publisher entry misconfigured | Verify owner / repo / workflow / environment on pypi.org match exactly |
| Publish job hangs / never starts | `pypi` Environment has a required reviewer or wait timer | Remove all required reviewers and wait timers from the `pypi` environment |
| `InvalidDistribution: Invalid distribution metadata: '<N.N>' is not a valid metadata version` | The build backend emits a newer core-metadata version than the `twine` the pinned publish action ships | Bump `pypa/gh-action-pypi-publish` in `release.yml` to a release carrying a `twine` that accepts it, and raise the `twine check` pin in `ci.yml`'s `build` job to match — both together |
| Publish fails `manifest unknown` before `twine` runs | The publish action is pinned to an **annotated tag object's** id rather than the peeled commit | Re-pin with `git rev-parse <tag>^{commit}`; the action uses `github.action_ref` as a GHCR image tag and no image exists under a tag-object id |
| GitHub Release / tag missing after a successful publish | The `release` job failed (e.g. `prepareCmd` stamp) | Re-check the `release` job logs; the version is already on PyPI, so ship a forward `fix:` to advance |
| `yarn release:dry-run` says "not triggered in a known release branch" | Running off `main` | Expected off `main` — this is informational, not an error |
| `Cannot find module '<preset>'` | `.yarnrc.yml` linker wrong | Ensure `.yarnrc.yml` contains `nodeLinker: node-modules` (it also carries `npmMinimalAgeGate` — keep both) |
| `yarn install --immutable` refuses a dependency version | The `npmMinimalAgeGate` floor — that version is less than three days old | Expected. Wait it out or resolve to an older version; do not lower the gate |
| Corepack downloads Yarn 1.x, or `yarn.lock` is rewritten during a release | `packageManager` pin missing or mismatched in `package.json` | Restore it with `corepack use yarn@<version>` — Yarn Classic cannot read the Berry lockfile, silently re-resolves every dependency, and ignores both `--immutable` and `.yarnrc.yml` |
| Project coverage < 85% | New code without tests | Add tests; never lower the floor |
| `evaluation/` coverage < 95% | New evaluation code without tests | Add tests to `tests/` covering the new paths |
| Parity gate fails | JS contract drift on a critical field | Fix the Python implementation, never the fixture; see parity workflow above |
| bounds-check (lower) fails | Code relies on an `httpx` feature not in 0.28.0 | Fix the code or deliberately widen the lower bound |

---

## What to read next

- [Testing](https://github.com/convertcom/python-sdk/blob/main/TESTING.md) — pytest layout, parity fixtures, mypy, lint, and coverage commands
