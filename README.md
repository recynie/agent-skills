# Agent Skills

Skills that I use in scientific research, codebase and daily development.

## Installation

Use [skills CLI](https://skills.sh/) to install from this repository (requires Node.js/npm):

```bash
# Choose skills and agents interactively; install in the current project
npx skills add recynie/agent-skills

# Install a specific skill for the current user
npx skills add recynie/agent-skills --skill init-workspace --global

# Preview available skills without installing
npx skills add recynie/agent-skills --list
```

Alternatively, clone the repository and copy the desired `skills/<name>` directory into your agent's skills directory. Keep the entire directory, including `SKILL.md` and any `references/` files. Consult your agent's documentation for the correct skills directory.

## Skills

### init-workspace

Initialize (or update) workspace `AGENTS.md`, serving as a codebase map.

### typst-report

Write reports with Typst.
