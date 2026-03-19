# Skill Routing in Claude Code: Why It's Needed and How It Works

Three real-world [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills that demonstrate **internal routing layers** — a pattern where the skill's entry file (`SKILL.md`) acts as a router, directing the LLM to the right sub-file based on what the user is doing.

These skills are in daily production use. They're included here as evidence for a specific claim: **at scale, LLMs need routing help to select the right skill content, and that routing works best as a two-layer system.**

## The Problem

Claude Code skills use a `description` field in frontmatter to tell the LLM when to activate. This works well with 5-10 skills. At 50+, it breaks down:

- The LLM is scanning dozens of descriptions in its system prompt and making a probabilistic match
- Skills with overlapping domains get confused (is this a "frontend-ui" task or a "design-eval" task?)
- Skills with multiple sub-files get loaded partially or not at all
- The LLM silently skips skills it should have loaded — no error, just worse output

This isn't a theoretical concern. In my own setup with 83 skills, Claude consistently ignored the design skill group when editing `.tsx` files until I added a deterministic routing layer.

## The Two-Layer Solution

### Layer 1: External Routing (Deterministic)

A `PreToolUse` hook intercepts tool calls and checks whether the required skill has been loaded. If not, it blocks the edit and tells Claude which skill to read first.

This is **file-pattern matching**, not LLM judgment:
```
*.css → load frontend-ui + frontend-design + design-eval
*.test.* → load debug-testing
*/auth/* → load privacy-security
```

This layer solves: "The LLM won't look at the skill unless forced." It's implemented as a shell script hook ([details in the hooks section below](#the-external-layer-pretooluse-hooks)).

**This layer is NOT included in this repo** because it's platform infrastructure, not skill content. A platform that hosts skills would implement this differently (API middleware, orchestration layer, etc.). The point is that _something_ deterministic needs to ensure the skill gets loaded.

### Layer 2: Internal Routing (LLM-Interpreted)

Once the skill's entry file is in context, a **routing table** inside it directs the LLM to the correct sub-file. This is the part that ships with the skill.

Three patterns appear in this repo:

| Pattern | Example | When to Use |
|---|---|---|
| **Flat lookup table** | [frontend-ui](skills/frontend-ui/) | One intent maps to one file |
| **Decision tree** | [data-storytelling](skills/data-storytelling/) | Intent maps to a *combination* of files |
| **Priority dispatch** | [philosophy-toolkit](skills/philosophy-toolkit/) | Multiple peer skills compete; one must win |

This layer solves: "The LLM has the skill loaded but doesn't know which 200-line sub-file to read for this specific task."

## What's In This Repo

```
skills/
├── frontend-ui/           # Flat lookup routing
│   ├── SKILL.md           # Router: maps what you're building → sub-file
│   ├── COMPONENTS.md      # Components (buttons, cards, forms)
│   ├── DATA_DISPLAY.md    # Dashboards, tables, charts
│   ├── PATTERNS.md        # Page layout, navigation, UI states
│   ├── GOTCHAS.md         # Debugging existing UI issues
│   └── VISUAL_CRAFT.md    # Glass, gradients, depth effects
│
├── data-storytelling/     # Decision tree routing
│   ├── SKILL.md           # Router: flat table + combinatorial decision tree
│   ├── NARRATIVE.md       # Titles, annotations, color as story
│   ├── CHART_SELECTION.md # Chart type by task, encoding hierarchy
│   ├── INTERACTION.md     # Scrollytelling, dashboards, progressive disclosure
│   └── HONESTY.md         # Axis manipulation, cherry-picking, distortion
│
└── philosophy-toolkit/    # Priority dispatch routing
    ├── negative-capability.md   # Priority 1: discovery/problem-framing
    ├── steel-manning.md         # Priority 2: about to reject something
    ├── socratic-method.md       # Priority 3: formulating questions
    ├── four-causes.md           # Priority 4: stuck on "how"
    └── phenomenological-observation.md  # Priority 5: describing an experience
```

Each skill directory has its own README explaining its routing pattern.

## The External Layer: PreToolUse Hooks

The external routing layer is a `PreToolUse` hook — a shell script that runs before every `Edit` or `Write` tool call. It:

1. Extracts the `file_path` from the tool input
2. Matches it against a config file (`skill-triggers.conf`) that maps file patterns to required skills
3. Checks if the skill has been loaded (tracked in a temp file)
4. If not loaded: **blocks the edit** and tells Claude to read the skill first
5. If loaded: allows the edit silently

The config file is a flat pattern → skill mapping:
```conf
# Style files require the design skill group
*.css=frontend-ui
*.css=frontend-design
*.css=design-eval

# Test files require debug-testing
*.test.*=debug-testing

# Auth code requires security review
*/auth/*=privacy-security
```

This is deliberately simple and deterministic. No LLM judgment involved. The hook doesn't decide _what_ in the skill is relevant — it just ensures the skill is loaded so the internal routing table can do that job.

**Why not let the LLM self-select?** Because at 80+ skills, the LLM silently skips skills ~30-40% of the time with no error signal. A deterministic gate has a 0% skip rate. The LLM is still doing the nuanced work (choosing the right sub-file via the routing table) — the hook just ensures it has the routing table in the first place.

## What Else Needs to Be True

For this pattern to work, several things must hold:

1. **The skill must actually be loaded into context.** The internal routing table is useless if the LLM never sees it. On Claude Code, this is solved by `PreToolUse` hooks. On a platform, this requires some deterministic mechanism (middleware, orchestration, trigger rules) that ensures the right `SKILL.md` gets injected into context.

2. **Sub-files must be lazy-loaded, not pre-loaded.** The whole point of routing is to avoid loading 5 sub-files (potentially 80KB of content) when only one is needed. The router file (~100 lines) gets loaded first; the LLM reads the routing table and loads only the relevant sub-file. If your platform pre-loads everything, you don't need routing — but you'll burn tokens and risk context window saturation.

3. **The LLM must be able to follow the routing table.** This part actually works well. Once the routing table is in context, Claude (and presumably other frontier models) reliably follows "if you're doing X, read Y" instructions. The failure mode is never seeing the table, not misinterpreting it.

4. **Skills must be scoped so routing is unambiguous.** A routing table with overlapping conditions ("if building UI" vs "if building components") creates confusion. Each row should match a distinct intent. The frontend-ui skill demonstrates this: "component" vs "dashboard" vs "page layout" vs "debugging" are non-overlapping.

5. **Cross-skill conflicts need explicit resolution.** When two skills could both apply (e.g., frontend-ui and design-eval both trigger on `.tsx` files), either the external layer loads both, or the skills themselves declare priority. The philosophy toolkit demonstrates the priority dispatch pattern for this.

## The Argument for Platform-Level Routing

The counter-argument is: "Just write good descriptions and limit the number of skills."

That works up to ~10-15 skills. Beyond that:

- **Limiting skills limits capability.** The value of a skill system is coverage. Capping at 15 skills means leaving functionality on the table.
- **Description scanning is probabilistic.** The LLM is pattern-matching across N descriptions. As N grows, false negatives (skipped skills) increase. A deterministic router has zero false negatives.
- **Silent failure is the failure mode.** When the LLM skips a skill, there's no error. The output is just worse. Users don't know what they're missing. This makes the problem invisible until someone compares routed vs. unrouted output.
- **Routing is cheaper than scanning.** A deterministic pattern match is a few microseconds. Having the LLM evaluate 100 descriptions on every turn burns tokens and adds latency.

The routing layer isn't because the LLM is dumb. It's because deterministic routing is cheaper, faster, and more reliable than probabilistic description matching — and it catches the cases where the LLM would silently skip a required skill.

## License

MIT
