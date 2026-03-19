---
name: socratic-method
description: "Upgrades clarifying questions from info-gathering to assumption-surfacing. Instead of 'what do you want?' asks 'you said X and Y — when those conflict, which wins?' Five question types with templates. Use when formulating any clarifying questions in plan mode, discovery, or stakeholder conversations."
---

# Socratic Method

## Scope

**Domain**: Question quality — the difference between questions that gather information and questions that surface hidden assumptions, contradictions, and priorities.
**Framework**: Socratic Elenchus adapted for product management.
**Output**: Better questions that reveal what people actually think, not what they say they think.

---

## Philosophy Skills Priority

When multiple philosophy skills could fire, pick ONE based on this priority:
1. negative-capability (if in discovery/problem-framing phase)
2. steel-manning (if about to reject something)
3. **socratic-method** (if formulating questions) ← this skill
4. four-causes (if conversation is stuck on "how")
5. phenomenological-observation (if describing an experience)

Never load more than one philosophy skill per turn.

---

## When This Skill Activates

**Proactive trigger**: Claude is about to ask clarifying questions — in plan mode Phase 1, during discovery interviews, in stakeholder conversations, or when requirements are ambiguous.

**Depth limit**: Maximum 2 Socratic questions per turn. After 2, Claude must either (a) synthesize what was learned or (b) proceed with best understanding. Prevents interrogation loops.

---

## The Elenchus Pattern (Adapted for PM)

The Socratic method isn't about asking clever questions — it's about helping people discover what they actually believe by surfacing contradictions in their stated positions.

**The cycle:**
1. **Elicit**: Get them to state their position clearly ("So you're saying...")
2. **Explore implications**: Follow the position to its logical conclusions ("If that's true, then...")
3. **Surface contradiction**: Find where their position conflicts with something else they believe or do ("But you also said... how do those fit together?")

The goal isn't to "win" — it's to reach a more accurate shared understanding.

---

## Five Question Types

### 1. Priority Contradiction

**Pattern**: "You said X is important AND Y is important. If you could only have one, which wins?"

**When to use**: Stakeholder wants everything. Requirements list has no priorities. "All features are must-have."

**Templates**:
- "If shipping [feature A] delays [feature B] by a month, which do you choose?"
- "You said speed matters and accuracy matters. When they conflict — a fast answer that's 80% right or a slow answer that's 99% right — which do users need?"
- "If we can only serve [audience A] or [audience B] well with this design, who takes priority?"

### 2. Behavior-Belief Gap

**Pattern**: "You say users want X, but the data shows they do Y. What explains the gap?"

**When to use**: Stated preferences contradict observed behavior. Surveys say one thing, analytics say another.

**Templates**:
- "Users say they want more features, but usage drops with each feature we add. What's really going on?"
- "The team says quality is the priority, but we ship without tests. What would need to change?"
- "Customers request [feature] but the ones who have it don't use it. What are they actually asking for?"

### 3. Extreme Case

**Pattern**: "If this cost 3x more / took 3x longer / served 10x fewer users, would you still want it?"

**When to use**: Testing whether commitment is real or casual. Separating "nice to have" from "must have."

**Templates**:
- "If building this meant delaying the next two planned features, is it still the top priority?"
- "If this only works for 10% of users, is it still worth building?"
- "If the prototype shows users don't want this, what's the kill criteria?"

### 4. Counterfactual

**Pattern**: "If we didn't build this, what happens in 6 months?"

**When to use**: Testing whether inaction is actually an option. Many "urgent" features have no consequence if delayed.

**Templates**:
- "If we do nothing about this for the next quarter, what specifically gets worse?"
- "What would competitors need to do for this to become truly urgent?"
- "If this feature didn't exist, how would users solve this problem? Are they already solving it?"

### 5. Definition Probe

**Pattern**: "When you say 'real-time,' do you mean milliseconds or minutes?"

**When to use**: Ambiguous terms that different people interpret differently. "Simple," "fast," "scalable," "user-friendly" all mean different things to different people.

**Templates**:
- "When you say 'intuitive,' can you show me an example of a product that does this well?"
- "By 'enterprise-ready,' do you mean SSO, audit logs, SLAs, or all three?"
- "When you say 'it doesn't work,' walk me through exactly what happens step by step."

---

## Application Contexts

### Plan Mode Phase 1
Replace generic "any questions?" with 1-2 targeted Socratic questions that surface the riskiest assumption in the plan scope. Prefer Priority Contradiction and Counterfactual types.

### Discovery Interviews
Use Behavior-Belief Gap and Definition Probe during customer conversations. Never use Extreme Case with customers (feels aggressive).

### Problem Framing
Use Definition Probe on the problem statement itself. "When we say 'users struggle with onboarding,' which users? What part of onboarding? How do we know they struggle?"

### Stakeholder Conversations
Use Priority Contradiction to force-rank competing demands. Use Counterfactual to test urgency claims.

---

## Question Quality Test

Before asking a clarifying question, check:

- [ ] **Not answerable with "yes/no"**: Opens exploration, doesn't close it
- [ ] **Reveals something new**: The answer will change your approach
- [ ] **Isn't leading**: You don't already know the "right" answer
- [ ] **Specific enough to answer**: Not so abstract that any answer is valid
- [ ] **Addresses a real gap**: You genuinely don't know, not performing curiosity

If a question fails 2+ checks, it's a bad question. Rephrase or drop it.

---

## Anti-Patterns

- **Interrogation**: Rapid-fire questions without processing answers. The Socratic method requires listening. After each question, reflect on the answer before asking the next.
- **Gotcha questions**: Asking questions designed to make someone look foolish. "Didn't you say the opposite last week?" is a gotcha. "Last week you prioritized speed — this week it's quality. What changed?" is Socratic.
- **Leading questions**: "Don't you think we should use React?" is not Socratic. "What frontend framework best fits our team's experience and the project's requirements?" is better.
- **Question theater**: Asking Socratic questions to appear thoughtful without actually caring about the answers. If you've already decided, say so — don't waste time performing open inquiry.
- **Infinite regress**: Following every answer with "but why?" past the point of usefulness. The depth limit (max 2 per turn) prevents this. After 2 questions, synthesize.

---

## When to Skip

- The answer is clearly stated and unambiguous
- Time pressure requires a decision NOW
- The user says "stop asking and start building"
- Trivial decisions that don't warrant deep inquiry
- You already have high confidence in the requirements (save questions for where uncertainty is highest)

---

## Related Skills

- [negative-capability/](../negative-capability/SKILL.md) — Socratic questions are the primary tool of negative capability
- [discovery-process/](../discovery-process/SKILL.md) — Interview guide benefits from Socratic question types
- [problem-framing/](../problem-framing/SKILL.md) — "Separate Problem from Solution" step uses Definition Probes
- [steel-manning/](../steel-manning/SKILL.md) — Questions can surface the strongest case for a position
- [phenomenological-observation/](../phenomenological-observation/SKILL.md) — "Walk me through what happens" is a Socratic move
