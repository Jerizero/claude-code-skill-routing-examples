# frontend-ui: Flat Lookup Routing

A UX/UI expert system for data-heavy web apps. 6 files, ~80KB total. Demonstrates the **flat lookup table** routing pattern.

## The Routing Pattern

`SKILL.md` contains a "Decision Framework" table that maps what the user is building to exactly one sub-file:

```markdown
| You're building... | Read this file |
|---|---|
| Component (button, card, form, input, badge, filter) | COMPONENTS.md |
| Dashboard, table, chart, metrics, search results | DATA_DISPLAY.md |
| Page layout, navigation, interaction flow, UI states | PATTERNS.md |
| Debugging or fixing an existing UI issue | GOTCHAS.md |
| Advanced visual accents (glass, gradients, depth effects) | VISUAL_CRAFT.md |
```

This is a **one-to-one mapping**: one user intent routes to one file. No combinations, no conditionals.

## Why This Needs Routing

Without the routing table, the LLM would need to either:

1. **Load all 5 sub-files** (~80KB) into context on every UI task — wasteful, risks context saturation, buries the relevant content in noise
2. **Guess which file to read** based on file names alone — unreliable ("should I read PATTERNS.md or COMPONENTS.md for a nav bar?")

The routing table is ~100 lines. It gives the LLM enough context to make a precise choice, then load only the 10-20KB sub-file that's actually relevant.

## What Makes This Routing Table Work

1. **Non-overlapping categories.** "Component" vs "dashboard" vs "page layout" vs "debugging" vs "visual accents" are distinct intents. A user building a button won't accidentally match "dashboard."

2. **Concrete examples in parentheses.** The table doesn't just say "Component" — it says "button, card, form, input, badge, filter." This disambiguates edge cases for the LLM.

3. **One cross-skill reference.** The table includes a route to `data-storytelling/SKILL.md` for data communication tasks. This prevents the LLM from trying to find storytelling guidance in DATA_DISPLAY.md (which covers implementation, not communication).

## File Structure

```
frontend-ui/
├── SKILL.md           # Entry point + routing table (~160 lines)
│                      # Also contains: design philosophy, priority hierarchy,
│                      # UX checklist, ship checklist, conflict resolution
│
├── COMPONENTS.md      # Button, card, form, input, badge, filter patterns
│                      # with embedded UX principles and a11y callouts
│
├── DATA_DISPLAY.md    # Dashboard, table, chart, KPI, search result patterns
│                      # Tufte-inspired data visualization rules
│
├── PATTERNS.md        # Page layout, navigation, interaction flow, UI states
│                      # Empty/loading/partial/error/ideal state patterns
│
├── GOTCHAS.md         # Debugging tips for flexbox, hydration, state, CSS
│                      # Framework-specific gotchas (React, Next.js, Tailwind)
│
└── VISUAL_CRAFT.md    # Glass, gradients, depth, micro-interactions, texture
│                      # Each technique includes code, dark mode, a11y guard
```

## What Needs to Be True

- **Something must ensure SKILL.md gets loaded.** In my setup, a `PreToolUse` hook blocks edits to `*.css`, `*.tsx`, `*/components/*`, etc. unless `frontend-ui` has been read. Without this, Claude routinely edits UI files without loading the skill.
- **Sub-files must be independently useful.** Each sub-file is self-contained with inline `[Principle]` annotations. You don't need to read COMPONENTS.md to understand PATTERNS.md.
- **The routing table must be near the top of SKILL.md.** It appears at line 57. If it were buried at line 300, the LLM might not reach it before starting work.
