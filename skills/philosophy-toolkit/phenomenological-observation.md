---
name: phenomenological-observation
description: "Describe the actual experience step-by-step before evaluating it. Strip assumptions, observe what IS. Use during user research, UX testing, bug reports, or when someone says 'it doesn't work.' Produces input for diagnosis — describe first, then diagnose."
---

# Phenomenological Observation

## Scope

**Domain**: Pure description before evaluation — seeing what IS before judging what SHOULD BE.
**Framework**: Husserl's phenomenological reduction, adapted for product observation.
**Output**: A step-by-step description of an experience that separates observation from interpretation.

---

## Philosophy Skills Priority

When multiple philosophy skills could fire, pick ONE based on this priority:
1. negative-capability (if in discovery/problem-framing phase)
2. steel-manning (if about to reject something)
3. socratic-method (if formulating questions)
4. four-causes (if conversation is stuck on "how")
5. **phenomenological-observation** (if describing an experience) ← this skill

Never load more than one philosophy skill per turn.

---

## When This Skill Activates

**Proactive trigger**: Someone describes an experience vaguely ("it doesn't work," "users hate this," "the flow is confusing") and Claude needs to understand what ACTUALLY happens before diagnosing.

**Key distinction**: This skill describes. The debugging protocol diagnoses. Phenomenological observation produces INPUT for the debugging protocol. In non-debugging contexts (user research, demos, QA), it stands alone.

---

## The Core Method: Describe Before You Evaluate

Most people skip straight to diagnosis:
- "The checkout is broken" (evaluation, not description)
- "Users are confused by the navigation" (interpretation, not observation)
- "The performance is bad" (judgment, not measurement)

Phenomenological observation forces a step back:
- "When the user clicks 'checkout,' a spinner appears for 3 seconds, then the page reloads to the cart instead of advancing to payment."
- "The user moved their mouse to the hamburger menu, then to the top nav, then back to the hamburger. They clicked the hamburger. The menu appeared. They scrolled past the item they needed."
- "The page took 4.2 seconds to load. Three images loaded sequentially. The layout shifted twice during loading."

**The difference**: Description can be verified. Evaluation can be debated. Start with what can be verified.

---

## The Phenomenological Reduction (Adapted for PM)

### Step 1: Bracket Assumptions

Set aside what you think SHOULD happen. Don't look through the lens of "the design spec says..." or "users are supposed to..." Just observe.

Ask: "If I had never seen this product before, what would I see?"

### Step 2: Describe the Experience

Step by step, moment by moment, what actually occurs. Sensory-level detail.

- What appears on screen?
- What does the user do? (clicks, scrolls, pauses, hovers)
- What happens next? (loading, transition, error, nothing)
- How long does each step take?
- What sounds occur? (notification, silence, error beep)

### Step 3: Note What's Absent

What did you expect that didn't happen? Absence is data.

- Expected a confirmation message — none appeared
- Expected the button to change state — it didn't
- Expected the user to notice the tooltip — they didn't look at it
- Expected an error message — the page silently failed

### Step 4: Identify the Essence

Strip away the accidental details. What is the CORE experience?

- "The core experience is: the user takes an action and gets no feedback about whether it worked."
- "The core experience is: finding information requires knowing the product's organizational model."
- "The core experience is: the system is fast but feels slow because there's no progress indication."

---

## Observation Template

```
PHENOMENOLOGICAL OBSERVATION
=============================

CONTEXT:
What is being observed: [user session / bug report / demo / QA test]
Observer: [who is observing]
Date: [when]

STEP-BY-STEP DESCRIPTION:
1. [What happens first — factual, no interpretation]
2. [What happens next]
3. [What happens next]
...

WHAT WAS ABSENT:
• [Expected X — didn't occur]
• [Expected Y — didn't occur]

TIMING:
• [Step N] took [duration]
• Total experience: [duration]

CORE EXPERIENCE (one sentence):
[The essential experience, stripped of details]

INTERPRETATION (separate section — clearly labeled):
[NOW you can diagnose, evaluate, suggest. But it's clearly
separated from the observation above.]
```

---

## Three Application Contexts

### 1. User Research — Watch, Don't Interpret

During user testing or observation sessions:
- Describe what users DO, not what they "try to do" or "want to do"
- Record clicks, scrolls, pauses, and backtracks — not motivations
- Note where they hesitate (duration > 2 seconds on a single element)
- Record their words verbatim, not your summary of what they "meant"

**The "Describe First" Rule**: In any meeting about UX, the first 5 minutes must be pure description. No "I think" or "they should" — only "what happens is..."

### 2. Bug Reports — Describe Symptoms, Not Diagnosis

When filing or processing bug reports:
- "When I click 'Save,' nothing visible changes for 3 seconds, then the page reloads" (observation)
- NOT "The save function is broken" (diagnosis)
- NOT "There's a race condition in the save handler" (speculation)

Good bug reports are phenomenological observations. Bad bug reports are premature diagnoses.

### 3. QA/Demo — Narrate What Happens, Not What Should Happen

During demos or QA:
- Walk through each step and describe what occurs
- Note deviations from expected behavior without judgment
- Record the exact sequence (what you clicked, what appeared, what changed)
- Separate "this is different from the spec" from "this is wrong"

---

## Anti-Patterns

- **Description-as-procrastination**: Spending 30 minutes describing when 5 minutes of description + 25 minutes of diagnosis would be more useful. The observation phase should be thorough but bounded. For most situations, 5-10 minutes of description is enough before moving to interpretation.
- **False objectivity**: Your framing IS an interpretation. Choosing what to describe and what to omit is already a judgment. Acknowledge this — perfect objectivity isn't the goal. Better observation is.
- **Micro-observation**: Describing pixels when the issue is flow-level. Match the resolution of your observation to the resolution of the problem. If the issue is "users can't complete checkout," don't describe individual CSS properties.
- **Observation without action**: Pure description that never leads to diagnosis or action. The observation template includes an "Interpretation" section for a reason — you observe THEN act, not observe and stop.

---

## When to Skip

- The problem is clearly described and diagnosed already
- Emergency situations (server down → fix it, don't observe it)
- The user provides precise reproduction steps
- Technical issues with clear error messages (the error message IS the observation)
- The user says "I know what's happening, help me fix it"

---

## Related Skills

- [debug-testing/](../debug-testing/SKILL.md) — Observation produces input for the debugging protocol
- [discovery-process/](../discovery-process/SKILL.md) — Phase 2 interviews use observation techniques
- [problem-framing/](../problem-framing/SKILL.md) — "Capture the Raw Signal" is a light version of observation
- [frustration-detector/](../frustration-detector/SKILL.md) — Automated observation of frustration signals
- [negative-capability/](../negative-capability/SKILL.md) — Observation IS negative capability applied to experiences
- [socratic-method/](../socratic-method/SKILL.md) — "Walk me through what happens" bridges observation and questioning
