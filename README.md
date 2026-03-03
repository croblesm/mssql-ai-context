# GitHub Copilot for SQL: Custom Instructions, Context & Skills

Companion repo for the [Data Exposed](https://learn.microsoft.com/en-us/shows/data-exposed/) episode on teaching GitHub Copilot about your project.

## What's in this repo

```
.github/
  copilot-instructions.md     ← Your team's T-SQL conventions (always on)

docs/
  ai-skills.md                ← Vector search architecture for SQL Server 2025
  business-rules.md           ← Application logic rules (future episode)
```

## How it works

| File | Purpose | When it's used |
|------|---------|---------------|
| `.github/copilot-instructions.md` | Naming conventions, data types, coding standards | Automatically on every GitHub Copilot request |
| `docs/ai-skills.md` | LangChain.js, VECTOR data type, embedding config | Referenced explicitly with `#file:docs/ai-skills.md` |
| `docs/business-rules.md` | Status transitions, soft deletes, constraints | Referenced explicitly with `#file:docs/business-rules.md` |

## Quick start

1. Copy `.github/copilot-instructions.md` into your project
2. Edit it to match your team's conventions
3. Open GitHub Copilot in VS Code — it reads the file automatically
4. For architecture-specific context, create files in `docs/` and reference them with `#file:` in your prompts

## Prerequisites

- [VS Code](https://code.visualstudio.com/)
- [MSSQL Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql)
- [GitHub Copilot](https://github.com/features/copilot)
- SQL Server 2025 (local container or Azure SQL Database)

## Related episodes

- [Next-Level SQL in VS Code: GitHub Copilot, Containers & more](https://youtu.be/jj9O5FR7v3A)
- [Next-Level SQL in VS Code: GitHub Copilot GA & AI-Ready SQL](https://youtu.be/Sd-3KpSNJzo)

## The ecosystem pattern

Every AI coding tool has adopted this pattern:

| Tool | File |
|------|------|
| **GitHub Copilot** | `.github/copilot-instructions.md` |
| Claude Code | `CLAUDE.md` |
| OpenAI Codex | `AGENTS.md` |
| Cursor | `.cursorrules` |

Same concept. Same power. Different file name.
