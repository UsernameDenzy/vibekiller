# Primitives

The shared foundation. Read this for any UI work, then read the pattern-specific reference.

## Spacing

4pt base unit. Use only: **4, 8, 12, 16, 20, 24, 32, 48**. Values outside this set should be rare and deliberate — arbitrary spacing is the single most common reason generated UI looks off, because inconsistency reads as sloppiness even when no individual value is wrong.

| Gap | Use |
|---|---|
| 4 | Icon to its label, tight pairs |
| 8 | Related items in a group |
| 12 | Dense list row padding |
| 16 | **Screen horizontal margin**, standard element gap |
| 20 | Comfortable list row vertical padding |
| 24 | Between sections |
| 32 | Major section breaks |
| 48 | Above a primary action, around empty-state content |

Screen margin is 16pt. Full-bleed content (images, dividers in lists) extends to the edge; text never does.

## Type

**San Francisco, always.** SF Pro Text below 20pt, SF Pro Display at 20pt and above — iOS switches automatically when you use system fonts, so use them rather than declaring a custom face. SF Pro Rounded only if the app has a deliberate reason. Never ship a third-party font; SF is why native apps look native, and it carries optical sizing and tracking that a webfont won't.

SwiftUI: `.font(.body)` and friends. React Native: `System` on iOS resolves to SF Pro; do not bundle Inter, Poppins, or similar.

Aligned to the iOS text styles, which is what makes an app feel native on both platforms.

| Level | Size / Line height | Weight | Use |
|---|---|---|---|
| Large Title | 34 / 41 | Bold | Screen title, collapses on scroll |
| Title 2 | 22 / 28 | Bold | Section headings |
| Title 3 | 20 / 25 | Semibold | Card titles |
| Headline | 17 / 22 | Semibold | List row primary text, emphasis |
| **Body** | **17 / 22** | Regular | **Default. Message text, paragraphs** |
| Callout | 16 / 21 | Regular | Secondary content |
| Subhead | 15 / 20 | Regular | List row secondary text |
| Footnote | 13 / 18 | Regular | Timestamps, metadata |
| Caption | 12 / 16 | Regular | Labels, smallest readable |

Body text is 17pt. Not 14, not 16 — 17. Text below 12pt is unreadable for a meaningful fraction of users and should not appear.

Use at most **three levels per screen**. A screen with six type sizes has no hierarchy, only noise.

For long-form reading (chat responses, articles), push line-height to 1.5× — so 17/25 rather than 17/22.

**SwiftUI:** `.font(.body)`, `.font(.headline)` — Dynamic Type is automatic.
**React Native:** define the scale in your token module, set `allowFontScaling` (default true), and test at the largest accessibility size. Don't fix heights on text containers.

## Color — the monochrome law

**The palette is black and white. It does not change based on what the app is about.**

A recipe app does not get warm greens and oranges. A finance app does not get trust-blue. A fitness app does not get energetic red. Theming a palette to a subject is the single fastest way to make an app look generic, because every app in that category made the same move. X and ChatGPT are two of the most-used interfaces in the world and both are essentially black and white.

### The base

| Token | Light | Dark |
|---|---|---|
| background | **#FFFFFF** | **#000000** |
| textPrimary | #000000 | #FFFFFF |
| textSecondary | #3C3C43 @ 60% | #EBEBF5 @ 60% |
| textTertiary | #3C3C43 @ 30% | #EBEBF5 @ 30% |
| separator | #C6C6C8 @ 36% | #38383A @ 60% |

Pure #FFFFFF and pure #000000, not off-white or charcoal. These are also exactly what iOS `systemBackground` resolves to, so the Apple rule and the monochrome rule agree.

### Text hierarchy — the brightness rule

**This is the single most common way an app ends up looking cheap.** Grey text everywhere reads as washed out, low-effort, and unfinished. The greys above are precise tools with narrow jobs, not a palette to decorate with.

| Level | Used for | Never used for |
|---|---|---|
| `textPrimary` | **Body text, list row titles, message text, button labels, headlines, any content the user came to read** | — |
| `textSecondary` | Timestamps, metadata, captions, section headers, helper text under a field, the trailing value on a settings row | Body copy, titles, anything primary |
| `textTertiary` | Input placeholders, decorative icons, disabled states | Anything the user needs to read |

**Primary content is always `textPrimary` at full opacity.** Pure #FFFFFF on black, pure #000000 on white. Not 90%, not 80%, not "a slightly softer white." If it's the thing on the screen the user is looking at, it is at full brightness.

Sanity check: **if more than about a third of the visible text on a screen is grey, the screen is washed out.** Look at ChatGPT — the message text is pure white, and only the timestamps and model label are grey. That ratio is what makes it look sharp.

### Weight carries hierarchy

Size alone is weak hierarchy. Weight is what makes a screen feel deliberate and structured.

- Large titles — **Bold**
- Section headings, card titles, list row titles, button labels — **Semibold**
- Body and long-form text — **Regular**
- **Never Light, Ultralight, or Thin.** They look fragile on phone screens, fail at small sizes, and are the second-biggest tell of an amateur interface

A screen where everything is Regular has no structure. Two adjacent pieces of text at the same size but different weights read as a clear title/subtitle pair — reach for that before reaching for a bigger font or a grey.

### The one grey exception

| Token | Light | Dark |
|---|---|---|
| surface | #F2F2F7 | #1C1C1E |

`surface` is permitted for **two things only**:

1. Grouped list cards — the rounded blocks in a Settings-style list
2. Text input fields — search bars, chat composers, form fields

Both need to read as a container you can put something into, and pure-on-pure gives them no shape. Everything else stays on `background`. Cards, sheets, modals, and headers do not get a grey fill just because they're a different thing — separate them with spacing, hairlines, or glass.

