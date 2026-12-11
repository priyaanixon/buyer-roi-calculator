# buyer-roi-calculator
Claude skill and interactive Artifact builder that turns SaaS value drivers into a shareable, CFO-ready buyer ROI calculator and business case.
# Buyer ROI Calculator (Claude)

Turn your product's pricing, time-savings benchmarks, and buyer workflow metrics into an interactive Claude Artifact calculator plus a copy-ready CFO business case memo.

## What you get
- **Interactive ROI calculator** — a single-file HTML artifact with live inputs, a Conservative/Expected toggle, KPI cards, an itemized math breakdown, and a copy-to-clipboard CFO summary. Zero external dependencies; works offline.
- **CFO business case memo** — a one-page brief with a conservative headline, a line-item math table, a tagged assumption log, named risks, and a recommendation.
- **Assumption log** — every rate tagged `[CUSTOMER INPUT]`, `[BENCHMARK: source]`, or `[ASSUMPTION — confirm]`, saved as `00-assumptions.md`.
- **A finance check** — payback formula verification, edge-case handling, cost-line audit, and a mechanical zero-CDN test, saved as `03-finance-check.md`.
- **Conservative by default** — 50% realization haircut, software and setup cost subtracted, payback in months. A 10x return is treated as a modeling error, not a result.

## What this showcases (Product Marketing)
- **Bottom-up SaaS math:** Models real operational savings (hours reclaimed, error reduction, deal velocity) rather than inflated vanity multipliers — and separates hard savings from soft time.
- **CFO credibility:** Defaults to conservative assumptions, shows gross and net side by side, subtracts implementation and training cost, and calculates payback period in months with the formula visible.
- **Champion enablement:** Gives internal champions a live interactive tool and a one-page executive summary they can forward straight to Finance — with every assumption tagged so the CFO can challenge the ones that matter.
- **Honest limits:** The memo names what could make the model wrong, states payback plainly when it's weak, and refuses to invent risk-avoidance dollars.

## Requirements
- Claude.ai (web/desktop) with **Artifacts** enabled (**Settings > Capabilities > Artifacts**), **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/value-model.md` and `context/cfo-guardrails.md` (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `Buyer ROI Calculator`.
2. Open `.claude/skills/buyer-roi-calculator/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/value-model.md`
   - `context/cfo-guardrails.md`
   - Both files inside `.claude/skills/buyer-roi-calculator/templates/`
4. Make sure **Artifacts** is turned on (**Settings > Capabilities > Artifacts**).
5. Start a chat in that project and paste your product's pricing and workflow benchmarks (or test with `inputs/example-roi-brief.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and both templates into a normal chat with Artifacts enabled — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/buyer-roi-calculator.git
   cd buyer-roi-calculator
