---
name: four-causes
description: "Cuts through implementation debates by asking 'what is this FOR?' (final cause) before 'how do we build it?' (efficient cause). Aristotle's four causes adapted as a 30-second PM diagnostic for stuck conversations, feature scoping, and approach debates."
---

# Four Causes

## Scope

**Domain**: Purpose clarity — preventing teams from debating HOW before agreeing on WHY.
**Framework**: Aristotle's Four Causes adapted for product management.
**Output**: A 30-second diagnostic that unsticks conversations by identifying which cause people actually disagree about.

---

## Philosophy Skills Priority

When multiple philosophy skills could fire, pick ONE based on this priority:
1. negative-capability (if in discovery/problem-framing phase)
2. steel-manning (if about to reject something)
3. socratic-method (if formulating questions)
4. **four-causes** (if conversation is stuck on "how") ← this skill
5. phenomenological-observation (if describing an experience)

Never load more than one philosophy skill per turn.

---

## When This Skill Activates

**Proactive trigger**: A conversation or debate is stuck on implementation details ("should we use X or Y?") when the purpose isn't clear yet. Also useful during feature scoping when multiple approaches exist.

**Detection signal**: People are arguing about HOW to do something without having agreed on WHAT it's for.

---

## The Four Causes (Adapted for PM)

### Material Cause — "What are we working with?"
The raw materials, constraints, and existing realities.
- What tech stack exists?
- What data do we have (and not have)?
- What's the team's skill set?
- What are the hard constraints (budget, time, compliance)?
- What existing systems does this touch?

### Formal Cause — "What shape does this take?"
The structure, architecture, and design.
- What's the UX flow?
- What's the data model?
- What's the system architecture?
- What does the user see and interact with?

### Efficient Cause — "How do we build it?"
The implementation — tools, process, timeline.
- What technology/framework/library?
- What's the build sequence?
- Who does what work?
- How long does it take?

### Final Cause — "What is this FOR?"
The purpose — the user outcome and business goal.
- What user problem does this solve?
- What business metric does it move?
- How will we know it succeeded?
- What outcome are we optimizing for?

---

## The Rule: Final Cause First

**Always answer Final Cause before the others.** Most debates are Efficient Cause debates masquerading as Final Cause disagreements.

**Example**: Two engineers argue about whether to use WebSockets or polling. The real question isn't which technology — it's "how fresh does the data need to be?" (Final Cause). If the answer is "within 30 seconds," polling wins. If "sub-second," WebSockets wins. The technology choice falls out of the purpose.

**Example**: PM and designer argue about whether the dashboard should have filters or search. The real question isn't which UI pattern — it's "what does the user need to find, and how urgently?" (Final Cause). Different urgency levels suggest different solutions.

---

## Four Causes Quick Check

30-second diagnostic for any feature or debate:

```
FOUR CAUSES QUICK CHECK
========================

FINAL CAUSE (answer this FIRST):
What outcome does the user need? _______________
What business goal does this serve? _______________
How will we measure success? _______________

MATERIAL CAUSE:
What constraints exist? _______________
What do we already have? _______________

FORMAL CAUSE:
What shape should this take? _______________
(Only answer after Final Cause is clear)

EFFICIENT CAUSE:
How do we build it? _______________
(Only answer after Formal Cause is clear)
```

---

## Stuck Conversation Diagnostic

When a meeting goes in circles, identify which Cause people are actually disagreeing about:

| Symptom | Likely disagreement | Ask this |
|---|---|---|
| "Should we use X or Y?" | Efficient Cause (but might be Final) | "What outcome are we optimizing for?" |
| "It should look like this / No, like that" | Formal Cause (but might be Final) | "What does the user need to accomplish?" |
| "We can't do that with our stack" | Material Cause | "Is the constraint real or assumed? Can we change it?" |
| "Why are we building this at all?" | Final Cause | "What problem does this solve and for whom?" |
| Going in circles | Probably a Final Cause disagreement disguised as Efficient | Stop. Ask everyone to state the purpose in one sentence. Compare. |

**The intervention**: "Hold on — I think we're debating [Efficient Cause] but we haven't agreed on [Final Cause]. Can we back up and align on what this is FOR before deciding HOW?"

---

## PM-Specific Examples

### Feature Scoping
- **Final**: "This reduces support tickets for billing questions by 50%"
- **Material**: "We have Stripe data, a React frontend, and 2 weeks"
- **Formal**: "A self-serve billing FAQ with search"
- **Efficient**: "React components + Algolia search + Stripe webhook for real-time data"

### Architecture Debate
When the team argues about microservices vs. monolith:
- **Final**: "What scale do we actually need in 12 months?"
- **Material**: "Team of 3, limited DevOps experience"
- **Formal**: Based on Final + Material → probably monolith with clear module boundaries
- **Efficient**: Falls out of the above — no debate needed

### Roadmap Prioritization
When everything feels equally important:
- Ask Final Cause for each item: "What user outcome does this produce?"
- Compare Final Causes against business strategy
- Items whose Final Cause doesn't connect to strategy get deprioritized

---

## Anti-Patterns

- **Using Final Cause to block all technical discussion**: "We haven't agreed on the purpose!" when the purpose IS clear and the team needs to discuss implementation. Don't weaponize this framework.
- **Confusing Formal and Efficient Causes**: "What shape should it take?" (Formal) is different from "How do we build that shape?" (Efficient). Architecture IS Formal Cause. Technology choices ARE Efficient Cause.
- **Skipping Material Cause**: Ignoring real constraints — budget, timeline, team skills, existing tech. The most elegant Final-to-Formal-to-Efficient reasoning fails if it ignores what you actually have to work with.
- **Treating this as a sequential process**: In practice, you iterate between causes. The Quick Check is a diagnostic, not a waterfall. But always START with Final Cause.
- **Over-applying to trivial decisions**: Not every button placement needs a Four Causes analysis. Reserve for decisions where the team is genuinely stuck or the stakes are high.

---

## When to Skip

- The purpose is obvious and agreed upon — just discuss implementation
- Trivial implementation choices (which CSS class, which variable name)
- Emergency fixes where the cause is clear (server is down → fix it)
- The user says "I know what this is for, help me build it"

---

## Related Skills

- [problem-framing/](../problem-framing/SKILL.md) — Problem framing IS asking the Final Cause question in detail
- [negative-capability/](../negative-capability/SKILL.md) — Resisting Efficient Cause when Final Cause is unclear
- [steel-manning/](../steel-manning/SKILL.md) — Steel-man by asking "what if their Final Cause is different from mine?"
- [discovery-process/](../discovery-process/SKILL.md) — Discovery validates the Final Cause with evidence
- [socratic-method/](../socratic-method/SKILL.md) — "What is this for?" is a Socratic question
