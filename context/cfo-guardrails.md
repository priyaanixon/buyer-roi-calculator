# CFO & Finance Credibility Guardrails

Read on every run by the buyer-roi-calculator skill. This file holds **process rules** — how to build a model a CFO will trust. Pricing and value-driver numbers live in `context/value-model.md`.

## Rules for bottom-up SaaS ROI models
- **Separate hard savings from soft time.** Label reclaimed employee hours clearly as productivity capacity unless they replace contractor spend or avoid a stated headcount hire.
  - *Test:* can you name the dollar that actually moves? If not, it's soft.
  - *Rule:* soft savings can be shown, but they must be labeled and reported separately from hard savings. Never blend them in a single "total savings" number without a breakdown.
- **Show the math inline.** Display the exact formula beneath each output card.
  - *Format:* `12 questionnaires/mo × 6 hrs × 70% saved × $85/hr × 60% realization = $3,672/mo`
  - *Test:* a CFO should be able to reproduce the number on a napkin from the formula shown. If they can't, the formula isn't complete.
- **Keep payback realistic.** B2B CFOs typically look for **<12 months payback in mid-market and <18 months in enterprise**.
  - *Source for these thresholds:* [State where they come from — sales-team experience, win/loss data, or `[BENCHMARK — confirm]`]. Unsourced thresholds drift.
  - *Rule:* if the model shows payback beyond the relevant threshold, say so plainly in the memo. Don't bury it and don't hide onboarding fees to shrink it.
  - *Rule:* payback calculation must include onboarding and setup cost, not just subscription.
- **No black-box multipliers.** Do not add arbitrary "brand lift," "strategic synergy," "risk avoidance," or "efficiency gain" dollar amounts.
  - *Test:* can the buyer point to the line item where the money shows up? If not, it doesn't belong in net savings.
  - *Risk avoidance* may be described qualitatively but never converted to dollars unless the buyer has stated a specific avoided cost.

## Cost lines that must be in the model
The calculator must subtract every line below. Missing one inflates every number on the page.

| Cost line | Usually omitted? | Why it matters |
|---|---|---|
| Annual subscription | No | The baseline — but check Year 1 vs. recurring |
| Onboarding / setup fee | Sometimes | One-time; must appear in payback math |
| Internal implementation time | **Yes** | 8–40 hours of admin time is normal; almost never zero |
| Training | **Yes** | 1–4 hours per admin, multiplied by loaded cost |
| Migration / data import | Often | Even "easy" migrations take hours |
| Integration maintenance | Often | Ongoing engineering time if an API connection exists |
| Internal review / procurement | Sometimes | Legal, security, and finance review take time |
| **Total Year 1 cost** | — | Must be stated explicitly, not implied |

## Haircut and realization rules
- **Default realization factor: 50%.** The conservative end of the 50–70% band. Move it up only with a stated reason.
- **Name what the haircut absorbs:** interruptions, ramp time, context switching, and slack. A CFO who understands what the 50% represents will trust the number more than one who sees 70% with no explanation.
- **Adoption below 100% reduces savings.** A model that assumes full adoption in month one is optimistic; state the assumed adoption rate.
- **Ramp is real.** Full value is rarely realized in month one. State the ramp curve (e.g., 50% by month 2, 100% by month 3).

## Rules for the CFO memo
- **Gross, net, and payback appear in prose**, not just tables. A CFO who skims should get the story from sentences.
- **The conservative scenario is the headline.** The expected scenario can be shown, but the memo leads with the number that survives scrutiny.
- **Every assumption is tagged** `[CUSTOMER INPUT]`, `[BENCHMARK: source]`, or `[ASSUMPTION — confirm]`. A memo with untagged numbers isn't ready.
- **Name what could make the model wrong.** Adoption below forecast, setup taking longer, price changing at renewal, workflow changing. A memo with no risks reads as sales copy.
- **No 10x claims.** If the model shows extreme returns, the memo says so and names the assumption driving it.

## When rules conflict
- **Conservative beats impressive.** A 3x return you can defend beats a 10x return you can't.
- **Honesty beats the deal.** A visible weak payback period is better than a buried one — the CFO finds it either way, and finding it buried is worse.
- **Soft savings labeled beat soft savings hidden.** Reclaimed hours are worth showing, but only as capacity, never as cash.
- **Traceable beats precise.** A rounded number with a visible formula beats an exact number nobody can reproduce.
