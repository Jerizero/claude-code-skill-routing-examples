---
name: frontend-ui-patterns
description: Page layout patterns, navigation rules, interaction patterns, and UI state management. Structural recipes for common interface problems.
---

# Layout & Interaction Patterns

## Context Override

Rules in this file are defaults, not laws. The parent [SKILL.md](SKILL.md) "Adapt to Project" section applies. Key overrides:
- "Never top bar AND sidebar simultaneously" — apps like Gmail and Notion prove this works when the two navs serve different scopes (global vs local). If both navs have clear, distinct purposes, the rule doesn't apply.
- "Every data-dependent view MUST handle all 5 states" — means all 5 states **that apply**. A read-only summary dashboard may legitimately only need Loading + Error + Ideal.
- "Single-column layout for forms" — applies to user-facing public forms. Admin/power-user forms with many fields may use multi-column when the fields are logically grouped.

**Override does NOT apply to**: keyboard navigability, error state handling (never "something went wrong" without an action), skip-to-content links on pages with navigation.

---

## Page Layouts

### Dashboard Layout (Data-Heavy Apps)
```
┌──────────────────────────────────────────┐
│ Sidebar (240px)  │  Main (scrollable)    │
│ ┌──────────────┐ │ ┌──────────────────┐  │
│ │ Logo         │ │ │ Breadcrumb + Title│  │
│ │ Nav Items    │ │ ├──────────────────┤  │
│ │              │ │ │ KPI Strip        │  │
│ │              │ │ ├──────────────────┤  │
│ │              │ │ │ Primary Content  │  │
│ │              │ │ │ (2/3 width)      │  │
│ │ User Menu    │ │ │ + Secondary (1/3)│  │
│ └──────────────┘ │ └──────────────────┘  │
└──────────────────────────────────────────┘
```
- **Sidebar**: logo at top, nav items in middle, user menu at bottom. [Serial Position: first and last items are remembered — logo and profile anchored]
- **Main area**: header bar (breadcrumb + page title + action buttons) -> content area
- **Content area**: KPI strip -> primary visualization/data -> secondary panels
- **Sidebar collapses** to icon-only on tablet, hidden on mobile with hamburger toggle.

### List-Detail (Master-Detail)
```
┌─────────────────────────────────────┐
│ List (1/3)      │  Detail (2/3)     │
│ ┌─────────────┐ │ ┌──────────────┐  │
│ │ Filter bar  │ │ │ Item Header  │  │
│ ├─────────────┤ │ ├──────────────┤  │
│ │ Item 1      │ │ │ Full content │  │
│ │ Item 2 ←────│─│─│ for selected │  │
│ │ Item 3      │ │ │ item         │  │
│ │ ...         │ │ │              │  │
│ └─────────────┘ │ └──────────────┘  │
└─────────────────────────────────────┘
```
- **List panel**: compact items, filterable, sortable. Active item highlighted with accent border or background.
- **Detail panel**: full information for the selected item.
- **Mobile**: list view -> tap -> detail view (navigation stack, not side-by-side).
- **Use for**: email/messaging, deal browsing, property lists, violation inspection.

### Content + Sidebar
```tsx
<div className="grid lg:grid-cols-3 gap-8">
  {/* Main content - 2 columns on large screens */}
  <div className="lg:col-span-2">
    {/* Cards, tables, lists */}
  </div>

  {/* Sidebar - 1 column */}
  <div className="space-y-6">
    {/* Widgets, stats, CTAs */}
  </div>
</div>
```
- Main content: 2/3 or more of width. This is the primary workspace.
- Sidebar: supplementary widgets, stats, quick actions, promotional cards.
- On mobile: sidebar stacks below main content.

### Promotional Card (Sidebar CTA)
```tsx
<div className="bg-gradient-to-br from-indigo-500 to-purple-600 rounded-xl p-6 text-white">
  <h3 className="font-semibold mb-2">Call to Action</h3>
  <p className="text-indigo-100 text-sm mb-4">
    Description text here
  </p>
  <Button className="w-full bg-white text-indigo-600 hover:bg-indigo-50">
    Action Button
  </Button>
</div>
```

### Focused Task (Forms, Editors, Checkout)
Full-width content area, max-width 768px, centered. No sidebar, no distractions.
- Use for: checkout flows, onboarding wizards, settings pages, data entry.
- Single focus: one task per screen. Minimize navigation and secondary content.
- Back/cancel always visible in header area.

---

## Navigation

