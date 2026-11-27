# ⚖️ Prioritization Workshop Workflow

> A structured process for when "everything is P0" and you need to make hard tradeoffs.
> Run this quarterly for roadmap planning, or ad-hoc when priorities feel chaotic.

## Pre-Workshop (30 min prep with Claude)

### Step 1: Dump Everything
Ask Claude: "I need to prioritize. Here's everything competing for attention:
[list all items — features, requests, tech debt, experiments]
Help me organize these into categories."

### Step 2: Choose Your Framework
Ask Claude: "Look at @frameworks/prioritization.md. Given that I have [X items]
and need to decide [quarterly roadmap / next sprint / resource allocation],
which prioritization framework should I use?"

**Quick guide:**
- **< 10 items, need a rough cut?** → Impact/Effort Matrix
- **10-30 items, need rigor?** → RICE Scoring
- **Stakeholder alignment needed?** → MoSCoW with the team
- **Understanding user delight?** → Kano Model first, then RICE

### Step 3: Score Everything
Ask Claude: "Walk me through RICE scoring for each of these items.
Challenge my estimates — especially Confidence. PMs always overestimate confidence."

## The Workshop (60-90 min)

### Step 4: Force-Rank
Ask Claude: "Based on the scores, create a force-ranked list.
Now, apply these strategic filters:
1. Does it align with our quarterly objectives? (Check GOALS.md)
2. Does it serve multiple enterprise customers or just one?
3. What's the cost of NOT doing it?
4. Does it compound — will it make future work easier?"

### Step 5: The Brutal Cut
Ask Claude: "I can only do [X] things this quarter with my current team.
Of this ranked list, draw the line. Everything below the line goes to backlog.
Help me write a clear rationale for each cut — I'll need this for stakeholder conversations."

### Step 6: Enterprise Request Reality Check
Ask Claude: "Review my enterprise customer requests from @tasks/backlog.md.
For each one, score it on:
- Strategic fit (1-5): Does this serve the broader market?
- Revenue at risk ($ amount): What happens if we say no?
- Effort (T-shirt): S/M/L/XL
- Alternatives: Can we solve this differently?"

## Post-Workshop

### Step 7: Communicate the Decisions
Ask Claude: "Using @frameworks/communication.md (SCQA format),
help me write a roadmap update that explains:
- What we're doing and why
- What we're NOT doing and why
- How enterprise requests were evaluated
Use @templates/stakeholder-update-template.md as the format."

### Step 8: Update the System
- Move prioritized items to @tasks/active.md
- Archive deferred items with rationale
- Update GOALS.md if priorities shifted
