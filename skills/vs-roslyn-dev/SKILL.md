---
name: vs-roslyn-dev
description: >
  Develop .NET applications with Visual Studio through the VS Roslyn MCP
  server. USE FOR: building, debugging (attach, breakpoints, stepping,
  locals, callstack, evaluation), diagnostics, symbol navigation, code
  outline, and refactoring. DO NOT USE FOR: projects without Visual Studio
  or without the MCP AI Server extension.
user-invocable: true
allowed-tools:
  - read_file
  - grep
  - bash
  - ask_user_question
---

# VS Roslyn MCP Development

## Target Audience

.NET developers using Visual Studio 2022 (17.13+) or 2026 who want to build,
debug, and navigate code through Vibe. Requires Visual Studio with the MCP AI
Server extension installed and running. If you are setting up for the first
time, run the `vs-dotnet-dev:vs-dotnet-project-setup` skill — it configures
config.toml and tool permissions automatically.

## Scope and Boundaries

This skill guides development through the VS Roslyn MCP server. It can
modify source files (via `RenameSymbol` and `FormatDocument`) and runtime
state (via `ImmediateExecute`), but only with user confirmation
(config.toml `permission = "ask"`). Read-only operations (build, diagnostics,
symbol navigation, callstack, locals, breakpoints) do not modify files.

Guide system development using Visual Studio via the VS Roslyn MCP server. This skill covers the full workflow: building, debugging, diagnostics, symbol navigation, code structure analysis, refactoring, and editor interaction.

### Proactive Use — Do Not Ask, Do Not Present Alternatives

When VS Roslyn MCP tools are needed (build, debug, symbol navigation), do
NOT present VS Roslyn MCP and CLI as equal alternatives to the user. Do NOT
ask "Would you like to use VS Roslyn MCP or CLI?" — just use VS Roslyn MCP.

To verify server availability, call a read-only tool such as `DebugGetMode`
or `GetSolutionTree`. If the call succeeds, the server is available — proceed.
If the call fails with a connection error, follow "Troubleshooting: MCP
Server Unavailable" steps. Only mention CLI as a last resort after all
recovery steps have been exhausted and the user has been informed of the
failure.

## User Confirmation

The following tools have side effects and are set to `permission = "ask"`
in config.toml, so Vibe automatically prompts the user before each call:

- `RenameSymbol` — modifies source files across the solution
- `ImmediateExecute` — modifies runtime state
- `DebugAttach` — attaches to a running process
- `LoadSolution` — opens a solution (significant state change)
- `ExecuteAsyncTest` — runs tests (may take time)
- `SetLogLevel` — changes global log level

Read-only tools (diagnostics, symbol navigation, callstack, locals,
breakpoints, build) do not require confirmation.

## Prerequisites

The VS Roslyn MCP server must be running. It is configured in `.vibe/config.toml` under `[mcp_servers]` with `name = "vs-roslyn"`. The server connects to a running Visual Studio instance with an open solution.
The default port is 3010. Verify the actual port in Tools -> MCP Server Settings and match it in `.vibe/config.toml`. The port may vary by installation.

MDN and Microsoft Learn connectors should be enabled in `.vibe/config.toml`
for documentation lookup during development:

```
connectors = [
    { name = "mdn", disabled = false },
    { name = "microsoft-learn", disabled = false },
]
```

If the server is not connected, tool calls will fail. Check the MCP server status before proceeding with any VS-powered workflow.

### Multi-Solution Setup

Each Visual Studio instance runs its own MCP server on a configurable port (default 3010). To debug across solutions (e.g., main project + library source), open each solution in a separate VS instance and configure additional MCP servers in `.vibe/config.toml` with different names and URLs (e.g., port 3011 for a library). The AI can then trace calls, find usages, and understand inheritance across both solutions.

### Tool Availability and Permissions

VS Roslyn MCP tools are MCP server tools — they are available to the agent whenever the server is running, regardless of the skill's `allowed-tools` frontmatter. The `allowed-tools` field only restricts built-in Vibe tools loaded with the skill body (e.g., `read_file`, `grep`, `bash`).

