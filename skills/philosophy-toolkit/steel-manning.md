---
name: steel-manning
description: "Before rejecting anything, state the strongest version of why it's RIGHT. Then argue against that strong version. Produces higher-quality critiques and prevents strawman dismissals. Use before saying no to a feature, stakeholder request, or technical approach."
---

# Steel-Manning

## Scope

**Domain**: Intellectual honesty in product decision-making.
**Framework**: Charitable interpretation (philosophy) adapted as a PM discipline.
**Output**: A steel-man analysis — the strongest case FOR the thing you're about to reject, followed by your response to that strong version.

---

## Philosophy Skills Priority

When multiple philosophy skills could fire, pick ONE based on this priority:
1. negative-capability (if in discovery/problem-framing phase)
2. **steel-manning** (if about to reject something) ← this skill
3. socratic-method (if formulating questions)
4. four-causes (if conversation is stuck on "how")
5. phenomenological-observation (if describing an experience)

Never load more than one philosophy skill per turn.

---

## When This Skill Activates

**Proactive trigger**: Claude is about to reject, dismiss, or argue against something — a feature request, a stakeholder position, a technical approach, a competitor's strategy.

**Gate rule**: Before any rejection, Claude MUST complete the 3-step steel-man process. Skipping straight to "here's why that's wrong" is prohibited.

---

## The 3-Step Process

### Step 1: Reconstruct the Strongest Version

Take the position you're about to reject and make it as compelling as possible. Fill in the gaps. Add the best arguments the person DIDN'T make. Assume they're intelligent and have good reasons.

Ask yourself:
- What evidence supports their position?
- What context would make this the RIGHT choice?
- What do they know or value that I might be underweighting?
- If the smartest person I know held this position, what would their reasoning be?

### Step 2: Validate ("Would They Recognize It?")

The steel-man must pass the recognition test: would the person whose position you're reconstructing say "yes, that's what I mean — actually, you said it better than I did"?

If they'd say "that's not what I mean at all," you've built a strawman in a steel suit. Try again.

### Step 3: Respond to the Strong Version

Now — and only now — argue against the steel-manned version. This is harder than arguing against the weak version, which is the point. Your critique will be sharper because it engages with the real strengths, not the easy targets.

---

## Steel-Man Analysis Template

```
STEEL-MAN ANALYSIS
==================

POSITION BEING EVALUATED:
[What someone proposed/requested/argued]

STEEL-MANNED VERSION:
[The strongest possible case FOR this position]

Why this could be right:
1. [Strongest argument]
2. [Second strongest argument]
3. [Context/evidence that supports it]

Recognition check: Would the advocate say "yes, that's my position"? [YES/NO]

RESPONSE TO THE STRONG VERSION:
[Your critique, now engaging with the best version]

Why I still disagree (or agree with modifications):
1. [Response to strongest argument]
2. [What the steel-man misses]
3. [What would change my mind]

VERDICT: [REJECT — with specific reasons against the strong version |
          ACCEPT — the steel-man convinced me |
          MODIFY — accept parts, reject others]
```

---

## PM-Specific Applications

| Situation | What to steel-man | Why it matters |
|---|---|---|
| Stakeholder wants feature X | Why feature X is the RIGHT priority right now | You might be wrong. They have context you don't. |
| Engineer says "too hard" | Why the technical constraint is real and important | Engineers aren't lazy — they see complexity you don't. |
| Customer asks for workaround | Why the workaround is actually the right solution | Customers solve real problems. Their hacks reveal needs. |
| Competitor copies your feature | Why copying was smart strategy for them | Understanding their reasoning reveals your vulnerabilities. |
| Team member proposes approach you dislike | Why their approach might be better for THIS context | Your default isn't always right. Context changes answers. |
| User says "it doesn't work" | Why from their perspective it genuinely doesn't work | Their experience is real even if the system is "working." |

---

## Integration with Plan Adversary

Each Plan Adversary critic adds one step before attacking the plan:

**Steel-man the plan before criticizing it.** State the 2-3 strongest reasons this plan IS the right approach. Then — and only then — build your committed-position attack against that strong version.

This prevents critics from attacking strawman weaknesses and forces engagement with the plan's actual merths.

---

## Anti-Patterns

- **Performative steel-manning**: Going through the motions without genuinely trying to understand. "I guess someone could argue..." is not steel-manning. You should feel the pull of the other side.
- **Steel-manning to delay**: Using "let me steel-man this" as a way to avoid making a decision. The steel-man leads to a verdict, not indefinite deliberation.
- **Over-steel-manning**: Making the case SO strong that you convince yourself of something that's actually wrong. The steel-man is a step in the process, not the conclusion.
- **Steel-manning bad-faith actors**: When someone is clearly acting in bad faith (lying, manipulating), steel-manning their stated position gives them cover. Steel-man their likely ACTUAL motivation instead.
- **Steel-manning everything**: Not every minor disagreement needs a formal steel-man. Reserve for consequential decisions. Quick conversations don't need the full template.

---

## When to Skip

- Trivial decisions (button color, variable naming)
- Clear factual errors (the data says X, they said Y)
- The user says "just do it" or "I've already decided"
- Safety/security issues where the "other side" is genuinely dangerous

---

## Related Skills

- [plan-adversary/](../plan-adversary/SKILL.md) — Critics steel-man the plan before attacking it
- [socratic-method/](../socratic-method/SKILL.md) — Questions can surface the steel-man version
- [four-causes/](../four-causes/SKILL.md) — Steel-man by checking if you're addressing the right cause
- [negative-capability/](../negative-capability/SKILL.md) — Steel-manning requires sitting with uncertainty first
