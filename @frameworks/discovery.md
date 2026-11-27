# 🔍 Discovery Frameworks

> Discovery is the process of understanding what to build and why — before you build it.
> The best PMs spend at least 30% of their time in discovery mode.

---

## Opportunity Solution Trees (Teresa Torres)

A visual framework for connecting business outcomes to opportunities to solutions.

```
        [Desired Outcome]
        (e.g., Increase D7 retention by 5%)
              │
    ┌─────────┼──────────┐
    │         │          │
[Opportunity] [Opportunity] [Opportunity]
(Users don't  (Onboarding  (No reason
 find value    is confusing) to return
 quickly)                    daily)
    │              │           │
 [Solution]    [Solution]   [Solution]
 [Solution]    [Solution]   [Solution]
```

**How to build one:**
1. Start with a measurable business outcome (from your GOALS.md)
2. Map the opportunity space through user research
3. For each opportunity, brainstorm multiple solutions
4. Pick the solution with the best risk/reward profile to test first

> 💡 **The power of OSTs** is that they force you to explore the opportunity space BEFORE jumping to solutions. Most PM failures happen when we skip this step.

---

## Jobs to Be Done (JTBD)

Users don't buy products — they "hire" them to do a job.

**The JTBD formula:**
> When I [situation/context], I want to [motivation/action], so I can [expected outcome].

**Functional vs Emotional vs Social jobs:**
- **Functional:** "I need to send money to a friend" (the practical task)
- **Emotional:** "I want to feel like I'm not being a burden" (how they want to feel)
- **Social:** "I want to seem generous and easy-going" (how they want to appear)

> 💡 **For B2C products**, the emotional and social jobs often matter MORE than the functional one. Instagram's job isn't "share photos" — it's "feel seen and connected."

---

## Assumption Mapping

Before building anything, map what you're assuming and how risky each assumption is.

| Assumption | Type | Evidence | Risk if Wrong | How to Test |
|-----------|------|---------|--------------|-------------|
| _Users want X_ | Desirability | _[None/weak/strong]_ | _[High/Med/Low]_ | _[Interview/survey/prototype]_ |
| _We can build X in Y weeks_ | Feasibility | | | |
| _X will move metric Y_ | Viability | | | |

**Priority: Test the riskiest assumptions first.** The ones with high risk and weak evidence.

---

## Customer Interview Guide

### Questions That Actually Reveal Insights

**About their current behavior (past tense — not hypothetical):**
- "Walk me through the last time you [did the relevant activity]."
- "What was the hardest part about that?"
- "What did you try before you found [current solution]?"

**About their pain points:**
- "What's the most frustrating part of [process]?"
- "If you had a magic wand, what would you change?"
- "How much time/money does this problem cost you?"

**About alternatives:**
- "What are you using today to solve this?"
- "What do you like about it? What do you wish was different?"
- "Have you tried anything else? Why did you switch?"

### Questions to AVOID
- ❌ "Would you use a feature that does X?" (Hypothetical — unreliable)
- ❌ "How much would you pay for X?" (People can't predict their own behavior)
- ❌ "Do you like this idea?" (Leading — they'll say yes to be polite)

---

## Running Discovery With Claude

**Example prompts:**
- "Help me build an Opportunity Solution Tree for [outcome]. Start with the opportunity space."
- "Write a JTBD statement for [persona] trying to [activity]"
- "What are the riskiest assumptions in this PRD? Map them by risk and evidence."
- "Generate an interview guide for understanding how users [behavior]"
- "I did 5 interviews. Here are the notes: [paste]. Synthesize the key themes."
