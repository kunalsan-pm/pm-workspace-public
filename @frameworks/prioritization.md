# 📊 Prioritization Frameworks

> The PM's eternal question: "What should we build next?" These frameworks help you answer it
> with rigor instead of gut instinct (though gut instinct has its place too).

## Which Framework When?

| Situation | Best Framework | Why |
|-----------|---------------|-----|
| Comparing many features objectively | **RICE** | Quantitative, forces estimation |
| Quick stakeholder alignment session | **MoSCoW** | Simple, inclusive, fast |
| Roadmap planning with limited data | **Impact/Effort** | Visual, intuitive, low overhead |
| Understanding user satisfaction drivers | **Kano** | Reveals non-obvious priorities |
| Complex tradeoffs with multiple criteria | **Weighted Scoring** | Customizable, transparent |

---

## RICE Scoring
**Reach × Impact × Confidence ÷ Effort**

| Factor | Definition | Scale |
|--------|-----------|-------|
| **Reach** | How many users will this affect per quarter? | Actual number estimate |
| **Impact** | How much will it move the target metric? | 3 = Massive, 2 = High, 1 = Medium, 0.5 = Low, 0.25 = Minimal |
| **Confidence** | How sure are we about these estimates? | 100% = High, 80% = Medium, 50% = Low |
| **Effort** | Person-months of work | Actual estimate |

**Worked Example:**
- Feature: "Add social sharing to results screen"
- Reach: 50,000 users/quarter
- Impact: 1 (medium — drives virality but not core value)
- Confidence: 80% (we have some data from competitors)
- Effort: 2 person-months
- **RICE Score: (50,000 × 1 × 0.8) ÷ 2 = 20,000**

> 💡 **Pro tip:** RICE works best when comparing items within the same category. Don't RICE a bug fix against a new feature — the scales don't translate.

---

## MoSCoW Method
**Must / Should / Could / Won't**

- **Must have:** Without this, the release has no value. Non-negotiable.
- **Should have:** Important but not critical. Painful to leave out.
- **Could have:** Nice to have. Include if time and resources allow.
- **Won't have (this time):** Explicitly descoped. The "not now" category.

> 💡 **The magic of MoSCoW** is the "Won't" category. Making things explicitly NOT in scope is just as powerful as deciding what IS in scope. It prevents scope creep and aligns stakeholders on what they're giving up.

---

## Impact/Effort Matrix (2×2)

```
High Impact │ Quick Wins     │ Big Bets
            │ (DO FIRST)     │ (PLAN CAREFULLY)
────────────┼────────────────┼──────────────────
Low Impact  │ Fill-ins       │ Money Pit
            │ (IF TIME)      │ (AVOID)
            │ Low Effort     │ High Effort
```

Best for: quick workshop exercises, aligning a room of stakeholders in 30 minutes.

---

## Kano Model
Categorizes features by how they affect user satisfaction:

- **Must-be (Basic):** Expected. Absence causes dissatisfaction; presence doesn't delight. (e.g., app doesn't crash)
- **One-dimensional (Performance):** More = better. Linear relationship with satisfaction. (e.g., faster load times)
- **Attractive (Delighters):** Unexpected. Absence doesn't hurt; presence delights. (e.g., year-in-review feature)
- **Indifferent:** Users don't care either way.
- **Reverse:** Some users actively don't want this.

> 💡 **For B2C consumer products**, the Attractive/Delighter category is your competitive moat. Basic features are table stakes — delighters create word-of-mouth.

---

## Using These With Claude

**Example prompts:**
- "RICE score these 5 features for me: [list]. My target metric is D7 retention."
- "Run a MoSCoW exercise on this backlog for our Q3 release"
- "Plot these items on an impact/effort matrix and tell me what to kill"
- "Which of these features are Must-be vs Delighters using the Kano model?"
