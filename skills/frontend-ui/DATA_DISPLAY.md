---
name: frontend-ui-data-display
description: Patterns for dashboards, tables, charts, search results, and data-heavy interfaces. Tufte-inspired data visualization with domain-specific examples.
---

# Data Display Patterns

## Context Override

Rules in this file are defaults, not laws. The parent [SKILL.md](SKILL.md) "Adapt to Project" section applies. Key override: "Comparison context is mandatory" doesn't mean every single number needs an inline comparison — context can come from surrounding UI visible without scrolling or interaction (filter state, section headers, adjacent metrics).

**Override does NOT apply to**: accessibility requirements for charts/tables, non-color indicators alongside color, empty state handling (never blank space).

---

## Dashboard Design

### Layout Rules
- **KPI strip at top**: 3-5 metric cards in a horizontal row. These are the first things users see and set context for everything below. [Serial Position: first items in a sequence are remembered best]
- **Primary visualization** gets the largest space (2/3 of content area).
- **Filters/controls** in a consistent location — top bar or sidebar. Pick one per app, never both.
- **Every metric links to a detail view.** Data without a path to action is decoration. [Progressive disclosure: summary -> detail on demand]

### KPI Metric Cards
```tsx
<div className="flex items-baseline gap-2">
  <span className="text-xs font-semibold text-slate-500 uppercase tracking-wide">
    Revenue
  </span>
</div>
<div className="text-2xl font-bold tabular-nums">$45,230</div>
<div className="flex items-center gap-1 text-sm">
  <TrendingUp className="w-3.5 h-3.5 text-emerald-600" />
  <span className="text-emerald-600 font-medium">+12%</span>
  <span className="text-slate-400">vs last month</span>
</div>
```

**Pattern**: Label (xs, muted, uppercase) -> Value (2xl, bold, tabular-nums) -> Trend (sm, colored + icon + comparison)

### Rules
- **Comparison context is mandatory.** A number alone is meaningless. Always show: vs. last period, vs. target, or vs. average. Anti-pattern: "Revenue: $45,230" with no context — is that good or bad?
- **Use `tabular-nums`** on all numeric values so digits maintain consistent widths and don't cause layout shift.
- **Trend indicator**: green + up-arrow = positive, red + down-arrow = negative. Pair color with icon (not color alone). [a11y]
- **Sparkline** (optional) adds temporal context without requiring a separate chart.

### Domain-Specific KPI Examples
- **Flight deals**: deals found | avg savings % | best deal score | searches remaining
- **Violation tracking**: total violations | critical count | risk score | next inspection date
- **Rental scouting**: listings found | avg price | price vs market % | best value score

### Premium KPI Card Patterns

**Subtle gradient background** (instead of flat white):
```tsx
<div className="bg-gradient-to-br from-white to-gray-50/80 border border-gray-100
                rounded-xl p-5 shadow-sm hover:shadow-md transition-shadow duration-200">
  <span className="text-xs font-semibold text-slate-500 uppercase tracking-wide">Revenue</span>
  <div className="text-2xl font-bold tabular-nums mt-1">$45,230</div>
  <div className="flex items-center gap-1 text-sm mt-1">
    <TrendingUp className="w-3.5 h-3.5 text-emerald-600" />
    <span className="text-emerald-600 font-semibold tabular-nums">+12.4%</span>
    <span className="text-slate-400">vs last month</span>
  </div>
</div>
```

**Trend indicators that feel alive** — subtle text-shadow creates a glow effect:
```tsx
// Positive trend with subtle color glow
<span className="text-emerald-600 font-semibold tabular-nums
                 [text-shadow:0_0_20px_rgba(16,185,129,0.15)]">
  +12.4%
</span>
```

**Dark mode variant**:
```tsx
<div className="dark:bg-gradient-to-br dark:from-gray-800 dark:to-gray-800/80
                dark:border-gray-700/50 dark:shadow-none">
```

### Dashboard Anti-Patterns
- **Everything is "important"** -> nothing stands out. Limit to 3-5 KPIs. If you have 12, you have 0.
- **Chart without context**: a line going up means nothing without axis labels, comparison, and time range.
- **Data without action**: every dashboard section should link to a detail view where the user can act.

