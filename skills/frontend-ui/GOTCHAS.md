---
name: frontend-ui-gotchas
description: Debugging tips, framework gotchas, and anti-patterns for frontend development.
---

# Frontend Gotchas & Debugging

## Flexbox Gotchas

### Overflow in Flex Children (CRITICAL)

Flex children have `min-width: auto` by default, which prevents them from shrinking below content size. This breaks `overflow-x: auto` scrolling.

**Symptom:** Horizontal scroll container expands beyond parent instead of scrolling.

**Fix:** Add `min-w-0` to flex children that need to shrink:
```tsx
{/* Parent with overflow-hidden */}
<div className="flex overflow-hidden">
  {/* Child needs min-w-0 to allow shrinking */}
  <div className="flex-1 min-w-0">
    {/* This will now scroll instead of expanding */}
    <div className="overflow-x-auto">...</div>
  </div>
</div>
```

---

## shadcn/ui Gotchas

### Button as Link (Navigation Buttons)

**Wrong** - Button inside Link can have click event issues:
```tsx
<Link href="/deals/123">
  <Button>View Deal</Button>  // Click may not navigate!
</Link>
```

**Correct** - Use `asChild` prop:
```tsx
<Button asChild>
  <Link href="/deals/123">View Deal</Link>
</Button>
```

The `asChild` pattern passes Button's styles to Link, making Link the actual rendered element.

### Select with Form State

When using Select in forms, ensure value is controlled:
```tsx
// Wrong - uncontrolled can cause hydration issues
<Select onValueChange={setFilter}>

// Correct - controlled
<Select value={filter} onValueChange={setFilter}>
```

---

## Filter UI vs Logic Mismatch

A common bug pattern: **UI shows a filter control but the filtering logic is missing**.

### Symptoms
- Filter appears in UI with active state
- Selecting filter updates UI (badges, chips)
- But data doesn't actually filter

### Diagnosis Checklist
1. **Check the filter state** - Is it being set? (console.log)
2. **Check the filtering logic** - Search for `filter` or `useMemo` that processes data
3. **Compare filters in UI vs logic** - Often one filter is added to UI but not to the data filtering

### Example Fix
```tsx
// UI has region AND country filters, but logic only had region:
const filteredDeals = useMemo(() => {
  let result = deals;

  // Region filter existed
  if (filters.regions.length > 0) {
    result = result.filter(d => filters.regions.includes(d.region));
  }

  // Country filter was MISSING - add it!
  if (filters.countries.length > 0) {
    result = result.filter(d => filters.countries.includes(d.country));
  }

  return result;
}, [deals, filters]);
```

### Prevention
When adding a new filter to UI:
1. Add the filter control (dropdown, checkbox, etc.)
2. Add state management (context, useState)
3. **Add filtering logic** (useMemo or useEffect that filters data)
4. Test by selecting the filter and verifying data changes

---

## Data Display Sanity Checks

Before displaying calculated values (percentages, scores, rankings), verify they make sense:

### Domain-Specific Reality Checks
```
Flight discounts: 10-30% is normal, 50%+ is rare, 70%+ needs verification
Star ratings: Should cluster around 3-4, not all 5s
Conversion rates: 1-5% is typical, 50%+ means bad data
Price comparisons: If "savings" exceed the item's typical value, verify the calculation
```

**Important**: Outliers aren't always bugs. A 70% flight discount could be:
- A calculation bug (comparing one-way price to round-trip average) -> fix the code
- A genuine mistake fare -> flag it as exceptional, don't dismiss it

The check is: **verify the calculation is correct**, not **reject unusual values**.

### Common Causes of Unrealistic Numbers

**1. Mixed-type data in averages**
```typescript
// BAD: Mixing one-way ($200) and round-trip ($400) corrupts the average
priceHistory.avgPrice = 300  // Meaningless number

// GOOD: Separate by category
priceHistory.avgOneWay = 200
priceHistory.avgRoundTrip = 400
```

**2. Wrong baseline for comparison**
```typescript
// BAD: Comparing one-way price against round-trip average
discount = (avgRoundTrip - oneWayPrice) / avgRoundTrip  // 50%+ "discount"

// GOOD: Match comparison types
discount = (avgOneWay - oneWayPrice) / avgOneWay  // Realistic discount
```

**3. Stale or skewed historical data**
- Old data from different market conditions
- Outliers (mistake fares, premium cabins) polluting averages
- Small sample sizes giving unreliable statistics

### Prevention
- Add domain-specific validation before displaying ("if discount > 50%, flag for review")
- Log calculations so you can trace how values were derived
- Show raw data alongside calculated values during development

---

## Tailwind Gotchas

### Class Override Conflicts
When using `cn()` (shadcn/ui's class merge utility):
- Later classes override earlier ones for the same property.
- BUT: `p-4` does NOT override `px-2 py-3` — directional classes have higher specificity than shorthand. Use matching specificity levels.
- Custom values: use arbitrary value syntax `w-[137px]` when no design token exists.

### Dynamic Classes
Tailwind purges unused classes at build time by scanning source for complete class strings.

```tsx
// WRONG - Tailwind can't find these at build time
const bgColor = `bg-${severity}-500`  // Purged!

// CORRECT - Use a lookup object with complete class strings
const severityColors = {
  critical: 'bg-red-500',
  high: 'bg-orange-500',
  medium: 'bg-amber-500',
  low: 'bg-green-500',
} as const
```

### Responsive Class Order
Mobile-first means the unprefixed class is the mobile default:
```tsx
// Show on mobile, hide on desktop
className="block md:hidden"

// Hide on mobile, show on desktop
className="hidden md:block"
```

---

## Next.js UI Gotchas

### Client vs Server Components
- `useState`, `useEffect`, event handlers -> `"use client"` directive required at top of file.
- shadcn/ui components that use internal state (Dialog, Select, DropdownMenu) -> must be rendered inside a client component or wrapped in one.
- Images from external domains -> configure `next.config.js` `remotePatterns`.

### Hydration Mismatch
Server and client HTML must match exactly on first render. Common causes:

**Date/time rendering** (server timezone != client timezone):
```tsx
// WRONG - Different on server vs client
<span>{new Date().toLocaleString()}</span>

// CORRECT - Render on client after mount
const [mounted, setMounted] = useState(false)
useEffect(() => setMounted(true), [])
if (!mounted) return <Skeleton className="h-4 w-24" />
return <span>{new Date().toLocaleString()}</span>
```

**window/localStorage access during render**:
```tsx
// WRONG - window doesn't exist on server
const theme = localStorage.getItem('theme')

// CORRECT - Access in useEffect
const [theme, setTheme] = useState('light')
useEffect(() => {
  setTheme(localStorage.getItem('theme') || 'light')
}, [])
```

### Layout Shift (CLS)
- Images without explicit `width`/`height` cause layout shift.
- Use Next.js `<Image>` with `width` + `height` props, or `fill` + `sizes`.
- Font loading: use `next/font` to eliminate FOIT/FOUT.
- Skeleton screens should match the exact dimensions of loaded content.
