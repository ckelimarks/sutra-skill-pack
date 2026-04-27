---
name: fresh
description: Save active session state before context compaction. Use when you say "/fresh", "fresh start", "clear context", "new session", or "switch to [project]".
---

# Fresh Context

Pre-saves active work state before context compaction so nothing is lost between sessions.

## Why This Exists

Claude Code has a context window. When it fills up and compacts, any work-in-progress that only exists in conversation gets lost. `/fresh` captures that semantic state — what you're working on, decisions made, next steps — before you clear context.

Think of it as committing your work before closing a tab.

## Instructions

When you say "/fresh" or similar trigger:

### 0. Identify This Agent (if using multiple agents)

```bash
echo "Agent: ${AGENT_CHAT_NAME:-Main} (${AGENT_CHAT_ID:-none})"
```

If no `AGENT_CHAT_NAME` is set, use "Main" as default.

### 1. Capture Active State

Parse the current conversation and extract:

**A. Active todos/tasks** (anything mentioned as needing to be done that isn't in a file yet):
- In-progress work
- Next steps discussed
- Decisions pending

**B. Key decisions made** (that aren't persisted to files yet):
- Architecture choices
- Content/copy decisions
- Strategy shifts

**C. Files modified this session:**
- List files touched with 1-line summary of what changed

**D. Plans in progress:**
- Any implementation plans discussed but not yet saved

### 2. Write State File

**Step 2a: Write timestamped session file (always safe)**

Save to: `.context/sessions/YYYY-MM-DD-HHMM.md`

```bash
mkdir -p .context/sessions
```

**Step 2b: Update active-work.md (agent-aware merge if using multiple agents)**

Read existing `.context/active-work.md` and apply these rules:

1. **Find your agent's section**: Look for `## [AgentName] — ` header
2. **If your section exists from TODAY**: Replace your section only (your old entry is stale)
3. **If your section exists from PREVIOUS DAY**: Replace your section only
4. **If your section doesn't exist**: Append your section
5. **NEVER delete other agents' sections** — they are still valid

**Format for active-work.md:**
```markdown
## [AgentName] — [Date, Time]

### Active Todos
- [ ] [task 1]
- [ ] [task 2]

### Decisions Made
- [decision]: [reasoning]

### Files Modified
- `path/to/file` — [what changed]

### Plans In Progress
- [plan summary]

### Next Session Should
- [1-2 bullets]

---
*Auto-saved by /fresh ([AgentName])*
```

**Session file format:**
```markdown
## Session State — [Date, Time]

### Active Todos
- [ ] [task 1]
- [ ] [task 2]

### Decisions Made
- [decision]: [reasoning]

### Files Modified
- `path/to/file` — [what changed]

### Plans In Progress
- [plan summary + where to find details if saved]

### Next Session Should
- [1-2 bullets on what to pick up]

---
*Auto-saved by /fresh*
```

### 3. Auto-Commit

```bash
git add -A
git commit -m "Auto-save before context clear $(date +%Y-%m-%d-%H:%M)" || true
```

Fail silently if nothing to commit.

### 4. Confirm and Instruct

```
State saved to:
  .context/sessions/2026-04-20-1430.md (permanent)
  .context/active-work.md (latest)
[N] files committed.

Run /clear when ready.
```

That's it. You then run `/clear` manually.

---

## Project-Specific Variant

If you say "switch to [project]" or "fresh + [project]":
- Do everything above
- ALSO save a session note to `[project]/context/last-session.md`
- On next session startup, read that file for continuity

---

## Trigger Phrases

- `/fresh`
- "fresh start"
- "clear context"
- "new session"
- "switch to [project]"
- "save state and clear"

---

## Key Principles

- **Nothing lost:** Active work is always persisted before context is wiped
- **Agent-aware:** Each agent owns its own section in active-work.md — never overwrites others
- **Smart merge:** Replace YOUR stale entry, preserve OTHER agents' entries
- **History preserved:** Timestamped files in `.context/sessions/` survive multiple /fresh calls
- **Fast:** Should complete in under 10 seconds
- **No ceremony:** Don't ask questions, just save and confirm

---

## Privacy: No PII in Session Files

**NEVER include personally identifiable information in session files.** Session files get committed to git. PII in version history is a privacy violation.

**Never include:**
- User names or emails
- Phone numbers
- Client names (use "[client]" or a project codename)
- Any identifying details about third parties

**Do include:**
- Technical details ("fixed checkout flow bug")
- Aggregate stats ("3 users affected")
- Bug descriptions ("webhook delivery failing")
- Feature work ("per-user frequency setting")

---

## Setup

Create the sessions directory:

```bash
mkdir -p .context/sessions
echo ".context/sessions/" >> .gitignore  # optional — or commit them for history
touch .context/active-work.md
```

---

## Notes

- Pairs with `/end-day` if you have that skill — end-day reads session files to build daily summaries
- Pairs with the PreCompact hook if you set one up — fresh handles manual clears, the hook handles automatic compaction
- The key habit: run `/fresh` before context fills up or before `/clear`
