# Settings And Artifacts

## Ownership

This repository owns MCP source code and the MCP solution. The sibling `CanDoItAll`
repository owns machine-specific runtime inputs and outputs.

Paths below are relative to this repository root when both repositories use the expected
sibling layout.

| Item | Owner | Location |
|---|---|---|
| MCP source and tests | MCP repo | `.` |
| DotNetWatch settings | Main repo | `..\CanDoItAll\CanDoItAll.Mcp.DotNetWatch.settings.json` |
| Components settings | Main repo | `..\CanDoItAll\CanDoItAll.Mcp.Components.settings.json` |
| CodeAnalytics settings | Main repo | `..\CanDoItAll\CanDoItAll.Mcp.CodeAnalytics.settings.json` |
| Mermaid settings | Main repo | `..\CanDoItAll\CanDoItAll.Mcp.Mermaid.settings.json` |
| SshOps settings | Main repo | `..\CanDoItAll\CanDoItAll.Mcp.SshOps.settings.json` |
| Current MCP installs | Main repo | `..\CanDoItAll\.artifacts\mcp-installs` |
| DotNetWatch shadow host | Main repo | `..\CanDoItAll\.artifacts\mcp-server-shadow` |
| Repository-owned skills | Main repo | `..\CanDoItAll\codex\skills` |

## Installation and client configuration

Configure Codex and Claude Code with user-scoped stdio registrations when the same
installation serves multiple projects. Use an absolute executable and settings path,
and set the working directory expected by the settings. The actual `--settings`
argument in the client registration identifies the active file. A server configured
with remote targets requires explicit local target settings.

The [CodeAnalytics installer](build-test-and-resetup.md#codeanalytics-mcp-installation)
builds from the MCP checkout, validates a staged executable and keeps the previous
install when it switches `current`. DotNetWatch uses a separate shadow host managed
by its wrapper. After replacing a stdio executable, reconnect the client and invoke a
tool to verify the new process.

## Secrets and local settings

Keep workspace paths, credentials, SSH targets and machine-specific settings in their
owning workspace. Generated binaries, runtime state and private protocol logs belong
outside source control.