### a11y
- Metric cards: `aria-label` describing the full meaning ("Revenue: $45,230, up 12% compared to last month")
- Trend colors always paired with icons or text (never color-only differentiation)

---

## Tables

### When to Use Tables
- Comparing multiple items across the **same attributes** (deals, listings, violations)
- Looking up specific values by identifier
- Sorting and filtering homogeneous data

**Don't use tables for**: narrative content, single-item detail views, trend visualization (use charts), or on mobile screens (transform to cards).

### Design Rules
- **Fixed header on scroll.** Always. Users need column context when scrolling through 50+ rows. [Spatial orientation]
- **Right-align numbers. Left-align text. Center short status badges.** Right-aligned numbers let decimal points align visually for quick comparison. [Scannability]
- **Zebra striping OR subtle horizontal dividers** — not both. Both together creates visual clutter.
- **Row hover highlight** for readability across wide tables. [Gestalt: continuity — helps eye track across columns]
- **Max 5-7 visible columns.** More -> "Columns" dropdown or expandable row detail. [Miller: chunking]
- **Sort**: click column header to sort, arrow shows direction. Default sort by most useful column (best deal score, highest risk — not database ID).
- **Empty table**: "No results found" + suggestion to adjust filters or create the first item. Never blank space.

### Responsive: Tables -> Cards on Mobile
Tables with 5+ columns break on mobile. Transform each row into a card:
```tsx
{/* Desktop: table */}
<div className="hidden md:block">
  <Table>...</Table>
</div>

{/* Mobile: card list */}
<div className="md:hidden space-y-3">
  {items.map(item => (
    <Card key={item.id}>
      <CardTitle>{item.primaryField}</CardTitle>
      <div className="grid grid-cols-2 gap-2 text-sm">
        <div><span className="text-slate-500">Price:</span> {item.price}</div>
        <div><span className="text-slate-500">Score:</span> {item.score}</div>
      </div>
    </Card>
  ))}
</div>
```

### a11y
- Use semantic HTML: `<table>`, `<thead>`, `<tbody>`, `<th>`, `<td>`
- Sortable headers: `aria-sort="ascending"` | `"descending"` | `"none"`
- Header cells: `scope="col"` on `<th>` elements
- Table purpose: `<caption>` or `aria-label` on `<table>` describing what data it contains

---

## Charts & Data Visualization

### Chart Type Selection

| You want to show... | Task (FT Vocabulary) | Use | Never use |
|---|---|---|---|
| Trend over time | Change Over Time | Line chart | Pie chart |
| Compare categories | Magnitude | Bar chart (horizontal if >5 categories) | Line chart for discrete items |
| Part of whole (2-5 parts) | Part-to-Whole | Donut chart | Pie with 8+ slices |
| Distribution | Distribution | Histogram | Bar chart for continuous data |
| Correlation between 2 variables | Correlation | Scatter plot | Dual-axis line chart |
| Rank order of items | Ranking | Horizontal bar, slope chart | Pie chart, vertical bar for 10+ items |
| Difference from baseline | Deviation | Diverging bar, surplus/deficit line | Standard bar chart without zero reference |
| Single KPI | — | Big number + trend arrow | A chart (overkill) |

For complex chart selection (multi-variable, unusual tasks), see [data-storytelling/CHART_SELECTION.md](../data-storytelling/CHART_SELECTION.md) for the full FT Visual Vocabulary and Munzner What-Why-How framework.

### Franconeri Encoding Hierarchy

Channels ranked by perceptual accuracy (Franconeri et al. 2021). **Use the highest-ranked channel for your primary comparison.**

| Rank | Channel | Perception Error | Use For |
|---|---|---|---|
| 1 | **Position (common scale)** | ~1-3% | Default. Dot plots, scatter, bar endpoints. |
| 2 | **Length** | ~5-8% | Bar charts. MUST start at zero. |
| 3 | **Angle / Slope** | ~10-15% | Line chart trends. Not for precise comparison. |
| 4 | **Area** | ~15-25% | Bubbles, treemaps. Approximate only. |
| 5 | **Color intensity** | ~25-40% | Heatmaps, density. Supplement with labels. |

