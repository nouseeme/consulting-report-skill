# Choose an exhibit from the reader's question

Use this original field guide before drawing the first chart. Start from the message—not the table shape—using Gene Zelazny's five comparison types (*Say It With Charts*), then test the baseline and the best alternative with the actual values. For each candidate record what a reader could conclude incorrectly. Select the exhibit that supports the headline at its final size.

## Start from the message (Zelazny's five comparisons)

- **Component** (*share of, percentage of, accounts for*): stacked or aligned 100% bars; avoid pies with many slices.
- **Item** (*largest, ranks above, higher than*): sorted horizontal bars or ordered dots.
- **Time series** (*grew, fell, trend since*): line chart for many periods, vertical columns for a few periods.
- **Frequency** (*distribution, range, concentration*): histogram, strip plot, or box plot.
- **Correlation** (*moves with, scales with, trades off against*): scatterplot or paired bars.

## Explore stronger encodings when the data justify it

| Reader needs to see | Starting point | Explore when the data justify it | Check before publishing |
| --- | --- | --- | --- |
| Biggest or smallest category | Sorted bars or dots | Paired dots or dumbbell for before/after change; **bar-table** when comparing a few items across several measures and magnitude matters | Preserve a meaningful natural order when ranking would obscure it. State how ties and missing values are handled. |
| Difference from a target | Signed bars around zero | Bullet chart when actual, target and defensible ranges are available | Distinguish a missed target from a negative level. |
| Change through time | Line with actual dates | Small multiples for several series, slopegraph for two comparable endpoints | Show gaps. Match reporting calendars and flag definition changes. |
| How individual cases vary | Dot strip | Box plot for distributions or interval plot for estimates | Label sample sizes and interval meaning. A confidence interval and a range of observations answer different questions. |
| Relationship between measures | Scatterplot | Facets by segment when aggregation conceals structure | Pair observations at the same grain. Label outliers and avoid causal claims from correlation. |
| Share of a whole | Aligned share bars | Variable-width columns (Marimekko) when both group size and composition matter | Confirm denominators and category coverage. Show totals when a change in total size matters. |
| Where the total is concentrated, or unit cost by volume | Ranked contributions | Cumulative share curve; **cost / efficiency curve** (variable bar width = volume or capacity, height = unit cost or return) | Define the denominator and unit basis. Negative offsets can make a cumulative percentage misleading. |
| What moved between states | Transition table | Flow diagram for measured origin–destination pairs; **from–to shift table** for structured before/after operating changes | Check inflows, outflows and residuals. Two sets of totals cannot identify who moved where. |
| How options or units score on multiple criteria | Comparison table | Heatmap for many items × measures; scorecard with an **inline verdict column** (status + short reason on each row) | Keep criteria explicit and verdicts aligned to rows so readers do not scan back and forth. |
| Where a difference occurs | Ranked regional dots | Map when proximity or a boundary matters | Normalize for exposure where relevant. Show missing regions distinctly from zero. |

**Worked choice.** Illustrative contribution rises from 100 to 108. Verified effects of price +12, volume −7 and mix +3 reconcile to +8. A waterfall answers how the business reached 108. Sorted signed bars better answer which intervention has the largest effect. With only the endpoints available, use paired dots or a two-row table and leave attribution open.

**Pairing and focusing exhibits.** A national average can support a statement about the overall level. Place regional distributions beside it only if they test a second claim about variation. When a takeaway concerns only a specific subset of bars or periods, point at it directly with a dashed outline or numbered callout marks matched to concise annotations instead of summarizing the whole chart. Reuse units, dates and color meanings, and place a source below each exhibit.

Further reading and rights: [FT Visual Vocabulary and its asset-specific licence notice](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md#licence). This guide contains original examples and links to the FT catalog.
