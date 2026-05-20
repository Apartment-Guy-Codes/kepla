# Ad Orchestrator

A small .NET 10 backend that orchestrates ad campaigns across multiple platforms (Meta, Google, etc.). Built as a portfolio piece exploring the kind of architecture Kepla's job description calls out: **clear service boundaries** and an event-driven, integration-heavy backend.

## Solution layout

Three projects, deliberately separated:

| Project | Role | Knows about |
|---|---|---|
| `AdOrchestrator.Core` | Pure domain — records (`Campaign`, `AdSet`, `AdCreative`) and abstractions (`IAdPlatformClient`) | Nothing outside itself |
| `AdOrchestrator.Infrastructure` | Implementations — platform clients (mock + real), persistence | Core (to implement its contracts) |
| `AdOrchestrator.Api` | Web API — controllers, DI wiring, HTTP surface | Core + Infrastructure (to wire everything together) |

## Dependency direction

```
        Api ──────┐
         │        │
         ▼        ▼
   Infrastructure ──► Core
```

Dependencies point **inward**. Core is the innermost ring and references nothing. Everything else depends on Core; Core depends on nobody.

## Why these boundaries?

The whole point of this layout is that **Core knows nothing about Meta, Google, HTTP, or a database**. It's just the shape of the domain — what a `Campaign` is, what an `IAdPlatformClient` must be able to do. The messy outside-world concerns (calling Meta's Graph API, talking to Postgres, handling HTTP requests) all live in Infrastructure and Api, plugged in behind interfaces Core defines.

Concretely, this buys us:

- **Swap-ability.** Adding TikTok or Bing Ads is a new class in Infrastructure that implements `IAdPlatformClient`. Core doesn't change. The Api doesn't change. Only the registration in DI changes.
- **Testability.** Core's logic can be unit-tested with a fake `IAdPlatformClient` — no network, no API keys, no flaky live calls. The Kepla JD specifically calls out "writing code which can be unit tested"; this is the structural prerequisite.
- **Reasoning.** When you read Core, you read the domain. You don't wade through HTTP boilerplate or Meta's quirks to figure out what a Campaign is.
- **Compile-time enforcement.** Because Core has zero project references, you *cannot* accidentally import a Meta SDK type into a domain record. The build itself enforces the boundary; you don't need code review to catch leaks.

This is the Dependency Inversion Principle applied at the project level — the high-value domain owns the abstractions, and the low-level integrations conform to them.

## Build & run

```bash
dotnet build           # builds all three projects
dotnet run --project AdOrchestrator.Api
```

Requires .NET 10 SDK.
