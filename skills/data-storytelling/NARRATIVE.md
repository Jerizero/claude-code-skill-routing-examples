# Narrative & Annotation

The communication layer between data and understanding.

---

## Declarative Titles

**The title IS the insight.** Not a description of the chart — a statement of the finding.

### Title Type Decision Table

| Context | Title Type | Example |
|---|---|---|
| News article, report, dashboard KPI | **Declarative** (states the finding) | "Rent increases outpace wage growth for the 8th consecutive quarter" |
| Exploratory tool, analyst dashboard | **Descriptive** (states the topic) | "Rent vs. wage growth, 2018-2026" |
| Engaging the reader to explore | **Question** (poses what the data answers) | "Are wages keeping up with rent?" |
| Academic, technical audience | **Descriptive** with detailed subtitle | "Quarterly rent-to-wage ratio by metro area" |

**Default to declarative.** When in doubt, the title should tell the reader what to conclude.

### Economist/FT Title Structure

Every chart gets three text layers:

| Layer | Purpose | Style |
|---|---|---|
| **Title** (required) | The finding / argument | `text-base font-semibold text-gray-900` |
| **Subtitle** (required) | Context, units, time range | `text-sm text-gray-500 mt-0.5` |
| **Source** (required) | Data provenance | `text-xs text-gray-400 mt-4` — bottom of chart |

```
Title:    "Remote work adoption plateaued after 2023"
Subtitle: "Share of US workers fully remote, monthly, Jan 2020 - Dec 2025"
Source:   "Source: Bureau of Labor Statistics, Current Population Survey"
```

### Title Anti-Patterns

| Bad | Why | Good |
|---|---|---|
| "Figure 3: Data" | Says nothing | "Flight prices dropped 23% on Tuesdays" |
| "Revenue Over Time" | Describes the axes, not the insight | "Revenue recovered to pre-pandemic levels in Q3" |
| "Chart showing correlation" | Meta-description | "Higher density neighborhoods have 3x more violations" |
| No title at all | Reader must decode the entire chart | Always. Have. A. Title. |

---

## Annotation Techniques

Annotations bridge the gap between what the chart SHOWS and what the reader should UNDERSTAND.

### Annotation Types (Ranked by Impact)

| Technique | When to Use | Max Per Chart |
|---|---|---|
| **Inflection-point label** | Mark the moment things changed ("Lockdown begins") | 2-3 |
| **Reference line** | Show a threshold, target, or average (dashed, labeled) | 1-2 |
| **Shaded region** | Highlight a time period or range ("Recession") | 1 |
| **Callout box** | Explain an anomaly or outlier | 1-2 |
| **Direct series label** | Label lines/bars directly instead of using a legend | Always preferred over legends |
| **Data point label** | Show the exact value at key points | 2-4 max |

### Working Memory Rule

