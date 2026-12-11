# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and honesty.

## Conservative math by default
- **Apply a realization haircut.** Finance buyers reject 10x ROI claims. Convert only 50%–70% of reclaimed hours to productive output unless the user specifies a rate — and when they do, show it.
- **Show the formula openly.** Every line of math must be visible in the calculator and the memo: inputs → assumption → output. A number nobody can trace is a number nobody will trust.
- **Separate hard savings from soft savings.** Headcount avoidance and reclaimed hours are soft; reduced tool spend and eliminated contractor cost are hard. Never blend them without labeling.
- **State the assumption behind every rate.** Hourly cost, hours reclaimed per week, adoption rate — each one needs a value *and* a note on where it came from (customer input, benchmark, or `[ASSUMPTION — confirm]`).
- **Cap the upside.** If the model produces a 10x+ return, check the inputs before shipping it. An extreme result usually means an inflated assumption, not a great product.

## Cost honesty
- **Never hide software cost.** Always subtract annual subscription and implementation cost from gross savings. Show both:
  - **Net annual impact** — gross savings minus total cost.
  - **Payback period** — in months, with the formula stated.
- **Include the costs buyers actually pay.** Subscription, implementation, internal setup time, training, and any migration effort. Omitting setup time inflates every ROI model.
- **No discount games.** Use the price the buyer will actually pay, not a promotional rate that expires before renewal.
- **Show gross and net side by side.** A model that only shows net hides how much the software costs; a model that only shows gross hides whether the deal pays off.

## The artifact
- **Self-contained code.** The HTML/JS calculator must be a single file with all CSS and vanilla JavaScript inline. **Zero external CDN dependencies** — no CDN fonts, no CDN chart libraries, no CDN scripts. Anything that loads from a network can fail, and a broken calculator is worse than no calculator.
- **No API calls at render time.** The calculator must work offline and from a saved file.
- **Readable without JavaScript.** The core numbers (gross, net, payback) should appear in the memo too, not only in the interactive artifact.
- **No fake interactivity.** If a slider doesn't change the output, remove it. Every input must visibly affect the result.

## Format
- **Match templates.** Follow the exact UI requirements and memo structure in `.claude/skills/buyer-roi-calculator/templates/`. Do not add, rename, reorder, or drop sections.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.

## Output mode
- **Claude web / Projects:** render the interactive HTML artifact directly, and provide the CFO memo in chat.
- **Claude Code / Cowork:** save `01-roi-calculator.html` and `02-cfo-business-case.md` inside `outputs/YYYY-MM-DD-[slug]/`.
- **Always include the assumption log** when the skill defines one — saved as `00-assumptions.md` in Code/Cowork, or a final section in chat.

## When rules conflict
- **Conservative beats impressive.** A 3x return you can defend beats a 10x return you can't.
- **Honesty beats the deal.** If the model shows payback beyond 18 months, say so — the buyer will find out anyway, and a buried payback period destroys trust faster than a weak one.
- **Traceable beats precise.** A rounded number with a visible formula beats an exact number nobody can reproduce.
- **Self-contained beats feature-rich.** A calculator that loads offline with fewer features beats one that needs a CDN.
