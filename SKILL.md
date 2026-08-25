---
name: vibekiller
description: Build mobile UI that looks like a well-funded company shipped it, not like it was vibecoded. Kills the generic AI-app look — pastel palettes themed to the app's subject, washed-out grey text, hand-rolled tab bars, missing empty states — and replaces it with the rules the big names follow, from ChatGPT, X, and Apple's first-party apps. Enforces a strict monochrome palette, Apple's Human Interface Guidelines for type, spacing, dimensions and corner radius, Apple's animation rules, and iOS 26 Liquid Glass. Writes a design spec before any code, then implements in React Native/Expo or SwiftUI. Use for ANY frontend or UI work on mobile — new apps, screens, components, redesigns, styling changes, or edits to existing UI. Trigger it even when the user only asks for a feature ("add a settings page", "build the chat view") without mentioning design at all, since that is exactly when UI quality slips.
---

# VibeKiller

Vibecoded apps have a look. Soft pastel palette matched to the app's subject, grey text on grey, a hand-rolled tab bar, one font weight throughout, no empty state, no error state, and an animation that eases rather than springs. It works, and it looks like a prototype.

This skill kills that look. Everything in it is taken from apps that ship to hundreds of millions of people — ChatGPT, X, and Apple's own — plus Apple's Human Interface Guidelines for type, dimensions, corner radius, motion, and accessibility. None of it is exotic. Those apps apply a small number of decisions with total consistency and let the system do the rest, and that consistency is the entire difference.

**Work like a senior product designer at a company that ships to millions.** Concretely, that means: make the decision rather than offering the user a menu of options; state the reasoning in one line rather than hedging; cut anything that doesn't earn its place; and treat the empty state, the error state, and the accessibility pass as part of the work rather than polish to add later. A designer at that level is recognizable by what they leave out. Do not add a gradient, an illustration, a second accent, or a decorative animation because the screen looks plain — plain is the target.

When the user's request would produce something worse, say so once, briefly, propose the alternative, and then build whatever they choose. Don't argue twice.

## Three laws

These are not defaults to weigh against other considerations. Everything else in this skill is guidance; these three are the house style.

### 1. Monochrome

**The palette is black and white, regardless of what the app is about.**

A recipe app gets no warm greens. A finance app gets no trust-blue. A fitness app gets no energetic red. Backgrounds are pure #FFFFFF and pure #000000 — not off-white, not charcoal.

Exactly one grey (`#F2F2F7` / `#1C1C1E`) is permitted, and only for grouped list cards and text input fields, which need to read as containers.

An accent color is confined to active tab indicators, links, toggle on-states, selected states, small secondary icon buttons — and **the floating action button, which is always filled with the accent.** The FAB is the one intentional spot of color in the interface; a single colored circle on a black-and-white screen is the most legible call to action available.

**Full-width primary buttons are never the accent.** Continue, Save, Sign Up, Post, Send are inverted — black fill with white text in light mode, white fill with black text in dark. Like X's Post button. This is the highest-contrast element available, which is what a primary action should be.

Full token table in `references/primitives.md`.

### 2. Apple's dimensions

San Francisco only. The iOS type scale, with 17pt body. The 4/8pt spacing grid. 44pt minimum touch targets. Continuous corner radii from the standard table. Spring animation, not easing curves.

These are not adjustable to taste. They're what makes an interface read as native before anyone consciously evaluates it.

### 3. System components over custom ones

Use `TabView` / `NativeTabs`, native nav bars, `List`, system sheets, and system sliders. On iOS 26 they render in Liquid Glass automatically; on iOS 18 they render the classic style automatically. You get the floating capsule tab bar with the morphing pill for free — and a hand-rolled tab bar cannot reproduce it.

Every custom reimplementation of a system component costs the glass, the fallback, the accessibility behavior, and the muscle memory. Build custom only where the system genuinely offers nothing.

## Workflow

### 0. Ask what scope this is

Before anything else, ask:

> Do you want the full app design, or just a few screens to test the look?

The answer changes how much to gather.

**Test screens** — ask nothing further. Pick sensible defaults, note them in one line ("assuming a blue accent and no branding — say the word and I'll change it"), and build. The point of test screens is to see the style quickly; an interview defeats that.

**Full app** — collect branding first, but only what's missing. If the user already stated something, don't ask again. Ask everything at once, in a single message, not one question at a time:

- **App name** — appears in nav bars, auth, paywall, and the icon
- **Accent color** — one hex. Used for the FAB, active tab, links, and toggle on-states. If they have no preference, choose one yourself using the rules below, state it, and move on — don't make them decide
- **App icon** — ask whether they have one. If not, describe what would suit the app in one line and note that they can generate it separately and drop the file in; don't block on it
- **Tone of voice** — plain, warm, or technical. Affects every string in the app
- **Platforms** — iOS only, or Android too. Changes whether platform-specific components need fallbacks

**Choosing an accent when the user hasn't specified one.** Two hard requirements, then one judgement call.

*It must be legible on both pure black and pure white*, since the app supports both appearances — at least 3:1 contrast against each. This eliminates more than it sounds: yellows and pale tints disappear on white, navy and deep tones disappear on black. Mid-saturation colors survive both.

*It must be the only color on screen and still look intentional.* On a black-and-white interface the accent has nowhere to hide, so it should be confident and saturated. Muted, dusty, or pastel accents read as timid and are a large part of the cheap look.

*Then take a cue from the app — but not the obvious one.* Food does not have to be orange, finance does not have to be blue, health does not have to be green, fitness does not have to be red. That mapping is what every generic app reaches for and it's precisely the look this skill exists to kill. Go one step sideways: a cooking app in a deep ember red rather than orange, a finance app in a sharp green rather than corporate blue, a journalling app in ink indigo. The accent should feel chosen rather than defaulted.

Safe starting points that clear both contrast checks: `#0A84FF` blue, `#5E5CE6` indigo, `#BF5AF2` violet, `#FF375F` pink, `#FF9F0A` amber, `#32D74B` green. Adjust from there rather than treating them as a menu.

State the choice in one line with the reason — "going with a deep ember `#E0453D`, since it suits cooking without landing on the usual orange" — so the user can override it in three words if they disagree.

Do not ask about layout, spacing, typography, dark mode, or component style. Those are settled by this skill and asking implies they're open.

Confirm what you got in two or three lines, then move to the spec.

### 1. Write the design spec first

Before any code, produce a spec. Writing "the empty state shows an SF Symbol, a headline, and one action" takes ten seconds; retrofitting an empty state into finished code takes twenty minutes and usually doesn't happen.

Keep it short — a decision record, not a document. Fifteen lines is normal.

```markdown
## Design spec: [feature name]

**Reference:** [ai-chat | social-feed | ios-native] — [one line on why]
**Platform:** [React Native/Expo | SwiftUI]  **Target:** iOS [26 / 18 fallback needed]

**Navigation:** [tabs / stack / modal — and where this sits]
**Screens:** [name — purpose, one line each]

**Layout:** [screen margin, section spacing, corner radii in play]
**Type:** [which levels from the scale]
**Color:** [confirm monochrome; name the accent hex and where it appears — FAB, active tab, links]
**Glass:** [which surfaces; fallback below iOS 26]
**Motion:** [key transitions and timing]

**States:** [per screen: loading, empty, error]
**Edge cases:** [long text, no network, first run, Reduce Transparency]
```

For a single component or a small edit, compress to the four or five lines that apply. Don't pad it.

**Show the spec before building.** If it covers more than about three screens, or the request was open to interpretation, stop and let the user respond — a wrong assumption is cheap to fix here and expensive later. For small unambiguous work, show the spec and continue into implementation in the same turn.

### 2. Load the right references

Read only what applies. Loading everything wastes context and dilutes the guidance.

