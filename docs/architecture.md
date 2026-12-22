# Architecture

## Overview

`vs-dotnet-dev` is a tightly coupled plugin suite (Agent Plugins 1.0 format)
for Visual Studio + .NET development in Mistral Vibe. It contains three
skills; one of them (`vs-dotnet-project-setup`) is an orchestrator that
invokes the other two plus three external skills from
[pgflow/vibe-skill-library](https://github.com/pgflow/vibe-skill-library).

## Dependency Map

The orchestrator runs its steps in order, each delegating to one skill:

| Step | Purpose | Skill invoked | Bundled? |
|---|---|---|---|
| 1 | Download .NET Skills | `vs-dotnet-dev:dotnet-skill-manager` | Yes (this package) |
| 2 | Initialize Git and GitHub | `git-dev-workflow` | No (external) |
| 3 | Configure VS Roslyn MCP Server | `vs-dotnet-dev:vs-roslyn-dev` | Yes (this package) |
| 4 | Organize Documentation | `vibe-docs-organize` | No (external) |
| 5 | Task Decomposition (optional) | `app-task-decomposer` | No (external) |

- Steps 1 and 3 use skills bundled in this same package. Their cross
  references use the plugin-prefixed runtime names.
- Steps 2, 4, and 5 use external skills installed individually from
  https://github.com/pgflow/vibe-skill-library (user-level:
  `~/.vibe/skills/<name>/`). If any external skill is missing, the
  orchestrator tells the user which one to install and stops at that step.

The orchestrator deliberately does not enumerate the internal workflows of
the external skills; it says "Follow its workflow" and lists only the
user-facing actions, so the two repositories can evolve independently.

## Release-Coupling Rule

Changes to `dotnet-skill-manager` or `vs-roslyn-dev` steps require reviewing
the orchestrator's step descriptions in the same commit. The bundled skills
are invoked by name and summarized in the orchestrator's steps; a step change
in one of them invalidates the other's description.

## Install-Mode Naming Table

Plugin skills are named `<plugin-name>:<skill-name>` at runtime. Which form
the suite's internal references must use depends on how it is installed:

| Install mode | Location | Runtime skill names | Reference form used in this suite |
|---|---|---|---|
| Vibe plugin | `~/.vibe/plugins/vs-dotnet-dev/` | `vs-dotnet-dev:<skill-name>` | `vs-dotnet-dev:<name>` (as written) |
| Individual skills | `~/.vibe/skills/<name>/` | `<skill-name>` (bare) | Must be rewritten from the prefixed form |

This suite is written for the plugin route: references to bundled skills use
the `vs-dotnet-dev:` prefix in all three SKILL.md files. If you copy the
skills individually instead, rewrite those references back to bare names.
