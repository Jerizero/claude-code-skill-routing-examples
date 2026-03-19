---
name: frontend-ui
description: "UX/UI expert system for data-heavy web apps. Embeds cognitive science and interaction design as inline decision rules. Use when building UI, creating components, styling elements, designing layouts, building dashboards, or making design decisions. Do NOT use for design quality evaluation (use design-eval)."
---

# UX/UI Expert System

## Scope

**Primary stack**: React/Next.js + Tailwind CSS + shadcn/ui (Radix) + TypeScript
**Principles are universal.** Code examples are stack-specific.
If the project uses a different stack, apply the same principles but adapt implementation patterns to the target framework.

---

## Design Philosophy

1. **Function dictates form.** Beauty amplifies function — it never replaces it.
   Walter's hierarchy: functional -> reliable -> usable -> delightful.
   Never invest in delight before achieving reliable usability.

2. **Data density is a feature.** Clarity at density is the goal — not whitespace for its own sake. Show information efficiently; don't hide it behind clicks to look "clean."

3. **Every visual choice has a reason.** If you can't name the principle behind a spacing choice, color choice, or layout decision, question the choice.

4. **Design for scanning, not reading.** Users don't read — they scan for the first reasonable option and take it. (Krug: satisficing) Use visual hierarchy, bold keywords, and clear grouping to support scanning.

5. **Optimize for perpetual intermediates.** Most users are neither first-timers nor power users. They're in the middle and stay there. Don't over-optimize for onboarding at the expense of daily use. (Cooper: goal-directed design)

6. **Beauty is not decoration — it's communication.** Visual polish signals quality, builds trust, and reduces cognitive load. A beautiful interface tells users "someone cared about this" — which means they trust it more. Invest in typography, whitespace, depth, and motion as design tools, not afterthoughts. Study the masters: Linear, Stripe, Raycast, Arc.

---

## Priority Hierarchy (When Principles Conflict)

1. **Function** — Does it work? Is it usable?
2. **Accessibility** — Can everyone use it? (WCAG AA minimum)
3. **Beauty** — Does it feel crafted, intentional, polished?

Beauty NEVER trumps accessibility. A gorgeous button that fails contrast is a broken button.
When a visual technique conflicts with a11y, degrade the visual — not the accessibility.

---

## Adapt to Project (Brand Override Rules)

If the project already has design tokens, a Tailwind theme, or brand guidelines:
- **USE their palette, fonts, and radii** — don't override with skill defaults
- **DO apply beauty principles**: depth (layered shadows), rhythm (8pt grid), motion (custom easing curves), whitespace
- The skill's specific values (Inter, indigo, slate, 12px radius) are defaults for **new projects only**
- Beauty principles (layered shadows, modular type scale, easing curves, whitespace rhythm) are **universal**

---

## Decision Framework

| You're building... | Read this file |
|---|---|
| Component (button, card, form, input, badge, filter) | [COMPONENTS.md](COMPONENTS.md) |
| Dashboard, table, chart, metrics, search results | [DATA_DISPLAY.md](DATA_DISPLAY.md) |
| Page layout, navigation, interaction flow, UI states | [PATTERNS.md](PATTERNS.md) |
| Debugging or fixing an existing UI issue | [GOTCHAS.md](GOTCHAS.md) |
| Advanced visual accents (glass, gradients, depth effects, texture) | [VISUAL_CRAFT.md](VISUAL_CRAFT.md) |
| Data story, annotations, narrative, scrollytelling, chart honesty | [data-storytelling/SKILL.md](../data-storytelling/SKILL.md) |

**Note**: Beauty fundamentals (shadows, easing, typography, spacing) are embedded in COMPONENTS.md and PATTERNS.md — they apply to EVERY UI task. VISUAL_CRAFT.md is for accent techniques used selectively on hero sections, landing pages, and premium surfaces.

Each file is self-contained with inline `[Principle]` annotations explaining WHY, plus `### a11y` sections for accessibility requirements.

---

## Conflict Resolution (When Principles Compete)

Principles are heuristics, not laws. When they conflict, use these trade-off rules:

**Hick's Law vs. feature completeness**: Don't remove options — chunk them. Progressive disclosure, grouped filters, search-within-options. 20 filters become 4 groups of 5 instead of 5 filters with 15 hidden.

**Fitts's Law vs. screen space**: Touch targets stay >=44px. Reduce the number of visible targets (use overflow menus) instead of shrinking targets below minimum size.

**Data density vs. cognitive load**: Show summary -> detail on demand. KPI cards summarize; drill-down reveals. Never sacrifice scannability for completeness. If a dashboard shows everything at once, nothing stands out.

**Aesthetic polish vs. shipping speed**: Polish the primary path. Secondary paths can be functional-only. Users spend 80% of time on 20% of screens — identify and polish those. Don't delay shipping to perfect edge-case screens.

**Consistency vs. locally optimal solution**: Consistency wins. A slightly suboptimal but consistent pattern beats a locally perfect but inconsistent one. Users transfer learned behavior across screens — breaking patterns breaks trust. (Nielsen H4)

