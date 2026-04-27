---
name: post
description: Draft and preview social media posts. Use when you want to write content for X, LinkedIn, or other platforms. Triggers on "/post", "draft a post", "write a post about".
---

# Social Media Post Skill

Draft, format, and preview posts for social platforms. Publishing is manual.

## Instructions

### Trigger Patterns

```
/post                           # Interactive mode
/post about [topic]             # Draft about a topic
/post [file.md]                 # Format from draft file
/post [content] for x           # Format for specific platform
```

### 1. Determine What to Post

**If topic provided:**
```
/post about the multi-agent debate pattern
```
→ Draft content based on topic + your voice

**If file referenced:**
```
/post draft-post.md
```
→ Read from the referenced file

**If no content:**
→ Ask: "What do you want to post about?"

### 2. Determine Platform(s)

**If specified:**
```
/post [content] for x
/post [content] for linkedin
```

**If not specified:**
→ Ask: "Where is this going? (x / linkedin / both)"

**Platform constraints:**
| Platform | Limit | Style |
|----------|-------|-------|
| X | 280 chars | Punchy, hooks, threads for long |
| LinkedIn | 3,000 chars | Professional, can be longer |
| Threads | 500 chars | Casual, conversational |
| Bluesky | 300 chars | Similar to X |

### 3. Draft & Preview

Show formatted preview with character count:

```
## Post Preview (X)

**Characters:** 247/280 ✓

---

[The actual post content here]

---

Good? (y / edit / shorter / longer / different angle)
```

### 4. Iterate Until Happy

- `edit` → Ask what to change
- `shorter` → Tighten it up
- `longer` → Expand (or suggest thread)
- `different angle` → Try a new approach
- `y` or `good` → Save final version

### 5. Save & Handoff

When approved:

1. Save final version to `content/posts/[date]-[topic].md`
2. Provide copy-ready text:
   ```
   ✅ Ready to post

   [Clean text block you can copy]

   Saved to: content/posts/2026-04-20-[topic].md
   ```

---

## Working with Draft Files

If a file has multiple drafts:

```markdown
# Topic Post

## Draft 1
[content]

## Draft 2
[content]
```

Show options:
```
Found 2 drafts:
1. Draft 1 (287 chars) ⚠️ over X limit
2. Draft 2 (198 chars) ✓

Which one? (1/2/combine/new)
```

---

## Voice Guidelines (customize these for yourself)

Default principles:
- Direct, no fluff
- Share what you're building or learning
- Tactical insights over hype
- Line breaks for readability
- Minimal emoji (one max, if any)

---

## Example Flow

```
/post about the debate skill

What angle?
1. "I built this" — ship announcement
2. "Here's the pattern" — tactical how-to
3. "Why this matters" — insight/philosophy

2

## Post Preview (X)

**Characters:** 267/280 ✓

---

Multi-agent debate pattern in Claude Code:

1. Define the problem
2. Spawn 4 agents with opposing perspectives
3. Run parallel for N rounds
4. Synthesize tensions + convergence

Better decisions than solo thinking. Built it as a /debate command.

---

Good? (y / edit / shorter)

good

✅ Ready to post
[copy-ready text]
```

---

## Notes

- Always show character count against platform limit
- Offer multiple angles when drafting
- Save all approved posts to `content/posts/` for reference
