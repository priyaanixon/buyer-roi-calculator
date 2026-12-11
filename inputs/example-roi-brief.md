# ROI Calculator Brief: Security Questionnaire Automation

**Product name:** TrustFill
**Brief owner:** [Name]
**Date:** [YYYY-MM-DD]
**Target buyer:** VP of Engineering & Security Lead — mid-market B2B SaaS, 100–300 employees
**Primary risk addressed:** Eliminates senior engineer sprint interruptions and prevents late-stage enterprise deal stalls.

## Pricing
- **Annual subscription:** $18,000/year (Growth plan)
- **Onboarding / setup fee:** $0 — *stated*
- **Implementation effort (buyer-side):** [Hours × loaded cost] — `[ASSUMPTION — confirm]`
  - *Rule:* setup time is almost never zero. If it's genuinely $0, say why (e.g., "self-serve import, 1 hour").
- **Training:** [Hours × loaded cost] — `[ASSUMPTION — confirm]`
- **Migration:** [Data import effort, or "none stated"]
- **Year 1 total cost:** $18,000 + implementation + training — *must be shown in the calculator*

## Buyer baseline inputs (defaults)
| Input | Default | Range | Unit | Source |
|---|---|---|---|---|
| Questionnaires completed per month | 8 | 1–40 | questionnaires/mo | `[CUSTOMER INPUT]` |
| Average hours per questionnaire today | 7 | 2–20 | hours | `[CUSTOMER INPUT]` |
| Blended hourly loaded cost (Security + Senior Eng) | $95 | $50–$200 | $/hr | `[BENCHMARK — confirm source]` |
| Annual software investment | $18,000 | editable | $/year | Price list |

- **Is $95/hr a loaded cost?** It must include benefits and overhead, or the ROI is inflated. `[CONFIRM: loaded vs. raw wage]`
- **Is 7 hours per questionnaire the pre-product baseline?** If it's a blended average across easy and hard questionnaires, say so. `[CONFIRM]`

## Value drivers

### Driver 1 — Time reclaimed
- **Claim:** Cuts questionnaire completion time by 70%.
- **Source:** `[BENCHMARK — name the study, beta cohort, or internal measurement, plus the date]`. The brief says "verified" — the calculator needs the actual source or it becomes `[ASSUMPTION — confirm]`.
- **Baseline it applies to:** 7 hours × 8 questionnaires/month.
- **Realization applied:** 60% (Conservative) — see haircut section.

### Driver 2 — Senior engineer time freed
- **Claim:** Eliminates senior engineer sprint interruptions.
- **How it monetizes:** [Senior eng hours × loaded rate]. The brief implies this is *part of* the $95/hr blended rate — confirm whether it's double-counted with Driver 1. `[CONFIRM: double-counting risk]`
- **Unit:** [Hours per month]
- **Hard or soft:** Soft — reclaimed engineer hours are capacity unless they replace contractor spend or avoid a hire.

### Driver 3 — Deal velocity (optional)
- **Claim:** Prevents late-stage enterprise deal stalls.
- **How it monetizes:** [Deal value × close rate × days saved — or "not monetized; reported qualitatively"]
  - *Rule:* if it can't be monetized defensibly, report it separately as a soft benefit. Do not fold it into net savings.

## Haircut & realization
- **Conservative realization factor:** 60% — *stated in brief.*
  - **Note:** the repo default is 50% (the conservative end of the 50–70% band). 60% is above default, so the memo must **state the reason** for the higher rate: `[REASON REQUIRED — e.g., "beta cohort showed 70% reduction sustained over 8 weeks"]`
- **Expected realization factor:** 85% — *stated in brief.*
  - **Note:** 85% is above the guardrails' 50–70% band. Either justify it or cap the Expected scenario at 70%. `[CONFIRM WITH PM]`
- **Adoption assumption:** [Default 80%, adjustable] — `[ASSUMPTION — confirm]`
- **Ramp:** [Full value by month N] — `[ASSUMPTION — confirm]`

## Benchmark provenance
- **Benchmark 1:** "70% time reduction" — source: `[name, date, method]`
- **Benchmark 2:** "$95/hr blended loaded cost" — source: `[customer input, industry survey, or ASSUMPTION]`
- **What we *don't* have a benchmark for:** [List — adoption rate, ramp time, error-reduction rate]

## What this brief does not claim
- **No hard headcount savings** — reclaimed engineer hours are capacity, not cash.
- **No revenue attribution** from deal velocity unless a deal closed because of the feature and the buyer confirms the link.
- **No error/rework savings** — the brief doesn't mention error reduction, so the calculator shouldn't add an error line. *(The spec mentions preventing unreviewed answers — that's a risk claim, not a measured saving.)*

## Open items for PM
- Is $95/hr loaded or raw? (loaded vs. raw changes the ROI by 20–40%)
- Is 7 hours/questionnaire a blended average?
- Is senior engineer time double-counted between Drivers 1 and 2?
- Where does the 70% benchmark come from — study, beta cohort, or estimate?
- Why 60% conservative and 85% expected, when the repo default is 50% and the band tops at 70%?
- What's the implementation and training effort for the buyer?
