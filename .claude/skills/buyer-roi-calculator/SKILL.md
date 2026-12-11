---
name: buyer-roi-calculator
description: Build an interactive HTML/JS Claude Artifact ROI calculator and a CFO-ready business case memo from SaaS pricing and workflow benchmarks.
---

# Buyer ROI Calculator

## Step 1: Load the value model and validate inputs
1. Read `context/value-model.md` and `context/cfo-guardrails.md` if available. If either is missing, proceed but flag it in the finance check.
2. Read the user's product pricing and workflow inputs.
   - **Ask up to 2 short questions first if:** annual software price, implementation cost, or the primary time/cost baseline is missing.
   - **Do not ask** if the inputs are sufficient — make a reasonable call and tag it `[ASSUMPTION — confirm]`.
3. Define 3–4 clean buyer inputs and 2–3 transparent value drivers, then **write the assumption log before building anything**:
   - **Buyer inputs:** e.g., team size, weekly questionnaire volume, hourly loaded cost, error or delay rate.
   - **Value drivers:** e.g., hours reclaimed per questionnaire, error reduction %, adoption rate.
   - **Costs included:** subscription, implementation, setup time, training, migration.
   - **Haircut applied:** default 50% of reclaimed hours converted to productive output — state the rate and the reason. Do not default to 70% because it produces a better number.
   - **Every rate tagged:** `[CUSTOMER INPUT]`, `[BENCHMARK: source]`, or `[ASSUMPTION — confirm]`.

4. **Sanity-check the inputs before building:**
   - Does the model produce a 10x+ return? If so, check the inputs — an extreme result usually means an inflated assumption.
   - Is implementation cost zero? It almost never is. Add setup time even if the user didn't.
   - Is the hourly rate a loaded cost (salary + benefits + overhead) or a raw wage? Raw wage inflates ROI. Flag it.

## Step 2: Build the 2 deliverables
Apply `context/cfo-guardrails.md` and the repo's global rules — especially *conservative math*, *never hide software cost*, and *self-contained artifact*.

### 2a. Interactive HTML/JS calculator (`templates/artifact-spec.md`)
- **Single-file HTML/CSS/JS.** All CSS and vanilla JavaScript inline. **Zero external CDN dependencies** — no CDN fonts, no chart libraries, no scripts that load from a network. The calculator must work offline and from a saved file.
- **Live inputs:** range sliders + number inputs for every assumption. Every input must visibly change the output; if it doesn't, remove it.
- **Scenario toggle:** Conservative vs. Expected, with the haircut rate visible and adjustable in both.
- **KPI cards:** Net Annual Savings, ROI %, Payback Period (months). Show Gross and Net side by side — never net alone.
- **Itemized math breakdown:** every line shows input → assumption → output. A number nobody can trace is a number nobody will trust.
- **"Copy CFO Summary" button** that produces plain text with the numbers and assumptions, not a screenshot.
- **Edge-case handling:** zero or negative net benefit shows a clear message ("This configuration doesn't pay back") rather than a broken number or `NaN`.

### 2b. CFO business case memo (`templates/cfo-business-case.md`)
- 1-page executive brief pre-filled with the **default (Conservative) scenario** math.
- **Explicit assumptions section** — every rate with its tag from Step 1.
- **Gross vs. net vs. payback** stated in plain prose, not just tables.
- **Risk mitigation:** what could make this model wrong (adoption below forecast, setup taking longer, price changing).
- **Implementation timeline** with setup effort included as a cost.
- **No 10x claims.** If the model shows extreme returns, the memo should say so and name the assumption driving it.

## Step 3: Output
- **In Claude web / Projects:** output the single-file HTML so Claude renders it as a live interactive Artifact, followed by the CFO business case memo in chat. Include the assumption log as a short section at the top of the reply.
- **In Claude Code / Cowork:** save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `00-assumptions.md` (the Step 1 assumption log)
  - `01-roi-calculator.html`
  - `02-cfo-business-case.md`
  - `03-finance-check.md` (the Step 4 check, written to file)

## Step 4: Finance sanity check
Before finishing, verify and record:
- **Payback formula:** `Annual Software Cost ÷ Net Monthly Benefit`. Confirm it's stated in the artifact and the memo.
- **Edge cases:** zero net benefit, negative net benefit, and missing cost inputs. Quote how each is handled.
- **Haircut applied:** state the rate used and where it appears in the calculator. If the user overrode the 50% default, record the override.
- **Costs included:** list every cost line in the model. Flag any missing (setup time, training, migration).
- **Gross vs. net shown side by side:** confirm both appear in the artifact and the memo.
- **Assumption tags:** count `[CUSTOMER INPUT]`, `[BENCHMARK: source]`, and `[ASSUMPTION — confirm]`. If more than half are assumptions, the model is a draft — say so.
- **Artifact integrity:** confirm zero external URLs in the HTML. Search for `http`, `cdn`, and `<script src=` and report any hits.
- **The 2 sales tips:**
  1. **How to run the calculator live on a champion call** — which input to move first and what it demonstrates.
  2. **Which number CFOs challenge first** — and the honest answer to give when they do.

## Rules
- **Conservative math by default.** Apply the realization haircut and show the formula openly.
- **Never hide software cost.** Subtract subscription and implementation cost; show net annual impact and payback period.
- **Self-contained artifact.** Zero external CDN dependencies; works offline.
- **Flag, don't fill.** When an input is unknown, tag it `[ASSUMPTION — confirm]` rather than inventing a plausible number.
