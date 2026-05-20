# GitHub Actions CI — Walkthrough

This document explains the CI workflow at `.github/workflows/ci.yml`, line by line, plus the concepts behind it. It exists so a future reader (or future me) can pick up the workflow without re-deriving everything from scratch.

## The file

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
      - run: dotnet restore
      - run: dotnet build --no-restore --configuration Release
      - run: dotnet test --no-build --configuration Release --logger "trx"
```

## Flow diagram

![GitHub Actions CI flow](diagrams/github-actions.png)

The dotted arrows show why each `--no-<previous>` flag is safe: each step consumes the artifacts the previous step produced.

## The outer shell

### `name: CI`

The workflow's display name in the GitHub UI (Actions tab, PR checks, status badge). Purely cosmetic — GitHub uses the file path if omitted. Short is better since it appears in narrow columns.

### `on:` — triggers

```yaml
on:
  push:
  pull_request:
```

- **`push:`** fires on any commit pushed to any branch. Catches direct pushes to `main`, feature branches, tags.
- **`pull_request:`** fires when a PR is opened, synchronized (new commits), or reopened. Crucially, it triggers on the **merge commit** (PR branch merged into base), not the raw PR branch tip — so CI tests "what main would look like after this merge."

**Why both?** Two reasons:
1. External contributors: a PR from a fork doesn't trigger `push` on this repo. Without `pull_request:`, fork PRs would never get CI.
2. Merge-commit testing: `push` tests the branch as-is; `pull_request` tests the projected merge result. Different when `main` has moved on since the branch was cut.

The cost is duplicate runs on own-branches with open PRs. Can de-duplicate later with `concurrency:` if it becomes annoying.

### `jobs:` and `runs-on:`

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

- A workflow has one or more **jobs**. Each runs on its own fresh VM (a *runner*) and runs in parallel with other jobs by default.
- The key `build` is the **job ID** — your choice, used for `needs:` references and status badges.
- `runs-on:` selects the runner image. GitHub-hosted options and their CI-minute cost:
  - `ubuntu-latest` — 1× (currently Ubuntu 24.04). Default choice.
  - `windows-latest` — 2×.
  - `macos-latest` — 10×.
- `.NET 10` is cross-platform, so `ubuntu-latest` works for this project. Only switch for platform-specific code (WPF, MAUI iOS, etc.).
- `-latest` rolls when GitHub promotes a new LTS. Pin to `ubuntu-24.04` if reproducibility matters more than freshness.

### `steps:`

A YAML sequence — each `-` is one step. Steps run sequentially top-to-bottom on the same VM, sharing filesystem and environment. If any step exits non-zero, the job fails and remaining steps are skipped (unless flagged with `if: always()`).

Two step forms:
- **`uses:`** — invokes a pre-built action
- **`run:`** — runs a shell command (bash on Linux, pwsh on Windows by default)

## The five steps

### Step 1: `actions/checkout@v4`

```yaml
- uses: actions/checkout@v4
```

**Why first?** The runner VM starts **empty** — no source code on it. `checkout` clones the repo onto the runner so subsequent steps have something to operate on.

**Anatomy of the reference:**
- `actions/` — the owner. Actions are GitHub repos; `actions/` is GitHub's official org for first-party actions (checkout, setup-dotnet, cache, upload-artifact, …).
- `checkout` — the repo at `github.com/actions/checkout`.
- `@v4` — version pin. Options:
  - `@v4` — major version tag (rolling: gets v4.x patches/minors automatically)
  - `@v4.1.7` — exact version
  - `@<commit-sha>` — pin to a commit (most secure)
  - `@main` — track a branch (not recommended)

**Default behavior** (no `with:` needed for this workflow):
- Clones the triggering repo
- Checks out the exact commit (for `push`) or merge commit (for `pull_request`)
- Shallow fetch (depth 1) for speed
- Places code at `$GITHUB_WORKSPACE`, the working dir for later steps
- Configures git auth via temporary `GITHUB_TOKEN`

### Step 2: `actions/setup-dotnet@v4`

```yaml
- uses: actions/setup-dotnet@v4
  with:
    dotnet-version: '10.0.x'
