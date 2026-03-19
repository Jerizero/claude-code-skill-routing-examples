# Interaction Design for Data

How users explore, navigate, and engage with data visualizations.

---

## Exploratory vs. Explanatory

**Know which you're building before writing any code.**

| Mode | Reader's role | Designer's job | Interaction model |
|---|---|---|---|
| **Exploratory** | Analyst finding their own insights | Provide tools: brush, filter, sort, zoom | User-driven discovery |
| **Explanatory** | Audience receiving your insight | Guide: scrollytelling, sequential reveal, annotation | Author-driven narrative |

### Decision Rule

- "I know the insight and want to communicate it" → **Explanatory** (NARRATIVE.md + this file's scrollytelling section)
- "The user needs to find their own insights" → **Exploratory** (this file's dashboard interaction section)
- "Both" → **Overview is explanatory, detail is exploratory.** KPI cards + declarative titles (explanatory) above interactive charts (exploratory).

---

## Scrollytelling Pattern

Sticky visualization + scrolling text steps. The dominant pattern for data journalism (NYT, Pudding, Reuters Graphics).

### Architecture

```
Container (relative)
├── Sticky viz panel (position: sticky, top: 0)
│   └── Chart (updates on step change)
└── Scroll steps (each step = one viewport height)
    ├── Step 1: "In 2019, prices were stable..."
    ├── Step 2: "Then the pandemic hit..."
    ├── Step 3: "Recovery was uneven..."
    └── Step N: Final insight
```

**Implementation**: Use Intersection Observer on each step container. When a step enters the viewport, trigger the corresponding chart state transition.

### Rules

| Rule | Why |
|---|---|
| **Max 7-10 steps** | Beyond 10, reader fatigue kills engagement |
| **Each step changes ONE thing** | Multiple changes per step = lost reader. Add one series, highlight one region, zoom to one period. |
| **Text steps are short** | 2-3 sentences max. The chart is the content, text is the guide. |
| **First step = full context** | Show the complete picture before zooming in. Shneiderman: overview first. |
| **Last step = the argument** | End with the declarative statement. "This is what this means." |
| **Backward scrolling works** | Steps must be reversible. Don't use one-way animations. |

### Mobile Adaptation

- **Stacked, not side-by-side.** Sticky viz on top (40-50vh), text below.
- **Reduce step count.** Mobile readers scroll faster and abandon sooner. Cut to 5-7 steps.
- **Larger touch targets.** If any step has interaction, ensure 44px minimum.

### Accessibility

- **"View all steps" button.** For users who can't scroll or use screen readers, provide a linearized view.
- **`aria-live="polite"`** on the chart region. When the chart updates, announce the new state.
- **Step indicators.** Show "Step 3 of 7" so the reader knows their position.

---

## Dashboard Interaction Patterns

### Core Interactions

| Pattern | What It Does | When to Use |
|---|---|---|
| **Brushing / Linking** | Select data in one chart, highlight same data in all others | Multi-chart dashboards showing same entities |
| **Filter** | Reduce displayed data by criteria | >20 data points, or data has clear categories |
| **Drill-down** | Click summary to see detail | Hierarchical data (country → state → city) |
| **Tooltip** | Show exact values on hover | Every chart (but NEVER as the only way to read values) |
| **Zoom + Pan** | Navigate dense visualizations | Scatter plots, maps, timelines with long ranges |
| **Time range selector** | Adjust temporal window | Any time series dashboard |

### Interaction Anti-Patterns

| Anti-Pattern | Why It Fails | Fix |
|---|---|---|
| **Entry animation blocking data** | User waits 2s to see data they came for | Show data instantly, animate transitions only |
| **Tooltip as only value reader** | Mobile users can't hover. Screen readers can't hover. | Always show key values in labels; tooltip for supplementary detail |
| **Filter resets other filters** | User selects 3 filters, the 4th wipes previous selections | Filters are additive. Clear requires explicit action. |
| **Drill-down with no breadcrumb** | User gets lost in the hierarchy | Always show: Country > State > [City] with clickable parents |
| **Hover effects on mobile** | No hover on touch devices | Use tap-to-reveal on mobile, hover on desktop |
| **Chart animation on load** | Bars growing, lines drawing — delays comprehension | Static display on load. Animate only on state transitions. |

### Cross-Filtering Protocol

When implementing brushing/linking across multiple charts:

1. **Selection source** is highlighted (blue fill, increased opacity)
2. **Linked charts** highlight matching data, dim non-matching to 20% opacity
3. **Click to lock** selection (not just hover — hover is preview, click is commit)
4. **Click empty space** to clear selection
5. **Selection count** shown: "23 of 150 items selected"

---

## Progressive Disclosure (Shneiderman's Mantra)

**Overview first, zoom and filter, then details on demand.**

### Three-Level Architecture

| Level | What the user sees | Interaction |
|---|---|---|
| **Overview** | KPI cards, summary chart, key numbers | Scan in 5 seconds |
| **Zoom / Filter** | Filtered charts, time range, category selection | Click/filter to focus |
| **Details on Demand** | Individual data points, tooltips, detail panels | Hover/click for specifics |

### Reachability Rule

**Every data point must be reachable in 3 clicks or fewer.**

- Click 1: Navigate to the relevant dashboard section
- Click 2: Filter or select the category of interest
- Click 3: Access the individual data point detail

If it takes 4+ clicks, the information architecture is too deep. Flatten it.

---

## Animation for Data

### Acceptable Animation

| Use Case | Duration | Easing |
|---|---|---|
| **State transition** (filter change, new data) | 300-500ms | ease-out |
| **Entering data points** (new data arriving) | 200-300ms | ease-out |
| **Drawing attention** (pulse on anomaly) | 1000ms, 1-2 cycles | ease-in-out |
| **Reordering** (sort change in bar chart) | 500-700ms | ease-in-out |
| **Axis rescaling** | 400ms | ease-out |

### Never Animate

| Anti-Pattern | Why |
|---|---|
| **Entry animation on page load** | Delays time-to-insight. User came for data, not a show. |
| **Gratuitous type transitions** (bar → pie → line) | Disorienting. Chart type shouldn't change without user action. |
| **Looping animation on static data** | Distracting. If data isn't changing, nothing should move. |
| **Staggered bar animation** | Each bar appearing one-by-one. Adds 2-3 seconds of waiting for no insight. |
| **Number counting up** | "Revenue: $0... $10k... $25k... $45k" — just show $45k. |

### Duration Rules

| Data change magnitude | Duration |
|---|---|
| Small (filter adds/removes few points) | 200-300ms |
| Medium (time range shift, new category) | 300-500ms |
| Large (complete data replacement) | 0ms — just swap. No animation for total replacement. |

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

**Always respect `prefers-reduced-motion`.** All animation durations go to near-zero. The state change still happens — just instantly.

---

## Accessibility for Interactive Visualizations

### Non-Negotiable Requirements

| Requirement | Implementation |
|---|---|
| **Keyboard navigation** | Tab between interactive elements. Arrow keys within a chart (move between data points). Enter to select. Escape to deselect. |
| **Screen reader announcements** | `aria-live="polite"` region announces chart state changes. "Filtered to 23 results in North region." |
| **Data table alternative** | Every interactive chart has a "View as table" toggle. The table is the canonical accessible form. |
| **Focus indicators** | Visible focus ring on all interactive chart elements (points, bars, filters). Never `outline: none` without replacement. |
| **`aria-label`** on chart container | "Interactive bar chart showing revenue by region. Use arrow keys to navigate bars." |

### Filter Accessibility

- Filter controls: standard form elements (`<select>`, `<input>`, checkboxes) — not custom divs.
- Active filters announced: `aria-live` region with "Filters active: Region: North, Year: 2025"
- Clear all button: always visible when filters are active.

### Touch Interaction

| Desktop | Mobile Equivalent |
|---|---|
| Hover to preview | Tap to reveal (same as click) |
| Click to select | Tap to select |
| Drag to brush | Two-finger drag, or use range input controls |
| Right-click context | Long press, or provide explicit menu button |
| Scroll to zoom | Pinch to zoom (but be careful not to hijack page scroll) |

**Rule**: Never hijack the page scroll for chart zoom. Use an explicit zoom control or require a modifier key (Ctrl+scroll).
