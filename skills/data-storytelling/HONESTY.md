# Honesty & Truthfulness

Data visualizations are arguments. Arguments can mislead. This file is your pre-publish integrity checklist.

---

## Cairo's 5 Truthfulness Principles

1. **Don't hide relevant data.** Showing only the data that supports your argument while omitting contradicting data is lying with a chart.
2. **Don't decontextualize.** A number without context is meaningless or misleading. Always show: comparison (vs what?), scale (how much?), time range (since when?).
3. **Don't distort the visual form.** The visual representation must be proportional to the data. A bar twice as tall must represent a value twice as large.
4. **Don't decorate in ways that bias interpretation.** Illustrations, icons, and embellishments create emotional framing that the data may not support.
5. **Don't cherry-pick.** Time range, categories, and baselines must be chosen for accuracy, not for narrative convenience.

---

## Axis Manipulation

### Bar Charts MUST Start at Zero

**No exceptions.** Bar charts encode magnitude using LENGTH (Franconeri Rank 2). A bar that starts at 50 and ends at 100 visually represents a full bar — but the actual difference is 50, not 100. This is the single most common chart lie.

| Chart Type | Zero Baseline | Why |
|---|---|---|
| **Bar chart** | MANDATORY | Encodes magnitude via length — truncation distorts proportion |
| **Line chart** | Recommended but optional | Encodes trend via slope — non-zero start can be honest with disclosure |
| **Scatter plot** | Not required | Encodes position — axes should fit data range |
| **Area chart** | MANDATORY | Encodes via area — same as bar chart logic |

### Non-Zero Baseline Disclosure (Line Charts)

If a line chart starts at non-zero (to show variation in a narrow range), you MUST:
1. Label the axis start clearly
2. Add a subtitle: "Note: Y-axis begins at [value] to show detail in variation"
3. Consider an inset showing the full-range context

### Time Axis Rules

| Rule | Why |
|---|---|
| **Equal intervals must be equal width** | Jan-Feb-Mar: equal. Jan-Mar-Dec: NOT equal width unless labeled. Irregular spacing creates false slopes. |
| **Missing data = gaps, not interpolation** | Drawing a line through a gap implies data exists. Show the gap with a dashed line or break. |
| **Label year transitions** | When crossing year boundaries, make the year visible. "Nov Dec Jan" is ambiguous without year context. |

### Aspect Ratio / Banking

The aspect ratio of a line chart changes the perceived slope. A 16:1 wide chart flattens dramatic changes. A 1:1 chart exaggerates them.

**Banking rule** (Cleveland): Adjust aspect ratio so the average slope of the data is approximately 45 degrees. This maximizes perception of slope changes.

**Practical rule**: Default to ~3:2 (width:height) for most line charts. Narrow (2:1+) only for long time series. Tall (1:1) only for data with very small variation.

---

## Cherry-Picking Detection

Before publishing, run these checks:

### Time Range

| Question | If Yes |
|---|---|
| Does a wider time range tell a different story? | Show the wider range, or explain why the narrow range is appropriate |
| Does the start date coincide with a peak/trough? | You may be starting at an outlier — check the trend before your start date |
| Does the range start at 2020? | Pandemic distortion. Consider pre-pandemic baseline or note the distortion |
| Did you cut off recent data that contradicts the trend? | Include it or disclose why it's excluded |

### Category Exclusion

| Question | If Yes |
|---|---|
| Are categories excluded without explanation? | Disclose exclusions and reason ("Excludes outliers > 3 SD") |
| Does including the excluded categories change the conclusion? | The exclusion is dishonest. Include them. |
| Are you showing "top 5" without saying so? | Always label: "Top 5 of 23 categories" |

### Baseline Selection

| Question | If Yes |
|---|---|
| Is the "before" period a deliberate low/high? | Choose a representative period, not a convenient one |
| Is "compared to 2020" a fair baseline? | Almost never — pandemic year. Use 2019 or 2018-2019 average. |
| Is "compared to last month" hiding a longer trend? | Show both: MoM and YoY |

---

## Uncertainty Visualization

If data has uncertainty, showing only the point estimate is dishonest.

### Technique Selection

