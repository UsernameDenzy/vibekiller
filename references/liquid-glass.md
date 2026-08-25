# Liquid Glass

Apple's iOS 26 material. Read this whenever building navigation chrome, floating controls, or sliders.

Liquid Glass is a translucent material that refracts the content behind it, catches specular highlights, and responds to device motion. It is not a blur with opacity — it behaves like a physical layer.

Minimum iOS 26. Fallbacks below.

## Where glass goes

Glass belongs on **floating chrome that sits above content**. It never goes on the content itself.

| Element | Glass? | How |
|---|---|---|
| Tab bar | Yes | System — use native tabs, see below |
| Nav bar / toolbar | Yes | System — automatic on recompile |
| Back button | Yes | System — part of the nav bar |
| Sliders | Yes | System — automatic on recompile |
| Floating action button | No | Solid accent fill — see the color law in `primitives.md` |
| Floating pill controls, segmented overlays | Yes | Manual, in a container |
| Sheets | Yes | System — automatic |
| **Message bubbles, body text, cards, list rows** | **No** | Solid backgrounds |
| **Text input fields** | **No** | Solid — glass under text you're typing hurts legibility |

**Never stack glass on glass.** Two translucent layers turn muddy and unreadable. If a glass button sits on a glass toolbar, the button is not glass.

**Never put long-form text on glass.** This is Apple's own guidance and it matters most in chat apps — the message list stays solid, only the chrome around it is glass.

## The floating tab bar

The capsule tab bar with the sliding pill behind the active item is **the system tab bar**. You get it by using the native component and recompiling. You cannot get the pill's morph, stretch, and specular edge by building your own — a hand-rolled tab bar gives you a static rectangle that slides.

**SwiftUI** — plain `TabView` gets it automatically:

```swift
TabView {
    Tab("Home", systemImage: "house.fill") { HomeView() }
    Tab("Cookbook", systemImage: "book.fill") { CookbookView() }
    Tab("Profile", systemImage: "person.fill") { ProfileView() }
}
```

**React Native / Expo** — use `NativeTabs` from `expo-router`, not the JS `Tabs`:

```tsx
import { NativeTabs, Icon, Label } from 'expo-router/unstable-native-tabs';

<NativeTabs>
  <NativeTabs.Trigger name="index">
    <Icon sf="house.fill" />
    <Label>Home</Label>
  </NativeTabs.Trigger>
  <NativeTabs.Trigger name="cookbook">
    <Icon sf="book.fill" />
    <Label>Cookbook</Label>
  </NativeTabs.Trigger>
</NativeTabs>
```

This delegates rendering to the OS: Liquid Glass on iOS 26, the classic bar on iOS 18 and earlier, Material 3 on Android. No conditionals needed — the fallback is free.

A floating action button next to the bar (as in the reference screenshot) is a **separate** element outside the tab bar, positioned above the safe area inset, with its own glass or solid fill.

## Manual glass in SwiftUI

```swift
Image(systemName: "line.3.horizontal.decrease")
    .font(.system(size: 20, weight: .medium))
    .padding(12)
    .glassEffect(.regular.interactive())
```

(Note: the floating action button is a solid accent circle, not glass — glass is for chrome that sits over content, and the FAB is a primary action.)

- Default shape is a Capsule. Override with `in:` — `.glassEffect(.regular, in: .rect(cornerRadius: 16, style: .continuous))`
- Variants: `.regular` (default, use this), `.clear` (more transparent, needs high-contrast content behind), `.identity` (no effect)
- `.interactive()` adds scale, bounce, and shimmer on press. Use it on anything tappable — it's the feedback that makes glass feel physical
- `.tint(_:)` colors the glass. Given the monochrome rule, use this sparingly and only with the accent

**Grouping.** Multiple glass elements near each other should share a container so they blend and morph as one mass:

```swift
GlassEffectContainer(spacing: 20) {
    HStack(spacing: 20) {
        Button { } label: { Image(systemName: "heart") }
            .glassEffect()
            .glassEffectID("heart", in: namespace)
        Button { } label: { Image(systemName: "square.and.arrow.up") }
            .glassEffect()
            .glassEffectID("share", in: namespace)
    }
}
```

`GlassEffectContainer` blends overlapping shapes, keeps lighting consistent, enables morphing between states, and renders faster than independent glass views. `.glassEffectID(_:in:)` with a `@Namespace` lets elements morph into one another across state changes — this is how expanding button clusters animate.

## Manual glass in React Native

Two options, both wrapping the real native API rather than approximating it.

**Expo (SDK 54+):**
```tsx
import { GlassView, GlassContainer, isLiquidGlassAvailable } from 'expo-glass-effect';

<GlassView style={{ borderRadius: 28, padding: 16 }} glassEffectStyle="regular" />
```

**Bare React Native (0.80+, New Architecture):**
```tsx
import { LiquidGlassView, isLiquidGlassSupported } from '@callstack/liquid-glass';
```

Neither works in Expo Go — both need a development build and Xcode 26.

**Check availability before rendering.** Some iOS 26 builds lack the API and will crash:

```tsx
import { isLiquidGlassAvailable, isGlassEffectAPIAvailable } from 'expo-glass-effect';

const canGlass = isGlassEffectAPIAvailable() && isLiquidGlassAvailable();
```

## Fallback ladder

Since the target includes iOS 18 and older, every glass surface needs a defined appearance below iOS 26. Three tiers, cheapest first:

**Tier 1 — system components: free.** Native tab bars, nav bars, toolbars, sheets, and sliders already render correctly on every iOS version. No conditional code. This is the strongest argument for using system components rather than custom ones.

**Tier 2 — custom surfaces: material blur.** `.ultraThinMaterial` has existed since iOS 15 and reads as a close cousin of glass.

```swift
@ViewBuilder
func glassBackground<S: Shape>(_ shape: S) -> some View {
    if #available(iOS 26, *) {
        Color.clear.glassEffect(.regular, in: shape)
    } else {
        shape.fill(.ultraThinMaterial)
    }
}
```

```tsx
// RN equivalent — expo-blur
canGlass
  ? <GlassView style={s} />
  : <BlurView intensity={60} tint={scheme === 'dark' ? 'dark' : 'light'} style={s} />
```

**Tier 3 — blur unavailable: solid.** Fall back to the surface grey with a hairline border. Never fall back to nothing — an element that was a visible floating control must remain visible.

## Glass on a monochrome background

Worth setting expectations: glass refracts what's behind it, so over a pure black or pure white background it is **subtle** — dark grey with a bright edge highlight, or light grey with a soft rim. It will not look like the colorful marketing demos.

This is correct, not a bug. It's exactly how the system apps look on a black background, and it's why glass reads as premium there rather than gaudy. The edge highlight and the motion response are doing the work, not the color.

Where content scrolls beneath a glass bar — images in a feed, a photo grid — the refraction becomes visible and the effect earns its place.

## Accessibility

**Reduce Transparency** must be handled. When enabled, the system replaces glass with an opaque fill on native components automatically; custom glass surfaces must do the same.

```swift
@Environment(\.accessibilityReduceTransparency) private var reduceTransparency
// if true → solid surface fill, no glass
```

```tsx
import { AccessibilityInfo } from 'react-native';
// isReduceTransparencyEnabled() → render solid
```

Contrast still applies on glass: 4.5:1 for body text against the *effective* background, which varies with what's scrolling underneath. This is the practical reason text-heavy content never goes on glass — you cannot guarantee contrast against unknown content.

Also check **Increase Contrast**, which thickens glass borders on system components and should do the same on custom ones.
