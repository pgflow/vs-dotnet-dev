# Common Development Task Patterns

Step-by-step patterns for recurring .NET development tasks using VS Roslyn MCP tools.

## Investigate a NullReferenceException

1. `ExceptionSettingsSet("System.NullReferenceException", breakWhenThrown: true)` — break when the exception is thrown.
2. Ask the user to run the failing scenario. Poll `DebugGetMode` for "Break".
3. `DebugGetCallstack` — see exactly where the null occurred.
4. `DebugGetLocals` — find which variable is null.
5. `DebugEvaluate("suspectVariable")` — confirm null and drill into object state.
6. `DebugStep("out")` — step back to the caller to trace where the null originated.
7. Fix: `FindSymbolUsages` on the variable to find all assignment sites and identify the missing initialization.

## Fix a Build Error

1. `ExecuteCommand("build")` — build and check `success` field.
2. If `success: false` but `Errors: 0` in the response → `OutputRead` (build pane) for actual error details (e.g., CS0592).
3. `ErrorListGet("error")` — get structured error list with file, line, and error code.
4. `FindSymbolDefinition` on the symbol mentioned in the error — navigate to the definition.
5. `GetDiagnostics` on the file — get detailed compiler diagnostics for context.
6. Fix the code, then `ExecuteCommand("build")` to verify the fix.
7. `ErrorListGet("error")` — confirm zero errors.

## Trace Data Flow Across Layers

1. `GetMethodCallers` on the entry method — see who calls it (upstream).
2. `GetMethodCalls` on the method — see what it calls (downstream).
3. `BreakpointSet(functionName: "LayerBoundaryMethod")` — set breakpoints at key data transition points.
4. At each breakpoint: `DebugGetLocals` → `DebugEvaluate` to inspect the data shape before and after transformation.
5. `DebugStep("into")` to follow data into the called method.
6. Compare input vs output at each layer to find where data gets corrupted or lost.

## Understand Unfamiliar Code

1. `GetSolutionTree` — see project structure and file organization.
2. `GetDocumentOutline` on the main file — classes, methods, properties at a glance without reading the full file.
3. `FindSymbolDefinition` on the entry point — find where execution starts.
4. `GetMethodCalls` on the entry method — see the call chain.
5. `GetInheritance` on key types — understand type relationships and interface implementations.
6. `FindSymbolUsages` on important methods — see where they're used in context across the solution.
7. `read_file` the most relevant files for full context only after the semantic overview.

## Refactor Safely

1. `FindSymbolUsages` on the symbol to rename — see all call sites before making changes.
2. `GetMethodCallers` / `GetMethodCalls` — understand the call graph impact.
3. `GetInheritance` — check if the symbol is part of an interface or base class that other types implement.
4. `RenameSymbol` — let VS handle all references with compiler verification.
5. `ExecuteCommand("build")` — verify the rename didn't break anything.
6. `ErrorListGet("error")` — confirm zero errors after the refactor.

## Investigate a Failing Test

1. `BreakpointSet(functionName: "TestMethodName")` — set a breakpoint on the failing test method.
2. Ask the user to run "Debug Test" in VS (right-click the test → Debug Test). Tests cannot be launched in debug mode via MCP.
3. Poll `DebugGetMode` for "Break" — the breakpoint hit means the test is executing.
4. `DebugGetCallstack` — see the full execution path from test to failure point.
5. `DebugGetLocals` — see test inputs and expected vs actual values.
6. `DebugStep("over")` through the test, checking `DebugGetLocals` after each step to find where values diverge.
7. When the failure is found: `DebugEvaluate` to confirm the bad value.
8. `GetMethodCalls` on the failing method — trace into the dependency that returned the wrong value.
