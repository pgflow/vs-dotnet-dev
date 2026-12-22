# VS Roslyn MCP Tool Permission Guide

Complete list of all 41 VS Roslyn MCP tools (22 Stable + 19 Debugging Preview) with recommended permission settings for `.vibe/config.toml`.

## Permission Levels

- **`"always"`** — Auto-approve. No prompt. Use for read-only tools and non-destructive actions.
- **`"ask"`** — Prompt before each use. Use for tools with side effects or destructive potential.

## Configuration Format

```
[tools.vs-roslyn_ToolName]
permission = "always"
```

## Semantic Navigation (7 tools) — all "always"

| Tool | Permission | Rationale |
|---|---|---|
| `FindSymbols` | always | Read-only symbol search |
| `FindSymbolDefinition` | always | Read-only definition lookup |
| `FindSymbolUsages` | always | Read-only usage search |
| `GetSymbolAtLocation` | always | Read-only symbol inspection |
| `GetMethodCalls` | always | Read-only call graph (downstream) |
| `GetMethodCallers` | always | Read-only call graph (upstream) |
| `GetInheritance` | always | Read-only type hierarchy |

## Code Understanding (2 tools) — all "always"

| Tool | Permission | Rationale |
|---|---|---|
| `GetDocumentOutline` | always | Read-only document structure |
| `GetDiagnostics` | always | Read-only compiler diagnostics |

## Code Analysis (1 tool) — "always"

| Tool | Permission | Rationale |
|---|---|---|
| `ErrorListGet` | always | Read-only VS Error List window |

## Refactoring (2 tools) — "ask"

| Tool | Permission | Rationale |
|---|---|---|
| `RenameSymbol` | ask | Modifies source files across solution |
| `FormatDocument` | always | Non-destructive formatting via VS settings |

## Project and Build (6 tools)

| Tool | Permission | Rationale |
|---|---|---|
| `ExecuteCommand` | always | Build/clean — non-destructive |
| `ExecuteAsyncTest` | ask | Runs tests — may take time and have side effects |
| `GetSolutionTree` | always | Read-only solution structure |
| `GetProjectReferences` | always | Read-only reference list |
| `LoadSolution` | ask | Opens a solution — significant state change |
| `TranslatePath` | always | Read-only path conversion |

## Editor Integration (5 tools) — all "always"

| Tool | Permission | Rationale |
|---|---|---|
| `GetActiveFile` | always | Read-only active file info |
| `GetSelection` | always | Read-only selection info |
| `CheckSelection` | always | Read-only selection check |
| `GetLoggingStatus` | always | Read-only logging config |
| `SetLogLevel` | ask | Changes global log level |

## Output Window (1 tool) — "always"

| Tool | Permission | Rationale |
|---|---|---|
| `OutputRead` | always | Read-only VS Output window |

## Debug Control (10 tools)

| Tool | Permission | Rationale |
|---|---|---|
| `DebugGetMode` | always | Read-only mode check |
| `DebugStart` | always | Starts debug session — non-destructive |
| `DebugStop` | always | Stops debug session — clean detach |
| `DebugBreak` | always | Pauses app — non-destructive |
| `DebugContinue` | always | Resumes execution — non-destructive |
| `DebugStep` | always | Steps through code — non-destructive |
| `ImmediateExecute` | ask | Modifies runtime state — side effects |
| `DebugListTransports` | always | Read-only transport discovery |
| `DebugListProcesses` | always | Read-only process discovery |
| `DebugAttach` | ask | Attaches to a process — significant side effect |

## Debug Inspection (5 tools) — all "always"

| Tool | Permission | Rationale |
|---|---|---|
| `DebugGetCallstack` | always | Read-only call stack |
| `DebugGetLocals` | always | Read-only local variables |
| `DebugEvaluate` | always | Read-only expression evaluation |
| `DebugGetMode` | always | Read-only mode check (already listed above) |
| `OutputRead` | always | Read-only output (already listed above) |

## Breakpoint Management (4 tools) — all "always"

| Tool | Permission | Rationale |
|---|---|---|
| `BreakpointSet` | always | Non-destructive breakpoint setup |
| `BreakpointRemove` | always | Non-destructive breakpoint removal |
| `BreakpointList` | always | Read-only breakpoint list |
| `ExceptionSettingsSet` | always | Non-destructive exception config |

## Summary

- **"always" (auto-approve)**: 35 tools — all read-only, build, breakpoint, debug control (non-destructive), and inspection tools
- **"ask" (prompt)**: 6 tools — `RenameSymbol`, `ExecuteAsyncTest`, `LoadSolution`, `SetLogLevel`, `ImmediateExecute`, `DebugAttach`
