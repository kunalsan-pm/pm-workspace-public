# 📈 Metrics Frameworks

> "If you can't measure it, you can't improve it." — But also: measuring the wrong thing
> is worse than measuring nothing. These frameworks help you find the RIGHT metrics.

---

## North Star Metric

The single metric that best captures the core value your product delivers.

**How to find yours:**
1. What is the core value your product delivers to users?
2. What user action best represents receiving that value?
3. Can you measure it? Is it leading (not lagging)?

**Good North Star Metrics for B2C:**
| Product Type | North Star Example | Why |
|-------------|-------------------|-----|
| Social media | Weekly active content creators | Value = content creation |
| Streaming | Hours watched per subscriber | Value = entertainment |
| Marketplace | Weekly transactions | Value = successful matches |
| Fitness app | Weekly workouts completed | Value = fitness progress |
| Productivity | Tasks completed per week | Value = getting things done |

> 💡 **The North Star is NOT revenue.** Revenue is an output. Your North Star should be the user behavior that DRIVES revenue.

---

## HEART Framework (Google)

| Dimension | What It Measures | Signal | Metric |
|-----------|-----------------|--------|--------|
| **Happiness** | User satisfaction | Survey, NPS, ratings | NPS score, app store rating |
| **Engagement** | How deeply users use the product | Session frequency, actions per session | DAU/MAU, avg session duration |
| **Adoption** | New user acquisition & activation | Signups, onboarding completion | Activation rate, time to first key action |
| **Retention** | Do users come back? | Return visits, churn | D1/D7/D30 retention, churn rate |
| **Task Success** | Can users accomplish their goals? | Completion rates, error rates | Core task completion %, error rate |

**Goal → Signal → Metric process:**
1. Set a GOAL for each dimension (e.g., "Users find value quickly")
2. Identify SIGNALS that indicate progress (e.g., "Users complete onboarding")
3. Define METRICS to track (e.g., "% of signups who complete onboarding in 24h")

---

## Pirate Metrics (AARRR)

The startup funnel — works for consumer products of any size:

```
Acquisition → Activation → Retention → Revenue → Referral
   "How do     "Do they     "Do they    "Do they    "Do they
   users find   have a       come back?"  pay us?"    tell others?"
   us?"         great first
                experience?"
```

| Stage | Key Question | Example Metrics |
|-------|-------------|-----------------|
| **Acquisition** | Where do users come from? | Signups by channel, CAC |
| **Activation** | Do they reach the "aha moment"? | Onboarding completion, time to first value |
| **Retention** | Do they keep coming back? | D1/D7/D30, cohort curves |
| **Revenue** | Do they pay? | Conversion rate, LTV, ARPU |
| **Referral** | Do they invite others? | Viral coefficient, NPS, share rate |

> 💡 **At enterprise scale**, even tiny % improvements in early funnel stages (Acquisition, Activation) create massive absolute impact. A 1% retention improvement on 10M users = 100K more active users.

---

## Input vs Output Metrics

| Type | Definition | Example | Use For |
|------|-----------|---------|---------|
| **Input (Leading)** | Actions that drive outcomes | Feature adoption rate, onboarding completion | Day-to-day decision making |
| **Output (Lagging)** | Results of those actions | Revenue, MAU, NPS | Quarterly reporting, strategy |

**The insight:** You can't directly control output metrics. You control input metrics, which eventually move output metrics. Focus your roadmap on moving input metrics.

---

## Using These With Claude

- "Help me define a North Star Metric for [product]. Walk me through the process."
- "Build a HEART framework scorecard for [product/feature]"
- "Map our current metrics to the AARRR funnel. Where are the gaps?"
- "What are the input metrics that drive [output metric]? Help me build a metrics tree."
- "Our D7 retention dropped 3% this week. Help me build a diagnostic framework."
