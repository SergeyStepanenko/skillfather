---
name: skillfather
description: How to add, store, and share agent skills across Claude Code, Codex, Cursor, Gemini CLI, and similar agents at user (global) or project scope. Use whenever installing, creating, building, writing, or scaffolding a new skill — including before you manually create any SKILL.md or copy an existing skill as a template. Triggers (match the intent, not just these exact words): "создай скилл", "создай <имя>-скилл", "create a skill", "make a skill", "build a skill", "write a skill", "install a skill", "add a skill", "scaffold a skill", "project skill", "where do skills go".
---

# SkillFather

Agent-agnostic skill management. One canonical location, every agent sees it.

## Problem

You use Claude Code, Codex, and Cursor. You write a skill in one tool. The other two don't see it. You copy the same SKILL.md into three different folders. Then you edit it in one place and forget the others. Drift. Confusion. Wasted time.

## Solution

One canonical directory. Symlinks for agents that don't read it natively.

```
~/.agents/skills/<skill-name>/SKILL.md   ← single source of truth
```

- **Codex, Cursor, Gemini CLI** — read `~/.agents/skills/` natively.
- **Claude Code** — reads only `~/.claude/skills/`, needs a one-time symlink.

## Quick start

### 1. One-time setup (per machine)

Bridge Claude Code to the canonical directory:

```bash
set -euo pipefail
test ! -e ~/.claude/skills
mkdir -p ~/.claude
ln -s ../.agents/skills ~/.claude/skills
```

Other agents that don't read `~/.agents/skills/` — same pattern, point their skills dir at the canon.

### 2. Install a global skill

```bash
set -euo pipefail
skill_name=<skill-name>
src=/path/to/skill
dest="$HOME/.agents/skills/$skill_name"

test -f "$src/SKILL.md"
test ! -e "$dest"
mkdir -p "$HOME/.agents/skills"
cp -R "$src" "$dest"
```

### 3. Install a project-scoped skill

```bash
set -euo pipefail
cd <project>
skill_name=<skill-name>
src=path/to/$skill_name
dest=".agents/skills/$skill_name"

test -f "$src/SKILL.md"
test ! -e "$dest"
mkdir -p .agents/skills .claude/skills
mv "$src" "$dest"
test ! -e ".claude/skills/$skill_name"
ln -s "../../.agents/skills/$skill_name" ".claude/skills/$skill_name"
```

### 4. Migrate a skill from agent-specific dir to canon

```bash
set -euo pipefail
skill_name=<skill-name>
old_path=/path/to/project/.cursor/skills/$skill_name
dest="$HOME/.agents/skills/$skill_name"

test -f "$old_path/SKILL.md"
test ! -e "$dest"
mv "$old_path" "$dest"
ln -s "$dest" "$old_path"
```

## Scope decision

When creating a new skill, pick scope:
- **Global** (`~/.agents/skills/`) — visible to all projects. Default for general-purpose skills.
- **Project** (`<project>/.agents/skills/`) — visible only inside one repo.

## Verify

```bash
test -f "$HOME/.agents/skills/<skill-name>/SKILL.md" && echo "global skill exists"
test -L "$HOME/.claude/skills" && readlink "$HOME/.claude/skills"
ls -1 ~/.agents/skills
```

## How it works

The [Agent Skills open standard](https://agentskills.io) defines `~/.agents/skills/` as the canonical user-level directory. Most modern agents read it. For the ones that don't, a symlink bridges the gap without duplicating files.

The result: write a skill once, edit it in one place, every agent picks it up.