| Technique | Best For | Audience |
|---|---|---|
| **Confidence band** (shaded area around line) | Time series forecasts, regression | General + technical |
| **Error bars** (whiskers on bar/point) | Discrete measurements with known error | Technical |
| **Violin plot** (distribution shape) | Comparing uncertainty across groups | Technical |
| **Forecast cone** (widening band into future) | Predictions with increasing uncertainty | General |
| **Gradient opacity** (darker = more certain) | Spatial data, heatmaps | General |
| **Ensemble spaghetti** (many thin lines) | Model comparison, scenario analysis | Expert only |

### Rules

- **Always label the confidence level.** "95% confidence interval" not just "confidence interval."
- **Band must be visually proportional to uncertainty.** A narrow band on highly uncertain data is dishonest.
- **Point estimate + uncertainty together.** Never show one without the other for forecasts.
- **"Forecast" label** on any projected/estimated data. Clear visual break between actual and forecast (e.g., dashed line).

### Anti-Pattern: Single Forecast Line

A forecast shown as a solid line with no uncertainty band implies precision that doesn't exist. **Every forecast needs a band, cone, or explicit uncertainty label.**

---

## Common Distortions Checklist

Run through this list before publishing any visualization:

| Distortion | How It Misleads | Detection |
|---|---|---|
| **Dual y-axis implying correlation** | Two unrelated metrics on same chart suggest relationship | Ask: "Would this correlation survive a proper statistical test?" |
| **3D effects** | Perspective distorts bar heights and pie slices | Never use 3D. Zero exceptions. |
| **Radius vs. area scaling** | Doubling the radius quadruples the visual area | Bubbles/circles must scale by AREA (radius = sqrt of value) |
| **Absolute vs. per-capita maps** | Populous regions always dominate in absolute terms | Use per-capita rates for choropleths, absolute for proportional symbols |
| **Cumulative vs. rate** | Cumulative always goes up — masks declining rates | Show the rate (new per day) alongside cumulative if needed |
| **Exploded pie** | Pulling out a slice distorts size perception | Never explode. If you need to highlight, use color. |
| **Misleading color scales** | Non-linear or asymmetric color breaks hide patterns | Equal interval breaks by default. Disclose if using quantile. |
| **Cherry-picked baseline** | Starting at a peak makes everything look like decline | See Cherry-Picking Detection above |
| **Interpolated gaps** | Drawing lines through missing data implies continuity | Show gaps or dashed lines with "no data" label |
| **Truncated axis** | Cutting the y-axis to exaggerate differences | Bar charts: always start at zero. Lines: disclose and annotate. |

---

## Lie Factor (Tufte)

```
Lie Factor = (Visual Effect Size) / (Data Effect Size)
```

- **Target**: 0.95 - 1.05 (visual proportional to data)
- **> 1.05**: Visual exaggerates the data change
- **< 0.95**: Visual understates the data change
- **> 2.0 or < 0.5**: Actively misleading — fix immediately

### How to Check

1. Measure the visual difference (e.g., bar A is 3x taller than bar B)
2. Measure the data difference (e.g., value A is 1.5x value B)
3. Lie Factor = 3 / 1.5 = 2.0 — the visual exaggerates by 2x

**Common cause**: Truncated y-axis. If bar A = 100 and bar B = 150, but y-axis starts at 90, bar B appears 5x taller (60px vs 10px visual height). Lie Factor = 5/1.5 = 3.3.

---

## Pre-Publish Honesty Checklist

Before any data visualization goes to an audience:

- [ ] **Axes honest?** Bars start at zero. Lines disclose non-zero start. Equal time intervals.
- [ ] **No cherry-picking?** Time range, categories, and baseline are representative, not convenient.
- [ ] **Uncertainty shown?** Forecasts have bands. Estimates have error bars. Nothing implies false precision.
- [ ] **Lie Factor ~1.0?** Visual proportions match data proportions.
- [ ] **No 3D?** Never. Not even "just for this one."
- [ ] **Area scaled correctly?** Circles/bubbles scale by area, not radius.
- [ ] **Context provided?** Comparison, scale, time range all present.
- [ ] **Missing data disclosed?** Gaps shown, not interpolated without disclosure.
- [ ] **Source cited?** Data provenance at bottom of every chart.
- [ ] **Would you defend this chart publicly?** If not, fix it.
