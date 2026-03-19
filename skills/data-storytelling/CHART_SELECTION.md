# Chart Selection & Encoding

Choose charts by analytical task, not by data shape. Encode data using the perceptual hierarchy.

---

## Munzner What-Why-How Framework

**Never start by picking a chart type.** Start here:

| Step | Question | Example |
|---|---|---|
| **What** (data) | What type of data do you have? | 3 years of monthly revenue by region |
| **Why** (task) | What comparison does the reader need to make? | "Which region grew fastest?" |
| **How** (idiom) | Which visual encoding best serves that comparison? | Slope chart (emphasizes rate of change) |

**Anti-pattern**: "I have time series data, so I'll use a line chart." That skips the WHY. A line chart shows trends. If the task is ranking, use a bar chart on the final values. If the task is part-of-whole, use a stacked area. Same data, different task, different chart.

---

## FT Visual Vocabulary

Choose chart type by the analytical task you're performing.

### Deviation

Show how values differ from a baseline, reference, or each other.

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Diverging bar** | Positive/negative from zero or target | More than 15 categories |
| **Surplus/deficit line** | Time series above/below threshold | Multiple thresholds |
| **Spine chart** | Two opposing metrics (like/dislike) | More than 2 metrics |

### Correlation

Show relationship between 2+ variables.

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Scatter plot** | Two continuous variables, <500 points | Overplotting (>500 points without jitter/hex) |
| **Connected scatter** | Two variables changing over time | Time isn't meaningful |
| **Bubble chart** | Three variables (x, y, size) | Size differences < 2x (imperceptible) |
| **Heatmap** | Two categorical axes, intensity as color | Precise value comparison needed |

### Ranking

Show position in an ordered list.

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Horizontal bar** | Ordered comparison of 5-30 items | Fewer than 5 (overkill) |
| **Slope chart** | Change in rank between two time points | More than 10 items (spaghetti) |
| **Bump chart** | Rank changes over multiple time points | More than 8 items |
| **Lollipop chart** | Same as horizontal bar, less ink | When precision matters (bar endpoint is clearer) |

### Distribution

Show the spread, shape, and outliers of data.

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Histogram** | Single variable distribution | Comparing 3+ distributions |
| **Box plot** | Compare distributions across categories | Audience unfamiliar with box plots |
| **Violin plot** | Distribution shape comparison | Fewer than 3 categories |
| **Density plot** | Smooth distribution shape | Multimodal with small sample |
| **Beeswarm / strip** | Show individual data points in distribution | >500 points |

### Change Over Time

Show temporal trends, patterns, and cycles.

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Line chart** | Continuous trend, 1-4 series | >4 series (use small multiples) |
| **Area chart** | Volume/magnitude over time | Comparing exact values (areas mislead) |
| **Stacked area** | Part-of-whole changing over time | More than 5 categories |
| **Bar chart (vertical)** | Discrete time periods (months, years) | Continuous data (use line) |
| **Sparkline** | Inline trend context (in KPI card or table) | When precise values matter |

### Part-to-Whole

Show how components sum to a total.

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Stacked bar** | Components across categories | >6 components |
| **Donut/pie** | 2-5 parts, approximate proportions | >5 parts, or precise comparison needed |
| **Treemap** | Hierarchical part-of-whole, 10-50 items | Precise comparison (rectangles hard to compare) |
| **Waterfall** | Sequential additions/subtractions to a total | Non-sequential components |
| **Marimekko** | Part-of-whole with varying totals | Audience unfamiliar with the form |

### Magnitude

Show size comparisons (not ordered like ranking — magnitude emphasizes scale).

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Bar chart** | Comparing magnitudes across categories | >20 categories (go horizontal) |
| **Paired bar** | Side-by-side comparison of two metrics | >2 metrics |
| **Proportional symbol** | Geographic or categorical size comparison | Precise comparison needed |
| **Isotype** | Making large numbers tangible (1 icon = 1000) | Precision matters |
| **Dumbbell chart** | Gap between two values per category | >15 categories |

### Spatial

Show geographic patterns.

| Chart Type | Best For | Avoid When |
|---|---|---|
| **Choropleth** | Rate/per-capita data by region | Absolute values (large regions dominate) |
| **Proportional symbol map** | Absolute values by location | Dense overlapping points |
| **Dot density** | Distribution patterns across geography | Precise values needed |
| **Flow map** | Movement between locations | >10 flows (visual chaos) |

---

## Franconeri Encoding Hierarchy

