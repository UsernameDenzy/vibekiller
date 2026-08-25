# Feeds & Timelines

Patterns from X and similar content-stream apps. Read alongside `primitives.md`.

The defining constraint: an unbounded list of heterogeneous items that the user scrolls fast and scans rather than reads. Density and scroll performance dominate.

## Row anatomy

The standard content row, which generalizes well beyond social:

```
┌────────────────────────────────────────┐
│ ⬤  Display Name @handle · 2h        ⋯ │  ← 40pt avatar, metadata single line
│    Body text, wrapping to as many      │
│    lines as needed, 15–17pt            │
│    ┌──────────────────────────┐        │
│    │  media, aspect-locked    │        │
│    └──────────────────────────┘        │
│    ↩ 12    ↺ 4    ♡ 89       ↗       │  ← engagement row, spread
└────────────────────────────────────────┘
```

- Avatar 40pt, circular, 12pt from the left edge
- Content column starts at 64pt and runs to 16pt from the right
- Metadata line **never wraps** — truncate the display name with an ellipsis and keep handle and timestamp visible, since those identify the source
- Timestamps are relative and short: `2h`, `3d`, then absolute past a week
- Row vertical padding 12pt, separator hairline at the content column's left inset (not full-bleed) — this is what makes lists feel grouped rather than striped

Engagement icons are 20pt with counts in Footnote, `textSecondary`. Active states fill the icon rather than just tinting it — red for likes and green for reposts are semantic and permitted; other active states use `textPrimary` or the accent.

## Optimistic updates

**Tap feedback is instant. The network call happens after.**

When someone taps like: flip local state immediately, animate the icon (scale to 1.3 and spring back, ~250ms), fire the haptic, increment the count. Then send the request. If it fails, revert and show a brief toast.

This is non-negotiable for engagement actions. A like that waits 300ms for a round-trip feels broken, and on a bad connection it feels catastrophic. Users tap these dozens of times per session.

## Virtualization

Any list that can exceed ~20 items must be virtualized.

- **React Native:** `@shopify/flash-list` with a realistic `estimatedItemSize`. A bad estimate causes blank frames during fast scroll
- **SwiftUI:** `LazyVStack` inside a `ScrollView`, or `List` — both are lazy. A plain `VStack` renders everything and will hang

Memoize row components. Give every row a stable key from the item ID, never the array index — index keys cause full re-renders and misplaced state when items are prepended, which happens constantly in feeds.

Images need explicit dimensions or an aspect-ratio container reserved before load. Otherwise rows resize as images arrive and the scroll position jumps, which is the most jarring bug in this category.

## Infinite scroll

Prefetch the next page when the user is ~80% down the current content, not at the very end — by the time they reach the bottom the data should already be there.

At the bottom during load, show **two or three skeleton rows**, not a centered spinner. Skeletons imply "more is coming" and keep the scroll gesture continuous.

When the list truly ends, say so — a small centered "You're all caught up" in `textSecondary` — rather than leaving the user pulling at nothing.

Never reset scroll position on a background refresh.

## Pull to refresh

Standard gesture, with a haptic at the threshold. On completion, if new items arrived above the current position, **don't jump the user** — insert them and show a floating pill near the top: "12 new posts," tappable to scroll up. This respects someone mid-read.

## Navigation

Bottom tab bar, **4–5 items maximum**. Beyond five they become unhittable and unlabelable.

- Icons with labels. Icon-only tab bars fail for anything not universally understood
- Active tab uses a filled icon variant, inactive uses an outline variant. The active tab indicator is one of the few places the accent is permitted; `textPrimary` also works and is more monochrome
- Tapping the active tab scrolls its list to top; a second tap can trigger refresh. Users rely on this
- Compose is a floating action button above the tab bar, bottom-right, 56pt, capsule/circular. **Filled with the accent color** — the FAB is the one place accent is required rather than optional. It sits outside the tab bar capsule as its own element, above the safe area inset

## Media

- Lock the container aspect ratio before load; fade the image in on decode
- Multiple images: 2-up equal split, 3-up as one large plus two stacked, 4-up as a grid, 2pt gaps, rounded 12pt as a group
- Tap opens a full-screen viewer with pinch-zoom and swipe-to-dismiss (dragging down shrinks and fades the background — this gesture is universally expected now)
- Video autoplays muted, pauses when scrolled out of view, with a visible unmute control

## Density and touch targets

Feeds are dense, which puts engagement buttons close together. They still need 44pt targets — use `hitSlop` generously. Overlapping hit areas are worse than a slightly less dense row, so if targets collide, add spacing.

The whole row is tappable to open detail; the engagement buttons stop propagation.

## Empty and error states

- **Empty feed** (new user): explain what will appear here and give an action — "Follow some accounts to fill your timeline" with a Discover button in the inverted primary style
- **Empty after filtering**: different message, offer to clear filters
- **Failed load**: keep any cached content visible, show an inline retry row rather than replacing the feed with an error screen. Never throw away content the user could still read offline
