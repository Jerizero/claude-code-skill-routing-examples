# data-storytelling: Decision Tree Routing

A data communication expert system that turns charts into arguments. 5 files, ~50KB total. Demonstrates the **decision tree** routing pattern — the most sophisticated of the three examples.

## The Routing Pattern

`SKILL.md` contains **two routing mechanisms** that work together:

### 1. Flat Lookup Table (simple cases)

```markdown
| You need to... | Read this |
|---|---|
| Write titles, annotations, sequence a narrative, use color as story | NARRATIVE.md |
| Choose chart type by task, understand encoding hierarchy | CHART_SELECTION.md |
| Build scrollytelling, dashboards with interaction | INTERACTION.md |
| Verify honesty: axes, cherry-picking, uncertainty, distortion | HONESTY.md |
```

### 2. Decision Tree (combinatorial cases)

```
What are you building?

Single insight (one finding, one chart)
  → NARRATIVE.md + CHART_SELECTION.md

Multi-step story (guided exploration)
  → NARRATIVE.md + INTERACTION.md

Exploratory dashboard (user finds their own insights)
  → INTERACTION.md + CHART_SELECTION.md

Any chart touching sensitive/public data
  → HONESTY.md (mandatory pre-publish check)
```

The decision tree maps one intent to **combinations** of sub-files. A single insight needs both narrative techniques (how to title and annotate) AND chart selection (which encoding to use). Neither file alone is sufficient.

## Why Two Routing Mechanisms

The flat table handles "I know what I need" — a user who knows they want annotation help goes straight to NARRATIVE.md.

The decision tree handles "I know what I'm building but not which files I need" — a user building a scrollytelling piece wouldn't know to load both NARRATIVE.md and INTERACTION.md without the tree.

This dual approach covers both expert users (who think in terms of sub-topics) and task-oriented users (who think in terms of deliverables).

## What Makes This Routing Work

1. **The tree produces file combinations, not single files.** This is the key difference from flat lookup. Data storytelling tasks genuinely require knowledge from multiple sub-files. The tree encodes that domain knowledge so the LLM doesn't have to guess.

2. **HONESTY.md has a mandatory trigger.** The tree says "Any chart touching sensitive/public data → HONESTY.md (mandatory pre-publish check)." This is a cross-cutting concern that applies regardless of what you're building. Without this explicit route, the LLM would skip the honesty check on most tasks.

3. **The skill also declares what it is NOT.** Lines 98-109 include a comparison table distinguishing data-storytelling from frontend-ui/DATA_DISPLAY.md. This prevents the LLM from confusing two skills with overlapping domains: "If you're writing CSS/JSX, you're in DATA_DISPLAY.md territory. If you're deciding what the chart SAYS, you're here."

## File Structure

```
data-storytelling/
├── SKILL.md              # Entry point + dual routing (table + tree)
│                         # Also: design philosophy, pre-work checklist,
│                         # cross-references, scope boundary with frontend-ui
│
├── NARRATIVE.md          # Declarative titles, annotation techniques,
│                         # color as narrative device, sequencing
│
├── CHART_SELECTION.md    # FT Visual Vocabulary, Munzner What-Why-How,
│                         # Franconeri encoding hierarchy
│
├── INTERACTION.md        # Scrollytelling, exploratory dashboards,
│                         # progressive disclosure, brushing/filtering
│
└── HONESTY.md            # Cairo's truthfulness principles, axis manipulation,
│                         # cherry-picking detection, uncertainty display
```

## What Needs to Be True

- **Something must ensure SKILL.md gets loaded.** This skill doesn't have a file-pattern trigger in my setup (data viz isn't tied to a file extension). It relies on the LLM's description matching: "Use AFTER choosing a chart type — this skill tells you how to COMMUNICATE with it, not how to BUILD it." This works because it's one of ~5 skills in the "data" domain — not 50.
- **Sub-files must be composable.** Since the decision tree routes to file *combinations*, each sub-file must make sense when read alongside any other. NARRATIVE.md can't assume you've read CHART_SELECTION.md.
- **Scope boundaries must be explicit.** The comparison table with frontend-ui/DATA_DISPLAY.md is critical. Without it, the LLM conflates "building a chart" (implementation) with "communicating with a chart" (storytelling) and loads the wrong file.