Channels ranked by perceptual accuracy. **Always use the highest-ranked channel available for your primary comparison.**

| Rank | Channel | Perception Error | Best For | Decision Rule |
|---|---|---|---|---|
| 1 | **Position (common scale)** | ~1-3% | Comparing exact values | Default. Use unless you have a reason not to. |
| 2 | **Length** | ~5-8% | Magnitude comparison | Bar charts. Always start at zero. |
| 3 | **Angle / Slope** | ~10-15% | Rate of change, trend direction | Line chart slopes. Not for precise comparison. |
| 4 | **Area** | ~15-25% | Approximate size comparison | Bubble charts, treemaps. Never for precise values. |
| 5 | **Color intensity** | ~25-40% | Density, heatmaps, sequential data | Supplement with labels if precision matters. |
| 6 | **Color hue** | Categorical only | Category membership (no magnitude) | Max 6 distinct hues. NOT for ordered data. |
| 7 | **Shape** | Categorical only | Category in scatter plots | Max 4-5 shapes. Hard to distinguish beyond that. |

### Application Rules

- **Primary comparison** → Rank 1-2 channel (position or length)
- **Secondary comparison** → Rank 3-4 channel (angle, area)
- **Category membership** → Rank 6-7 channel (hue, shape)
- **Never encode the primary insight in a low-rank channel.** If the key comparison is between magnitudes, use position (bar chart), not area (bubble chart).

---

## Working Memory Constraints

The reader's visual working memory limits what they can process simultaneously.

| Constraint | Limit | Implication |
|---|---|---|
| **Series per line chart** | Max 4 | Beyond 4, use small multiples |
| **Categorical colors** | Max 6 | Beyond 6, group or use sequential |
| **Variables per scatter** | Max 4 (x, y, size, color) | Beyond 4, split into multiple charts |
| **Items in a comparison** | Max 7 | Beyond 7, rank and show top N |
| **Annotations per chart** | Max 3-4 | Beyond 4, progressive disclosure |

### The "One Comparison" Rule

**Every effective chart makes exactly ONE comparison.** If you're trying to show two comparisons in one chart, you probably need two charts.

| One Chart | Two Charts |
|---|---|
| "Revenue grew over time" | "Revenue grew over time" AND "East region grew fastest" |
| "Crime correlates with density" | "Crime correlates with density" AND "The effect is stronger in winter" |

Test: Can you describe the chart's message in one sentence without "and"? If not, split.

---

## Cairo: No Bad Chart Types

Every chart type has legitimate uses AND common misuses.

| Chart Type | Legitimate Use | Common Misuse |
|---|---|---|
| **Pie chart** | 2-5 parts, approximate proportions, familiar audience | 8+ slices, precise comparison, 3D explosion |
| **Dual y-axis** | Two metrics with established relationship and clear labeling | Implying correlation, mismatched scales to exaggerate |
| **Stacked bar** | Part-of-whole across categories | Comparing middle segments (only top and bottom are readable) |
| **Area chart** | Emphasizing volume/magnitude | Comparing exact values (use line instead) |
| **3D chart** | **NEVER** | Always distorts perception. No legitimate use case. |
| **Donut chart** | Same as pie, with KPI in center hole | Too many slices, comparing between multiple donuts |

---

## Extended Chart Selection

Charts beyond the basics, for specific analytical needs.

| Chart | When to Reach for It |
|---|---|
| **Slope chart** | Comparing exactly 2 time points across multiple items |
| **Bump chart** | Ranking changes over 3-8 time points, <10 items |
| **Horizontal bar** | Any ranking of 10+ items (labels are readable) |
| **Dumbbell chart** | Showing gap between two values per category |
| **Violin plot** | Comparing distribution shapes across 3+ groups |
| **Connected scatter** | Two related variables both changing over time |
| **Confidence band** | Forecast or estimate with uncertainty range |
| **Marimekko** | Part-of-whole where the totals also vary |
| **Treemap** | Hierarchical part-of-whole with 10-50 leaf nodes |
| **Waterfall** | Sequential additions and subtractions leading to a total |

---

## Integration Note

**This file chooses the chart. `frontend-ui/DATA_DISPLAY.md` implements it.**

- Chart type selected here by analytical task and encoding hierarchy
- Tufte rules, color tokens, axis styling, a11y in DATA_DISPLAY.md
- Narrative layer (titles, annotations) in NARRATIVE.md
- Honesty verification in HONESTY.md
