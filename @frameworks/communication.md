# 💬 Communication Frameworks

> A PM's job is 50% making the right decisions and 50% communicating them effectively.
> These frameworks ensure your ideas land with any audience.

---

## SCQA (Situation → Complication → Question → Answer)

The gold standard for executive communication. McKinsey uses it, and so should you.

**Structure:**
1. **Situation:** The context everyone agrees on (stable, known)
2. **Complication:** The change or problem that creates tension
3. **Question:** The natural question that arises
4. **Answer:** Your recommendation (this is the BLUF)

**Example:**
> **S:** Our D7 retention is 42%, which has been stable for 3 quarters.
> **C:** Since the last release, D7 retention dropped to 38% — a 4-point decline affecting ~200K users.
> **Q:** What's causing the decline and how do we recover?
> **A:** We've traced it to the new onboarding flow. I recommend reverting to the previous flow while we fix the 3 identified friction points. Timeline: 2 weeks.

---

## BLUF (Bottom Line Up Front)

Military-style brevity. Lead with the conclusion.

**Formula:** [Recommendation/conclusion]. [Key supporting reason]. [What you need from the reader].

**Example:**
> "We should delay the launch by 2 weeks. Our load testing revealed performance issues at 2x current traffic. I need your approval to adjust the timeline by EOD Friday."

> 💡 **When to use BLUF:** Slack messages, email subject lines, the first sentence of any stakeholder update. Execs will thank you.

---

## Minto Pyramid

Structure your argument like a pyramid — conclusion first, then supporting logic:

```
        [Main Point / Recommendation]
              │
    ┌─────────┼──────────┐
    │         │          │
[Reason 1] [Reason 2] [Reason 3]
    │         │          │
[Evidence] [Evidence] [Evidence]
```

**Rule:** Every level should answer "why?" for the level above it. If it doesn't, remove it.

---

## SBI Feedback Model (Situation → Behavior → Impact)

For giving clear, non-confrontational feedback to anyone.

- **Situation:** "In yesterday's sprint planning meeting..."
- **Behavior:** "...when you proposed cutting feature X without discussing it with design first..."
- **Impact:** "...it created confusion about our decision process and made the design team feel excluded."

---

## Stakeholder Communication Matrix

Different people need different things. Map it:

| Stakeholder | What They Care About | Format They Prefer | Cadence | Example |
|------------|---------------------|-------------------|---------|---------|
| CEO/Exec | Business impact, strategy alignment | SCQA, 1-page brief | Monthly | "Revenue impact: +$2M ARR" |
| Engineering Lead | Feasibility, scope, dependencies | Detailed spec, async | Per project | "Here are the edge cases..." |
| Designer | User experience, research insights | Collaborative doc, meeting | Weekly | "Users told us X in research..." |
| Data Analyst | Metric definitions, statistical rigor | Clear hypotheses | Per experiment | "Success = +3% with p<0.05" |
| Sales/CS | Customer stories, timeline, positioning | Battlecard format | Per launch | "Tell customers: [value prop]" |

---

## Using These With Claude

- "Rewrite this update in SCQA format for our VP"
- "Convert this PRD into a BLUF summary for the exec team"
- "Give me SBI feedback phrasing for [situation]"
- "Take this 3-page doc and restructure it as a Minto Pyramid"
- "Translate this engineering-heavy update for a non-technical stakeholder"
