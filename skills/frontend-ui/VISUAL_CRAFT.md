---
name: frontend-ui-visual-craft
description: Advanced visual accent techniques for premium UI moments. Glassmorphism, gradients, depth, micro-interactions, dark mode, texture. Every technique includes code, dark mode variant, a11y guard, and performance note.
---

# Visual Craft — Advanced Accent Techniques

## When to Use This File

- Hero sections and landing pages
- Empty states that need visual interest
- Premium/marketing surfaces (pricing cards, feature showcases)
- Command palettes, modals, and overlay surfaces
- When the user explicitly asks for "wow factor" or "premium feel"

**NOT for**: data tables, form inputs, settings pages, admin panels.
Data-dense views follow Tufte principles (see DATA_DISPLAY.md). Beauty fundamentals (shadows, easing, type scale, spacing) live in COMPONENTS.md and PATTERNS.md and apply to EVERY task.

## Priority Hierarchy (Always Applies)

1. **Function** — Does it work?
2. **Accessibility** — Can everyone use it? (WCAG AA minimum)
3. **Beauty** — Does it feel crafted?

If a visual effect breaks contrast or triggers motion sensitivity, **skip it**. A gorgeous modal that fails contrast is a broken modal.

---

## 1. Glassmorphism

Frosted glass surfaces that float over content — modals, command palettes, overlays, nav bars.

```css
/* Light mode */
.glass {
  background: rgba(255, 255, 255, 0.70);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.20);
  border-radius: 12px;
}

/* Dark mode */
.glass-dark {
  background: rgba(15, 23, 42, 0.80);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.05);
}
```

```tsx
{/* Tailwind */}
<div className="bg-white/70 backdrop-blur-xl border border-white/20 rounded-xl
                dark:bg-gray-900/80 dark:border-white/5">
```

### Rules
- **Minimum opacity**: `bg-white/70` in light mode, `bg-gray-900/80` in dark. Lower opacities fail contrast.
- **Always test** text contrast against your **darkest possible background** — glass overlays vary.
- **Use for floating surfaces only**: modals, command palettes, overlays, sticky navs. Never for cards or form containers.
- **Pair with subtle shadow**: `shadow-lg` adds grounding. Glass without shadow feels like it's pasted on.

### a11y
- Verify 4.5:1 contrast ratio with content visible through the glass
- Provide solid-color fallback for browsers without `backdrop-filter` support
- Test with high-contrast mode enabled

### Performance
- **Max 3 blurred elements** per viewport. Each `backdrop-filter` creates a GPU composite layer.
- **Mobile fallback**: Replace blur with higher opacity on small screens:
  ```css
  @media (max-width: 768px) {
    .glass { background: rgba(255, 255, 255, 0.92); backdrop-filter: none; }
  }
  ```

---

## 2. Gradient Craft

Gradients add warmth, depth, and visual direction. Use strategically — not on everything.

### Subtle Background Warmth
```tsx
{/* Barely visible — adds life to flat surfaces */}
<div className="bg-gradient-to-br from-white via-white to-indigo-50/40">
```

### Hero Gradient
```tsx
{/* Bold, directional — for primary visual areas */}
<div className="bg-gradient-to-r from-indigo-600 to-indigo-400
                dark:from-indigo-500 dark:to-indigo-700">
```

### Gradient Text (Headings Only)
```tsx
<h1 className="bg-clip-text text-transparent
               bg-gradient-to-r from-indigo-500 to-purple-500
               dark:from-indigo-400 dark:to-purple-400
               text-4xl font-bold tracking-tight">
  Beautiful Heading
</h1>
```

### Animated Gradient (Loading/Premium States)
```css
.gradient-animated {
  background: linear-gradient(-45deg, #6366f1, #8b5cf6, #6366f1);
  background-size: 200% auto;
  animation: gradient-shift 3s ease infinite;
}

@keyframes gradient-shift {
  0% { background-position: 0% center; }
  50% { background-position: 100% center; }
  100% { background-position: 0% center; }
}
```

