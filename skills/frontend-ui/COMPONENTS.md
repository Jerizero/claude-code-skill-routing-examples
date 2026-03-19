---
name: frontend-ui-components
description: Component patterns with embedded UX principles and accessibility callouts. Every pattern has a research-backed reason.
---

# Component Patterns

## Design Tokens

### Color Palette

#### Modern Neutral (Safe Default)
```css
--gray-50: #f8fafc;
--gray-100: #f1f5f9;
--gray-200: #e2e8f0;
--gray-300: #cbd5e1;
--gray-400: #94a3b8;
--gray-500: #64748b;
--gray-600: #475569;
--gray-700: #334155;
--gray-800: #1e293b;
--gray-900: #0f172a;
```

#### Primary Accents (Pick One Per App)
```css
/* Indigo (Professional) */
--primary: #6366f1;
--primary-dark: #4f46e5;
--primary-light: #a5b4fc;

/* Blue (Trust) */
--primary: #3b82f6;
--primary-dark: #2563eb;
--primary-light: #93c5fd;

/* Emerald (Growth) */
--primary: #10b981;
--primary-dark: #059669;
--primary-light: #6ee7b7;
```

#### Semantic Colors
```css
--success: #22c55e;
--warning: #f59e0b;
--error: #ef4444;
--info: #3b82f6;
```
Use these consistently app-wide. [Nielsen H4: consistency] Never use red for a non-error, non-destructive action.

### Typography

#### Font Stack
```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
             "Helvetica Neue", Arial, sans-serif;

/* Monospace for code */
font-family: "SF Mono", Monaco, "Cascadia Code", monospace;
```

#### Scale
```css
--text-xs: 12px;   /* Labels, captions, metadata */
--text-sm: 13px;   /* Secondary text, table cells */
--text-base: 14px; /* Body text, inputs */
--text-lg: 16px;   /* Subheadings, card titles */
--text-xl: 18px;   /* Section headings */
--text-2xl: 22px;  /* Page titles */
--text-3xl: 28px;  /* Hero headings */
```

### Spacing System

Use multiples of 4px. Inner spacing < outer spacing to create visual groups. [Gestalt: proximity]
```css
--space-1: 4px;    /* Tight: icon-to-label, badge padding */
--space-2: 8px;    /* Compact: between related items */
--space-3: 12px;   /* Default: input padding, small gaps */
--space-4: 16px;   /* Standard: card padding, field gaps */
--space-5: 20px;   /* Comfortable: card padding (preferred) */
--space-6: 24px;   /* Spacious: between card groups, sections */
--space-8: 32px;   /* Section: between major content blocks */
--space-10: 40px;  /* Page: major section separation */
--space-12: 48px;  /* Hero: above-the-fold breathing room */
```

### Shadows
```css
/* Subtle — for borders and dividers */
box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);

/* Small — default card elevation */
box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08),
            0 4px 12px rgba(0, 0, 0, 0.04);

/* Medium — hover states, active cards */
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);

/* Large — modals, popovers, dropdowns */
box-shadow: 0 10px 40px rgba(0, 0, 0, 0.12);

/* Colored — primary action buttons */
box-shadow: 0 2px 8px rgba(99, 102, 241, 0.3);
```

---

## Context Override

Rules in this file are defaults, not laws. The parent [SKILL.md](SKILL.md) "Adapt to Project" section applies: if the project has established tokens/patterns, USE THEM. Before flagging a violation, ask: "does this serve a functional purpose for the user?" If yes, the rule doesn't apply in this context.

**Override does NOT apply to**: accessibility requirements (a11y subsections), focus state requirements, minimum touch targets for primary actions.

---

## Buttons

```css
.btn {
  padding: 10px 18px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 14px;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary {
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  color: white;
  box-shadow: 0 2px 8px rgba(99, 102, 241, 0.3);
}

.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.4);
}

.btn-secondary {
  background: #f1f5f9;
  color: #475569;
}

.btn-secondary:hover {
  background: #e2e8f0;
}
```

