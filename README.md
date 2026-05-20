# Ad Orchestrator

[![CI](https://github.com/Apartment-Guy-Codes/kepla/actions/workflows/ci.yml/badge.svg)](https://github.com/Apartment-Guy-Codes/kepla/actions/workflows/ci.yml)

Portfolio build for the Kepla role. A .NET 10 solution exploring clean boundaries between API, Core, and Infrastructure layers.

## Structure

- `AdOrchestrator.Api/` — HTTP entry point
- `AdOrchestrator.Core/` — domain logic, no external dependencies
- `AdOrchestrator.Infrastructure/` — adapters for external systems
- `documentation/` — design notes and diagrams

## Build and test locally

```bash
dotnet restore
dotnet build --configuration Release
dotnet test --configuration Release
```

## CI

Every push and pull request runs `dotnet build` and `dotnet test` via GitHub Actions. See [`documentation/github-actions.md`](documentation/github-actions.md) for the full walkthrough of the workflow.
