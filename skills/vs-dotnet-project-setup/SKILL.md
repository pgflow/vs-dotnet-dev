---
name: vs-dotnet-project-setup
description: >
  Orchestrate Visual Studio + .NET project setup: download skills, init git,
  configure MCP, and organize docs. USE FOR: starting a new .NET project with
  Visual Studio, or resetting development environment after major changes.
  DO NOT USE FOR: single-skill operations — invoke the specific skill directly.
---

# VS + .NET Project Setup

Orchestrate the full development environment setup for a Visual Studio + .NET
project. This skill runs its sub-skills in the correct order, with user
confirmation between steps or autonomously.

## Target Audience

Developers starting or resetting a Visual Studio + .NET project in Vibe.
No prior knowledge of Vibe internals (MCP, connectors, trusted folders) is
required — this skill orchestrates setup automatically. Requires the
prerequisites listed below to be met.
## Scope and Boundaries

This skill orchestrates project setup only. It does not modify project source
code (`.cs`, `.xaml`, `.csproj`, etc.). Documentation files (`.md`) are edited
only during the vibe-docs-organize step. If source code changes are required,
handle them outside this skill.

## Prerequisites

Before starting, verify:

- .NET SDK installed (`dotnet --version`)
- Git installed (`git --version`)
- gh CLI installed (`gh --version`)
- Visual Studio 2022 (17.13+) or 2026 with the MCP AI Server extension
- Project directory exists and is a trusted folder in Vibe
- Required connectors enabled in `.vibe/config.toml`:
  `github_app` (GitHub PR/issue/repo operations), `mdn` (MDN Web Docs),
  `microsoft-learn` (Microsoft official documentation for .NET/WinUI).
  If not configured, add to the project's `.vibe/config.toml`:
  ```
  connectors = [
      { name = "github_app", disabled = false },
      { name = "mdn", disabled = false },
      { name = "microsoft-learn", disabled = false },
  ]
  ```

If any prerequisite is missing, inform the user and stop.

## Dependencies

This skill invokes two kinds of sub-skills:

- **Bundled skills** (shipped in this same package): Steps 1 and 3 use
  `vs-dotnet-dev:dotnet-skill-manager` and `vs-dotnet-dev:vs-roslyn-dev`.
- **External skills** (installed individually): Step 2 requires
  `git-dev-workflow`, Step 4 requires `vibe-docs-organize`, and Step 5
  (optional) requires `app-task-decomposer` — all installed individually
  from https://github.com/pgflow/vibe-skill-library (user-level:
  `~/.vibe/skills/<name>/`).