### Mesh Gradient (Organic Blending)
```css
.mesh-gradient {
  background:
    radial-gradient(at 40% 20%, rgba(99, 102, 241, 0.15) 0px, transparent 50%),
    radial-gradient(at 80% 0%, rgba(139, 92, 246, 0.1) 0px, transparent 50%),
    radial-gradient(at 0% 50%, rgba(59, 130, 246, 0.08) 0px, transparent 50%);
}
```

### Rules
- **Gradient direction matters**: `to-r` = left-to-right reading flow. `to-br` = forward/down energy.
- **Max 3 colors** per gradient. More = muddy.
- **Dark mode**: reduce saturation 20-30% and shift endpoints darker. Vibrant gradients on dark backgrounds cause eye strain.
- **Never gradient body text** — only headings. Gradient on small text is unreadable.

### a11y
- Gradient text: verify BOTH endpoint colors meet 4.5:1 contrast against the background
- Animated gradients: wrap in `@media (prefers-reduced-motion: no-preference)`

### Performance
- Static gradients: zero cost.
- Animated gradients: use `will-change: background-position` and `transform: translateZ(0)` for GPU acceleration.

---

## 3. Depth & Layering

Creating spatial hierarchy through visual stacking — makes interfaces feel three-dimensional.

### Spatial Hierarchy Through Combined Techniques
```tsx
{/* Background layer — subtle, recessed */}
<div className="bg-gray-50 dark:bg-gray-950">

  {/* Content layer — primary surface */}
  <div className="bg-white dark:bg-gray-900 shadow-sm rounded-xl">

    {/* Elevated element — floats above content */}
    <div className="bg-white dark:bg-gray-800 shadow-lg rounded-lg
                    ring-1 ring-black/5 dark:ring-white/5">
    </div>
  </div>
</div>
```

### Background Texture Layers
```css
/* Subtle dot pattern — adds depth without distraction */
.textured-bg {
  background-image: radial-gradient(circle, rgba(0,0,0,0.04) 1px, transparent 1px);
  background-size: 24px 24px;
}

/* Dark mode variant */
.textured-bg-dark {
  background-image: radial-gradient(circle, rgba(255,255,255,0.03) 1px, transparent 1px);
  background-size: 24px 24px;
}
```

### Focus Blur (Modal Background)
```tsx
{/* When modal opens, blur the page behind it */}
<div className={cn(
  "transition-all duration-300",
  isModalOpen && "blur-sm scale-[0.99] brightness-[0.7]"
)}>
  {/* Page content */}
</div>
```

### Rules
- **Three layers maximum**: background → content → floating. More layers = visual confusion.
- **Each layer needs visual distinction**: different background color, shadow level, OR border.
- **Depth reinforces hierarchy**: the most important element should be the "closest" (highest shadow, lightest surface in dark mode).

### a11y
- Background blur must not obscure content users need to read
- Focus management must move to the floating layer (modal/dialog)

---

## 4. Micro-Interactions for Delight

Small, purposeful animations that make the interface feel alive. Every interaction below MUST be wrapped in `@media (prefers-reduced-motion: no-preference)`.

### Button Press Choreography
```css
.btn-craft {
  transition:
    transform 150ms cubic-bezier(0.4, 0, 0.2, 1),
    box-shadow 200ms cubic-bezier(0.4, 0, 0.2, 1),
    filter 150ms cubic-bezier(0.4, 0, 0.2, 1);
}

/* Hover: lift + brighten */
.btn-craft:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
  filter: brightness(1.05);
}

/* Press: depress + dim */
.btn-craft:active {
  transform: translateY(0) scale(0.98);
  box-shadow: 0 1px 3px rgba(99, 102, 241, 0.2);
  filter: brightness(0.98);
}
```

