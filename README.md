# Bloodwork + fuelOS MCP Prompt Pack

**fuelOS is in Claude's connector directory:** [claude.ai/directory/connectors/fuelos](https://claude.ai/directory/connectors/fuelos). Setup guide: [fuelos.site/connect](https://fuelos.site/connect?ref=gh-prompts).

fuelOS is an intake app. It logs food, supplements and a daily check-in. Claude reads that log through the connector.

ChatGPT is not in a directory for fuelOS. It works through a custom connector in Developer mode (see Setup).

> Outputs are informational. Use them for your own review and for conversations with your clinician.

---

Your blood panel shows where your markers landed twice a year. It does not show what you ate, which supplements you actually took, or how you felt on Tuesday afternoon between draws.

This open-source prompt pack pairs **your bloodwork** (via the Function Health connector or any exported lab PDF from Quest, LabCorp, InsideTracker, or Superpower) with **your daily intake log in [fuelOS](https://fuelos.site/connect?ref=gh-prompts)** inside a single Claude or ChatGPT thread.

> **Informational use only.** Every prompt in this pack organizes your own records for personal review and clinician visits. None of these prompts diagnose conditions, prescribe treatments, or replace a licensed physician.

---

## Setup (2 minutes)

### Option A: Live Dual-Connector Mode (Function Health + fuelOS)

Works in **Claude** (web/desktop) and **ChatGPT**:

1. **Connect Function Health**
   - In Claude: `Settings → Connectors → Browse Connectors → Function Health` (or custom connector URL `https://services.functionhealth.com/ai-chat/mcp`).
   - In ChatGPT: link Function Health in `Settings → Apps & Connectors` (or Health).
2. **Connect fuelOS** (OAuth 2.1 + PKCE; read + non-deleting logging, never deletes records)
   - In Claude, search **fuelOS** in the connector directory. In ChatGPT, add a custom connector in Developer mode with this URL:
     ```text
     https://api.fuelos.site/mcp
     ```
   - Sign in with the Apple account you use in the fuelOS iOS app. Full setup guide: [fuelos.site/connect](https://fuelos.site/connect?ref=gh-prompts).
3. **Open one chat** with both connectors enabled and paste any prompt below.

### Option B: Lab PDF + fuelOS Mode (Quest, LabCorp, InsideTracker, Superpower, or Function PDF)

1. Connect **fuelOS** (`https://api.fuelos.site/mcp`) in Claude or ChatGPT.
2. Download your lab report PDF (for Function Health: `my.functionhealth.com/documents` → *Lab result of record*).
3. Drag the PDF into your chat and paste any prompt below.

---

## Native Prompts (copy-paste)

These match the six prompts built into the fuelOS server (`bloodwork_gap_audit`, `stack_reality_check`, `symptom_plate_trace`, `pre_retest_brief`, `clinician_visit_prep`, `data_quality_audit`). In Claude they appear in the prompt picker. Or paste them below. Replace the values in `[brackets]`. Informational only.

### 1. `bloodwork_gap_audit`
When to use it: a new lab panel just landed and you want to see how your food and stack line up with the flags. Optional: `days` (default 30), `end_day` (lab draw date, YYYY-MM-DD).

```text
Compare my bloodwork (from the Function Health connector or attached lab PDF) against my fuelOS intake log over the last [30] days [ending YYYY-MM-DD].
1. Call get_profile, get_goals, list_stack, and ONE get_nutrient_trends call covering the relevant nutrients (vitaminD, iron, vitaminB12, folate, magnesium, zinc, fiber, saturatedFat, sugar, sodium, potassium, protein).
2. Report daysLogged and mealsStating so unlogged days or unstated nutrients are never mistaken for zero.
3. Build a Biomarker vs. Food + Stack table separating food intake from fromDoses, list the top 3 data-backed patterns, and end with 4 questions for my clinician. Informational only — no medical diagnosis.
```

### 2. `stack_reality_check`
When to use it: you want to see which Stack items you actually take and whether anything overlaps with food.

```text
Audit my fuelOS supplement/medication stack against my logged intake, check-ins, and any bloodwork in this chat.
1. Call list_stack, list_meals (kind: "intake", last 30 days) to check real adherence, get_nutrient_trends (last 30 days), and get_check_ins (limit: 30).
2. Build a table per active stack item showing configured schedule, logged adherence count, food overlap, matching biomarkers, and check-in trends (remember 1.0 = best/comfortable/none).
3. Flag overlaps, paused items, and items with no clear signal yet, and draft 3 questions for my doctor. Informational only.
```

### 3. `symptom_plate_trace`
When to use it: you have a run of bad check-in days and want to see what the meals before them had in common.

```text
Investigate patterns behind my lowest-scoring check-in days over the last 30 days.
1. Call get_check_ins (limit: 30) — remember 0.0 to 1.0 where 1.0 is ALWAYS better (bloating/inflammation/cravings 1.0 = none/comfortable).
2. Pick my 4-6 lowest days and contrast against 4 high baseline days using get_daily_intake and get_meal (including the day prior for late caffeine or heavy dinners), plus list_stack and any bloodwork in this chat.
3. Report exact counts (e.g. "3 of 4 low days followed X"), separate observation from hypothesis, and propose a 14-day self-observation check plus 3 clinician questions. Informational only.
```

### 4. `pre_retest_brief`
When to use it: one or two markers were out of range and you want a tracking plan before the next draw. Optional: `biomarkers`.

```text
Build a 90-day pre-retest intake tracking brief focused on [1-2 biomarkers, e.g. ApoB and Vitamin D, or leave this out to use my top 1-2 flagged biomarkers].
1. Call get_profile, get_goals, list_stack, get_nutrient_trends (30 days), and get_check_ins (limit: 30) to establish my real baseline.
2. Propose 2-3 measurable daily benchmarks grounded in foods I already log (list_meals), list confounders to note in check-ins, and write a 3-sentence check-in message for my doctor. Informational only.
```

### 5. `clinician_visit_prep`
When to use it: you have an appointment and want one page you can hand over.

```text
Create a concise (<500 words), neutral 1-page clinician visit summary combining my recent bloodwork with my last 30 days in fuelOS.
1. Call get_profile, get_goals, list_stack, get_nutrient_trends (30 days), get_check_ins (limit: 30), and get_health_inventory (plus get_health_metrics for RHR/HRV/sleep if synced).
2. Output: Self-logged context (with daysLogged), Flagged labs, 30-day intake averages, Active stack, Check-in summary, Optional wearable summary, and 5 direct questions for today's visit.
```

### 6. `data_quality_audit`
When to use it: before you trust any pattern. It shows how complete your log is.

```text
Audit the quality and completeness of my last 30 days in fuelOS before I draw conclusions.
1. Call get_nutrient_trends (30 days), list_meals (last 30 days, limit: 200), get_meal on a sample of 5-10 recent meals to inspect userCorrected and entries, get_check_ins (limit: 30), list_stack, and get_health_inventory.
2. Report daysLogged vs partial days, mealsStating gaps for key micronutrients, hand-corrected vs estimated meal ratio, check-in coverage, and which questions my data is strong enough to answer today.
```

The longer versions in `prompts/` add step-by-step structure and boundary text.

---

## The 6 Prompts (long versions)

These 6 workflows are also registered natively as MCP prompts on the fuelOS server, so MCP clients that support prompts can invoke them directly without copy-pasting.

| # | Prompt | What it compares | File |
|---|---|---|---|
| **1** | **Biomarker-to-Plate Gap Audit** | Flagged labs vs. 21–30 day food intake (39 nutrients) and supplement stack | [01-biomarker-to-plate-gap-audit.md](prompts/01-biomarker-to-plate-gap-audit.md) |
| **2** | **Supplement Stack Reality Check** | Before/after blood panels + active/paused stack doses + daily check-ins | [02-supplement-stack-reality-check.md](prompts/02-supplement-stack-reality-check.md) |
| **3** | **Symptom → Plate → Lab Trace** | Low check-in days (energy, clarity, bloating, inflammation, cravings, skin) vs. meals and biomarkers | [03-symptom-plate-lab-trace.md](prompts/03-symptom-plate-lab-trace.md) |
| **4** | **90-Day Pre-Retest Experiment Brief** | 1–2 out-of-range markers → clean daily intake targets to test before your next draw | [04-90-day-pre-retest-brief.md](prompts/04-90-day-pre-retest-brief.md) |
| **5** | **1-Page Clinician Visit Prep** | Neutral summary of lab flags, 30-day averages, active doses, check-in trends, and 5 questions for your doctor | [05-clinician-one-page-prep.md](prompts/05-clinician-one-page-prep.md) |
| **6** | **Data Quality & Bias Audit** | Checks logging gaps, hand-corrected vs. estimated meals, and sample size before you trust a pattern | [06-data-quality-and-bias-audit.md](prompts/06-data-quality-and-bias-audit.md) |

---

## Illustrative Example

These files use made-up data (no real person). Look at them before connecting your own data:

- Synthetic lab panel: [examples/synthetic-function-panel.md](examples/synthetic-function-panel.md)
- Worked output (Prompts #1 and #3 run against a 21-day fuelOS log): [examples/sample-output.md](examples/sample-output.md)

---

## Guardrails Built Into Every Prompt

1. **Zero invented numbers:** Every prompt requires the assistant to state exact date ranges, days logged, and raw averages returned by fuelOS tools before drawing comparisons.
2. **Check-in polarity safety:** fuelOS stores all 8 check-in dimensions on a `0.0–1.0` scale where `1.0` is always better (`bloating: 1.0` = comfortable, `0.0` = severe). Each prompt reminds the model not to invert symptom scores.
3. **Unit discipline:** Prompts read dietary intake from `get_daily_intake` and `get_nutrient_trends` (where sodium is `sodium_mg`) rather than mixing Apple Health units (`get_health_metrics`, where sodium is in grams).
4. **Clinician-first framing:** Outputs end with specific questions to review with a licensed healthcare provider.

---

## Get fuelOS

- Setup & MCP directory links: [fuelos.site/connect](https://fuelos.site/connect?ref=gh-prompts)
- iOS App Store: [Download fuelOS](https://apps.apple.com/us/app/fuelos/id6756439581?pt=126258939&ct=mcp_bloodwork_pack&mt=8)

## License

MIT. Fork it, adapt the prompts for your own lab provider, or open a PR to add new non-diagnostic workflows.
