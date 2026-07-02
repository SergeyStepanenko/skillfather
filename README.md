# SkillFather

**One skill. Every agent. Zero drift.**

SkillFather is an agent skill that manages other agent skills. It ensures your skills live in one canonical location (`~/.agents/skills/`) and are accessible to every AI coding agent you use — Claude Code, Codex, Cursor, Gemini CLI, and any tool that follows the [Agent Skills open standard](https://agentskills.io).

## The problem

You use multiple AI coding agents. You write a skill in Cursor. Claude Code doesn't see it. You copy it over. Then you update the original. Now you have two versions, one outdated. Multiply by 10 skills and 3 agents — you've got 30 copies drifting apart.

## The fix

```
~/.agents/skills/          ← canonical directory (Agent Skills standard)
├── skillfather/
│   └── SKILL.md
├── humanizer/
│   └── SKILL.md
├── telegram-chat/
│   └── SKILL.md
└── ...

~/.claude/skills → ../.agents/skills   ← symlink for Claude Code
```

One directory. Symlinks for agents that don't read it natively. Zero duplication.

## Install

### Option 1: Clone and copy

```bash
git clone https://github.com/SergeyStepanenko/skillfather.git /tmp/skillfather
cp -R /tmp/skillfather ~/.agents/skills/skillfather
```

### Option 2: Manual

```bash
mkdir -p ~/.agents/skills/skillfather
curl -o ~/.agents/skills/skillfather/SKILL.md \
  https://raw.githubusercontent.com/SergeyStepanenko/skillfather/main/SKILL.md
```

### Bridge Claude Code (one-time, if not done already)

```bash
# Skip if ~/.claude/skills already exists
test ! -e ~/.claude/skills && ln -s ../.agents/skills ~/.claude/skills
```

## What it does

Once installed, tell any agent "add a skill" or "create a skill" — SkillFather handles:

1. **Scope decision** — global (`~/.agents/skills/`) or project-scoped (`<project>/.agents/skills/`)
2. **Canonical placement** — skill goes into the standard directory
3. **Symlink bridging** — creates compatibility symlinks for agents that need them
4. **Migration** — moves skills from agent-specific dirs (`.cursor/skills/`, `.claude/skills/`) to canon
5. **Verification** — checks both canonical and agent-specific paths resolve

## Supported agents

| Agent | Reads `~/.agents/skills/` natively | Needs bridge |
|---|---|---|
| Codex | Yes | No |
| Cursor | Yes | No |
| Gemini CLI | Yes | No |
| Claude Code | No (reads `~/.claude/skills/`) | `ln -s ../.agents/skills ~/.claude/skills` |

## Why "SkillFather"

It's the skill that manages all other skills. A meta-skill. The one you install first so every skill after it lands in the right place, visible to every agent, without manual copying.

## Related

- [Agent Skills open standard](https://agentskills.io)
- [SKILL.md](./SKILL.md) — the actual skill file agents read

## License

MIT