**Maximum 3-4 annotations per chart.** (Cowan's k = 4 +/- 1 for visual working memory.)

More than 4 annotations → the chart becomes a wall of text. Split into multiple charts or use progressive disclosure (tooltip for secondary details).

### The Curse-of-Knowledge Test

After annotating, show the chart to someone who doesn't know the data. Ask: "What is this chart telling you?" If they can't answer in 10 seconds, you need more/better annotation — not more data.

### Annotation Placement Rules

- **Labels on the data, not in a legend.** Legends require the reader to look back and forth. Label each series directly at its endpoint or at the point of maximum separation.
- **Annotations near the relevant data point.** A callout box in the corner explaining a spike in the middle is a failed annotation.
- **Leader lines** when labels would overlap data. Thin (0.5-1px), gray, with a small gap between line end and data point.
- **Consistent side.** If labeling multiple series, put all labels on the same side (right end of lines, top of bars).

---

## Narrative Arc

### 3-Act Structure for Data Stories

| Act | Purpose | Chart Technique |
|---|---|---|
| **Setup** (baseline) | Establish what's normal | Show historical context, averages, expectations |
| **Confrontation** (anomaly) | Reveal what changed | Highlight the divergence, annotate the inflection point |
| **Resolution** (action) | What should happen next | Show trajectory, comparison to targets, call to action |

Not every chart needs all three acts. A single-insight chart may only need Act 2 (the anomaly). But multi-chart stories should follow this sequence.

### Sequencing Rules

| Pattern | When to Use |
|---|---|
| **Overview -> Detail** | Dashboard: KPI summary -> drill-down charts |
| **Familiar -> Unfamiliar** | Start with known context, introduce new data |
| **Simple -> Complex** | Single variable -> multivariate |
| **Chronological** | When time is the primary dimension |
| **Contrast -> Synthesis** | Show two opposing views, then reconcile |

### NYT "3 Key Takeaways" Rule

For any multi-chart story or dashboard, the reader should be able to extract exactly 3 takeaways. If they can't:
- **More than 3**: You're showing too much. Cut or split.
- **Fewer than 3**: You don't have enough insight to justify a story. Simplify to a single chart.

---

## Strategic Color as Narrative

### The ONE Series Rule

**Highlight exactly ONE series. Gray everything else.**

```
Primary series:   fill-blue-500 / stroke-blue-500 (full opacity)
All other series: fill-gray-300 / stroke-gray-300 (30% opacity)
```

This creates an instant focal point. The reader's eye goes to the colored series without needing a legend, bold label, or annotation.

### Sequential Reveal

In scrollytelling or multi-step dashboards, introduce color progressively:
1. Step 1: All gray
2. Step 2: One series colored
3. Step 3: Second series colored
4. Step 4: Comparison visible

Never start with all colors — the reader has no hierarchy.

### Color Consistency Across Story

**Same data = same color, every chart.** If "Revenue" is blue in chart 1, it's blue in chart 7. Breaking color consistency forces the reader to re-learn the mapping.

### Color Anti-Patterns

| Anti-Pattern | Why It Fails | Fix |
|---|---|---|
| Rainbow palette (all series different vivid colors) | No hierarchy, no focal point | ONE highlight color, rest gray |
| Color with no meaning | Decorative, wastes a perception channel | Every color must encode data |
| Red/green for good/bad without icon | 8% of men are colorblind | Pair color with shape or icon |
| Changing color meaning between charts | Breaks learned association | Lock color-to-data mapping |

---

## "Show AND Tell" (Cairo's Rule)

**Every visualization ships with three components:**
1. **Title** (the insight)
2. **Annotation** (the context)
3. **Source** (the provenance)

Missing any one = incomplete visualization.

### Annotation Density by Audience

| Audience | Density | Example |
|---|---|---|
| **General public** | Dense — explain everything. Assume no domain knowledge. | NYT graphics: every inflection annotated, plain-language callouts |
| **Domain expert** | Sparse — label key points only. They'll read the axes. | Academic paper figure: minimal annotation, detailed caption |
| **Executive** | One KPI + one sentence. They have 5 seconds. | "Revenue: $4.2M (+12% QoQ)" + one trend line |

Match density to audience. Over-annotating for experts is patronizing. Under-annotating for general audiences is excluding.

---

## Small Multiples

Small multiples are the most underused powerful technique in data visualization.

### Rules (Non-Negotiable)

| Rule | Why |
|---|---|
| **SAME scale on all panels** | Different scales make comparison impossible — the entire point of small multiples |
| **SAME axis range on all panels** | Even if some panels have empty space — consistency > compactness |
| **Labels on first panel only** | Repeat only if panels are far apart (2+ rows between first and current) |
| **2-4 columns** | More than 4 columns and individual panels become too small to read |
| **Max 16 panels** | Beyond 16, small multiples lose their advantage. Use a different technique. |
| **Highlight the focal panel** | If one panel is the story, give it a colored border or background tint. Others stay neutral. |

### When to Use Small Multiples

- Comparing the SAME metric across MANY categories (countries, products, time periods)
- When overlay would create spaghetti (> 4 lines on one chart)
- When the PATTERN matters more than exact values (e.g., "which regions have similar trends?")

### When NOT to Use

- When exact comparison between two specific series matters (use overlay instead)
- When you have < 3 categories (just label them on one chart)
- When panel size would be too small for the data density

---

## Publishing Checklist (Pre-Ship)

Before any data visualization goes live:

- [ ] **Title is declarative** — states the finding, not the topic
- [ ] **Subtitle provides context** — units, time range, geography
- [ ] **Source is cited** — data provenance at bottom
- [ ] **Annotations explain anomalies** — no unexplained spikes or drops
- [ ] **Max 3-4 annotations** — working memory respected
- [ ] **Color has meaning** — no decorative rainbow
- [ ] **One focal series** — not everything competing for attention
- [ ] **Audience-appropriate density** — not over/under-annotated for the reader