### Rules
- **ONE primary button per viewport section.** The primary action must be visually isolated. [Von Restorff: the item that differs is remembered]
- **Minimum touch target: 44x44px** (padding counts). [Fitts's Law: larger targets = faster acquisition]
- **ALL 6 states required**: default, hover, active, focus, disabled, loading. Missing any = broken feedback loop. [Norman: feedback]
- **Destructive buttons**: red/outline style, NEVER primary gradient. Require confirmation for irreversible actions. [Nielsen H5: error prevention]
- **Loading state**: spinner replaces label text, button stays same width to prevent layout shift.

### a11y
- Focus ring must be visible — use `outline` or `ring`, not just color change
- Icon-only buttons: `aria-label="Delete item"` (describe the action, not the icon)
- Disabled state: `aria-disabled="true"` + `pointer-events: none` (not just visual dimming)
- Non-submit buttons: always `type="button"` to prevent accidental form submission

---

## Cards

```css
.card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08),
              0 4px 12px rgba(0, 0, 0, 0.04);
  border: 1px solid #e2e8f0;
  transition: all 0.2s ease;
}

.card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  border-color: #c7d2fe;
}
```

### Rules
- **Clickable cards MUST show affordance**: `cursor-pointer` + hover shadow lift + focus ring. If it doesn't look interactive, users won't click it. [Norman: affordances/signifiers]
- **Internal content hierarchy**: title -> key metric -> supporting details -> action. [Gestalt: proximity groups related content]
- **Maximum 3 badges per card.** More = visual noise that slows scanning. [Miller: cognitive load]
- **Card groups: use CSS Grid** (not flexbox) for equal heights in a row. `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`

### a11y
- Clickable cards: use `<a>` or `<button>` as the root element, or `role="link"`/`role="button"`
- Card groups: `role="list"` on container, `role="listitem"` on cards (for screen reader navigation)
- Ensure DOM/focus order matches visual order

---

## Inputs & Forms

```css
.input {
  width: 100%;
  padding: 10px 14px;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 14px;
  background: #f8fafc;
  transition: all 0.2s ease;
}

.input:focus {
  border-color: #6366f1;
  background: white;
  outline: none;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.input::placeholder {
  color: #94a3b8;
}
```

```css
.label {
  display: block;
  font-size: 12px;
  font-weight: 600;
  color: #475569;
  margin-bottom: 6px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
```

### Rules
- **Labels ALWAYS above field** — never use placeholder as the only label (it vanishes on focus). [Nielsen H6: recognition over recall]
- **Validate inline on blur**, not on keystroke. Users need to finish typing before seeing validation. [Wroblewski]
- **Group related fields**: max 3-5 per visual group, separated by 24-32px from the next group. [Miller: chunking]
- **Single-column layout for forms.** Two-column forms reduce completion rate. [Wroblewski research]
- **Error messages**: red text + error icon, placed below the specific field. State what's wrong AND how to fix it. Preserve all user input on error. [Nielsen H9: help recover from errors]

### a11y
- Every input MUST have an associated `<label>` with matching `htmlFor`/`id`
- Error messages linked via `aria-describedby` on the input
- Required fields: `aria-required="true"` + visual indicator (asterisk, not color alone)
- Use semantic input types: `type="email"`, `type="tel"`, `type="url"` (triggers appropriate mobile keyboards)

---

## Badges & Status Indicators

```tsx
// Success/positive
<Badge className="bg-emerald-100 text-emerald-700">Good Deal</Badge>

// Warning/neutral
<Badge className="bg-amber-100 text-amber-700">Fair</Badge>

// Info/highlight
<Badge className="bg-purple-100 text-purple-700">2.1 cpp</Badge>

// With icon
<Badge className="bg-blue-100 text-blue-700">
  <TrendingUp className="w-3 h-3 mr-1" />
  Trending
</Badge>
```

### Rules
- **Consistent semantic color mapping across the ENTIRE app**: green=positive, red=negative/critical, amber=warning/caution, blue=info/neutral, gray=inactive/default. [Nielsen H4: consistency]
- **Max 3 badges on one element.** Beyond that, the information competes for attention and nothing stands out. [Cognitive load]
- **Never rely on color alone** for meaning — always pair color with text label or icon. [a11y: 8% of men are color blind]

---

## Filter Controls

### Active State Toggle Buttons
```tsx
<Button
  variant={isActive ? "default" : "outline"}
  onClick={() => setIsActive(!isActive)}
  className={isActive ? "bg-purple-600 hover:bg-purple-700" : ""}
>
  <FilterIcon className="w-3.5 h-3.5 mr-1.5" />
  Filter Name
</Button>
```

### Segmented Control
```tsx
<div className="flex items-center gap-1 bg-slate-100 p-1 rounded-lg">
  {options.map(option => (
    <Button
      key={option.value}
      variant={selected === option.value ? "default" : "ghost"}
      size="sm"
      onClick={() => setSelected(option.value)}
      className={selected === option.value
        ? "bg-white shadow-sm"
        : "hover:bg-slate-200"}
    >
      {option.label}
    </Button>
  ))}
</div>
```

### Rules
- **Active filters visually elevated**: filled/colored state distinct from inactive outline. [Gestalt: figure-ground]
- **Show active filter count** on trigger button: "Filters (3)". Users need to know filters are applied without expanding the panel. [Nielsen H1: visibility of system status]
- **"Clear all" always available** when any filter is active. [Nielsen H3: user control and freedom]
- **Filter controls positioned ABOVE or BESIDE** the content they filter. [Norman: mapping — controls near what they affect]
- **For 10+ filter options**: group into categories of 5-7 each. Don't remove options — chunk them. [Hick's Law via grouping, not elimination]

