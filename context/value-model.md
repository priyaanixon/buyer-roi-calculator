# SaaS Value Model & Pricing Inputs

Read on every run by the buyer-roi-calculator skill. Keep it factual — every number here must be traceable to a customer input or a named benchmark. Untraceable numbers become `[ASSUMPTION — confirm]`.

## Product & pricing
- **Product name:** [Your Product Name]
- **What it does (1 plain sentence):** [e.g., Auto-fills security questionnaires from verified docs]
- **Pricing model:** [Per seat / usage / flat annual — affects how the calculator scales]
- **Annual subscription price:** [e.g., $18,000/year]
  - *Source:* [Price list / contract / `[ASSUMPTION — confirm]`]
  - *Note:* Use the price the buyer will actually pay, not a promotional rate that expires before renewal.
- **One-time onboarding / setup fee:** [e.g., $0 or $2,000]
- **Implementation cost (internal, buyer-side):** [e.g., 8 hours of admin time × $65/hour = $520]
  - *Rule:* this is almost never zero. Include it even if the user didn't mention it.
- **Training cost:** [e.g., 2 hours per admin × $65/hour]
- **Migration cost:** [Data import, integration setup, or "none stated"]

## Value drivers
Each driver needs a rate, a source, and an honest unit. No driver ships without all three.

### Value driver 1 — Time reclaimed
- **Claim:** [e.g., Cuts manual review time by 70%]
- **Source:** [Benchmark from beta cohorts, customer input, or `[ASSUMPTION — confirm]`]
- **Baseline it applies to:** [e.g., 6–8 hours per questionnaire]
- **Unit:** [Hours per questionnaire / per week / per month — state it]
- **Realization factor applied:** [e.g., 50% — see below]

### Value driver 2 — Error / rework reduction
- **Claim:** [e.g., Reduces compliance escalation tickets by 60%]
- **Source:** [Benchmark / customer input / `[ASSUMPTION — confirm]`]
- **Baseline it applies to:** [e.g., 4 escalations/month at 2 hours each]
- **Unit:** [Tickets per month]
- **Converted to dollars via:** [e.g., hours × loaded hourly cost]

### Value driver 3 — Revenue / velocity (optional)
- **Claim:** [e.g., Shaves 8 days off enterprise security review cycle]
- **Source:** [Benchmark / customer input / `[ASSUMPTION — confirm]`]
- **How it converts to money:** [e.g., "8 days × deal value × close rate" — or "not monetized; reported as a time-to-close improvement only"]
  - *Rule:* if it can't be monetized defensibly, report it separately as a soft benefit. Do not fold it into net savings.

## Cost assumptions
The calculator must subtract every line below. Missing a line inflates every ROI number on the page.

| Cost line | Value | Source | Notes |
|---|---|---|---|
| Annual subscription | [e.g., $18,000] | [Price list] | Year 1 only, or ongoing? |
| Onboarding / setup fee | [e.g., $0] | [Contract] | One-time |
| Internal implementation time | [e.g., $520] | [8 hrs × $65/hr] | `[ASSUMPTION — confirm]` |
| Training | [e.g., $130] | [2 hrs × $65/hr] | `[ASSUMPTION — confirm]` |
| Migration / integration | [e.g., $0] | [None needed] | |
| **Year 1 total cost** | **[sum]** | | |

## Realization & haircut
- **Conservative realization factor:** [e.g., 50%]
  - *Default is 50%* — the conservative end of the 50–70% band. Move it up only with a stated reason.
  - *What it means:* only this share of reclaimed hours converts to productive output. The rest is absorbed by interruptions, ramp time, or slack.
- **Adoption assumption:** [e.g., 80% of eligible seats active in month 1]
  - *Rule:* adoption below 100% reduces savings. A model that assumes full adoption in month one is optimistic.
- **Ramp assumption:** [e.g., full value realized by month 3 — state the ramp curve]

## Benchmark sources
- **Benchmark 1:** [Name, date, what it covers, where it came from]
- **Benchmark 2:** [same]
- **What we *don't* have a benchmark for:** [List — these become `[ASSUMPTION — confirm]` in the calculator]

## What this model does *not* claim
- **No hard headcount savings** unless the buyer has actually reduced headcount. Reclaimed hours are soft savings until proven otherwise.
- **No revenue attribution** unless a deal closed because of the feature and the buyer confirms the link.
- **No 10x returns.** If the model produces one, the assumption is wrong before the product is that good.

## Last validated
- **Date:** [YYYY-MM-DD]
- **Owner:** [Who keeps this current]
- **Pricing effective through:** [When this price expires or changes — prevents stale quotes]
- **Confidence:** [High / Medium / Low — and why]
