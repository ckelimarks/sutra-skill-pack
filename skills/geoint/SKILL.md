---
name: geoint
description: Personal geopolitical intelligence briefing. Ingests RSS feeds, tracks evolving hotspots in markdown files, and provides actionable preparation recommendations. Use when you say "/geoint", "what's happening in the world", "brief me", "geopolitical update", or ask about current events/conflicts/preparedness.
---

# GEOINT — Geopolitical Intelligence Briefing

Fetch global news, reason over it against existing situation trackers, produce a structured briefing with personal preparation actions.

## Token Economy

**Use cheap models (haiku) for data gathering, expensive model (you) for analysis only.**

- Step 1 (read state): You do this — local file reads, cheap.
- Step 2 (fetch feeds): Delegate to haiku agents — they fetch RSS and extract structured data.
- Step 3 (analyze): You do this — this is where judgment matters.
- Step 4 (write): You do this — quality writing needs the big model.

## Briefing Modes (The OP Order Framework)

Inspired by Army operations orders — most people need the squad-leader version, not the battalion brief.

**Private Mode (default)** — "Where do I point my gun?"
- Actions only. No analysis, no sources, no hotspot detail.
- Output: numbered list of what to do this week, sorted by urgency.
- Use when: `/geoint` or `/geoint private`

**NCO Mode** — "Here's what the big briefing means for your squad"
- Actions + 1-2 sentence context per hotspot + personal impact.
- The translation layer between strategic and tactical.
- Use when: `/geoint nco`

**Officer Mode** — Full strategic picture
- Complete briefing with all hotspots, trajectories, sources, new signals.
- Use when: `/geoint officer` or `/geoint full`

Default to Private Mode unless specified otherwise.

## Analytical Enhancements

### Consensus Extraction
For each hotspot, identify what MULTIPLE sources agree on vs. where they diverge.
- **Signal** = facts all sources confirm
- **Framing** = editorial divergence
- Check `feeds.json` bias field to contextualize divergence.
- One sentence: "All sources confirm X. Divergence on Y: [Source A] says Z, [Source B] says W." Max 2-3 divergence notes per hotspot.

### Historical Parallels
For each hotspot, identify the closest historical rhyme.
- ONE parallel per hotspot, max 2 sentences.
- Format: "Historical parallel: [Event, Year]. Outcome: [what happened]. Lesson: [one line]."

### Fear Filter
Flag when sources are feeding doom vs. delivering actionable intel.
- If a headline uses superlatives ("catastrophic", "unprecedented", "worst ever") without data to back it, note: "⚠ Fear-framing — [source] editorial, not confirmed by data."
- In Private/NCO mode, strip fear-framed items unless they have actionable implications.
- Remember: news algorithms are designed to keep you worried. Calibrate accordingly.

### Bias Awareness
Each source in feeds.json has a `bias` field. Use it during analysis:
- When sources with opposing biases agree → high-confidence signal
- When only one bias cluster reports something → flag it, lower confidence
- Never present a single-source claim as confirmed fact

## Instructions

### Step 1: Get Current Date + Read Existing State

```bash
date
```

Read existing context in parallel:
- `geoint/feeds.json` — RSS sources
- `geoint/actions.md` — Current prep checklist
- All files in `geoint/hotspots/` — Existing situation trackers
- Latest file in `geoint/briefings/` — Last briefing for diff

### Step 2: Fetch RSS Feeds via Haiku Agents

**Do NOT fetch feeds yourself. Spawn haiku agents to do the data gathering.**

Launch 4-6 parallel Agent calls, each with `model: "haiku"`. Split the feeds from feeds.json across agents by category.

Agent prompt template:
```
Fetch these RSS feeds using WebFetch and extract structured data from each.

Feeds to fetch:
- [Name]: [URL]
- [Name]: [URL]

For EACH feed, use WebFetch with this prompt:
"Extract all news headlines, summaries, publication dates, and article links from this RSS feed. Return the 15 most recent items as a structured list."

Compile ALL results into a structured report:
SOURCE: [feed name]
HEADLINE: [title]
SUMMARY: [description/summary]
DATE: [publication date]
URL: [article link]

If a feed fails, note it as:
FEED_FAILED: [name] — [reason]

Return ONLY structured data. No analysis, no commentary.
```

**Suggested feed categories (customize feeds.json for your region):**
- Agent 1 (haiku): Global news (BBC World, Al Jazeera, Google News)
- Agent 2 (haiku): Defense/intel (War on the Rocks, Defense One, ISW, Bellingcat)
- Agent 3 (haiku): Energy + economics (EIA, OilPrice, CNBC Markets)
- Agent 4 (haiku): Government/maritime (US Travel Advisories, IAEA, shipping/maritime feeds)
- Agent 5 (haiku): Local/regional news (your city, state/region — customize these)
- Agent 6 (haiku): National news (NPR, ProPublica or equivalents)

Launch ALL agents in a single message (parallel execution). Wait for all to return.

### Step 3: Analyze

With all agent-returned feed data + existing hotspot files in context:

1. **Identify active situations** — Group related headlines into situations
2. **Diff against existing hotspots** — What escalated? De-escalated? New?
3. **Assess trajectory** — Based on pattern of events, where is each heading in 1-4 weeks?
4. **Personal impact** — For each hotspot, what does it mean for YOU specifically? Think about:
   - Gas/energy prices
   - Investment portfolio (customize with your holdings)
   - Supply chain (consumer goods, electronics)
   - Travel safety
   - Food prices
   - Job market implications