### Input Focus Sequence
```css
.input-craft {
  border: 2px solid var(--gray-200);
  background: var(--gray-50);
  box-shadow: 0 0 0 0px transparent;
  transition:
    border-color 200ms cubic-bezier(0.4, 0, 0.2, 1),
    box-shadow 200ms cubic-bezier(0.4, 0, 0.2, 1),
    background-color 200ms cubic-bezier(0.4, 0, 0.2, 1);
}

.input-craft:focus {
  border-color: var(--primary);
  background: white;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
  outline: none;
}
```

### Toggle Animation
```tsx
<button
  className={cn(
    "relative w-11 h-6 rounded-full transition-colors duration-200",
    "focus:ring-2 focus:ring-primary/30 focus:ring-offset-2",
    isOn ? "bg-indigo-600" : "bg-gray-200 dark:bg-gray-700"
  )}
>
  <span className={cn(
    "absolute top-0.5 left-0.5 w-5 h-5 bg-white rounded-full shadow-sm",
    "transition-transform duration-200 cubic-bezier(0.34, 1.56, 0.64, 1)",
    isOn && "translate-x-5"
  )} />
</button>
```

### List Item Stagger
```tsx
{items.map((item, index) => (
  <div
    key={item.id}
    className="animate-in fade-in slide-in-from-bottom-2"
    style={{
      animationDelay: `${index * 50}ms`,
      animationFillMode: 'backwards'
    }}
  >
    {/* Item content */}
  </div>
))}
```

### Success Checkmark (SVG Stroke Animation)
```css
.checkmark-path {
  stroke-dasharray: 30;
  stroke-dashoffset: 30;
  animation: draw-check 400ms cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
}

@keyframes draw-check {
  to { stroke-dashoffset: 0; }
}
```

### Number Count-Up
```tsx
// CSS approach: use tabular-nums + transition on width
<span className="tabular-nums inline-block transition-all duration-300">
  {animatedValue}
</span>

// JS approach for smooth counting:
// Use requestAnimationFrame to interpolate from startValue to endValue over 600ms
```

### Rules
- **Subtle > dramatic**. The best micro-interactions are barely noticed consciously but intuitively felt.
- **Every animation serves exactly ONE purpose**: orient, focus, feedback, or signify.
- **Never animate for decoration** — if removing the animation doesn't reduce usability, remove it.
- **Stagger limit**: max 8-10 items. Beyond that, the stagger takes too long and feels slow.

---

## 5. Premium Dark Mode

Dark mode is NOT inverted light mode. It's a distinct aesthetic with its own rules.

### Surface Elevation (Shadows Don't Work on Dark)
```css
:root[data-theme="dark"] {
  --surface-base: #0f172a;    /* Deepest — page background */
  --surface-raised: #1e293b;  /* Cards, panels */
  --surface-elevated: #334155; /* Dropdowns, popovers */
  --surface-floating: #475569; /* Modals, command palettes */
}
```
Each surface level gets progressively lighter. This creates depth without shadows.

### Border-Based Separation
```tsx
{/* Dark mode: replace shadow with subtle border */}
<div className="bg-white shadow-sm dark:bg-gray-800 dark:shadow-none dark:border dark:border-white/[0.06]">
```

### Accent Glow Effects
```css
/* Replace colored shadows with soft glow */
.btn-primary-dark {
  box-shadow: 0 0 15px rgba(99, 102, 241, 0.20);
}

.btn-primary-dark:hover {
  box-shadow: 0 0 25px rgba(99, 102, 241, 0.30);
}
```

### Saturation Reduction
```css
/* Reduce accent saturation 15-25% in dark mode */
:root[data-theme="dark"] {
  --primary: #818cf8;     /* indigo-400 — softer than indigo-600 */
  --success: #6ee7b7;     /* emerald-300 */
  --warning: #fcd34d;     /* amber-300 */
  --error: #fca5a5;       /* red-300 */
}
```