### Rules
- **Top bar** for <=5 items (horizontal layout with text labels).
- **Sidebar** for 5+ items or hierarchical content.
- **Never top bar AND sidebar simultaneously.** Two navigation systems = cognitive overload — users don't know which one to use. [Hick's Law: more choices = slower decisions]
- **Mobile**: bottom tab bar for 4-5 primary items (thumb zone). 6+ items -> bottom bar with "More" that opens a drawer/sheet. [Fitts's Law: bottom of mobile screen = natural thumb position]
- **Breadcrumbs** for hierarchical navigation >2 levels deep (Dashboard > Projects > Project X).
- **Steppers** for linear flows (Step 1: Details -> Step 2: Review -> Step 3: Confirm). Don't use breadcrumbs for linear flows.
- **Most important nav items** at first and last positions. [Serial Position Effect: primacy and recency — users remember endpoints]

### a11y
- `<nav>` landmark with `aria-label` ("Main navigation", "Sidebar navigation")
- Current page: `aria-current="page"` on the active nav item
- Keyboard navigation: Tab moves between items, Enter/Space activates
- Skip-to-content link as first focusable element on the page

---

## The 5 UI States

**Every data-dependent view MUST handle all 5 states.** Designing only the ideal state is the most common frontend quality failure.

### 1. Empty State
```tsx
<div className="flex flex-col items-center justify-center py-16 text-center">
  <div className="p-4 bg-slate-100 rounded-full mb-4">
    <SearchIcon className="w-8 h-8 text-slate-400" />
  </div>
  <h3 className="font-semibold text-lg mb-1">No deals found</h3>
  <p className="text-slate-500 text-sm mb-4 max-w-sm">
    Run your first search to discover flight deals from your home airport.
  </p>
  <Button>Search Flights</Button>
</div>
```
- Illustration or relevant icon (not just text)
- Clear message: what will appear here
- Primary CTA: the action that populates this view
- Anti-pattern: blank white space

### 2. Loading State
- Skeleton screens matching the content layout structure
- Navigation and page chrome stays visible — never a full-page spinner
- For >5s: add descriptive text ("Searching 103 destinations...")
- Use `animate-pulse` for shimmer effect

### 3. Partial State
- Show what you have + loading indicator for what's still coming
- Especially important for: streaming results, multi-source data, paginated loads
- Flight deals streaming search: deals appear as found, progress bar shows remaining destinations

### 4. Error State
```tsx
<div className="flex flex-col items-center justify-center py-16 text-center">
  <div className="p-4 bg-red-50 rounded-full mb-4">
    <AlertCircle className="w-8 h-8 text-red-400" />
  </div>
  <h3 className="font-semibold text-lg mb-1">Search failed</h3>
  <p className="text-slate-500 text-sm mb-4 max-w-sm">
    We couldn't connect to the flight data source. Your filters are still saved.
  </p>
  <Button onClick={retry}>Try Again</Button>
</div>
```
- What happened (plain language)
- What the user can do (Retry, adjust filters, contact support)
- Preserve input and selections
- Anti-pattern: "Something went wrong" with no action

### 5. Ideal State
- The happy path with real data. Design this first — but ship only after 1-4 exist.

---

## Interaction Patterns

### Optimistic UI
Update the UI immediately. Reconcile with the server in the background.
- **Use when**: success rate >99% — toggles, likes, reorders, archive, mark as read
- **Don't use when**: side effects matter to the user — payments, sends, permanent deletes
- **On failure**: revert UI state + show toast explaining the failure + offer retry

### Confirmation Patterns
| Action Type | Pattern |
|---|---|
| Reversible (archive, hide, mark read) | No confirmation needed. Show undo toast. |
| Irreversible, low-stakes (unsubscribe, remove filter) | Inline confirmation ("Are you sure?" with Yes/Cancel) |
| Irreversible, high-stakes (delete account, cancel subscription) | Modal dialog with explicit confirmation (type to confirm or checkbox) |

### Toast Notifications
```tsx
// Position: bottom-right for LTR
// Use inset-inline-end for RTL-safe positioning
<div className="fixed bottom-4 right-4 z-50">
  <Toast>{message}</Toast>
</div>
```
- **Info toasts**: auto-dismiss after 5 seconds
- **Error toasts**: persistent until manually dismissed
- **Max 3 visible simultaneously.** Queue additional toasts.
- **Include action button** when applicable: Undo, View, Retry

### Inline Editing
```
Display text  ->  [Click]  ->  Input field  ->  [Blur/Enter]  ->  Save + brief success indicator
```
- Use for: single-field edits on list items (renaming, updating labels, quick status changes)
- Show subtle edit icon (pencil) on hover to signal editability. [Norman: signifiers]
- On save: brief green checkmark or subtle highlight, then return to display mode
- On error: keep input open, show inline error message

### Skeleton Loading Pattern
Match the **exact layout** of the content being loaded:
```tsx
{/* Card skeleton */}
<div className="rounded-xl border p-5 space-y-3">
  <div className="h-5 w-2/3 bg-slate-200 rounded animate-pulse" />
  <div className="h-4 w-full bg-slate-100 rounded animate-pulse" />
  <div className="h-4 w-4/5 bg-slate-100 rounded animate-pulse" />
  <div className="flex gap-2 mt-4">
    <div className="h-6 w-16 bg-slate-100 rounded-full animate-pulse" />
    <div className="h-6 w-20 bg-slate-100 rounded-full animate-pulse" />
  </div>
</div>

{/* Table skeleton */}
<div className="space-y-2">
  {Array.from({ length: 5 }).map((_, i) => (
    <div key={i} className="flex gap-4 p-3">
      <div className="h-4 w-1/4 bg-slate-200 rounded animate-pulse" />
      <div className="h-4 w-1/6 bg-slate-100 rounded animate-pulse" />
      <div className="h-4 w-1/5 bg-slate-100 rounded animate-pulse" />
      <div className="h-4 w-1/6 bg-slate-100 rounded animate-pulse" />
    </div>
  ))}
</div>
```
- First column skeleton slightly wider/darker (simulates the primary identifier)
- Badge-shaped skeletons use `rounded-full` to match badge appearance
- Never use a generic spinner where a skeleton would preserve layout structure
