# Apple App Playbook

An agent skill that guides AI coding agents (Claude Code, Codex, Cursor, and other harnesses that support [Agent Skills](https://agentskills.io)) to design and build better apps for Apple platforms.

The skill lives in [`skills/apple-app-playbook/`](skills/apple-app-playbook/):

- `SKILL.md`: the rules and review checklist the agent follows while building.
- `references/`: deeper notes the agent reads on demand (one file per source).

## Install

### Claude Code (plugin)

```
/plugin marketplace add renthelautomations/apple-app-playbook
/plugin install apple-app-playbook@apple-app-playbook
```

### Claude Code (manual)

```bash
git clone https://github.com/renthelautomations/apple-app-playbook.git
cp -R apple-app-playbook/skills/apple-app-playbook ~/.claude/skills/
```

### Codex

```bash
git clone https://github.com/renthelautomations/apple-app-playbook.git
mkdir -p ~/.codex/skills && cp -R apple-app-playbook/skills/apple-app-playbook ~/.codex/skills/
```

### Any harness (skills CLI)

```bash
npx skills add renthelautomations/apple-app-playbook
```

### Harness without skill support

Point the agent at `skills/apple-app-playbook/SKILL.md` from your `AGENTS.md` or `CLAUDE.md`, or paste it in.

## Use

The agent loads the skill on its own when you work on an Apple-platform app. You can also ask directly: "Use the apple-app-playbook skill to review this screen."

## Add new guidance

1. Add a file to `skills/apple-app-playbook/references/` (one topic or source per file). Summarize in your own words; link the source.
2. List it under "How to use this skill" in `SKILL.md`.
3. If it adds a must-follow rule, add a line to the build rules or review checklist.
4. Bump `version` in `.claude-plugin/plugin.json`.

## Sources

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [WWDC26: Principles of great design](https://www.youtube.com/watch?v=Xa9L2yx_QH8)

Not affiliated with Apple. Apple, iOS, macOS and related names are trademarks of Apple Inc.