### Text Hierarchy
```css
:root[data-theme="dark"] {
  --text-primary: #f1f5f9;   /* gray-100 — main text */
  --text-secondary: #94a3b8; /* gray-400 — supporting text */
  --text-muted: #64748b;     /* gray-500 — captions, metadata */
}
```

### Subtle Noise Texture (Prevents "Void" Feeling)
```css
.dark-bg::after {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  opacity: 0.025;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.7' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

### Rules
- **Never just invert**. Dark mode requires separate color tokens, not CSS `filter: invert()`.
- **Depth through lightness**: lighter surfaces = higher elevation. Opposite of light mode.
- **Test readability**: `text-gray-100` on `bg-gray-900` = 15.4:1 contrast. `text-gray-400` on `bg-gray-900` = 5.6:1. Both pass AA.
- **Reduce ALL color vibrancy** in dark mode — including success/error/warning colors.

---

## 6. Shimmer & Loading Polish

Upgrade loading skeletons from gray pulse to gradient shimmer.

### Gradient Shimmer Effect
```css
.shimmer {
  background: linear-gradient(
    90deg,
    var(--gray-200) 25%,
    var(--gray-100) 50%,
    var(--gray-200) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* Dark mode */
.shimmer-dark {
  background: linear-gradient(
    90deg,
    var(--gray-800) 25%,
    var(--gray-700) 50%,
    var(--gray-800) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}
```

```tsx
{/* Tailwind shimmer skeleton */}
<div className="h-4 w-2/3 rounded bg-gradient-to-r from-gray-200 via-gray-100 to-gray-200
                dark:from-gray-800 dark:via-gray-700 dark:to-gray-800
                bg-[length:200%_100%] animate-[shimmer_1.5s_ease-in-out_infinite]" />
```

### Progressive Reveal
```tsx
{/* Items fade in with stagger as data loads */}
{items.map((item, i) => (
  <div
    key={item.id}
    className="animate-in fade-in duration-300"
    style={{ animationDelay: `${i * 75}ms`, animationFillMode: 'backwards' }}
  >
    <Card>{/* ... */}</Card>
  </div>
))}
```

### Rules
- Shimmer direction should match reading direction (left-to-right in LTR)
- Skeleton shapes MUST match the exact layout of loaded content
- Progressive reveal: max 8 items staggered, rest appear instantly
- a11y: `aria-busy="true"` on loading containers, announce completion

---

## 7. Typography Art

Display-level typography techniques for headings and hero text.

### Display Headings
```tsx
<h1 className="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight
               leading-[1.1] text-gray-900 dark:text-gray-50">
  Build something<br />
  <span className="text-indigo-600 dark:text-indigo-400">beautiful</span>
</h1>
```

### Responsive Font Sizing (Fluid)
```css
/* Scales smoothly from mobile to desktop — no breakpoint jumps */
.display-heading {
  font-size: clamp(1.75rem, 4vw + 0.5rem, 3.5rem);
  line-height: 1.1;
  letter-spacing: -0.025em;
  font-weight: 700;
}
```

### Text Shadow for Depth (Over Images)
```tsx
<h1 className="[text-shadow:0_2px_4px_rgba(0,0,0,0.15)]">
  Heading Over Image
</h1>
```

### Accent Word Highlighting
```tsx
<h2 className="text-3xl font-bold tracking-tight">
  Stop searching.{' '}
  <span className="relative">
    <span className="relative z-10">Start finding.</span>
    <span className="absolute bottom-1 left-0 right-0 h-3 bg-indigo-200/50 dark:bg-indigo-500/20 -z-0" />
  </span>
</h2>
```

### Rules
- Display techniques (gradient text, clamp sizing) for headings ONLY — never body text
- `tracking-tight` on anything `text-2xl` and above — large type needs tightening
- `leading-[1.1]` for display headings — tighter than body for visual impact
- Color accent on ONE word/phrase per heading — more dilutes the emphasis

---

## 8. Texture & Materiality

Subtle textures that add tactile quality and prevent flat-design sterility.

### Noise Overlay (Adds Grain/Depth)
```css
.textured::before {
  content: '';
  position: absolute;
  inset: 0;
  opacity: 0.03;
  pointer-events: none;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

### Warm Paper Texture
```tsx
{/* Very faint warm gradient — organic, not digital */}
<div className="bg-gradient-to-br from-orange-50/20 via-transparent to-amber-50/10">
```

### Frosted Surface (Glass-Lite)
```tsx
{/* Lighter than full glassmorphism — less performance cost */}
<div className="bg-white/50 dark:bg-gray-900/50 backdrop-blur-sm
                border border-gray-200/50 dark:border-white/5">
```

### Rules
- Noise opacity: **2-4% maximum**. More becomes visible distraction.
- Texture on **background layers only** — never on text-containing elements where it could reduce readability.
- Test texture visibility on both light and dark modes — adjust opacity for each.
- Paper/warmth textures work for lifestyle/consumer apps. Skip for developer/enterprise tools.

---

## 9. The Polish Checklist

15 micro-details that separate "good enough" from "beautiful." Run this before shipping any UI:

- [ ] **ONE border-radius** used consistently across all components (12px default)
- [ ] **Layered shadows** (2 shadows per level) — never a single flat `shadow-md`
- [ ] **Consistent shadow direction** — all shadows cast down-right
- [ ] **Named easing curves** on all transitions — no bare `ease` or `linear`
- [ ] **Hover = transform + shadow + color** combined — never just background color change
- [ ] **Page background is off-white** (`bg-gray-50` / `dark:bg-gray-950`) — not pure white/black
- [ ] **Modular type scale** — no arbitrary font sizes outside the scale
- [ ] **Headings use `tracking-tight`**, uppercase labels use `tracking-wide`
- [ ] **Max 3 font weights** visible per view (400, 500/600, 700)
- [ ] **Macro whitespace** (48-64px / `space-y-12`+) between major page sections
- [ ] **Focus rings match brand color** — `ring-2 ring-primary/30 ring-offset-2`
- [ ] **Numbers use `tabular-nums`** for stable layout width
- [ ] **Dark mode uses surface elevation** (lighter surfaces = higher) — not shadows
- [ ] **All animations wrapped** in `prefers-reduced-motion: no-preference`
- [ ] **Color follows 60/30/10** — 60% neutral, 30% secondary, 10% accent

---

## 10. Performance Budget

Visual beauty must not come at the cost of janky interactions.

| Technique | Cost | Budget | Fallback |
|-----------|------|--------|----------|
| `backdrop-filter: blur()` | GPU composite layer | Max 3 per viewport | `bg-white/90` without blur on mobile |
| Colored `box-shadow` | Repaint on animation | Static only; don't animate | Use `filter: drop-shadow()` for animated |
| Animated gradients | GPU texture + paint | `will-change: background-position` | Static gradient on mobile |
| `transition: all` | Jank (animates layout props) | **Never use.** Specify properties. | List each property explicitly |
| List stagger (50ms × N) | Blocks perceived readiness | Max 8-10 items | Items 9+ appear instantly |
| Noise/texture overlays | Extra paint layer | One overlay per page | Skip on `prefers-reduced-data` |

### Mobile-First Performance Rule
```css
/* Apply expensive effects only on capable devices */
@media (min-width: 768px) {
  .glass { backdrop-filter: blur(12px); }
}

/* Mobile gets solid fallback */
.glass {
  background: rgba(255, 255, 255, 0.92);
}
```

### GPU Acceleration Hints
```css
/* Force GPU compositing for animated elements */
.animated-element {
  will-change: transform;
  transform: translateZ(0);
}
```

Use `will-change` sparingly — on the specific elements being animated, not globally. Remove after animation completes if it's a one-time animation.
