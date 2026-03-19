# philosophy-toolkit: Priority Dispatch Routing

Five PM thinking disciplines adapted from philosophy. Each is a single-file skill. Together they demonstrate the **priority dispatch** routing pattern — how peer skills that could all apply in the same context resolve which one fires.

## The Routing Pattern

Each skill contains an identical priority table:

```markdown
When multiple philosophy skills could fire, pick ONE based on this priority:
1. negative-capability (if in discovery/problem-framing phase)
2. steel-manning (if about to reject something)
3. socratic-method (if formulating questions)
4. four-causes (if conversation is stuck on "how")
5. phenomenological-observation (if describing an experience)

Never load more than one philosophy skill per turn.
```

This is **cross-skill conflict resolution**. The router lives inside each skill (not in a central file) and prevents the LLM from loading multiple competing skills simultaneously.

## Why This Pattern Is Different

The other two examples (frontend-ui, data-storytelling) route **within** a single skill — one entry file dispatches to sub-files in the same directory.

The philosophy toolkit routes **across** peer skills. Each skill is independent and self-contained, but they operate in overlapping domains. A planning session could trigger negative-capability (discovery phase), socratic-method (asking questions), AND four-causes (purpose clarity) simultaneously. Without priority dispatch, the LLM would either:

1. **Load all five** — contradictory instructions (negative-capability says "don't propose solutions" while four-causes says "diagnose the stuck conversation")
2. **Pick randomly** — inconsistent behavior across sessions
3. **Load none** — the overlapping descriptions cancel each other out

The priority table resolves this deterministically: check conditions top-to-bottom, fire the first match, stop.

## What Makes This Routing Work

1. **Conditions are mutually checkable.** "In discovery phase" vs "about to reject something" vs "formulating questions" are states the LLM can assess from conversation context. They're not ambiguous.

2. **Priority order reflects dependency.** Negative-capability (stay in the question) must fire before socratic-method (ask better questions) because you need the discipline of not-answering before the technique of asking. The ordering encodes domain knowledge about which thinking mode is prerequisite to which.

3. **The "never more than one" rule is explicit.** Without this constraint, the LLM might reason "both are relevant, I'll use both." The hard limit forces a choice, which produces clearer output.

4. **The table is duplicated in every skill.** This is intentional redundancy. If only negative-capability had the priority table, the LLM would need to load negative-capability first to learn about the routing — a chicken-and-egg problem. By embedding the table in every skill, whichever one the LLM loads first contains the full routing logic.

## The Five Skills

| Priority | Skill | Fires When | Core Discipline |
|---|---|---|---|
| 1 | **negative-capability** | Discovery or problem-framing phase | Stay in uncertainty. Don't propose solutions until the Convergence Test passes. |
| 2 | **steel-manning** | About to reject a proposal, feature, or approach | Build the strongest case FOR the thing you're rejecting, then argue against that strong version. |
| 3 | **socratic-method** | Formulating clarifying questions | Upgrade questions from info-gathering to assumption-surfacing. Five question types with templates. |
| 4 | **four-causes** | Conversation stuck on "how" without agreeing on "why" | Aristotle's four causes as a 30-second diagnostic. Always answer Final Cause (purpose) first. |
| 5 | **phenomenological-observation** | Describing an experience (bug report, user test, demo) | Describe what IS before evaluating what SHOULD BE. Separate observation from interpretation. |

## File Structure

```
philosophy-toolkit/
├── negative-capability.md           # Priority 1 — hard lock on premature solutions
├── steel-manning.md                 # Priority 2 — charitable interpretation before rejection
├── socratic-method.md               # Priority 3 — five question types for assumption-surfacing
├── four-causes.md                   # Priority 4 — purpose before implementation
└── phenomenological-observation.md  # Priority 5 — pure description before diagnosis
```

## What Needs to Be True

- **The LLM must see the priority table before deciding which skill to load.** This is the chicken-and-egg problem. In my setup, the priority table is duplicated in every skill, so whichever the LLM loads first contains the routing logic. On a platform, you'd solve this differently — a meta-skill or group descriptor that gets loaded when any skill in the group is a candidate.
- **Conditions must be assessable from conversation context alone.** "In discovery phase" works because the LLM knows the conversation state. "User's expertise level is intermediate" would NOT work because the LLM can't reliably assess that. Priority dispatch only works when the conditions are observable.
- **Skills must be designed as peers, not layers.** Each philosophy skill is complete on its own. They don't depend on each other. This is what makes priority dispatch work — skipping priority 2 to fire priority 3 doesn't break anything. If skills were layered (each building on the previous), you'd need a different pattern.
- **The "never more than one" constraint must match the domain.** For thinking disciplines, loading two simultaneously produces contradictory guidance. For other skill groups (e.g., frontend-ui + design-eval), loading multiple is correct. Priority dispatch with mutual exclusion is a domain-specific choice, not a universal rule.
