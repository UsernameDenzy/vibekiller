# Native iOS Patterns

Patterns from Apple's first-party apps — Settings, Mail, Notes, Photos, Music. Read alongside `primitives.md`.

These are the conventions users have internalized from the OS itself. Matching them means the app is legible before anyone reads a label. Deviating costs you familiarity, so deviate only where you're gaining something real.

The full reference is Apple's Human Interface Guidelines at `developer.apple.com/design/human-interface-guidelines` — consult it for anything not covered here.

## Large titles

The screen title starts at 34pt Bold, left-aligned, below the nav bar. On scroll it shrinks and moves into the nav bar as a centered 17pt Semibold title. This is the signature of a native iOS app.

```swift
.navigationBarTitleDisplayMode(.large)   // SwiftUI, automatic
```

In React Native, use `react-native-screens` native headers (Expo Router and React Navigation both expose this) rather than building a JS header — the collapse animation runs on the native thread and a JS reimplementation will stutter.

Use large titles on top-level screens. Push screens (detail views) use inline titles.

## Grouped inset lists

The Settings pattern, and the right default for any list of options, fields, or properties.

```swift
List { ... }.listStyle(.insetGrouped)
```

- Rows grouped into rounded 10pt blocks filled with `surface`, inset 16pt from the screen edges, sitting on the pure `background`. This inverts Apple's usual layering (grey cards on pure black rather than white cards on grey) to keep the base monochrome
- **Section headers** in Footnote, `textSecondary`, uppercase, 16pt above the group
- **Section footers** in Footnote, `textSecondary` — use these. One sentence explaining what a toggle does prevents a support question, and Apple uses them constantly
- Row height 44pt minimum
- Separators between rows inset to align with the label text, not the row edge
- Disclosure chevron in `textTertiary` on rows that navigate; nothing on rows that don't

Row types: label + value (value right-aligned, `textSecondary`), label + toggle (accent permitted for the on state), label + chevron, plain action (accent-colored label — this counts as an inline text action), destructive action (red label).

## Appearance setting

**Every app ships a Light / Dark / System switcher.** Not System-only. This is not optional, and it is a frequent omission.

It matters more here than in a colored app: when the entire palette is black and white, appearance *is* the app's look. A user who prefers one over the other and can't choose will feel the app is imposing something.

Put it in Settings under an Appearance section — a push row leading to three options, or an inline segmented control:

```
Appearance
  ○ Light
  ● Dark
  ○ System
```

- **System is the default**, but all three must be selectable
- Persist the choice across launches — `@AppStorage` in SwiftUI, `AsyncStorage` or MMKV in React Native
- Apply it at the root so it overrides the system value everywhere

```swift
@AppStorage("appearance") private var appearance: Appearance = .system
// at the root:
.preferredColorScheme(appearance.colorScheme)   // nil for .system
```

In React Native, hold the preference in a context at the app root and have the token lookup read from that context rather than calling `useColorScheme()` directly in components — otherwise the override won't reach them.

Switching should be instant. Do not animate a cross-fade between themes; it draws attention to a change the user just deliberately made.

## Sheets and modals

Prefer sheets over full-screen presentation. A sheet keeps context visible behind it, which tells the user where they'll return to.

```swift
.sheet(isPresented: $showing) {
    DetailView()
        .presentationDetents([.medium, .large])
        .presentationDragIndicator(.visible)
}
```

- Show the grabber. It signals the sheet is draggable and dismissible
- Use `.medium` for anything that fits — a half sheet is less disruptive than a full one
- Sheets need an explicit Cancel (left) and confirmation action (right) in their nav bar when they contain a form. Drag-to-dismiss alone isn't discoverable enough for destructive data loss
- If a sheet has unsaved changes, intercept dismissal with a confirmation dialog

Full-screen covers are for immersive content only: media playback, camera, onboarding.

## Navigation

**Never disable the edge-swipe back gesture.** It's how a large share of users navigate, and breaking it makes an app feel hostile. If you're using a custom header, verify the gesture still works.

Back buttons show the previous screen's title, not "Back," when it fits.

Modal vs push: push for going deeper into a hierarchy, modal for a self-contained task with a start and an end.

## Icons

**SF Symbols** for everything. There are thousands, they're consistent, they scale with Dynamic Type, and they match the OS.

```swift
Image(systemName: "square.and.arrow.up")
    .imageScale(.medium)
    .fontWeight(.medium)     // match adjacent text weight
```

In React Native use `expo-symbols` on iOS, with a vector icon fallback on Android. Don't mix icon families within one app — the differing stroke weights are visible and cheap-looking.

Toolbar icons ~22pt, list row icons ~20pt, tab bar ~24pt.

## Swipe actions

Rows in a list should support swipe actions where relevant. Users expect them.

```swift
.swipeActions(edge: .trailing) {
    Button(role: .destructive) { delete() } label: { Label("Delete", systemImage: "trash") }
}
```

Trailing edge for destructive and primary actions, leading edge for secondary (mark read, flag, pin). Two actions per edge maximum. Include icons and labels — icon-only swipe actions are guessy.

## Search

```swift
.searchable(text: $query, placement: .navigationBarDrawer)
```

Search lives in the nav bar and reveals on pull-down, matching Mail and Messages. Debounce input by ~300ms. Show recent searches when the field is focused but empty, and a clear "No results for X" when a query returns nothing.

## Destructive actions

Red label. Confirmation via `.confirmationDialog` (an action sheet from the bottom), not an alert, when the action originates from a list or toolbar.

The confirmation's button text names the action — "Delete Draft," not "OK." Users tap OK reflexively; they read verbs.

Provide undo where it's cheap. A toast with an Undo action for five seconds is better UX than a confirmation dialog, because it doesn't interrupt the 95% of cases where the user meant it.

## Forms

- One field per row in a grouped list
- Labels left, input right — or label above for long inputs
- Correct keyboard type per field (`.emailAddress`, `.numberPad`, `.URL`) and correct `textContentType` so autofill works. Autofill failing is a real friction point users blame the app for
- Validate on blur, not on every keystroke. Inline error text below the field in red Footnote
- The primary action stays enabled and explains what's wrong on tap, rather than being disabled with no explanation of why. Style it inverted, not accent

## Empty states, Apple style

Centered at roughly 40% height:
- SF Symbol at 48pt in `textTertiary`
- Headline: what would be here — "No Notes"
- Optional Body line in `textSecondary`
- One action if applicable, in the inverted primary style

Notes, Mail, and Photos all follow this. It's plain, and that's why it works — an empty state shouldn't feel like an event.

## Accessibility

Native patterns get most of this free, which is a reason to use them.

- Label every icon-only button: `.accessibilityLabel("Share")`
- Group related elements so VoiceOver reads a row as one unit rather than four fragments
- Test at the largest Dynamic Type setting — this is where fixed-height containers break
- Contrast: 4.5:1 for body text, 3:1 for large text and interactive elements
- Support Reduce Motion and Increase Contrast
