# CanDoItAll.Mcp.CodeAnalytics

## Purpose

MCP adapter for source, solution, symbol, and code-analysis inspection over the local CanDoItAll workspace.

For a large solution, request `code_analytics_snapshot_prepare` with the scoped project,
inspect its counts and diagnostics, then query by snapshot ID. `code_analytics_snapshot_build`
returns the full snapshot when a client needs all facts.

The snapshot cache uses the engine assembly's informational version by default.
Set `Analysis.GeneratorVersion` only when intentionally supplying a separate cache identity.

The `code_analytics_impacted_tests_get` operation accepts actual changed diff seeds and
separate test workspace paths. Files that were only inspected are context, not impact
seeds. Behavior-preserving containment is an explicit caller assertion and is reported
as such; it never silently proves semantic equivalence.

## Project Type

- SDK: `Microsoft.NET.Sdk`
- Target framework(s): `net10.0`
- Validation command:

```powershell
dotnet build src/CanDoItAll.Mcp.CodeAnalytics/CanDoItAll.Mcp.CodeAnalytics.csproj
dotnet test tests/CanDoItAll.Mcp.CodeAnalytics.Tests/CanDoItAll.Mcp.CodeAnalytics.Tests.csproj
```

## References

Project references:

- `../CanDoItAll.Mcp.Core/CanDoItAll.Mcp.Core.csproj`
- `../../../CanDoItAll.CodeAnalysis/src/CanDoItAll.CodeAnalytics.Abstractions/CanDoItAll.CodeAnalytics.Abstractions.csproj`
- `../../../CanDoItAll.CodeAnalysis/src/CanDoItAll.CodeAnalytics.Analysis/CanDoItAll.CodeAnalytics.Analysis.csproj`
- `../../../CanDoItAll.CodeAnalysis/src/CanDoItAll.CodeAnalytics.Application/CanDoItAll.CodeAnalytics.Application.csproj`
- `../../../CanDoItAll.CodeAnalysis/src/CanDoItAll.CodeAnalytics.Facts/CanDoItAll.CodeAnalytics.Facts.csproj`
- `../../../CanDoItAll.CodeAnalysis/src/CanDoItAll.CodeAnalytics.Rendering/CanDoItAll.CodeAnalytics.Rendering.csproj`
- `../../../CanDoItAll.CodeAnalysis/src/CanDoItAll.CodeAnalytics.Storage/CanDoItAll.CodeAnalytics.Storage.csproj`
- `../../../CanDoItAll.CodeAnalysis/src/CanDoItAll.CodeAnalytics.Workspace/CanDoItAll.CodeAnalytics.Workspace.csproj`

Framework references:

- None

Direct package references are maintained in
[CanDoItAll.Mcp.CodeAnalytics.csproj](CanDoItAll.Mcp.CodeAnalytics.csproj).

## Architecture Notes

This project is an adapter for agent-facing tooling. It must stay thin over canonical app/module services and should not become a second implementation of product behavior.

## Related Docs

- [Repository overview](../../README.md)
- [Architecture and ownership](../../docs/architecture-and-ownership.md)