**Decision rule**: If two encodings could work, pick the higher-ranked one. A bar chart (length, Rank 2) beats a bubble chart (area, Rank 4) for magnitude comparison.

For the full hierarchy with application rules, see [data-storytelling/CHART_SELECTION.md](../data-storytelling/CHART_SELECTION.md).

### Tufte's Rules (Distilled for Implementation)
1. **Maximize data-ink ratio**: Remove gridlines (or make them very faint), remove chart borders, remove backgrounds. Every pixel should represent data or essential structure — nothing decorative.
2. **Label directly on data**: Put labels on data points or series. Kill the legend unless 6+ series make direct labeling impractical. Legends require the user to look back and forth. [Cognitive load]
3. **Small multiples > complex charts**: 8 simple charts with one line each beat 1 chart with 8 overlapping colored lines. Same scale, same axes, different data slice.
4. **No chartjunk**: No 3D effects, no gradient fills on bars, no decorative icons in chart areas, no pattern fills, no unnecessary tick marks.

### Making Charts Beautiful (Without Violating Tufte)

Tufte says remove chartjunk. "Chartjunk" means decorative noise — NOT thoughtful aesthetics. Beautiful charts follow Tufte AND look polished:

**Color for data storytelling**:
- Highlight the ONE data point that matters: full opacity primary color
- Everything else: 20-30% opacity gray
- This creates instant focal point without legends or labels fighting for attention

**Subtle gridlines** (barely visible, not absent):
- `stroke: var(--gray-100)` at 0.5px — provides reading aid without visual noise
- Horizontal only (vertical gridlines rarely help)
- No border on the chart container

**Smooth line charts**:
- Use `curve: 'monotone'` (preserves data accuracy) or `'natural'` (smoothest)
- Line weight: 2px (1px looks fragile; 3px looks heavy)
- Area fill beneath: 5-10% opacity of line color — adds substance without clutter

**Axis typography**:
- Axis labels: `text-xs text-gray-400 tabular-nums` — present but not competing with data
- Chart title: `text-sm font-semibold` — the only prominent text element
- No axis title if the chart title or context makes units obvious

### Declarative Titles (Economist/FT Pattern)

**The title states the finding, not the topic.** Subtitle provides context.

| Bad Title | Good Title |
|---|---|
| "Revenue Over Time" | "Revenue recovered to pre-pandemic levels in Q3" |
| "Flight Prices by Day" | "Tuesday flights are 23% cheaper than weekend flights" |
| "Violations by Borough" | "Brooklyn accounts for 40% of all critical violations" |

**Structure** (every chart gets all three):
```tsx
<div>
  <h3 className="text-sm font-semibold text-gray-900">Revenue recovered to pre-pandemic levels in Q3</h3>
  <p className="text-xs text-gray-500 mt-0.5">Quarterly revenue in USD millions, 2019-2025</p>
  {/* ... chart ... */}
  <p className="text-xs text-gray-400 mt-4">Source: Internal financial reports</p>
</div>
```

For full annotation techniques, narrative sequencing, and audience-specific density rules, see [data-storytelling/NARRATIVE.md](../data-storytelling/NARRATIVE.md).

### Color for Data
- **Sequential data** (temperature, intensity): single hue, light to dark (e.g., blue-100 -> blue-800)
- **Categorical data** (types, groups): distinct hues, max 6 categories. Use a colorblind-safe palette: blue, orange, green, red, purple, brown. Avoid placing red and green adjacent.
- **Diverging data** (positive/negative, above/below average): two hues from a neutral center (red <- gray -> blue)

### Chart Anti-Patterns
- **3D charts**: distort perception of values. Always use 2D.
- **Dual y-axis**: implies correlation where none may exist. Use two separate charts instead.
- **Truncated y-axis**: starting at non-zero without clear indication is misleading.
- **Rainbow color schemes**: not meaningful, not accessible, not professional.