---

## Progress Indicators

### Floating Progress Card
```tsx
<div className="fixed bottom-4 right-4 z-50 animate-in slide-in-from-bottom-4">
  <div className="bg-white rounded-xl shadow-lg border p-4 w-80">
    <div className="flex items-center gap-2 mb-3">
      <div className="p-1.5 bg-indigo-100 rounded-lg">
        <Icon className="w-4 h-4 text-indigo-600" />
      </div>
      <span className="font-semibold">Operation Name</span>
    </div>
    <div className="h-2 bg-slate-100 rounded-full overflow-hidden mb-3">
      <div
        className="h-full bg-gradient-to-r from-indigo-500 to-indigo-600 transition-all"
        style={{ width: `${progress}%` }}
      />
    </div>
    <div className="flex justify-between text-sm">
      <span className="text-slate-600">Searching 103 destinations...</span>
      <span className="text-slate-500 tabular-nums">~2m 30s</span>
    </div>
  </div>
</div>
```

### Timing Rules
```tsx
// Use tabular-nums for all numeric displays (prevents layout jitter)
<span className="tabular-nums">~{minutes}m {seconds}s</span>

// Cap progress at 95% until actually complete
const progress = Math.min((elapsed / estimated) * 100, 95);

// Pulse animation when finishing
className={phase === "finishing" ? "animate-pulse" : ""}
```

### Rules
- **<200ms**: no indicator needed (feels instant). [Doherty Threshold]
- **200ms-1s**: skeleton screen matching content layout.
- **1s-10s**: progress bar (determinate) or skeleton with label (indeterminate).
- **10s+**: progress bar + time estimate (`tabular-nums`) + cancel button.
- **NEVER replace all content with a single spinner.** Keep navigation visible. Skeleton in the content area only. [Nielsen H1: visibility of system status]

---

## Dark Mode

```css
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0f172a;
    --bg-secondary: #1e293b;
    --text: #f1f5f9;
    --text-secondary: #94a3b8;
    --border: #334155;
  }
}
```

### Rules
- **Dark != inverted.** Surfaces elevate with lighter shades (dark-700 -> dark-600 -> dark-500). Background is darkest; cards/modals are lighter.
- **Reduce saturation** of accent colors 10-20% in dark mode — vibrant hues on dark backgrounds cause eye strain.
- **Shadows don't work in dark mode** — they're invisible against dark backgrounds. Use subtle `border` or lighter background instead for elevation.

---

## Animations & Transitions

```css
/* Default for most elements */
transition: all 0.2s ease;

/* For hover effects */
transition: transform 0.15s ease, box-shadow 0.2s ease;

/* Button press */
.btn:active { transform: translateY(0) scale(0.98); }

/* Hover lift */
.card:hover { transform: translateY(-2px); }

/* Fade in */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-4px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-in { animation: fadeIn 0.2s ease; }
```

### Purpose Framework
Every animation MUST serve exactly one purpose:
1. **Orient**: Where did this come from? (slide-in from source direction)
2. **Focus**: Look here. (fade-in, scale-up on the important element)
3. **Feedback**: Your action worked. (button press depression, toggle slide, success checkmark)
4. **Signify**: You can interact with this. (subtle pulse on a draggable element)

If an animation doesn't serve one of these four purposes, remove it.

- **Duration**: <200ms for micro-feedback, 200-400ms for state transitions, never >500ms.
- **Easing**: `ease-out` for elements entering the viewport, `ease-in` for elements leaving.
- **ALWAYS respect `prefers-reduced-motion`**: wrap animations in `@media (prefers-reduced-motion: no-preference)` or use Tailwind's `motion-safe:` prefix. [a11y: vestibular disorders]
- **Anti-pattern**: bouncing icons, decorative parallax, entrance animations that replay on every page load, transitions >500ms that feel sluggish.

---

## Responsive Patterns

### Breakpoints (Mobile-First)
```css
/* Mobile is the default (unprefixed) */
@media (min-width: 640px) { /* sm */ }
@media (min-width: 768px) { /* md */ }
@media (min-width: 1024px) { /* lg */ }
@media (min-width: 1280px) { /* xl */ }
```

Design for mobile constraints first, then progressively add complexity for larger screens. [Wroblewski: mobile-first forces prioritization of what truly matters]

### Flexible Layouts
```css
/* Flex row that wraps */
.flex-row {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

/* Grid that adapts */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}
```

### Rules
- **Touch targets: 44x44px minimum** on mobile. [Fitts's Law]
- **Data tables -> card lists on mobile.** Tables with 5+ columns don't work on small screens. Transform each row into a card.
- **Full-width buttons on mobile.** Edge-to-edge buttons are easier to tap in the thumb zone.
- **Collapse navigation** to bottom tab bar (4-5 items) or hamburger + drawer on mobile.