If any external skill is missing, tell the user which one to install
(from https://github.com/pgflow/vibe-skill-library) and stop at that step.

## Execution Mode

At the start, ask the user to choose an execution mode via
`ask_user_question`:

- **Confirmation mode**: Pause after each step and ask the user before
  proceeding to the next. Recommended for first-time setup or when the user
  wants careful control.
- **Autonomous mode**: Run all steps without pausing. The user must
  understand that this includes irreversible operations (git init, commits,
  GitHub repository creation, file moves/deletions in docs). Only choose this
  when the user explicitly accepts the risk.

## Workflow

### Step 1: Download .NET Skills

Load and execute the `vs-dotnet-dev:dotnet-skill-manager` skill:

1. Use the `skill` tool to load `vs-dotnet-dev:dotnet-skill-manager`.
2. Follow its workflow: analyze the project, select relevant skills, download
   to `.agents/skills/`, verify frontmatter.
3. Report downloaded skills.

In confirmation mode: present the results and ask the user before proceeding.

### Step 2: Initialize Git and GitHub

Load and execute the `git-dev-workflow` skill:

1. Use the `skill` tool to load `git-dev-workflow`.
2. Follow its workflow. Ask the user whether to create a GitHub remote or
   manage locally only.
   If the user chooses local-only, skip `gh repo create`. If a local
   repository already exists without a remote, offer to add one.
3. This step includes irreversible operations — the `git-dev-workflow` skill's
   User Confirmation section governs each operation. Even in autonomous mode,
   `gh repo create` should be confirmed unless the user explicitly pre-authorized
   it during the execution mode selection.

In confirmation mode: present the results and ask the user before proceeding.

### Step 3: Configure VS Roslyn MCP Server

Load and execute the `vs-dotnet-dev:vs-roslyn-dev` skill:

1. Use the `skill` tool to load `vs-dotnet-dev:vs-roslyn-dev`.
2. Follow its setup guidance: verify MCP server is running on port 3010,
   configure `.vibe/config.toml` with connectors (`github_app`, `mdn`,
   `microsoft-learn`) and 41 tool permission blocks if not already present.
3. Report MCP server status.

In confirmation mode: present the results and ask the user before proceeding.

### Step 4: Organize Documentation

Load and execute the `vibe-docs-organize` skill:

1. Use the `skill` tool to load `vibe-docs-organize`.
2. Follow its workflow.
3. This step runs last so that documentation reflects all changes from steps
   1-3 (downloaded skills in AGENTS.md, Git workflow status, MCP config).
4. Ensure AGENTS.md includes a "Project File Protection" section with
   the following rules (adapt wording to match the project's file types):
   - DO NOT edit `.csproj`, `.slnx`, `.sln`, `.props`, or `.targets`
     files unless explicitly asked by the user.
   - If a build fails, investigate the root cause in source code, NOT
     in project configuration files.
   - Never add platform mappings, configuration overrides, or Build
     attributes to `.slnx` or `.csproj` to "fix" warnings — the SDK
     auto-infers these.
   - If you believe a project file change is necessary, ask the user
     first and explain why.
5. Ensure AGENTS.md does not contain version numbers (e.g., ".NET 10.0",
   "Windows App SDK 1.8") — use framework names without versions. VS error
   message mappings (e.g., non-English error strings for MCP tool recovery)
   are acceptable — they are functional content for MCP-based development,
   not noise.
6. Ensure README.md follows Microsoft's recommended README structure,
   adapting sections to match the project type discovered during
   investigation (e.g., desktop app, library, web API). Use the general
   structure: About, Key Features, How to Use (prerequisites, setup,
   build), Additional Documentation (links), Feedback & Contributing.
   Include or omit sections like Main Types based on what the project
   actually is. Do not list individual source file paths.
7. For library projects, brief usage code snippets in README.md are
   acceptable. These demonstrate how to call the library from outside
   and are not duplicating internal implementation. For other project
   types (desktop apps, web APIs), do not include CLI command examples
   in README — build instructions belong in AGENTS.md, not README.

The `vibe-docs-organize` skill's User Confirmation section governs file
deletions and moves. Even in autonomous mode, respect its confirmation
requirements.

### Step 5: Task Decomposition (Optional)

If the user wants to develop the application using small models:

1. Use the `skill` tool to load `app-task-decomposer`.
2. Follow its workflow to break the application into task documents under
   `docs/tasks/`.
3. The user can then execute tasks with a small model using the `implement`
   agent profile with `vibe -p "..." --agent implement --auto-approve` or
   interactively via `/model` + `Shift+Tab`.

This step is optional — skip if the user wants to develop directly
with the current model.

### Post-Setup

After all steps complete:

1. Remind the user to restart Vibe to load the MCP server config and new skills.
2. Remind the user to run `/reload` if they want to pick up skills without
   restarting.
3. Summarize what was done in each step.

## When to Re-run

Re-run this skill when the project undergoes major changes:

- New technology stack added (e.g., adding tests, AI features) — re-run from
  Step 1 to download new skills.
- Git repository reset or remote changed — re-run from Step 2.
- MCP server port or config changed — re-run from Step 3.
- Major documentation drift after changes — re-run from Step 4.

In most cases, only the affected step and Step 4 (documentation) need to be
re-run. Use the specific skill directly for single-step operations.

## Error Recovery

### .NET SDK Not Installed

If `dotnet --version` fails, install the .NET SDK from
https://dotnet.microsoft.com/download. For local SDK installation without
affecting the system-wide install, use the `setup-local-sdk` skill.

### Visual Studio or MCP AI Server Extension Missing

If the VS Roslyn MCP server is unreachable (port 3010):
1. Ensure Visual Studio 2022 (17.13+) or 2026 is running with a solution open.
2. Install the MCP AI Server extension from the Visual Studio Marketplace:
   https://marketplace.visualstudio.com/items?itemName=LadislavSopko.mcpserverforvs
3. Confirm the port in Tools -> MCP Server Settings matches the URL in
   `.vibe/config.toml`.
4. Restart Visual Studio if the MCP server does not start automatically.

### Trust Folder Not Set

If skills are downloaded but not recognized after `/reload`:
1. Check `~/.vibe/trusted_folders.toml` for the project directory path.
2. If missing, add the project path to the `trusted` list.
3. Restart Vibe to apply the trust change.

### Connectors Not Active

If connector tools are unavailable after restart:
1. Run `/mcp` to check connector status.
2. Verify `.vibe/config.toml` has the required connector entries
   (`github_app`, `mdn`, `microsoft-learn`).
3. Restart Vibe to load connector configuration.
