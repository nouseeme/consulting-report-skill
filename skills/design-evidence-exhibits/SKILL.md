---
name: design-evidence-exhibits
description: Explore, compare, and build analytically defensible charts and qualitative exhibits from source data for consulting briefs, decks, and editorial reports. Use when charts feel generic, crowded, or weakly connected to a claim.
---
# Evidence Exhibit Design

Write the reader's exact comparison question before choosing the chart. First classify what the message compares using Zelazny's five comparison types—*component* (share of a whole), *item* (ranking across categories), *time series* (change over time), *frequency* (distribution), or *correlation* (relationship between two measures)—to pick a clean baseline, then test richer encodings only when they reveal more. Record the available grain, units, population, period, missing observations and source locator. Independently recompute derived values at full precision. Use weighted aggregates when warranted. Distinguish percent change, percentage points and basis points. Inspect the original layout of ambiguous source tables. Mark unavailable values as missing.

For each major claim, sketch a familiar baseline and two meaningfully different candidates if the data allow. Compare what a reader must estimate, which assumptions are required, and how legible each is at the intended size. Inspect the best alternatives with the actual data. Select the simplest encoding that reveals the material relationship. A table or concise passage can win.

Use the table as examples. Search beyond it when the baseline hides an important relationship or the source has a different structure. For example, a concentration curve needs cumulative shares on a common basis; a control chart needs ordered process observations and defensible control limits; a decision tree needs defensible branches and inputs before assigning expected values. Verify unfamiliar constructions from an authoritative method source when needed. Compare the leading candidate with the baseline on actual data at final display size. Keep the richer form only when the reader can recover an additional decision-relevant fact reliably. Stop once that comparison is resolved.

| Reader's question | Candidate exhibits | Evidence test |
| --- | --- | --- |
| What explains the change between two totals? | Waterfall, contribution bars, endpoint dumbbell | Use a bridge only for additive signed effects with a common basis. Reconcile opening + effects = closing. Label a known residual; use endpoints if attribution is missing. |
| Which groups lead, or switched rank? | Ordered dots, dumbbells, slopegraph, bar-table | Pair the same entities. Show magnitude as well as rank where economically relevant. Use small multiples if lines cross densely. |
| Where did mix shift, or how does cost stack by volume? | Aligned share bars, small multiples, mosaic/Marimekko, cost/efficiency curve | Reconcile shares within each group. Variable width requires meaningful group totals or volumes; supply totals and direct labels. |
| Where is a threshold or exposure? | Break-even curve, sensitivity heatmap, tornado | Disclose the formula, baseline, tested ranges and held-constant inputs. Mark illustrative scenarios. Check both sides of the crossover. |
| How dispersed or uncertain are outcomes? | Strip plot, box plot, interval plot | Use underlying observations or published interval bounds. Identify interval meaning and sample sizes. Preserve outliers and missingness. |
| Where do people or funds move? | Cohort heatmap, stage bars, alluvial/Sankey | Flows require observed links; stage totals alone cannot identify transitions. For cohorts, align age and distinguish immature cells. |
| What explains a qualitative difference or shift? | Case-by-theme evidence matrix, from–to shift table, annotated process map, inline-verdict scorecard | Cite observations at the cell or exhibit. Distinguish absence of evidence from observed absence. Avoid converting anecdotes to prevalence. |

Test the headline against the marks alone. “Pricing improved cash” needs evidence connecting both; two parallel time series establish co-movement. Every number named in the headline must appear in the exhibit or its direct derivation, and highlight only what the headline names—keep everything else neutral. If grouping exhibits, give each a different question such as magnitude, distribution and decision implication. Vary exhibit forms across a report rather than repeating one chart type mechanically. Use common scales when comparing panels, zero for bar lengths, and clear boundaries between actuals and scenarios. Show the denominator beside a rate, units near the marks, and the basis/formula beside any modeled estimate (showing driver ranges or sensitivity when three or more inputs drive a key estimate, and avoiding standalone exhibits for a single step of arithmetic). Name what every number measures; prefer spelled-out units in prose (*percentage points*, *N times*, *compared with*) and shorthand (*pp*, *Nx*, *vs.*) in labels. Direct-label a hinge point or exception, or use numbered callout marks / dashed outlines when pointing at a specific subset. Encode meaning redundantly for grayscale. Place a source immediately beneath every exhibit with issuer or author, period, document and page/table or URL. Identify own calculations and material assumptions there. Never fabricate precision, causal attribution, or a missing component to make a chart work.

## Apply the local exhibit guides

Read [Choose an exhibit](references/chart-selection.md) when selecting charts. For a financial comparison also apply [Financial exhibit notation](references/financial-notation.md) before styling. Both guides travel with this skill and can be used offline.

## External editorial references

Use the [Financial Times Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md) when the comparison remains ambiguous. Name the relationship first, explore a mark suited to it, then compare against the simplest candidate at final size. A rank change and a widening absolute gap can justify different exhibits from the same table.

For finance comparisons, consult the [International Business Communication Standards](https://www.ibcs.com/standards/). Keep actual, plan and forecast distinguishable across pages and in grayscale. Label scenario boundaries, units and whether a variance helps or hurts the business. A positive expense variance may be adverse. Preserve client conventions when they communicate these distinctions clearly.
