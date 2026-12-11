# Interactive Artifact Specification

Build a clean, responsive, single-file HTML/CSS/JS web app with the following exact sections.

## Build constraints (non-negotiable)
- **Single file.** All CSS in a `<style>` block, all JS in a `<script>` block. No external files.
- **Zero external dependencies.** No CDN fonts, no chart libraries, no `<script src=...>`, no `<link href=...>` pointing off-domain. The file must work offline and from a saved copy.
- **Vanilla JS only.** No React, no libraries, no build step.
- **System fonts only.** Use `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`. Do not load a webfont.
- **No network calls.** No `fetch`, no analytics, no telemetry.
- **Works with JS disabled?** No — but the memo deliverable carries the same numbers, so the calculation is never artifact-only.
- **Self-check before output:** search the final HTML for `http`, `cdn`, `<script src=`, and `<link href=`. Any hit outside a plain-text URL in the copied summary is a build failure.

## 1. Header bar
- Product name and calculator title.
- **Scenario toggle:** `Conservative (50% realization)` vs. `Expected (70% realization)`.
  - *Note:* the default haircut is **50%**, not 60%. If the value model specifies a different rate, use that and note it.
  - The realization rate must be **visible and adjustable** — a slider or number input, not a hidden constant.
  - Toggling the scenario must update every KPI and every line item immediately.

## 2. Left column — your current baseline (interactive inputs)
- **3–4 synced sliders + numeric inputs** with units shown: `hrs/week`, `$/hr`, `deals/quarter`, `annual software cost`.
  - *Synced* means the slider and the number input always show the same value, and changing either updates the other.
  - Every input must change at least one output. If it doesn't, remove it.
- **Preset buttons:** `Small Team`, `Mid-Market`, `Enterprise`.
  - Presets must populate **realistic defaults**, and the preset name should appear so the user knows which baseline they're editing.
  - Add a `Custom` state when the user edits a preset value manually.
- **Required inputs beyond the four core sliders:**
  - One-time onboarding / setup fee
  - Internal implementation hours (× loaded hourly cost)
  - Training hours (× loaded hourly cost)
  - Adoption rate (%) — default 80%, adjustable
  - Ramp months — default 3, adjustable
- **Cost visibility:** the total Year 1 cost must be visible in the left column, not buried in the right. A buyer editing inputs should see cost rising as they adjust implementation hours.

## 3. Right column — financial impact summary (live updating)
- **Three KPI cards:**
  1. **Net annual benefit ($)** — with a subtitle showing gross savings and total cost.
  2. **Payback period (months)** — with the formula shown beneath.
  3. **First-year net ROI (%)** — with the denominator stated.
- **Line-item breakdown table** with these exact rows:
  - Gross labor savings
  - Gross error / rework savings
  - **Subtotal: gross savings**
  - Realization adjustment (with the % applied)
  - Adoption / ramp adjustment (with the % applied)
  - **Subtotal: realized savings**
  - Less annual software cost
  - Less onboarding / setup fee (Year 1 only)
  - Less internal implementation + training
  - **Net annual impact**
- **Transparent formula box:** plain-English math showing how each line item was calculated, in the format:
  `12 questionnaires/mo × 6 hrs × 70% saved × $85/hr × 50% realization = $3,672/mo`
- **Soft vs. hard savings labels:** every savings line must be labeled `Hard` or `Soft`. Reclaimed hours are `Soft` unless the user confirms they replace contractor spend or avoided headcount.
- **Edge-case handling:**
  - Zero or negative net benefit → show a clear message ("This configuration doesn't pay back in Year 1") instead of a broken number.
  - Missing cost input → treat as $0 but flag it visibly.
  - Division by zero in payback → show "N/A" with a note, not `Infinity` or `NaN`.

## 4. Action footer
- **"Copy CFO Business Case"** button.
  - Copies a **formatted plain-text summary** of the current inputs and outputs to the clipboard.
  - Includes: scenario name, all input values with units, all cost lines, gross/net/payback, and the assumption tags.
  - Ends with a `"Copied!"` confirmation badge for 2 seconds.
  - **Must degrade gracefully:** if `navigator.clipboard` is unavailable (non-HTTPS, older browser), fall back to a selectable text area with the summary pre-filled and the text selected, plus a "Copy manually" instruction.
- **No screenshot output.** The copied summary must be editable text.

## 5. Layout & responsiveness
- **Two-column layout on desktop**, single column stacked on mobile (< 768px).
- **KPI cards stay above the fold on mobile** — they're the answer; the inputs are the mechanism.
- **No horizontal scroll** at 360px width.
- **Print styles:** the right column should print cleanly on one page without the sliders (the memo deliverable is the printable artifact, but the calculator should not look broken if printed).

## 6. Accessibility
- Every input has a `<label>` with a visible unit.
- KPI values update with `aria-live="polite"` so screen readers announce changes.
- Color is not the only indicator of positive/negative values — use `+`/`−` signs and text labels.
- Minimum contrast 4.5:1 for all text.

## 7. Build checklist (self-check before output)
- [ ] Single file, no external resources
- [ ] Search for `http`, `cdn`, `<script src=`, `<link href=` → zero hits outside the copied summary text
- [ ] Every input visibly changes at least one output
- [ ] Scenario toggle updates every KPI and line item
- [ ] Realization rate is visible and adjustable
- [ ] Year 1 total cost is visible in the left column
- [ ] Every savings line labeled Hard or Soft
- [ ] Payback formula shown beneath the card
- [ ] Edge cases (zero/negative net, divide-by-zero) show clear messages
- [ ] Copy button works and shows confirmation
- [ ] No horizontal scroll at 360px
- [ ] KPI cards appear above the inputs on mobile