---

## UX Checklist (Before Every UI Implementation)

- [ ] What is the user's **GOAL** on this screen? (Not the feature — the goal)
- [ ] What is the **ONE primary action**? Is it visually dominant? [Von Restorff]
- [ ] What are **ALL 5 UI states**? (Empty, Loading, Partial, Error, Ideal) — see PATTERNS.md
- [ ] Can the user **scan** (not read) to find what they need? [Krug]
- [ ] Are interactive elements **obviously interactive**? [Norman: affordances]
- [ ] Does every action produce **visible feedback within 400ms**? [Doherty Threshold]
- [ ] Are related items **grouped** and unrelated items **separated**? [Gestalt: proximity]
- [ ] Is information **chunked into <=7 groups**? [Miller's Law]
- [ ] **Keyboard navigable**? Focus indicators visible? [a11y]
- [ ] Does the typography create **visual rhythm**? (consistent modular scale, intentional weight contrast, adequate line-height)
- [ ] Does the layout use **whitespace as a design element**? (not just padding — intentional breathing room between sections)
- [ ] Do interactive elements have **polished transitions**? (custom easing, not default `ease`; coordinated hover states)

---

## Ship Checklist (Before Every PR)

- [ ] All 5 UI states designed and implemented (empty, loading, partial, error, ideal)
- [ ] All interactive elements have hover + focus + active + disabled states
- [ ] Touch targets >=44px on mobile [Fitts's Law]
- [ ] Color contrast >=4.5:1 for normal text, >=3:1 for large text [WCAG AA]
- [ ] Animations respect `prefers-reduced-motion` [a11y]
- [ ] Loading states use skeleton screens (not spinners) where layout is predictable
- [ ] Error messages: plain language + what to do next + preserve user input
- [ ] Responsive: tested at 375px (mobile), 768px (tablet), 1280px (desktop)
- [ ] All numeric displays use `tabular-nums` for stable width
- [ ] Primary CTA is the most visually prominent element in its section
- [ ] No color used as sole indicator of meaning (always pair with icon or text) [a11y]
- [ ] Calculated values pass domain sanity checks — see GOTCHAS.md
- [ ] Shadow system is consistent (single light source direction, layered depth, interactive elevation on hover)
- [ ] Typography uses the modular scale (no arbitrary sizes) with intentional weight contrast
- [ ] Spacing follows 8pt grid with generous macro whitespace (48-64px / `space-y-12`+) between major sections
- [ ] All transitions use named easing curves (no bare `ease` or `linear` — see COMPONENTS.md easing table)

---

## Gemini Design Consultation (Multi-Turn via `gemini_chat`)

**Trigger**: Complex component design decisions — data tables, dashboards, multi-step forms, visualization layouts. NOT simple button/input styling.
**Max turns**: 3

### When to Consult Gemini

UI design involves trade-offs (density vs. clarity, flexibility vs. simplicity) where a second perspective surfaces options Claude wouldn't consider. Gemini's abstract reasoning helps with layout and information hierarchy. Consult when:
- Building a complex data-heavy component (dashboard, data table, multi-panel layout)
- Choosing between 2+ valid layout/interaction approaches
- Designing information hierarchy for a new feature

### Consultation Protocol

**System instruction:**
> "You are a UX design consultant evaluating a component design. Focus on cognitive load, information hierarchy, and interaction patterns. Suggest alternatives when you see issues. When the design is sound, set is_converged to true."

**Flow:**
1. **Turn 1**: Claude describes component + user context + constraints → Gemini evaluates cognitive load, hierarchy, interaction patterns
2. **Turn 2**: Claude explains trade-offs of suggested changes → Gemini validates or suggests alternatives
3. **Turn 3**: Final recommendation

**End when**: `is_converged: true` OR max 3 turns

**Caveat**: Gemini cannot see the actual UI. Descriptions must be specific about layout, spacing, visual weight, and interaction flow.

---

## Related Skills

- [design-eval/](../design-eval/SKILL.md) — Visual quality evaluation, anti-pattern detection, composition judgment. On-demand post-build review.
- [accessibility/](../accessibility/SKILL.md) — WCAG 2.2 AA expert system: POUR principles, component ARIA patterns, automated+manual testing, framework gotchas
- [debug-testing/](../debug-testing/SKILL.md) — When UI bugs need systematic debugging or component tests need design heuristics
- [privacy-security/](../privacy-security/SKILL.md) — When UI handles PII, auth flows, or needs XSS prevention in user-generated content
- [data-storytelling/](../data-storytelling/SKILL.md) — Data communication: narrative titles, annotation, chart selection by task (FT Visual Vocabulary), encoding hierarchy (Franconeri), scrollytelling, honesty rules. Complements DATA_DISPLAY.md's construction focus with the communication layer.
- [frustration-detector/](../frustration-detector/SKILL.md) — Runtime monitoring for rage clicks, dead clicks, error clicks during browser testing
