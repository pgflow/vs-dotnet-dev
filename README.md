# vs-dotnet-dev

A tightly coupled plugin suite (Agent Plugins 1.0 format) for Visual Studio +
.NET development with [Mistral Vibe](https://docs.mistral.ai/mistral-vibe/).

## Overview

The suite is organized around `vs-dotnet-project-setup`, an orchestrator that
walks a new or reset Visual Studio + .NET project through environment setup:
downloading .NET skills, initializing git/GitHub, configuring the VS Roslyn
MCP server, organizing documentation, and (optionally) decomposing the
application into task documents for small models.

## Skills

| Skill | Description |
|---|---|
| [vs-dotnet-project-setup](skills/vs-dotnet-project-setup/) | Orchestrate Visual Studio + .NET project setup: download skills, init git, configure MCP, and organize docs. |
| [dotnet-skill-manager](skills/dotnet-skill-manager/) | Download and apply .NET development skills from the dotnet/skills repository. |
| [vs-roslyn-dev](skills/vs-roslyn-dev/) | Develop .NET applications with Visual Studio through the VS Roslyn MCP server. |

## Installation

### As a Vibe plugin (recommended)

Clone this repository to `~/.vibe/plugins/vs-dotnet-dev/`:

```
git clone <this-repository-url> ~/.vibe/plugins/vs-dotnet-dev
```

Then restart Vibe or run `/reload`. Installed this way, the skills are named
with the `vs-dotnet-dev:` prefix at runtime (for example,
`vs-dotnet-dev:vs-roslyn-dev`).

### As individual skills

Copy each `skills/<name>/` directory into `~/.vibe/skills/<name>/`. Installed
this way, the skills keep their bare names (for example, `vs-roslyn-dev`),
and the skill-name references inside the suite files (which use the
`vs-dotnet-dev:` prefix form) must be adjusted accordingly.

## External Dependencies

The orchestrator (`vs-dotnet-project-setup`) also invokes skills that are NOT
bundled in this package. They come from
[pgflow/vibe-skill-library](https://github.com/pgflow/vibe-skill-library)
(user-level: `~/.vibe/skills/<name>/`):

| Skill | Required by | Required? |
|---|---|---|
| [git-dev-workflow](https://github.com/pgflow/vibe-skill-library) | Step 2 (Initialize Git and GitHub) | Yes |
| [vibe-docs-organize](https://github.com/pgflow/vibe-skill-library) | Step 4 (Organize Documentation) | Yes |
| [app-task-decomposer](https://github.com/pgflow/vibe-skill-library) | Step 5 (Task Decomposition) | Optional |

If an external skill is missing, the orchestrator tells you which one to
install and stops at that step.

See [docs/architecture.md](docs/architecture.md) for the full dependency map
and the install-mode naming table.
