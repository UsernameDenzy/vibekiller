# Chat & Assistant Interfaces

Patterns from ChatGPT mobile and similar assistant apps. Read alongside `primitives.md`.

The defining constraint: the content is text the user actually reads, arriving over several seconds, at unpredictable length. Almost every decision below follows from that.

## Message list

**Bottom-anchored.** New messages appear at the bottom and the view sits there by default. Implement with an inverted list (`inverted` on FlashList, or reverse the array and flip) so growth doesn't fight the scroll position.

**Auto-scroll only when already at the bottom.** If the user has scrolled up to read something, yanking them down when a new token arrives is infuriating. Track distance from bottom; if it's more than ~100pt, stop auto-scrolling and show a "scroll to bottom" pill — a small circular button with a chevron, floating above the composer, which appears with a fade.

**Assistant messages are full-width with no bubble.** This is the detail most implementations get wrong. Long-form text inside a chat bubble is hard to read — the bubble implies a short utterance and the padding wastes horizontal space. Give assistant text the full content width with 16pt margins, no background.

**User messages get a bubble**, right-aligned, max ~80% width, ~18pt corner radius, filled with `surface`. Not the accent — the bubble marks who spoke, it isn't an action. They're usually short, so the bubble reads correctly, and the asymmetry makes turn-taking legible at a glance.

Vertical spacing between turns: 24pt. Between paragraphs inside one message: 12pt.

Line height 1.5 for assistant text (17/25) — people read this, they don't scan it.

## Streaming

**Render tokens as they arrive.** A spinner followed by a wall of text feels slower than streaming even when total time is identical, because streaming gives the user something to do — read — while waiting.

Batch updates to roughly one render per frame rather than per token, or you'll drop frames on long responses. Accumulate into a buffer and flush on an interval of ~16–33ms.

An optional blinking cursor block at the tail of the streaming text reinforces that output is live.

Markdown should render progressively. Handle the case where a code fence or bold marker is opened but not yet closed — render it as plain text until the closing token arrives rather than flickering between styles.

## Composer

The composer is the primary interface. Get it right and the app feels good regardless of everything else.

- **Pinned above the keyboard**, always visible, never scrolling away with content
- **Grows from one line to about five**, then scrolls internally. Fixed-height single-line inputs make people write less; unbounded growth eats the whole screen
- Rounded container, 20–22pt radius, `surface` background (this is one of the two permitted grey exceptions), 12pt internal padding. Solid, never glass — glass under text you're typing hurts legibility
- Placeholder in `textTertiary` — one short prompt, not instructions
- **Send button is disabled and dimmed when empty.** Once there's content it becomes the inverted fill — white circle with a black arrow in dark mode, black circle with a white arrow in light. Not the accent; send is a primary action
- **During generation, send becomes stop** — a filled square in a circle. Same position, so it's where the thumb already is. Users abandon bad generations constantly; make it one tap

Attachment or tool buttons sit left of the text field, 44pt targets, in `textSecondary` so they don't compete with send.

On send: clear the field, dismiss nothing (keep the keyboard up if the user might follow up), add the user message optimistically, scroll to bottom.

## Message actions

**Hidden until requested.** Always-visible copy/regenerate/share buttons under every message create visual noise proportional to conversation length.

Long-press a message → context menu with Copy, Regenerate (assistant only), Select text, Share. On iOS use the native context menu with a preview (`.contextMenu` in SwiftUI); it's free and it's what users expect.

Exception: a Regenerate affordance on the **most recent** assistant message only is reasonable, since it's the one people actually retry.

Copy should fire a success haptic and a brief toast — the clipboard is invisible, so confirm it.

## Thread history

A slide-over drawer from the left edge, not a separate tab. Chats are the app; history is navigation.

Group by recency with sticky headers: **Today**, **Yesterday**, **Previous 7 Days**, **Previous 30 Days**, then by month. This is more useful than raw timestamps because people remember "the one from yesterday," not dates.

Each row: title (auto-generated from the first message, truncated to one line), nothing else. Resist adding previews and timestamps — the density is the point.

Swipe left on a row for Delete and Rename.

## Chrome

Minimal. The nav bar holds a menu button (opens history), the model or thread name centered, and a new-chat button. That's it. Every additional control competes with the text.

No tab bar in a pure chat app — there's nothing to tab between.

## Error handling in generation

Generation fails mid-stream more than any other operation. Handle it inline:

- Keep whatever text already streamed — don't discard partial output
- Below it, a subtle inline error row: an exclamation icon, "Response interrupted," and a Retry link
- Retry continues from the same prompt rather than making the user retype

Network loss during generation should show a persistent but unobtrusive banner, not a modal alert.

## Performance

Long conversations get heavy. Virtualize the list. Memoize message components on their content and streaming state — an unmemoized list re-renders every message on every streamed token, which is the most common cause of janky chat apps.

Markdown parsing on every token is expensive; parse incrementally or throttle it.
