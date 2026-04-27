---
name: debate
description: Spawns an agent team with distinct perspectives to debate a problem through live interaction. Use when you want diverse viewpoints on a decision, strategy, or problem. Triggers on "/debate", "debate this", "argue this out", "multi-agent debate".
---

# Multi-Agent Debate

Orchestrate a live agent team with different perspectives to stress-test ideas. Teammates maintain state, can message each other directly, and you can jump into any perspective mid-debate.

## Requirements

- Agent Teams must be enabled (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`)
- If not enabled, falls back to the parallel Task approach

## Instructions

### 1. Gather Parameters

**Required:**
- The problem/question to debate

**Optional (with smart defaults):**
- Number of teammates (default: 4)
- Teammate roles/perspectives (default: generate based on problem domain)
- Mode: `rounds` (structured) or `live` (free-flowing, default)
- Any constraints or context they should know

**Quick trigger examples:**
```
/debate Should we pivot to B2B?
/debate 3 agents, live: How should we handle churn?
/debate [Problem] with: PM, Engineer, Customer, CFO
```

### 2. Confirm Setup Before Starting

Present the debate setup for approval:

```
## Debate Setup

**Question:** [The problem to debate]

**Team (4 teammates):**
1. **[Role 1]** — [1-line perspective description]
2. **[Role 2]** — [1-line perspective description]
3. **[Role 3]** — [1-line perspective description]
4. **[Role 4]** — [1-line perspective description]

**Mode:** Live (teammates argue freely) / Rounds (structured turns)

**Context:** [Any constraints or info they'll all know]

Ready to start? (y/adjust)
```

Wait for approval before spawning the team.

### 3. Generate Default Teammate Perspectives

If user doesn't specify roles, create perspectives based on the problem domain:

**Product/Strategy problems:**
- Product Purist (user-first, long-term thinking)
- Growth Pragmatist (metrics, scale, revenue)
- Devil's Advocate (challenges assumptions, uncomfortable truths)
- Domain Expert (relevant to the problem — therapist, engineer, lawyer, etc.)

**Technical problems:**
- Architect (system design, scalability)
- Pragmatist (ship fast, iterate)
- Security/Risk (what could go wrong)
- User Advocate (UX, simplicity)

**Business problems:**
- CFO (unit economics, runway)
- Customer (what do users actually want)
- Competitor (how would rivals respond)
- Long-term Strategist (5-year view)

### 4. Spawn the Agent Team

Create the team with each teammate having:
- Their role and perspective baked into their system context
- The debate question and any provided context
- Instructions to argue their position genuinely (not softly agree)
- Awareness they can message other teammates directly

**Team spawn prompt:**
```
Create an agent team to debate: [QUESTION]

Teammates:
1. [Role 1]: [Perspective] — Argue genuinely from this POV, push back on others
2. [Role 2]: [Perspective] — Argue genuinely from this POV, push back on others
3. [Role 3]: [Perspective] — Argue genuinely from this POV, push back on others
4. [Role 4]: [Perspective] — Argue genuinely from this POV, push back on others

Context all teammates know: [CONSTRAINTS/INFO]

Mode: [live/rounds]
- Live: Teammates freely argue, respond to each other, build on points
- Rounds: Each teammate takes turns, then synthesis

The team lead (me) will synthesize and the user can jump into any teammate's perspective to redirect.
```

### 5. Live Mode — Let Them Argue

In live mode:
- Teammates message each other directly
- Devil's Advocate challenges Growth Pragmatist's points
- Product Purist responds to CFO's concerns
- Natural back-and-forth emerges

**You can:**
- Watch the debate unfold
- Use Shift+Up/Down to message specific teammates
- Inject context: "All of you — consider X"
- Redirect: "Devil's Advocate, push harder on the cost angle"
- Ask: "Product Purist, what do you think of what CFO said?"

**Team lead role:**
- Summarize key tensions periodically
- Flag when debate is circling or stuck
- Ask if you want to intervene or synthesize

### 6. Rounds Mode — Structured Turns

If using rounds mode:
- Each round has a focus question
- All teammates respond (can reference each other's prior points)
- Synthesis after each round
- 3 rounds default, can extend

### 7. Mid-Debate Controls

You can say:
- "Add a legal perspective" → spawn new teammate
- "Remove CFO" → teammate exits
- "Everyone focus on X now" → redirect whole team
- "Devil's Advocate, you're being too soft" → targeted push
- "Pause" → freeze debate, discuss with team lead
- "Synthesize now" → jump to final synthesis

### 8. Final Synthesis

When you say "synthesize" or debate naturally concludes:

```
## Debate Synthesis

**The Question:** [Original problem]

**Key Insights:**
1. [Insight 1 with attribution]
2. [Insight 2 with attribution]
3. [Insight 3 with attribution]

**Points of Agreement:**
- [What all/most teammates converged on]

**Unresolved Tensions:**
- [Where legitimate disagreement remains]

**Recommended Path Forward:**
[Synthesized recommendation based on strongest arguments]

**Minority View Worth Noting:**
[Any dissent that shouldn't be dismissed]
```

### 9. Confirm Before Closing

**Always ask before ending:**

```
Are you satisfied with these insights, or should we:
- Keep the team arguing on a specific point?
- Add a new perspective?
- Dig deeper on [specific tension]?
- Document this somewhere?
```

Only close the debate when you confirm you have what you need.

---

## Fallback: No Agent Teams

If agent teams aren't enabled, fall back to the original approach:
- Use parallel Task tool calls with general-purpose subagents
- Synthesize between rounds manually
- Note to user that agent teams would enable richer interaction

---

## Key Principles

- **Live interaction**: Teammates argue directly, not through you
- **Real tension**: Configure teammates to genuinely disagree
- **You control**: You can intervene, redirect, or pause anytime
- **State preserved**: Teammates remember the whole debate (no re-injection)
- **Synthesis over volume**: Quality insights > lots of text

---

## Example Flow

```
/debate Should we charge during beta?

## Debate Setup

**Question:** Should we charge during beta?

**Team (4 teammates):**
1. **Product Purist** — Focus on learning and iteration over revenue
2. **Growth Pragmatist** — Revenue validates demand, funds development
3. **Devil's Advocate** — Challenge both free and paid assumptions
4. **Customer Voice** — What message does pricing send to early users?

**Mode:** Live

Ready to start? (y/adjust)

y

[Team spawns, teammates start arguing]

Product Purist → Growth Pragmatist: "Revenue now means optimizing for the wrong metric..."
Growth Pragmatist → Product Purist: "Free users don't give real feedback..."
Devil's Advocate → All: "You're both assuming beta has to be one or the other..."

synthesize

## Debate Synthesis
[Key insights, tensions, recommendation]
```

---

## Notes

- Uses Agent Teams feature (requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`)
- Teammates are stateful — they remember the full debate
- Falls back to Task-based parallel agents if teams unavailable