### a11y
- Never rely on color alone — use patterns, shapes, or labels alongside color
- SVG charts: include `<desc>` element with text summary of the data
- Provide a data table alternative view for screen reader users
- Ensure chart text meets 4.5:1 contrast ratio

### Data Communication Layer

This file covers chart **construction** (axes, colors, code, a11y). For the **communication** layer — how to tell a story WITH charts — see [data-storytelling/](../data-storytelling/SKILL.md): narrative titles, annotation techniques, chart selection by analytical task, scrollytelling, interaction design, and honesty/truthfulness rules.

---

## Search Results

### Pattern
```tsx
<div className="flex items-center justify-between mb-4">
  <p className="text-sm text-slate-600">
    <span className="font-semibold tabular-nums">247</span> results for
    <span className="font-medium">"Paris flights"</span>
  </p>
  <Select value={sortBy} onValueChange={setSortBy}>
    <SelectTrigger className="w-40"><SelectValue /></SelectTrigger>
    <SelectContent>
      <SelectItem value="relevance">Best Match</SelectItem>
      <SelectItem value="price-asc">Price: Low to High</SelectItem>
      <SelectItem value="price-desc">Price: High to Low</SelectItem>
    </SelectContent>
  </Select>
</div>
```

### Rules
- **Result count prominent**: "247 results for 'Paris flights'" — tells the user the scope immediately. [Nielsen H1: system status]
- **Sort control visible**, defaulted to most useful sort (relevance, best score — not alphabetical).
- **Result cards**: primary identifier bold -> 2-3 key attributes inline -> search term highlighted -> action button right-aligned.
- **Pagination or infinite scroll** with "Showing 1-20 of 247" context.

### Empty Results
- "No results for [query]" — restate their search term so they can verify
- Suggest actionable next steps: "Try broadening your filters" or "Check spelling"
- Show popular/recent items as fallback content
- **NEVER just blank space.** An empty search result with no guidance feels broken.

---

## Data Precision

Display decisions for numeric data — choose precision appropriate to the domain:

| Data Type | Precision Rule |
|---|---|
| Prices <$100 | 2 decimal places ($42.50) |
| Prices >$1,000 | No decimals ($1,250) |
| Percentages <10% | 1 decimal (3.2%) |
| Percentages >10% | No decimals (42%) |
| Dates <7 days old | Relative ("2 days ago") |
| Dates >7 days old | Absolute ("Jan 15, 2026") |
| Scores/ratings | Match domain scale (1-10, 1-5 stars). Don't mix scales within an app. |
| Currency | Always show symbol. Use locale-appropriate formatting (commas, periods). |

### Sanity Check Before Display
When showing calculated values (discounts, scores, rankings), verify they pass domain-specific reality checks before rendering. If a flight discount shows 70%, verify the calculation before displaying — it could be a bug (one-way vs round-trip comparison) or a genuine mistake fare. See GOTCHAS.md for detailed sanity check patterns.

---

## The 5 UI States (Every View Must Handle)

### 1. Empty State
- Illustration or relevant icon (not just text)
- Clear message explaining what this area will contain
- Primary CTA: "Create your first X" / "Run your first search"
- Anti-pattern: blank white space with no guidance

### 2. Loading State
- Skeleton screen matching the content layout structure
- Keep navigation and page chrome visible — never replace entire page with spinner
- For >5s operations: add descriptive text ("Loading deals..." / "Searching 103 destinations...")
- Use `animate-pulse` (Tailwind) for skeleton shimmer

### 3. Partial State
- Show what you have + loading indicator for what's still arriving
- Use for: paginated data, streaming results, multi-source aggregation
- The flight deals streaming search is a textbook partial state

### 4. Error State
- What happened (plain language, NOT error codes or stack traces)
- What the user can do about it (Retry button, "adjust filters", "contact support")
- Preserve all user input and filter selections
- Anti-pattern: "Something went wrong" with no next step and no preserved state

### 5. Ideal State
- The happy path with real data
- Design this first, but **ship only after states 1-4 are built.** If you skip the other states, the first user to encounter empty data or a network error sees a broken experience.