### The accent

An accent color is **optional**. Ship without one and the app is still complete.

If used, exactly one, and only in these places:
- **The floating action button** — the FAB is always the accent, filled solid. It is the one intentional spot of color in the interface, which is exactly why it works: on a black-and-white screen, a single colored circle is the most legible call to action possible
- Active tab indicator
- Links and inline text actions
- Toggle in its on state
- Selected state on a list row or chip
- Small secondary icon buttons

**Never on full-width primary buttons.** Continue, Save, Sign Up, Post, Send — these are monochrome and inverted: black fill with white text in light mode, white fill with black text in dark mode. This is what X does with Post and what ChatGPT does with its primary actions. An inverted button is the highest-contrast element on the screen, which is precisely what a primary action should be. An accent-colored one is less prominent and less distinctive.

The FAB is the deliberate exception. It's a small circle, not a full-width bar, so it needs color to hold weight against the content around it — and being the only colored element on screen makes it unmissable rather than decorative.

Semantic colors override the accent where meaning requires it: destructive red, success green, warning orange. These are functional, not decorative, and Apple's system values should be used.

### Enforcement

No hex literal appears inside a component, ever. All colors resolve from a token module (RN) or `Color(.systemBackground)`-style semantic colors (SwiftUI). A hardcoded color is a dark-mode bug that hasn't surfaced yet.

Never communicate state through color alone — pair it with an icon, weight, or text.

## Corner radius

Apple uses **continuous** corners (the squircle), not circular ones. The difference is visible at larger radii and is part of why native UI looks native.

```swift
.clipShape(.rect(cornerRadius: 12, style: .continuous))
```

React Native has no continuous corners built in; standard `borderRadius` is the accepted compromise, or use a squircle library for large surfaces where it shows.

| Element | Radius |
|---|---|
| Small buttons, chips | 8 |
| Grouped list cards | 10 |
| Standard buttons, text fields | 12 |
| Images and media in feeds | 12 |
| Alerts | 14 |
| Cards, modals | 16 |
| Chat composer | 20–22 |
| Glass elements, pills, FABs | Capsule (height ÷ 2) |

Nested corners: the inner radius equals the outer radius minus the padding between them. An 8pt-padded element inside a 16pt-radius card has an 8pt radius. Matching radii on nested elements looks wrong and it's a common miss.

## Touch targets

**44×44pt minimum.** This is not a guideline to weigh against aesthetics; below it, people miss and get frustrated without knowing why.

The visual can be smaller than the target. A 20pt close icon needs 12pt of padding around it, or:

```tsx
<Pressable hitSlop={12} />          // RN
```
```swift
.frame(minWidth: 44, minHeight: 44)
.contentShape(Rectangle())           // SwiftUI — makes padding tappable
```

Adjacent targets need 8pt between them minimum.

## Motion

**Springs, not easing curves.** Physical motion reads as responsive; a linear or ease-in-out translation reads as a slideshow.

```swift
.spring(response: 0.35, dampingFraction: 0.85)      // standard
.spring(response: 0.25, dampingFraction: 0.9)       // quick, small elements
```
```ts
withSpring(target, { damping: 18, stiffness: 200 }) // Reanimated
```

Rough durations: micro-interactions (button press, toggle) ~150ms; standard transitions ~300ms; modal presentation ~400ms. Nothing above 500ms — past that the interface feels like it's making you wait.

Animate `transform` and `opacity`. Animating layout properties (width, height, margin) causes reflow and drops frames.

Always honor Reduce Motion: `UIAccessibility.isReduceMotionEnabled` / `useReducedMotion()` from Reanimated. Substitute a cross-fade for movement, don't just shorten the duration.

## The five states

Every view that fetches or displays variable data needs all five. Missing states are the clearest signal of unfinished work.

**Default** — content is present.

**Loading** — use a **skeleton** when you know the shape of what's coming: gray blocks matching the eventual layout, with a subtle shimmer or pulse. This makes waits feel shorter because the layout doesn't jump when content lands. Use a spinner only for indeterminate waits where the layout is unknown. Never block an entire screen for something that affects one section.

**Empty** — centered, at ~40% of screen height, not vertically dead-centered:
- An icon (SF Symbol), 48pt, in `textTertiary`
- A headline saying what would be here, in Headline weight
- Optionally one line of body explaining how to fill it
- **One** action button if there's something to do

"No messages yet" with a "Start a chat" button. Not a bare "Empty."

**Error** — say what failed in plain language and give a retry. "Couldn't load messages. Check your connection." with a Retry button. Never surface a raw error string or status code to the user; log those instead.

**Success** — for actions with consequences, confirm briefly. A toast, a checkmark that fades, a haptic. Don't leave the user wondering whether the thing happened.

## Safe areas and keyboard

Content respects safe areas — but *backgrounds* should extend behind them, or you get white bars on notched devices.

```swift
.ignoresSafeArea(edges: .bottom)     // background only
.safeAreaInset(edge: .bottom) { ... } // for pinned bars
```
```tsx
const insets = useSafeAreaInsets();  // react-native-safe-area-context
```

Anything the keyboard could cover must move. On RN use `react-native-keyboard-controller` rather than `KeyboardAvoidingView` — the latter behaves differently on iOS and Android and doesn't track the keyboard's actual animation curve.

Scroll views under a keyboard need `keyboardDismissMode="interactive"` so dragging down dismisses it.

## Haptics

Feedback on meaningful state changes, not on every tap.

- Selection change (picker, segment): `.selection` / `Haptics.selectionAsync()`
- Action succeeded: `.success`
- Action failed: `.error`
- Toggle, pull-to-refresh triggering: `.light` impact

Over-haptics is worse than none — it becomes noise and users disable it system-wide.