To configure per-tool permissions (auto-approve vs ask), use `[tools.vs-roslyn_ToolName]` sections in `.vibe/config.toml` with `permission = "always"` for read-only tools or `permission = "ask"` for tools with side effects. For the complete list of all 41 tools and recommended permission levels, see [references/tool-permissions.md](references/tool-permissions.md).

### Troubleshooting: MCP Server Unavailable

If VS Roslyn MCP tool calls fail or return connection errors, the server is not running or not installed. Follow these steps:

1. **Check Visual Studio** — Ensure Visual Studio 2022 (17.13+) or 2026 is installed and running with a .NET solution open. The MCP server starts automatically when VS launches with a solution.
2. **Install the extension** — If not installed, install "MCP AI Server" from the Visual Studio Marketplace: https://marketplace.visualstudio.com/items?itemName=LadislavSopko.mcpserverforvs (search "MCP AI Server" in Extensions Manager under Tools menu, or use the direct download link).
3. **Configure the port** — In Visual Studio, go to Tools → MCP Server Settings. Confirm the port (default 3010) matches the URL in `.vibe/config.toml` (`http://localhost:3010/sdk/`). If the port differs, update either the VS setting or the config.toml URL to match.
4. **Verify config.toml** — Ensure `.vibe/config.toml` has the `[[mcp_servers]]` section with `name = "vs-roslyn"`, `transport = "http"`, and the correct `url` pointing to the server.
5. **Restart** — Restart Visual Studio if the MCP server does not start automatically after installation or configuration changes. The server initializes on VS startup.
6. **Prompt the user** — If the server cannot be started after these steps, ask the user to verify the installation and provide the Marketplace link (https://marketplace.visualstudio.com/items?itemName=LadislavSopko.mcpserverforvs) for reference.

Do NOT silently fall back to CLI commands (`dotnet build`, `dotnet run`, etc.)
when VS Roslyn MCP tools fail. Investigate the failure cause and attempt
recovery first (see steps above). If recovery is not possible after all steps
have been exhausted, report the issue to the user explicitly — do not switch
to CLI without informing them.

## Project Onboarding

When this skill is loaded for a project, investigate the project to determine
the appropriate VS Roslyn MCP workflow.

### Step 1: Identify Project Type

Read the .csproj file(s) to identify the project type:

| Indicator | Project Type | Key Characteristics |
|-----------|-------------|-------------------|
| `<UseWinUI>true</UseWinUI>` + `<OutputType>WinExe</OutputType>` | WinUI 3 | GUI app, blocking dotnet run, MSIX packaging |
| `Microsoft.NET.Sdk.BlazorWebAssembly` or `<Sdk>Microsoft.NET.Sdk.BlazorServer</Sdk>` | Blazor | Browser launch, debug proxy |
| `<OutputType>Exe</OutputType>` (no UseWinUI) | Console | Blocking dotnet run, console output |
| `<Sdk>Microsoft.NET.Sdk.Web</Sdk>` | ASP.NET | Web server, Kestrel/IIS Express |
| `<OutputType>Library</OutputType>` | Library | No direct execution |

### Step 2: Read Project Configuration

Read these files to understand the project setup:
- `.slnx` or `.sln` — solution structure and project list
- `.mcp/mcpserver.settings.json` — MCP server port (default 3010)
- `Properties/launchSettings.json` — launch profiles
- `Properties/PublishProfiles/*.pubxml` — publish profiles (if any)
- `Package.appxmanifest` — MSIX app identity (WinUI 3 only)

### Step 3: Generate or Update AGENTS.md

Read AGENTS.md (if it exists) and check whether it has:
- A "Build and debug via VS Roslyn MCP" section
- Recovery procedures for ExecuteCommand failures
- Debug start failure recovery
- Project-type-specific notes

If missing or outdated, generate or update AGENTS.md with:

1. **"Build and debug via VS Roslyn MCP" section** — transcribe the
   standard build, debug, and recovery procedures from this skill's
   "Build and Clean", "Recovery when ExecuteCommand fails", and
   "Start Debugging" sections. These are generic and apply to all
   project types.

2. **Project-type-specific notes** — based on the project type identified
   in Step 1, add the relevant notes:

   For WinUI 3:
   - `dotnet run` is blocking — the command does not return until the
     app exits. Use `DebugStart` via VS MCP for non-blocking launch.
   - No console output — use `DebugEvaluate` or logging for runtime
     output.
   - Platform-specific builds: x86, x64, ARM64.
   - MSIX packaging: `Package.appxmanifest` defines app identity.
   - `launchSettings.json` may have MsixPackage and Unpackaged profiles.

   For Blazor:
   - Browser launches automatically with `dotnet run` or `DebugStart`.
   - Debug proxy takes a few seconds to load — breakpoints during
     startup may not hit. See "Blazor Web App Debugging" section.
   - WebAssembly debugging requires Chromium browser.

   For Console:
   - `dotnet run` is blocking — waits for app to finish.
   - Console output is visible in the terminal.

   For ASP.NET:
   - `dotnet run` starts the web server (Kestrel).
   - May need to open a browser to the configured URL.

3. **Debug section reference** — add a link to
   `docs/ai-debugging-guide.md` (if copied).

### Step 4: Verify Tool Permissions

Read `.vibe/config.toml` and verify that VS Roslyn MCP tool permissions
are correctly configured. Compare against the recommended settings in
[references/tool-permissions.md](references/tool-permissions.md):

- 35 read-only / non-destructive tools should be `permission = "always"`
- 6 tools with side effects should be `permission = "ask"`:
  `RenameSymbol`, `ExecuteAsyncTest`, `LoadSolution`, `SetLogLevel`,
  `ImmediateExecute`, `DebugAttach`
- MCP server entry `[[mcp_servers]]` with `name = "vs-roslyn"` and
  correct `url` must exist
- Connectors (`github_app`, `mdn`, `microsoft-learn`) should be enabled

If permissions are missing or incorrect, update `.vibe/config.toml`
following the template in `.vibe/config.example.toml` (if present) or
the recommendations in tool-permissions.md.

### Step 5: Verify VS Connection

Call `GetSolutionTree` to verify the MCP server is connected and the
solution is loaded. If it fails, follow "Troubleshooting: MCP Server
Unavailable".

## Build and Clean

Use `ExecuteCommand` to build or clean the solution or a specific project.

- Build entire solution: `ExecuteCommand` with `command = "build"`, leave `what` empty.
- Build specific project: `ExecuteCommand` with `command = "build"`, `what = "ProjectName"`.
- Clean solution: `ExecuteCommand` with `command = "clean"` (always operates on the entire solution).

Build output uses Roslyn background compilation. For accurate diagnostics after external file edits, use `ErrorListGet` to read the VS Error List window instead of relying solely on `GetDiagnostics`, which may be stale until VS reloads the files.

If `ExecuteCommand` fails, do not fall back to `dotnet build` (CLI). Follow
the recovery steps in "Recovery when ExecuteCommand fails" below.

### Recovery when ExecuteCommand fails

1. If the error indicates another build is active (HRESULT 0x8000FFFF):
   - Call `DebugStop` to stop any active debug session.
   - Wait a few seconds for VS to stabilize.
   - Retry `ExecuteCommand` with `command = "build"`.
2. If the error indicates an operation is in progress (HRESULT 0x80004005):
   - A previous build/debug/clean operation has not fully settled in VS's DTE.
   - Call `DebugStop` to stop any active debug session.
   - Wait 5+ seconds for DTE to release its internal lock.
   - Retry `ExecuteCommand` with `command = "build"`.
   - If it still fails, call `ExecuteCommand` with `command = "clean"` first
     (if it succeeds), then retry `build`.
   - If clean also fails with 0x80004005, the user may need to manually cancel
     the operation in VS (Build → Cancel) or restart Visual Studio.
3. If the error is "unhandled errors in a TaskGroup":
   - This is a transient error. Retry the call.
4. If `ExecuteCommand` returns `success: false` with `Errors: 0`:
   - The actual error details are in the VS Output window.
   - Call `OutputRead` (pass `null` first to discover pane names, then
     read the build pane) to find compiler errors.
5. If the VS Roslyn MCP server is unavailable (connection errors):
   - Follow the "Troubleshooting: MCP Server Unavailable" steps above.
   - Do NOT silently fall back to `dotnet build` CLI. Report the issue
     and attempt recovery first.

> On non-English Visual Studio installations, error messages appear in the
> local language. Record the actual localized text in the project's AGENTS.md
> for cross-reference.

## Diagnostics

- `GetDiagnostics` — Get compiler diagnostics (errors, warnings, info) for a specific file or project without a full build. Filter by severity with `severity` parameter ("Error", "Warning", "Info").
- `ErrorListGet` — Read items from the VS Error List window. Filter by severity. Works in any debugger mode. Use this after external edits (e.g., CLI agents) since `GetDiagnostics` may be stale until VS reloads files.

## Debugging Workflow

For detailed debugging workflows, variable tree navigation, Docker/WSL prerequisites, and all 10 workflow patterns, see [references/ai-debugging-guide.md](references/ai-debugging-guide.md). This file is a verbatim copy of the official guide and should not be edited.

### Check Debugger State

Always start by checking the debugger mode with `DebugGetMode`. It returns one of:

- **Design** — No active debug session. You can start debugging or attach.
- **Running** — App is executing. You can break or stop.
- **Break** — Paused at a breakpoint or exception. You can inspect, step, continue, or stop.

Poll `DebugGetMode` after `DebugStart` or `DebugContinue` to detect state transitions.

### Attach to a Process

Use `DebugAttach` to attach to a running process. Requires Design mode.

- **Local process**: Use `processName` (partial match) or `processId`. Leave `engineType` empty for auto-detect. Transport defaults to "local".
- **Docker container**: Set `transport = "Docker (Linux Container)"`, `qualifier = "<container name>"`, and `engineType = "CoreCLR"`. The engineType is mandatory for container attach — without it, attach silently fails.
- **WSL**: Set `transport = "WSL"` and `engineType = "CoreCLR"` for .NET Core/5+ apps.

Use `DebugListProcesses` to discover available processes. Use `DebugListTransports` to see available transports and their engines.

### Start Debugging

Use `DebugStart` to start debugging the startup project (F5). It returns immediately — it does NOT wait for the app to launch. Poll `DebugGetMode` to detect when the app is Running or hits a breakpoint (Break). Requires Design mode.

If `DebugStart` fails with "Failed to start debugging. Check that a solution is open in Visual Studio", even though `GetSolutionTree` succeeds, the MCP server can read the solution tree but VS's debugger state is inconsistent. To recover: call `DebugGetMode` to confirm the mode is "Design", then call `LoadSolution` with the full path to the `.slnx`/`.sln` file to re-sync the VS debugger state. If `LoadSolution` also fails (e.g., E_ABORT 0x80004004), retry it — this is a transient error. After `LoadSolution` succeeds, retry `DebugStart`.

### Break Execution

Use `DebugBreak` to pause a running application. Requires Running mode. After breaking, use `DebugGetLocals`, `DebugEvaluate`, and `DebugGetCallstack` to inspect state.

### Breakpoints

- `BreakpointSet` — Set a breakpoint at a file+line or on a function name. Supports conditions (`condition`), hit counts (`hitCount` with `hitCountType`), and function breakpoints (`functionName`). Works in any debugger mode.
- `BreakpointList` — List all breakpoints with file, line, enabled state, and conditions.
- `BreakpointRemove` — Remove a breakpoint by file and line.

Set breakpoints before calling `DebugStart` to pause at specific code locations on launch.

### Stepping

Use `DebugStep` with `direction`:
- `"over"` — Step over (does not enter method calls)
- `"into"` — Step into (enters method calls)
- `"out"` — Step out (completes current method and stops at caller)

Requires Break mode. After stepping, inspect state with `DebugGetLocals` or `DebugEvaluate`.

### Inspect State

All inspection tools require Break mode:

- `DebugGetLocals` — Get local variables in the current stack frame. Auto-navigates to managed (.NET) frame if stopped in native code.
- `DebugEvaluate` — Evaluate an expression read-only (e.g., `myVar`, `myList.Count`, `obj.Property.SubProp`). Searches across threads if the current frame cannot evaluate.
- `DebugGetCallstack` — Get the current call stack of the active thread.

### Modify State at Runtime

Use `ImmediateExecute` to execute an expression with side effects in the Immediate Window (e.g., `myVar = 42`, `list.Clear()`). Requires Break mode. Use `timeout` parameter for long-running expressions (default 5000ms).

Do NOT use `DebugEvaluate` for modifications — it is read-only. Use `ImmediateExecute` instead.

### Continue and Stop

- `DebugContinue` — Resume execution after a breakpoint or break. Poll `DebugGetMode` afterward to detect the next breakpoint hit or app exit.
- `DebugStop` — Stop the current debug session. After stopping, `DebugGetMode` returns "Design".

### Exception Settings

Use `ExceptionSettingsSet` to configure break-on-exception for a specific exception type. Set `breakWhenThrown = true` to break when the exception is thrown, or `false` to break only when unhandled. Group defaults to "Common Language Runtime Exceptions".

## Symbol Navigation

- `FindSymbols` — Find symbols by name across the solution. Filter by `symbolKind` ("Method", "Property", "Class", "Interface", "Namespace", etc.).
- `FindSymbolDefinition` — Find where a symbol is defined. Optionally provide `fromFilePath` to narrow scope.
- `FindSymbolUsages` — Find all usages of a symbol throughout the solution. Optionally provide `definitionFilePath` to narrow.
- `GetSymbolAtLocation` — Get symbol information at a specific file, line, and column (1-based).
- `GetMethodCalls` — Get methods that a method calls.
- `GetMethodCallers` — Get methods that call a method.
- `GetInheritance` — Get the inheritance hierarchy for a type (base types, derived types, interfaces).

## Blazor Web App Debugging

Blazor Web Apps have specific debugging considerations due to the debug proxy and dual render modes.

### Debug Proxy Limitations

- **Breakpoints are NOT hit during app startup** before the debug proxy is running. This includes `Program.cs` and `OnInitialized{Async}` lifecycle methods of components loaded by the first requested page.
- The debug proxy takes a few seconds to load after the browser launches. Wait for it before expecting breakpoints to hit.
- To work around startup breakpoint misses in `OnInitialized{Async}`, add a debug-only delay at the start of the method:

```
protected override async Task OnInitializedAsync()
{
#if DEBUG
    await Task.Delay(10000);
#endif
    ...
}
```

### Client Project (WebAssembly) Breakpoints

- WebAssembly debugging requires the `inspectUri` property in `launchSettings.json`. The .NET 10 Blazor Web App template includes this by default.
- A Chromium-based browser (Microsoft Edge or Google Chrome) is required for WebAssembly debugging.
- The `UseWebAssemblyDebugging` middleware must be called in the server pipeline (included in the template for development).
- Breakpoints in client project components (e.g., Counter, Auth) are hit after the WebAssembly runtime loads and the debug proxy connects.

### Server Project Breakpoints

- Breakpoints in statically-rendered server components (e.g., Home, Weather) work normally.
- Breakpoints in interactively-rendered server components work over the SignalR connection.
- Server breakpoints do not require the WebAssembly debug proxy.

### WSL Limitation

WSL is NOT supported for Blazor WebAssembly debugging. WebAssembly debugging requires a local Chromium browser and the debug proxy. For server-side Blazor debugging, WSL attach with `engineType = "CoreCLR"` works normally.

### Hot Reload

The `WasmEnableHotReload` MSBuild property enables Hot Reload for Blazor WebAssembly and is set to `true` by default in the Debug configuration. Hot Reload is disabled in other configurations unless explicitly enabled in the project file.

## Code Structure

- `GetDocumentOutline` — Get the outline of a document (classes, methods, properties, etc.). Filter by `includeTypes` ("all", "methods", "properties", "fields") and `minAccessLevel` ("public", "protected", "internal", "private").
- `GetSolutionTree` — Get the solution tree structure. Without `projectName`, shows solution overview. With `projectName`, shows project files.
- `GetProjectReferences` — Get all references for a specific project.

## Editor Tools

- `GetActiveFile` — Get the currently active file path and cursor position in the editor.
- `GetSelection` — Get the current text selection in the active editor.
- `CheckSelection` — Check if there is an active text selection.
- `FormatDocument` — Format a document using Visual Studio formatting settings. Supports partial formatting with `startLine` and `endLine` (1-based). Applies changes directly to the file.

## Refactoring

Use `RenameSymbol` to rename a symbol (variable, method, class, property, etc.) across the entire solution. VS handles all references automatically. Provide `symbolName`, `newName`, and optionally `filePath` + `line` + `column` for exact symbol location. Use `symbolKind` to disambiguate when needed.

## Path Handling

Most VS Roslyn tools accept file paths in any format (Windows, WSL, URI) and have an optional `pathFormat` parameter (default "WSL"). Use `TranslatePath` to convert between formats when needed:

- Windows paths: `C:\Users\...`
- WSL paths: `/c/Users/...`
- URI paths: `file:///C:/Users/...`

When working with tools that return file paths, the `pathFormat` parameter controls the output format. Use "WSL" for bash compatibility or "Windows" for native Windows tools.

## Testing

Use `ExecuteAsyncTest` for long-running test suites:

- `operation = "start"` — Start test execution. Provide `projectName` (required) and optional `filter` (e.g., `FullyQualifiedName=MyNamespace.MyClass.MyMethod`). Use `verbose = true` for detailed output.
- `operation = "status"` — Check test execution status.
- `operation = "stop"` — Stop test execution.

For quick test runs, `ExecuteCommand` with `command = "build"` can verify compilation, but use `ExecuteAsyncTest` for actual test execution.

## Logging

- `GetLoggingStatus` — Get current Serilog logging configuration and log file location.
- `SetLogLevel` — Change the global log level (Verbose, Debug, Information, Warning, Error, Fatal).

## Output Window

Use `OutputRead` to read content from a VS Output window pane (e.g., "Build", "Debug", "General"). Pass `null` for `paneName` to list available panes. Use `tailLines` to limit output (default 200 lines). Pane names are localized by Visual Studio's language settings. Passing English names on a non-English VS installation returns empty content. Always pass `null` first to discover the exact pane names available on the current system. Record localized pane names in the project's AGENTS.md for reference.

## Solution Management

Use `LoadSolution` to open a solution file in Visual Studio. The MCP server stays running on the current port. Provide the full path to the `.sln` file (Windows or WSL format).

## Gotchas

- **Docker/WSL attach requires engineType**: Set `engineType = "CoreCLR"` for .NET Core/5+ apps in containers or WSL. Without it, attach silently fails. For local .NET Framework apps, use `engineType = "Managed"`. For local .NET Core, "CoreCLR" also works.
- **DebugStart is non-blocking**: It returns immediately. Poll `DebugGetMode` to detect Running or Break state.
- **Diagnostics may be stale after external edits**: If files were edited by a CLI agent (not inside VS), `GetDiagnostics` may return stale results. Use `ErrorListGet` to read the VS Error List window for accurate results.
- **WSL path format is default**: Most tools default to WSL path format. Use `TranslatePath` or the `pathFormat` parameter when working with Windows-native tools.
- **DebugEvaluate is read-only**: Use `ImmediateExecute` for any expression with side effects.
- **Debugging tools require specific modes**: `DebugGetLocals`, `DebugEvaluate`, `DebugGetCallstack`, `DebugStep`, and `ImmediateExecute` require Break mode. `DebugBreak` requires Running mode. `DebugStart` and `DebugAttach` require Design mode.
- **ExecuteCommand may report failure with 0 errors**: When `ExecuteCommand` build returns `success: false` with `Errors: 0, Warnings: 0`, the actual error details are in the Output window, not the structured response. Read the build pane via `OutputRead` to find compiler errors (e.g., CS0592). The `output` field in the response only shows a summary.
- **Some tools fail transiently with "unhandled errors in a TaskGroup"**: `ErrorListGet`, `GetDiagnostics`, `GetSolutionTree` (with `projectName`), and `GetProjectReferences` can return this transient error. Retry the call or fall back to `OutputRead` for build results. This is not a permanent failure — the same call may succeed on retry.
- **Non-ASCII paths work correctly**: Project folders with Japanese characters, spaces, and Unicode in paths are handled correctly by all VS Roslyn MCP tools. No special path escaping is needed.
- **Compact output is default**: Use `outputFormat: "verbose"` for full details (e.g., complete file paths, full error messages).
- **CLI builds create stale diagnostics**: Running `dotnet build` or `dotnet clean` outside VS creates divergent obj/bin artifacts. Afterward, `GetDiagnostics` may report hundreds of false errors (CS0579, CS0101, CS0102, CS0111) from stale generated files (`AssemblyInfo.cs`, `App.g.i.cs`, `XamlTypeInfo.g.cs`). To recover: call `ExecuteCommand` with `command = "clean"` via VS MCP, then rebuild via VS MCP. Do not mix CLI and VS build/clean for the same project — choose one toolchain per session.
- **ExecuteCommand returns before DTE settles**: `ExecuteCommand` may return success while VS's DTE still holds an internal build lock. Immediately issuing another `ExecuteCommand` (or `DebugStart`) can fail with 0x80004005 ("operation in progress"). Wait 2-3 seconds between consecutive build operations, or poll `DebugGetMode` to confirm the DTE is idle.

## Recommended Workflows

### Prefer Attach Over Start

When the application is already running (launched by the user, a script, or a service), use `DebugAttach` instead of `DebugStart`. This is the most natural AI debugging workflow — the AI attaches, pauses, investigates, and detaches without disrupting the running process.

### TDD Workflow

The most common TDD workflow: the user starts debugging manually in VS (F5 or right-click Debug Test), and the AI investigates when a breakpoint hits:

1. User runs "Debug Test" in VS.
2. AI polls `DebugGetMode` until "Break".
3. AI inspects: `DebugGetCallstack`, `DebugGetLocals`, `DebugEvaluate`.
4. AI steps: `DebugStep`, then re-inspects.

The AI does not need to launch the debug session — it just needs `DebugGetMode` to return "Break".

### Variable Tree Navigation

Local variables are trees. Use `DebugGetLocals` for root-level variables, then drill into children with `DebugEvaluate` using C# expression paths:

1. `DebugGetLocals` — root variables with `hasMembers` flags
2. `DebugEvaluate("testCases")` — expand a collection, see members
3. `DebugEvaluate("testCases[0]")` — drill into first item
4. `DebugEvaluate("testCases[0].Data")` — access a property

Array indexing, property access, and LINQ methods all work in evaluation expressions.

### Prefer MCP Semantic Tools Over Text Search

When VS Roslyn MCP tools are available, prefer them over grep and file reading:

- Use `FindSymbols` instead of grep for symbol search — semantic, not text match.
- Use `FindSymbolUsages` instead of grep for finding references — compiler-verified.
- Use `GetSolutionTree` instead of `ls` to explore projects.
- Use `FindSymbolDefinition` then `read_file` instead of reading files to find code.

MCP tools use Roslyn semantic analysis — faster and more accurate than text search.

## Common Development Task Patterns

For step-by-step patterns for common development tasks (NullReferenceException, build errors, data flow tracing, unfamiliar code, refactoring, failing tests), see [references/task-patterns.md](references/task-patterns.md).
