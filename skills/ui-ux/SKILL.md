---
name: ui-ux
description: Pointers for good, modern, minimal UI and UX that carries information with low cognitive load. Use when designing, building, or reviewing a screen, component, or flow.
---

# UI and UX

Modern, minimal, and powerful. Every element earns its place by helping the
user finish the task; the best interface needs the least thought. Follow the
repo's existing design system and components first. These are pointers for
what it doesn't settle.

## The feel

Someone glances at it for 2 seconds and gets what's happening and what their
choice is. If they have to think about how to use it, it's wrong. Beauty
means removing: an icon and a number instead of a label and a sentence. Big
moments get attention, and small things never pop into their face. Nothing
jumps, flickers, or shifts, and everything lines up. It feels like clicking
something solid.

## Think first

- Name the one thing the user came to do on this screen, and make it the
  most obvious thing. Everything else is secondary or gone.
- Cut before adding. Remove an element, label, border, or option and see if
  anything is lost. Hide the rare behind progressive disclosure, don't
  delete it.
- Choose sensible defaults, prefill what you know, and don't ask twice.

## Structure the whole

Simple elements still add up to clutter when they all sit at the same level.
The eye should meet a few groups, not many items.

- **Chunk first.** Divide the screen into a few regions, each with one job,
  and rank them. One dominates; the rest are visibly quieter.
- **Uneven space.** Leave at least twice as much space between groups as
  within them, on a spacing scale (4/8px steps). Equal gaps everywhere read
  as one flat pile.
- **Separate with the lightest thing that works:** space, then a subtle
  background shift, then a hairline, then a card. Use a surface when regions
  differ in role (navigation, content, detail) or when dense content makes
  space alone ambiguous. Avoid cards inside cards.
- **Quiet the supporting cast.** Mute metadata and show secondary actions as
  plain text or icons. Dim the neighbors before enlarging the star.
- **Spend signals on exceptions.** If every row has a badge, none stands out.
  The normal state stays quiet; what needs attention gets the color.
- **Share edges.** Use few alignment lines and the same anatomy in every row,
  so the eye learns the pattern once.

## Convey information

- **Hierarchy** by size, weight, and contrast, in about three levels. If
  everything is emphasized, nothing is.
- **Type.** One family, few sizes, body at 16px or more, line length 45-75
  characters, tabular numerals for data. Left-align text.
- **Color.** Neutral base, one accent for action, semantic colors only for
  status. Never color alone: pair it with text or an icon. Contrast at least
  4.5:1. Support dark mode through tokens, not overrides.
- **Encode, don't explain.** Turn state and numbers into things the eye reads
  before it reads words: status dots, badges with counts, progress bars,
  ✓/✗, sparklines, small inline charts. Keep each meaning consistent (green
  always means healthy), and still pair color with a symbol or text.
- **Words.** Plain, specific labels: verbs on buttons ("Save changes"), not
  "Submit". Say what happened and what to do next. Show data over describing it.
- **Consistency.** Same thing looks and behaves the same everywhere. Reuse
  before inventing.

## Low cognitive load

- One primary action per view, visually distinct. Destructive actions are
  separated, confirmed, or undoable (prefer undo to a confirm dialog).
- Show state: loading, empty (say what to do), error (say how to fix it,
  next to the cause), success. Design these first.
- **Never leave them wondering.** Anything that takes time shows that it's
  happening, right where they acted. A clicked button shows a spinner and
  disables, so it can't fire twice. Loading content gets a skeleton in its
  final shape. Background work gets a quiet status ("Saving…" then
  "Saved", a pulsing dot). Long jobs show progress or the current step.
- Respond instantly: visible feedback within 100ms, optimistic updates where
  safe, an indicator once anything passes ~1s, and progress with a way to
  cancel past ~10s. No layout shift when the result lands.
- Keep users oriented: where am I, what can I do, how do I go back. Don't
  hide core navigation. Don't make people remember across screens.
- Forms: one column, labels above fields, validate inline on blur, right
  input types and autocomplete, mark the optional not the required.
- Keyboard first-class for power: shortcuts, command palette, focus order
  and visible focus rings. Dense and fast for experts, clear for newcomers.
- Motion is functional: 150-250ms, ease-out, to explain change, never to
  decorate. Honor `prefers-reduced-motion`.

## Check

- Squint test: does the primary action and the main information still stand
  out when blurred? Can you count the regions and tell which comes first? If
  it blurs into one even texture, it's too flat.
- Works at phone width, touch targets 44px or more, and with keyboard only.
- Real content: long names, empty lists, 1,000 rows, slow network, errors.
- Throttle the network and click everything: does every action show it's
  working, and does nothing sit silent?
- Look at it. Screenshot it with `headless-browser` (or `before-after`) and
  judge the result, not the code.
