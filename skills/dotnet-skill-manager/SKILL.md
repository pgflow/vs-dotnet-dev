---
name: dotnet-skill-manager
description: >
  Download and apply .NET development skills from the dotnet/skills
  repository. USE FOR: fetching relevant skill files from GitHub, saving them
  unedited to .agents/skills/, and making them available to the AI agent.
  DO NOT USE FOR: editing project source code (.cs, .xaml, .csproj, etc.) or
  documentation files — this skill only downloads skill files to .agents/skills/.
user-invocable: true
allowed-tools:
  - read_file
  - grep
  - bash
  - ask_user_question
---

# .NET Skill Manager

## Target Audience

.NET developers who want to enhance their Vibe experience with official
.NET skills from the dotnet/skills repository. Requires basic familiarity
with .NET project types (Blazor, ASP.NET Core, MAUI, console) and the Vibe
trusted folder concept. If you are new to Vibe, run the
`vs-dotnet-dev:vs-dotnet-project-setup` skill first — it handles trust setup
automatically.

## Scope and Boundaries

This skill downloads skill files from the dotnet/skills repository to
`.agents/skills/` only. It does not modify project source code (`.cs`, `.xaml`,
`.csproj`, etc.) or documentation files (`.md`). Permitted operations: fetching
files from GitHub, saving to `.agents/skills/`, verifying frontmatter, and
read-only project analysis to select relevant skills. If source code or
documentation changes are required, handle them outside this skill.

Download and apply .NET development skills from the official dotnet/skills repository (https://github.com/dotnet/skills). Skills are saved unedited to the project's `.agents/skills/` directory and become available to the AI agent via skill discovery.

## Prerequisites

- GitHub access (raw.githubusercontent.com must be fetchable)
- The target .NET project must have a `.agents/skills/` directory (create it if missing)
- The project directory must be a trusted folder in Vibe (`~/.vibe/trusted_folders.toml`). Without trust, `.agents/skills/` skills are not discovered by the agent. Run Vibe in the project directory and accept the trust prompt, or add the path manually to `trusted_folders.toml`.

## Available Plugins

The dotnet/skills repository contains 16 plugins organized by domain. Each plugin has a `skills/` directory with individual skill directories containing `SKILL.md`.

| Plugin | Description | Key Skills |
|---|---|---|
| dotnet | C# language server (LSP) integration, high-level .NET development | (core skills) |
| dotnet-advanced | Special .NET scenarios | (advanced skills) |
| dotnet-data | .NET data access, Entity Framework | optimizing-ef-core-queries, create-datadriven-aspnetcore |
| dotnet-diag | Performance, debugging, incident analysis | (diagnostic skills) |
| dotnet-msbuild | MSBuild failure diagnosis, performance, modernization | (build skills) |
| dotnet-nuget | NuGet package management and modernization | (package skills) |
| dotnet-upgrade | .NET migration and upgrade across versions | (upgrade skills) |
| dotnet-maui | .NET MAUI development, environment setup, diagnostics | (MAUI skills) |
| dotnet-ai | AI/ML for .NET: LLM integration, RAG, MCP, ML.NET | (AI skills) |
| dotnet-template-engine | .NET template discovery, scaffolding, authoring | (template skills) |
| dotnet-test | Test execution, generation, coverage, testability | (test skills) |
| dotnet-test-migration | Test framework migration: MSTest/xUnit upgrades | (migration skills) |
| dotnet-aspnetcore | ASP.NET Core web: middleware, endpoints, real-time, API | dotnet-webapi, configuring-opentelemetry-dotnet |
| dotnet-blazor | Blazor: component authoring, interactivity, web patterns | author-component, configure-auth, coordinate-components, support-prerendering, use-js-interop, collect-user-input, fetch-and-send-data, plan-ui-change, create-blazor-project |
| dotnet-template-engine | Template discovery, project scaffolding | (template skills) |
| dotnet11 | New .NET 11 APIs and language features | (.NET 11 skills) |

## Plugin Selection Guide

Analyze the project to determine which plugins are relevant:

| Project Type | Plugin | Skills to Download |
|---|---|---|
| Blazor Web App | dotnet-blazor | author-component, configure-auth, coordinate-components, support-prerendering, use-js-interop |
| Blazor Web App (data) | dotnet-blazor | collect-user-input, fetch-and-send-data, plan-ui-change |
| ASP.NET Core API | dotnet-aspnetcore | dotnet-webapi |
| ASP.NET Core (telemetry) | dotnet-aspnetcore | configuring-opentelemetry-dotnet |
| EF Core / data access | dotnet-data | optimizing-ef-core-queries, create-datadriven-aspnetcore |
| Test project exists | dotnet-test | (all test skills) |
| .NET version upgrade | dotnet-upgrade | (upgrade skills) |
| .NET MAUI app | dotnet-maui | (MAUI skills) |
| Performance issues | dotnet-diag | (diagnostic skills) |
| AI/ML features | dotnet-ai | (AI skills) |

## Download Workflow

1. **Analyze the project** — Read the solution file (`.sln` or `.slnx`), project files (`.csproj`), and `Program.cs` to determine:
   - Project type (Blazor, API, MAUI, console, etc.)
   - Frameworks used (ASP.NET Core, EF Core, Identity, etc.)
   - Target framework version (net10.0, net11.0, etc.)
   - Whether a test project exists
   - Whether data access (EF Core) is used

2. **Select relevant skills** — Use the Plugin Selection Guide above to choose which skills to download. Only download skills relevant to the project's actual technology stack.

3. **Create the target directory** — Ensure `.agents/skills/` exists in the project root:
   ```
   mkdir -p .agents/skills
   ```

4. **Download each skill** — For each selected skill, fetch `SKILL.md` and any `references/` files from GitHub raw URLs:
   - SKILL.md: `https://raw.githubusercontent.com/dotnet/skills/main/plugins/<plugin>/skills/<skill-name>/SKILL.md`
   - References: `https://raw.githubusercontent.com/dotnet/skills/main/plugins/<plugin>/skills/<skill-name>/references/<file>`

5. **Save unedited** — Save each file to `.agents/skills/<skill-name>/SKILL.md` (and references to `.agents/skills/<skill-name>/references/<file>`). Do NOT modify the content — these are verbatim copies from the official repository.

6. **Verify** — Check that each downloaded `SKILL.md` has valid YAML frontmatter with `name` and `description` fields.

7. **Reload** — Run `/reload` to pick up the new skills.

## Rules

- **Never edit downloaded files** — They are verbatim copies from the official dotnet/skills repository. To update, re-download from the latest `main` branch.
- **Only download relevant skills** — Do not download all 16 plugins. Select based on the project's actual technology stack.
- **Preserve directory structure** — Each skill gets its own directory under `.agents/skills/` with the skill name as the directory name.
- **Check for existing skills** — If a skill already exists in `.agents/skills/`, skip or re-download to update (ask the user if unsure).

## File Structure

Target directory layout after downloading Blazor + ASP.NET Core + EF Core skills:

```
.agents/skills/
├── author-component/SKILL.md
├── configure-auth/SKILL.md
├── coordinate-components/SKILL.md
├── support-prerendering/SKILL.md
├── use-js-interop/SKILL.md
├── dotnet-webapi/SKILL.md
├── configuring-opentelemetry-dotnet/SKILL.md
├── optimizing-ef-core-queries/SKILL.md
└── create-datadriven-aspnetcore/SKILL.md
```

## Post-Download

After downloading skills, run `/reload` to make them available to the AI agent. The skills will be discovered from `.agents/skills/` automatically.
