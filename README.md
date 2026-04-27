# Sutra Skill Pack

7 Claude Code skills for thinking, writing, researching, and staying sharp.

## What's Included

| Skill | What It Does | Trigger |
|-------|-------------|---------|
| **debate** | Spawn a 4-agent team to argue both sides of any decision | `/debate [question]` |
| **delegate** | Fire off background research while you keep working | `/delegate research [topic]` |
| **post** | Draft and preview social posts with character counts | `/post about [topic]` |
| **write** | Collaborative long-form writing — Claude as editor, you as author | `/write [topic]` |
| **results-mechanism** | Turn a discovery call into a scoped consulting offer | `/results-mechanism` |
| **fresh** | Save session state before context compaction | `/fresh` |
| **geoint** | Personal geopolitical intelligence briefing from live RSS feeds | `/geoint` |

---

## Requirements

- [Claude Code](https://claude.ai/code) installed and running
- For `/debate`: set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in your environment
- For `/geoint`: create a `geoint/` directory with `feeds.json` (template included in the skill)

---

## Installation

### Option 1: Install all skills at once

```bash
# From the skill-pack directory
cp -r skills/debate ~/.claude/skills/
cp -r skills/delegate ~/.claude/skills/
cp -r skills/post ~/.claude/skills/
cp -r skills/write ~/.claude/skills/
cp -r skills/results-mechanism ~/.claude/skills/
cp -r skills/fresh ~/.claude/skills/
cp -r skills/geoint ~/.claude/skills/
```

### Option 2: Install just the ones you want

```bash
# Example: just debate and write
cp -r skills/debate ~/.claude/skills/
cp -r skills/write ~/.claude/skills/
```

### Option 3: Symlink (advanced — changes sync automatically)

```bash
ln -s /path/to/skill-pack/skills/debate ~/.claude/skills/debate
```

---

## Verify Installation

Open Claude Code and type:
```
/debate Should I do X or Y?
```

If Claude interprets this as a structured debate setup rather than a general question, the skill is active.

---

## How Skills Work

Skills are markdown files that Claude Code loads as behavioral instructions. When you type a trigger like `/debate`, Claude reads the corresponding `SKILL.md` and follows it.

Each skill in this pack:
- Has a clear trigger phrase
- Gives Claude a structured process to follow
- Produces consistent, formatted output
- Is stateless — safe to run multiple times

---

## Customization

Each `SKILL.md` is plain markdown. You can edit them directly:

- **`/write`** — Update the voice guidelines section to match your writing style
- **`/post`** — Add your own platform constraints or social voice rules
- **`/geoint`** — Add your local RSS feeds and investment holdings to `feeds.json`
- **`/delegate`** — Update the save paths to match your project structure
- **`/results-mechanism`** — Add your standard pricing tiers or deliverable templates

---

## Start Here

If you're new to skills, start with `/write` or `/post` — they're the simplest and show immediate value. Then try `/debate` when you have a real decision to make.

`/geoint` requires the most setup (feeds.json, directory structure) but pays off with a weekly intelligence briefing you actually act on.
