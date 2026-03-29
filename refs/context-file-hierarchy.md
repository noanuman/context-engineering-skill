---
name: context-file-hierarchy
description: How to structure and place context files across a layered system — project, subdomain, and feature scopes.
---

# Context File Hierarchy

Claude Code uses a layered context system. Place information at the right level:

```
project-root/
  ├── CLAUDE.md                       # Project-wide instructions for Claude Code
  ├── docs/
  │   ├── architecture.md             # High-level architecture overview
  │   ├── decisions/                  # Architecture Decision Records
  │   │   ├── 0001-use-zustand-for-state.md
  │   │   ├── 0002-rest-over-graphql.md
  │   │   └── template.md            # ADR template
  │   ├── knowledge/                 # Deep technical knowledge files
  │   │   ├── ditto-policies.md      # Example: niche library reference
  │   │   └── auth-flow.md           # Example: complex subsystem docs
  │   ├── requirements/
  │   │   └── feature-x.prd.md       # Feature specifications
  │   └── architecture/
  |       └── section-a.md           # Directory/section/package docs
  └── ops/
      └── NOTES.md                   # Anything that needs the human's attention, but does not have a specific place
```

## Placement Principles

| Scope | Where | Examples |
|-------|-------|---------|
| Project-wide | `CLAUDE.md` + `./docs/` at root | Architecture, tech stack, team conventions |
| Subdomain-specific | `./docs/architecture/` | Frontend patterns, API design, infra rules |
| Feature-specific | `./docs/requirements/` | PRDs, user stories, acceptance criteria |
| Decision history | `docs/decisions/` | Tech choices, pattern adoptions, deprecations |
| Deep technical | `docs/knowledge/` referenced on demand | Niche library guides, algorithm references |

## Integration with Claude Code

- **CLAUDE.md** at project root is automatically loaded by Claude Code and serves as the top-level entry point for project context.
- Reference docs/ files from CLAUDE.md to guide Claude to deeper context when needed.
- Use Claude Code's memory system for user preferences and cross-project knowledge; use docs/ for project-specific context.
