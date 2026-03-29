# Context Engineering Skill for Claude Code

A Claude Code skill offering guidance and templates for structuring project context so coding agents load "only what they need."

Forked and refactored from [kekuspraeclarus/context-engineering-skill](https://github.com/kekuspraeclarus/context-engineering-skill) (originally for Cursor) to work natively with Claude Code.

## Contents

- `SKILL.md` — Entry point using progressive disclosure routing to deeper documentation
- `refs/` — Reference documentation covering hierarchy, ADRs, knowledge files, token efficiency
- `prompts/` — Reusable prompt templates for common context-engineering workflows
- `templates/` — Document templates including ADR examples

## Installation for Claude Code

### As a skill in your project

Clone or symlink this folder into your project's `.claude/skills/` directory:

```bash
git clone https://github.com/noanuman/context-engineering-skill.git .claude/skills/context-engineering
```

### As a global skill

Clone into your global Claude Code skills directory:

```bash
git clone https://github.com/noanuman/context-engineering-skill.git ~/.claude/skills/context-engineering
```

Then reference it in CLAUDE.md or use the skill's prompts directly.

## Available Prompt Templates

- `/adr-creation` — Record a significant architectural decision
- `/adr-maintenance` — Review and update existing ADRs
- `/context-maintenance` — Audit and refresh context files after refactors
- `/directory-investigation` — Analyse an unfamiliar area of the codebase
- `/feature-context-setup` — Set up context files for a new feature
- `/knowledge-file-bootstrap` — Create a knowledge file for a new technology
- `/new-project-bootstrap` — Bootstrap context engineering for a new project
- `/session-learning` — Capture learnings at the end of a session

## Design Principles

- **Progressive disclosure**: start minimal, load details on demand
- **Token efficiency**: keep defaults tiny; push complexity into `refs/`
- **Portability**: minimal platform lock-in
