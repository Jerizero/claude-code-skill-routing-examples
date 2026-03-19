---
name: data-storytelling
description: "Data communication expert system. Turns charts into arguments. Covers narrative titles, annotation, chart selection (FT Visual Vocabulary), encoding hierarchy (Franconeri), interaction design, scrollytelling, and honesty/truthfulness. Use AFTER choosing a chart type — this skill tells you how to COMMUNICATE with it, not how to BUILD it."
---

# Data Visualization Storytelling

## Design Philosophy

1. **Every chart argues something.** A visualization without an argument is a table with extra steps. State the insight BEFORE choosing the chart. (Cairo)
2. **Start with the reader's question, not the data.** What does the audience need to decide? Work backwards from decision to data to encoding. (Munzner)
3. **Attention is serial, not parallel.** Readers process ONE visual element at a time. Guide their eye with annotation, color, and sequence — don't dump everything at once. (Franconeri et al. 2021)
4. **Annotation is not optional.** The gap between what the chart shows and what the reader understands is bridged by titles, labels, and callouts. Every chart ships with all three. (FT/NYT standard)
5. **Simplicity is honesty.** Every decorative element, extra series, or clever encoding that doesn't serve the argument actively harms comprehension. Remove until it hurts, then add one thing back. (Knaflic)

---

## Priority Hierarchy

When principles conflict:

1. **Truthfulness** — Never distort, hide, or decontextualize data
2. **Clarity** — The insight must be understood in < 10 seconds
3. **Beauty** — Polish serves trust and engagement, never at the expense of 1 or 2

---

## Routing Table

| You need to... | Read this |
|---|---|
| Write titles, annotations, sequence a narrative, use color as story | [NARRATIVE.md](NARRATIVE.md) |
| Choose chart type by task, understand encoding hierarchy, working memory limits | [CHART_SELECTION.md](CHART_SELECTION.md) |
| Build scrollytelling, dashboards with interaction, progressive disclosure | [INTERACTION.md](INTERACTION.md) |
| Verify honesty: axes, cherry-picking, uncertainty, distortion | [HONESTY.md](HONESTY.md) |

---

## Quick Decision Tree

```
What are you building?

Single insight (one finding, one chart)
  → NARRATIVE.md (title + annotation) + CHART_SELECTION.md (encoding)

Multi-step story (guided exploration)
  → NARRATIVE.md (arc + sequencing) + INTERACTION.md (scrollytelling)

Exploratory dashboard (user finds their own insights)
  → INTERACTION.md (brushing, filtering) + CHART_SELECTION.md (encoding)

Any chart touching sensitive/public data
  → HONESTY.md (mandatory pre-publish check)
```

---

## Pre-Work Checklist (Before Any Data Viz)

- [ ] **Can you state the insight in ONE sentence?** If not, you don't know what the chart argues. Stop and clarify.
- [ ] **Who is the audience?** Expert (sparse annotation) | General (dense annotation) | Executive (KPI + one sentence)
- [ ] **What is the ONE comparison?** Every effective chart makes exactly one comparison. If you have two, you need two charts.
- [ ] **What would change the reader's behavior?** If nothing, the chart is decoration.

---

## Cross-References

- **Implementation**: [frontend-ui/DATA_DISPLAY.md](../frontend-ui/DATA_DISPLAY.md) — How to build the chart (Tailwind, axes, color tokens, a11y)
- **Evaluation**: [design-eval/EVALUATION.md](../design-eval/EVALUATION.md) — Dimension 6: Data Communication scoring
- **Honesty audit**: [HONESTY.md](HONESTY.md) — Pre-publish truthfulness checklist

---

## Gemini Narrative & Honesty Review (Multi-Turn via `gemini_chat`)

**Trigger**: Building visualizations with editorial choices (axis scales, color encodings, narrative framing)
**Max turns**: 2

### When to Consult Gemini

Data honesty benefits from adversarial review. Subtle misleading encodings (non-zero baselines, cherry-picked time ranges, dual-axis distortion) are easier to catch with a second perspective.

**System instruction:**
> "You are a data visualization honesty reviewer. Check for misleading patterns: truncated axes, cherry-picked time ranges, non-zero baselines, dual-axis distortion, missing context, correlation-as-causation framing. When the visualization is honest, set is_converged to true."

**Flow:**
1. **Turn 1**: Claude describes data story (chart type, axis ranges, narrative title, color choices, what data is shown/hidden) → Gemini evaluates for misleading patterns
2. **Turn 2**: Claude adjusts based on feedback → Gemini validates

**End when**: `is_converged: true` OR max 2 turns

---

## When This Skill Activates

This skill complements, never duplicates, `frontend-ui/DATA_DISPLAY.md`:

| DATA_DISPLAY.md | data-storytelling/ |
|---|---|
| Chart type basics | Chart selection by analytical task (FT vocabulary) |
| Tufte rules (data-ink, no chartjunk) | Franconeri encoding hierarchy with error estimates |
| Color palettes | Color as narrative device |
| Axis typography | Declarative titles (Economist/FT structure) |
| a11y requirements | Annotation techniques, working memory constraints |
| Implementation code | Communication strategy |

**Rule**: If you're writing CSS/JSX, you're in DATA_DISPLAY.md territory. If you're deciding what the chart SAYS, you're here.