5. **Preparation actions** — Concrete, actionable steps with urgency levels

### Step 4: Write Outputs

**All writes happen in parallel where possible.**

**4a. Today's Briefing** → `geoint/briefings/YYYY-MM-DD.md`

If a briefing already exists for today, append a `## Update — HH:MM` section rather than overwriting.

**4b. Hotspot Files** → `geoint/hotspots/[slug].md`
- **Existing hotspot:** Append new dated entry to Timeline section. Update Status and Current Assessment if changed.
- **New hotspot:** Create new file following the hotspot format below.
- **De-escalated/resolved:** Update status to "calm" or "resolved". Don't delete — history matters.

**Hotspot file format:**
```markdown
# [Hotspot Name]

**Status:** CRITICAL | ELEVATED | MONITORING | CALM | RESOLVED
**Last Updated:** [Date]

## Current Assessment
[2-3 sentences on current state]

## Timeline
### [Date]
[What happened] ([Source Name](https://full-url))

## Personal Impact
[What this means for you specifically]
```

**4c. Actions** → `geoint/actions.md`
- Add new actions from today's analysis
- Keep existing uncompleted actions
- Move completed items to Completed section if situation resolved

### Step 5: Present Briefing

#### Private Mode (default):
```
# What To Do This Week — [Date]

1. [Most urgent action] — [one line why]
2. [Next action] — [one line why]
3. [...]

Most pressing: [single sentence — what matters most right now]
```

#### NCO Mode:
```
# Briefing — [Date]

**Global: [THREAT LEVEL]**

## [Hotspot 1] — [STATUS] [↑↓→]
[1-2 sentences. What it means for you.]
**Do:** [specific action]

## Actions
- [ ] [Urgent items first]

---
[count] articles, [count] feeds
```

#### Officer Mode:
```
# Briefing — [Date]

**Global: [THREAT LEVEL]**

## [Hotspot 1] — [STATUS] [↑↓→]
[2-3 sentences. What changed. Where it's heading.]
**Consensus:** [What all sources agree on]
**Divergence:** [Where sources disagree + bias context]
**Historical parallel:** [One-line precedent]
**You:** [Personal impact + action in one line]

## New Signals
- [Emerging situations not yet hotspots]

## Actions
- [ ] [Urgent items first]

---
Sources: [count] articles from [count] feeds
Hotspots tracked: [count] ([count] updated, [count] new)
```

Use arrows: ↑ escalating, ↓ de-escalating, → stable

---

## Setup

### Directory Structure

```
geoint/
  feeds.json          # RSS feed list with bias metadata
  actions.md          # Running prep checklist
  hotspots/           # One file per tracked situation
  briefings/          # One file per day
```

### feeds.json Format

```json
[
  {
    "name": "BBC World",
    "url": "http://feeds.bbci.co.uk/news/world/rss.xml",
    "category": "global",
    "bias": "center-left"
  },
  {
    "name": "Al Jazeera",
    "url": "https://www.aljazeera.com/xml/rss/all.xml",
    "category": "global",
    "bias": "center (Qatar-funded)"
  }
]
```

Add feeds relevant to your region, investment exposure, and areas of concern. Include at least one feed per category and a mix of bias orientations.

### actions.md Format

```markdown
# Prep Actions

## Active
- [ ] [Action] — [why / urgency]

## Completed
- [x] [Action] — [completed date]
```

---

## Key Principles

- **30 seconds to read** — Terminal output should be scannable in half a minute
- **Personal impact is mandatory** — Every hotspot needs a "You:" line
- **Don't over-warn** — Calibrate urgency honestly. Not everything is critical.
- **Trajectory > snapshot** — "This has been building for 2 weeks" is more useful than "this happened today"
- **Source everything with full URLs** — Every claim must have a clickable markdown link. Never bare source names without URLs.
- **Update, don't duplicate** — Check existing hotspots before creating new ones
- **Token economy** — Haiku fetches data, you analyze.

## Feed Failure Handling

RSS feeds break. Handle gracefully:
- If >50% of feeds fail, note it prominently and work with what you have
- If ALL feeds fail, read existing hotspots and provide a status-quo briefing based on last known state
- Never fabricate information to fill gaps

---

## Example Output

```
# Briefing — 2026-04-20

**Global: ELEVATED**

## Strait of Hormuz — CRITICAL ↑
Iran threatened shipping lane closure after US carrier group repositioned.
Oil futures up 8% this week. IRGC naval exercises ongoing through April 24.
Third escalation in 10 days.
**You:** Fill gas now. Review energy sector exposure in your portfolio.

## US-China Tariffs — ELEVATED →
New 25% tariffs on electronics effective April 15. Beijing signaled
retaliatory measures. No de-escalation signals.
**You:** Electronics purchases — buy now if needed. Check supply chain exposure.

## Actions
- [ ] Fill gas tanks — Hormuz disruption risk (HIGH)
- [ ] Review portfolio energy exposure (MEDIUM)
- [ ] Stock pantry basics if tariff escalation continues (LOW)

---
Sources: 47 articles from 11 feeds
Hotspots tracked: 4 (3 updated, 1 new)
```

---

## Customization Checklist

Before first use, customize:
- [ ] `feeds.json` — Add local/regional feeds for your city and country
- [ ] Portfolio tickers — Update the personal impact analysis with your actual holdings
- [ ] Local feed categories — Replace the Austin/Texas example feeds with your region
- [ ] Threat level definitions — Adjust CALM/ELEVATED/CRITICAL thresholds to your risk tolerance
