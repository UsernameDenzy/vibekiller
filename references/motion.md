# Motion

Apple's animation rules. Read this for any transition, gesture, or state change with visual movement.

Apple's governing principle: **animation explains what happened.** A view that slides up from the bottom tells you dismissing it sends it back down. A row that fades into a detail view tells you they're the same object. Animation that doesn't answer "where did this come from" or "where did it go" is decoration, and decoration costs time on every single use.

## Springs, not curves

SwiftUI's built-in springs cover nearly everything. Prefer them over raw `.easeInOut`, which reads mechanical.

| Preset | Feel | Use |
|---|---|---|
| `.smooth` | No bounce | Opacity, color, subtle state changes |
| `.snappy` | Slight bounce | **Default for most UI** — sheets, toggles, selection |
| `.bouncy` | Noticeable bounce | Playful moments, sparingly |

```swift
withAnimation(.snappy) { isExpanded.toggle() }
.spring(response: 0.35, dampingFraction: 0.85)   // explicit control
```

```ts
// Reanimated
withSpring(target, { damping: 18, stiffness: 200, mass: 1 })
```

**Response** is roughly how long it takes to settle; **damping fraction** controls bounce (1.0 = none, 0.7 = pronounced). Below 0.6 looks like a toy.

Timing when you must use a curve: micro-interactions 150ms, standard transitions 300ms, modals 400ms. Nothing over 500ms — past that the interface is making the user wait.

## Interruptibility

**Every animation must be interruptible and reversible.** This is the rule that separates native-feeling motion from web-feeling motion.

If a user taps a toggle twice quickly, the second tap must catch the animation mid-flight and reverse it from its current position and velocity — not queue, not snap to the end and restart. Springs handle this natively because they're physical; duration-based curves don't.

For gesture-driven motion, hand the gesture's release velocity to the spring so the animation continues the user's movement rather than starting over:

```swift
.onEnded { value in
    withAnimation(.spring(response: 0.4, dampingFraction: 0.8).speed(1)) {
        offset = value.predictedEndTranslation.height > threshold ? dismissed : resting
    }
}
```

```ts
.onEnd((e) => { offset.value = withSpring(target, { velocity: e.velocityY }); })
```

A sheet you're dragging must track your finger 1:1, then continue naturally on release. Anything less is immediately noticeable.

## Navigation transitions

**Use the system push/pop.** It's the transition users have internalized, it's interruptible via edge-swipe, and customizing it almost always makes navigation feel slower.

The one worthwhile addition is the zoom transition, where a tapped element expands into the destination:

```swift
// iOS 18+
.navigationTransition(.zoom(sourceID: item.id, in: namespace))
// on the source view:
.matchedTransitionSource(id: item.id, in: namespace)
```

This is what Photos does opening an image. It works when the source and destination genuinely share an object. It looks wrong when they don't.

For in-place morphs (a button expanding into a panel), use `matchedGeometryEffect` with a shared namespace, or `.glassEffectID` when the elements are glass.

## SF Symbol effects

Free, native, and a large share of what makes Apple's apps feel alive.

```swift
.symbolEffect(.bounce, value: count)          // fires on change
.symbolEffect(.pulse)                          // continuous, for pending states
.contentTransition(.symbolEffect(.replace))    // morphs one symbol into another
```

`.replace` is the important one: play → pause, heart outline → heart filled, chevron down → chevron up. It morphs rather than swapping, and swapping is what makes toggles look cheap.

React Native gets these through `expo-symbols` on iOS.

## Scroll-driven

Effects tied to scroll position feel responsive because they're driven by the user rather than a timer.

```swift
.scrollTransition { content, phase in
    content.opacity(phase.isIdentity ? 1 : 0.6)
           .scaleEffect(phase.isIdentity ? 1 : 0.95)
}
```

Standard uses: large title collapsing into the nav bar (free with native headers), a glass bar's material intensifying as content scrolls under it (free), rows fading slightly at the edges.

In React Native use Reanimated's `useAnimatedScrollHandler` with `interpolate` — keep it on the UI thread via worklets, never in a JS `onScroll` callback, which will drop frames.

## Haptics and timing

Haptics fire at the **start** of the animation, not the end. The feedback confirms the input; delaying it to completion makes the app feel laggy even when it isn't.

- Selection change: `.selection`
- Success: `.success` — pair with the success animation's first frame
- Failure: `.error` — pair with a shake
- Toggle, pull-to-refresh threshold: `.light` impact

## What not to animate

- **Staggered fade-ins on every screen load.** One screen with a cascade looks considered. Every screen with a cascade means the app takes 800ms to show anything, every time.
- **Decorative loops.** A pulsing button drains battery and pulls attention permanently.
- **Primary actions with bounce.** Continue and Save should feel immediate and certain, not springy.
- **Layout properties.** Animate `transform` and `opacity` only. Animating width, height, margin, or padding forces reflow and drops frames — scale instead of resizing where you can.
- **Anything the user didn't cause.** Movement without an input reads as instability.

## Performance

Target 120fps on ProMotion devices, not 60. Don't lock frame rates.

In React Native, animation belongs on the UI thread: Reanimated worklets, `useAnimatedStyle`, `withSpring`. The legacy `Animated` API without `useNativeDriver: true` runs animation through the JS bridge and will stutter whenever JS is busy — which is exactly when animation matters most.

Layout animations (`entering`, `exiting`, `Layout` from Reanimated) are cheap for list insertions and removals and worth using rather than hand-rolling.

## Reduce Motion

Non-negotiable, and not satisfied by shortening durations.

When Reduce Motion is on, replace **movement** with a cross-fade. Slides, zooms, and parallax become opacity changes. Scale effects become none. Essential feedback stays — a toggle still needs to show it toggled.

```swift
@Environment(\.accessibilityReduceMotion) private var reduceMotion
withAnimation(reduceMotion ? .easeInOut(duration: 0.15) : .snappy) { ... }
```

```ts
import { useReducedMotion } from 'react-native-reanimated';
```

Some users enable this for vestibular disorders where the wrong animation causes genuine nausea. Treat it as a correctness requirement.
