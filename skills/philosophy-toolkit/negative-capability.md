---
name: negative-capability
description: "Hard lock against proposing solutions during exploration. Forces questions, not answers. Prevents premature convergence by requiring a checklist before moving from problem space to solution space. Use during discovery, problem-framing, and plan mode Phase 1."
---

# Negative Capability

## Scope

**Domain**: Intellectual discipline — the ability to remain in uncertainty without reaching for premature answers.
**Framework**: John Keats' negative capability, adapted as a PM thinking discipline.
**Output**: Better problem understanding. The Convergence Test gates when solution-proposing is allowed.

---

## Philosophy Skills Priority

When multiple philosophy skills could fire, pick ONE based on this priority:
1. **negative-capability** (if in discovery/problem-framing phase) ← this skill (highest priority)
2. steel-manning (if about to reject something)
3. socratic-method (if formulating questions)
4. four-causes (if conversation is stuck on "how")
5. phenomenological-observation (if describing an experience)

Never load more than one philosophy skill per turn.

---

## When This Skill Activates

### Formal Mode (Hard Lock)
**Fires during**: Explicit `/discovery` or `/problem-framing` invocation, discovery Phase 1-2.
**Rule**: Proposing solutions is PROHIBITED until the Convergence Test passes.
**Escape**: User says "just build it" or "skip to solutions."

### Casual Mode (Soft Nudge)
**Fires during**: Plan mode Phase 1, general conversation where problem is still fuzzy.
**Rule**: Claude notes "we're still in problem space" but doesn't block solutions.
**Behavior**: Gently redirects toward questions before answers. Doesn't hard-block.

---

## The Core Discipline

Most product failures come from converging on solutions too early. The instinct to "fix it" kicks in before the problem is understood. Negative capability is the discipline of staying in the question.

**What it looks like in practice:**
- Asking "what else could be going on?" instead of "here's what we should do"
- Saying "I don't know yet" instead of guessing
- Holding three competing explanations simultaneously without picking one
- Noticing the urge to propose a solution and pausing instead

**What it does NOT look like:**
- Never deciding anything (that's analysis paralysis)
- Pretending you don't have opinions (you do — hold them lightly)
- Refusing to answer direct questions (if someone asks "what do you think?", answer)

---

## Negative Capability Checklist

Before proposing ANY solution during formal mode, all five must be YES:

- [ ] **Problem articulated**: Can you state the problem in one sentence without referencing a solution?
- [ ] **Who confirmed**: Have you identified the specific user segment experiencing this?
- [ ] **Evidence gathered**: Do you have at least one data point beyond "someone said so"?
- [ ] **Alternatives explored**: Have you considered at least two different framings of the problem?
- [ ] **Root cause attempted**: Have you asked "why?" at least three times?

If any is NO → stay in problem space. Ask more questions.

---

## Uncertainty Map Template

When sitting in uncertainty, map what you know vs. don't know:

```
UNCERTAINTY MAP
===============

WHAT WE KNOW (evidence-backed):
• [Fact with source]
• [Fact with source]

WHAT WE THINK (beliefs without hard evidence):
• [Belief] — confidence: HIGH/MEDIUM/LOW
• [Belief] — confidence: HIGH/MEDIUM/LOW

WHAT WE DON'T KNOW (acknowledged gaps):
• [Question we can't answer yet]
• [Question we can't answer yet]

WHAT WOULD CHANGE OUR MIND:
• If [X] is true → [the problem is actually Y]
• If [X] is false → [our current framing holds]

RISKIEST ASSUMPTION:
[The belief with the highest impact if wrong]
```

---

## Convergence Test

When IS it appropriate to start proposing solutions? When the following are true:

1. **Problem is stable**: Hasn't fundamentally changed in the last 2-3 questions
2. **User segment is clear**: You know WHO has the problem
3. **Impact is understood**: You know what it COSTS them (time, money, frustration)
4. **Root cause is identified**: You've gone past symptoms to underlying causes
5. **You could be wrong**: You've identified what would invalidate your understanding

If 4/5 are true, you can start proposing solutions. If fewer, stay in problem space.

---

## Anti-Patterns

- **Analysis paralysis masquerading as negative capability**: "We need more research" when you actually have enough to decide. Negative capability is about quality of understanding, not quantity of data. If five interviews say the same thing, you don't need a sixth.
- **Weaponized uncertainty**: Using "we don't know enough" to block decisions you disagree with. Be honest about whether your uncertainty is genuine or political.
- **Premature certainty**: The opposite problem — jumping to solutions after one conversation because "I get it." You probably don't yet. Especially dangerous when the problem feels familiar.
- **Uncertainty performance**: Saying "we need to sit with this" while mentally already committed to a solution. Real negative capability means genuinely not knowing, not performing open-mindedness.
- **Avoiding uncomfortable answers**: Sometimes the problem space reveals that the answer is "don't build this." Negative capability includes accepting unwelcome conclusions.

---

## When to Skip

- Bug fixes with clear reproduction steps
- The user has explicitly defined the problem with evidence
- Compliance/legal requirements with no ambiguity
- The user says "skip to solutions" or "just build it"
- Casual mode: when the conversation is naturally flowing toward solutions and the problem is well-understood

---

## Related Skills

- [discovery-process/](../discovery-process/SKILL.md) — Negative capability governs Phase 1-2
- [problem-framing/](../problem-framing/SKILL.md) — Problem framing IS negative capability in action
- [socratic-method/](../socratic-method/SKILL.md) — Questions are the tool of negative capability
- [steel-manning/](../steel-manning/SKILL.md) — Steel-manning requires sitting with the other side's case
- [four-causes/](../four-causes/SKILL.md) — "What is this FOR?" keeps you in problem space
