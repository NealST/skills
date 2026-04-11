# Skills

A curated collection of high-quality [Agent Skills](https://agentskills.io/) for AI coding agents (GitHub Copilot, Claude Code, Roo Code, etc.).

## Available Skills

| Skill | Description |
|-------|-------------|
| [sbti-test](skills/sbti-test/) | SBTI personality test for AI agents — let your AI take a fun Chinese internet personality quiz and discover its type among 27 possibilities |

## Installation

### One-click install (VS Code)

In VS Code, open the Command Palette (`⇧⌘P`) → run **Chat: Install Plugin From Source** → paste:

```
https://github.com/NealST/skills.git
```

This installs all skills as an [agent plugin](https://code.visualstudio.com/docs/copilot/customization/agent-plugins). Skills will appear in your `/` slash command menu automatically.

### Manual install (any agent)

Copy a skill folder into your agent's skill directory:

```bash
# GitHub Copilot / VS Code (personal)
cp -r skills/sbti-test ~/.copilot/skills/

# GitHub Copilot / VS Code (project)
cp -r skills/sbti-test .github/skills/

# Claude Code (personal)
cp -r skills/sbti-test ~/.claude/skills/

# Claude Code (project)
cp -r skills/sbti-test .claude/skills/

# Generic agents
cp -r skills/sbti-test .agents/skills/
```

### One-liner install (curl)

```bash
# Install sbti-test to your personal Copilot skills
mkdir -p ~/.copilot/skills && \
  git clone --depth 1 --filter=blob:none --sparse https://github.com/NealST/skills.git /tmp/nealst-skills && \
  cd /tmp/nealst-skills && git sparse-checkout set skills/sbti-test && \
  cp -r skills/sbti-test ~/.copilot/skills/ && \
  rm -rf /tmp/nealst-skills
```

## Skill Standard

All skills follow the open [Agent Skills specification](https://agentskills.io/specification). Each skill is a folder containing a `SKILL.md` with YAML frontmatter and optional `references/`, `scripts/`, and `assets/` directories.

## License

MIT
