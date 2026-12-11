# Executive Business Case: [Product Name]

**Prepared for:** [Prospect Company / Finance Review]
**Prepared by:** [Name, Title]
**Date:** [YYYY-MM-DD]
**Proposed investment:** $[Annual Cost] / year ([Plan Name]) + $[Setup Fee] one-time
**Projected net annual benefit (Conservative):** $[Net Savings]
**Estimated payback period:** [X.X] months
**Scenario shown:** Conservative ([X]% realization) — the Expected scenario is shown in §3 for reference only

> **One-line version:** [e.g., "Replaces 6–8 hours per questionnaire with ~35 minutes, paying back the $18K annual cost in 4.2 months under conservative assumptions."]

---

## 1. Executive summary
[3 sentences: the current manual bottleneck, the proposed investment, and the net financial return backed by conservative assumptions.]
- **Sentence 1 — the cost:** [What the status quo costs, with a number]
- **Sentence 2 — the investment:** [What's being bought, and for how much — including setup]
- **Sentence 3 — the return:** [Net benefit and payback, conservative scenario, no 10x language]
- **No 10x claims.** If the model shows extreme returns, name the assumption driving it in §5.

## 2. Baseline cost of status quo

| Operational metric | Current state | With [Product Name] | Net delta |
|---|---|---|---|
| [e.g., Hours spent per month] | [Value] | [Value] | [Delta] |
| [e.g., Senior escalation hours] | [Value] | [Value] | [Delta] |
| [e.g., Error / rework hours] | [Value] | [Value] | [Delta] |
| **Annualized operational cost** | **$[Current]** | **$[Future]** | **$[Gross Savings]** |

- **Source per row:** [Where each current-state number came from — customer input, benchmark, or `[ASSUMPTION — confirm]`]
- **Hard vs. soft:** [Label each row `Hard` or `Soft`. Reclaimed hours are soft unless they replace contractor spend or avoided headcount.]

## 3. Investment & net ROI math (Year 1)

Show every line. A CFO should be able to reproduce the number from this section alone.

| Line item | Amount | Formula / note |
|---|---|---|
| Gross labor savings | $[A] | [e.g., 12 questionnaires/mo × 6 hrs × 70% × $85/hr × 12] |
| Gross error / rework savings | $[B] | [formula] |
| **Subtotal: gross savings** | **$[A+B]** | |
| Realization haircut ([X]%) | −$[C] | [X]% of gross, absorbing interruptions and ramp |
| Adoption / ramp adjustment | −$[D] | [e.g., 80% adoption, full value by month 3] |
| **Subtotal: realized savings** | **$[A+B−C−D]** | |
| Annual subscription | −$[E] | [Plan name] |
| Onboarding / setup fee | −$[F] | One-time, Year 1 |
| Internal implementation + training | −$[G] | [hours × loaded cost] |
| **Net Year 1 value** | **$[Net]** | Realized savings − total cost |
| **Payback period** | **[X.X] months** | Annual software cost ÷ net monthly benefit |

- **Expected scenario (for reference):** $[Amount] at [Y]% realization — shown for comparison, not as the headline.
- **If payback exceeds [12 / 18] months:** [State it plainly here. Do not bury it.]

## 4. Implementation & risk mitigation
- **Time to go-live:** [e.g., Under 5 business days using existing templates]
- **Implementation effort required from your team:** [Hours, and whose time]
- **Key risk 1 — adoption:** [What could keep usage below forecast, and the guardrail]
- **Key risk 2 — implementation:** [What could delay go-live, and the guardrail]
- **Key risk 3 — workflow change:** [What could make the baseline wrong — e.g., questionnaire volume drops]
- **What the tool prevents:** [e.g., unreviewed answers reaching enterprise exports — with the mechanism, not the promise]
- **Rollback:** [How the buyer can stop using it if it doesn't work]

## 5. Assumptions & confidence
Every number in this memo, tagged with its source. A memo with untagged numbers isn't ready for finance review.

| Assumption | Value | Tag | Note |
|---|---|---|---|
| Hourly loaded cost | $[X]/hr | `[CUSTOMER INPUT]` / `[BENCHMARK: source]` / `[ASSUMPTION — confirm]` | [salary + benefits + overhead, or raw wage] |
| Hours reclaimed per questionnaire | [X] | [tag] | [source] |
| Questionnaires per month | [X] | [tag] | [source] |
| Adoption rate | [X]% | [tag] | [source] |
| Ramp to full value | [X] months | [tag] | [source] |
| Realization haircut | [X]% | [tag] | Default 50%; override reason if different |
| Annual subscription | $[X] | [tag] | [price list / contract] |
| Setup / implementation cost | $[X] | [tag] | [source] |

- **Assumptions that could move the number most:** [List the 2–3 assumptions with the biggest impact on net savings — and what would change if they're wrong]
- **What we don't have a benchmark for:** [List — these are the weakest parts of the model]

## 6. What this model does *not* claim
- **No hard headcount savings** unless you have actually reduced headcount or avoided a specific hire. Reclaimed hours are capacity, not cash.
- **No revenue attribution** unless a deal closed because of the feature and you can confirm the link.
- **No strategic synergy, brand lift, or risk-avoidance dollars** — those are described qualitatively and kept out of net savings.
- **No 10x returns.** If the model shows one, the assumption is wrong before the product is that good.

## 7. Recommendation & next step
- **Recommendation:** [e.g., "Proceed with a 14-day pilot on 3 questionnaires per week"]
- **What the pilot will confirm:** [Which assumption it tests — e.g., "whether reviewers actually use the Slack approval path"]
- **Decision date:** [When a go/no-go decision is needed]
- **What happens if the pilot fails:** [The exit path — no penalty, data export, etc.]

## Sources
- **Pricing:** [Source and date]
- **Benchmarks:** [Name, date, what it covers]
- **Customer inputs:** [Who, when — or `[ASSUMPTION — confirm]`]
- **Model version:** [Calculator version or date, so the memo can be traced to its model]