```

**Why this step exists:** the runner image ships with *some* SDKs pre-installed, but versions drift across image refreshes. Pinning the SDK explicitly makes the build deterministic.

**What it does:**
- Downloads the requested .NET SDK
- Installs it on the runner
- Adds `dotnet` to `PATH` so later steps can call `dotnet …`
- Caches the install for faster re-runs

**The `with:` block — action inputs:**
- `with:` — standard YAML key for action inputs
- `dotnet-version: '10.0.x'` — installs the latest 10.0 patch. Other forms:
  - `'10.0'` — same effect
  - `'10.0.100'` — exact version, no auto-patch
  - Multi-line list for multiple SDKs side-by-side

`.NET 10` is current (released Nov 2025, LTS).

### Step 3: `dotnet restore`

```yaml
- run: dotnet restore
```

Reads every `.csproj` in the solution, resolves the NuGet dependency graph, and downloads packages into `~/.nuget/packages/`. Also writes `obj/project.assets.json` per project (a lock-like manifest the build consumes).

The .NET equivalent of `npm install` or `pip install -r requirements.txt`.

**Why a separate step from build?**
- **Caching**: can be wrapped in a cache action later (key on `*.csproj` hashes) to skip downloads when the dep graph hasn't changed.
- **Clarity**: a failure here is unambiguously a dependency problem, not a compile problem.

No flags needed — run from the repo root, auto-discovers `AdOrchestrator.slnx` and restores every project.

### Step 4: `dotnet build --no-restore --configuration Release`

```yaml
- run: dotnet build --no-restore --configuration Release
```

Compiles every project. Produces in each project's `bin/Release/net10.0/`:
- `<Project>.dll` — the assembly
- `.pdb` — debug symbols
- `.deps.json`, `.runtimeconfig.json` — runtime metadata

**Flags:**

- `--no-restore` — by default `dotnet build` runs restore again. This says "skip that, step 3 already did it." Benefits: speed, plus guaranteed use of the exact restore output (no race-window package updates).
- `--configuration Release` — selects optimized build (vs. the default `Debug`). CI should build the way production builds, so tests run against the optimizer-applied output. Shorthand: `-c Release`.

### Step 5: `dotnet test --no-build --configuration Release --logger "trx"`

```yaml
- run: dotnet test --no-build --configuration Release --logger "trx"
```

Scans the solution for test projects (those referencing xUnit/NUnit/MSTest), loads their assemblies, discovers tests, runs them.

**Currently a no-op** — the solution has no test project yet. Per APA-30, `AdOrchestrator.Core.Tests` is a follow-up ticket. The step still exits 0 when there are no tests, so CI stays green; it's wired up now so the moment the first test project lands, results appear automatically.

**Flags:**

- `--no-build` — same idea as `--no-restore`: step 4 already built everything; don't rebuild. Requires that the build configuration matches…
- `--configuration Release` — must match step 4. If build is Release but test defaults to Debug, test goes looking for `bin/Debug/…/*.dll` files that don't exist and fails.
- `--logger "trx"` — output format for test results. `trx` (Test Results XML) is the .NET-standard format. Picks up well in GitHub Actions UI, Visual Studio, Rider; expected by test-summary and coverage-merge tools. Results land at `TestResults/<runId>.trx` per project.

## Why the pipeline ordering matters

```
restore  → downloads packages         (writes obj/project.assets.json, ~/.nuget/)
build    → compiles with those        (--no-restore: don't re-download)
test     → runs against the build     (--no-build: don't recompile)
```

Each step's `--no-<previous>` flag enforces "the prior step already did this; don't redo it." Result: a faster pipeline and clear isolation — when a step fails, it's clear which phase broke.

## What's not in this file (APA-30 follow-ups)

These are part of the same ticket but live outside the yml:

- Push `kepla/` to a new public GitHub repo
- README CI status badge linking to the latest workflow run
- Branch protection on `main` requiring CI green before merge (manual UI step)

And these are explicit non-goals (separate tickets):

- First test project (`AdOrchestrator.Core.Tests`)
- Container build / publish