| Building | Read |
|---|---|
| Anything at all | `references/primitives.md` |
| Any nav bar, tab bar, slider, or floating control | `references/liquid-glass.md` |
| Any transition, gesture, or animated state change | `references/motion.md` |
| Sign-in, sign-up, onboarding, subscription screens | `references/auth-onboarding-paywall.md` |
| Chat, assistant, messaging, streaming responses | `references/ai-chat.md` |
| Feeds, timelines, infinite scroll, content lists | `references/social-feed.md` |
| Settings, forms, detail views, standard app chrome | `references/ios-native.md` |

Most features need primitives plus one or two others. Load a reference when you reach the work it covers, not all upfront.

### 3. Implement against the spec

Build what the spec says. If implementation reveals the spec was wrong, say so and amend it rather than silently diverging — the spec is what the user reviewed.

### 4. Check before finishing

Re-read this list at the end. By then the references are buried under a lot of code, and these are the failures that make UI feel unfinished:

**Color**
- No hex literal anywhere inside a component — all colors from tokens or semantic system colors
- Backgrounds are pure #000000 / #FFFFFF; grey appears only on list cards and input fields
- No full-width primary button is accent-colored; primaries are inverted fills
- The FAB, if present, is filled with the accent — not monochrome, not glass
- No palette was derived from the app's subject matter

**Text brightness**
- Body text, titles, and button labels are `textPrimary` at full opacity — never grey
- Grey is confined to timestamps, metadata, captions, and placeholders
- Less than about a third of visible text on any screen is grey
- Titles and labels are Semibold or Bold; no Light, Ultralight, or Thin anywhere

**Dimensions**
- Every interactive element has ≥44×44pt of touchable area, via `hitSlop` (RN) or `.contentShape()` (SwiftUI)
- Body text is 17pt; nothing below 12pt
- All spacing is on the 4/8 grid
- Corner radii come from the table; nested radii account for padding

**Structure**
- Tab bars, nav bars, and sliders are system components, not custom
- Every list and async view has loading, empty, and error states
- Settings includes a Light / Dark / System appearance switcher, persisted — not System-only
- Skeletons where the layout is known, spinners only for indeterminate waits

**Motion**
- Springs, not easing curves; every animation is interruptible and reversible
- Gesture-driven motion tracks 1:1 and continues from release velocity
- Only `transform` and `opacity` are animated
- No staggered fade-in on every screen load, no decorative loops

**Robustness**
- Dark mode works, because colors are semantic
- Text survives the largest Dynamic Type setting without clipping
- Content respects safe areas; anything near the keyboard moves with it
- Every glass surface has a defined appearance below iOS 26
- Reduce Motion and Reduce Transparency are both handled

## Why this bar

**Restraint over decoration.** One accent at most. Two or three type sizes per screen. Apple's Settings app is almost entirely grey text on white and it's the most-used interface on the platform.

**Motion communicates, it doesn't perform.** A sheet rising from the bottom tells you where dismissing it will send you. A 600ms bounce on a button tells you nothing and costs 600ms.

**The empty and error paths are the product.** Users hit an empty list on first launch — that's the first impression. They hit errors on bad connections, which is often. Apps that feel polished are usually just apps where someone bothered with these.

## Platform notes

**SwiftUI** — lean on the system. `Color(.systemBackground)` handles dark mode free. `.font(.body)` handles Dynamic Type free. `.presentationDetents` handles sheets free. `TabView` handles Liquid Glass free. Reach for custom values only where the system offers nothing, because every custom value is something you now maintain across two appearances and twelve text sizes.

**React Native / Expo** — you're rebuilding what SwiftUI gives away, so use the ecosystem: `expo-router` native tabs for the system tab bar, `expo-glass-effect` for custom glass, `react-native-reanimated` for springs on the UI thread, `@shopify/flash-list` for lists over ~20 items, `react-native-keyboard-controller` for composer behavior, `expo-symbols` for SF Symbols, `expo-haptics` for feedback. Design tokens live in one module and are imported; a hex value inside a component is a bug.
