---
name: software-design
description: Pointers for simple, modular software with small interfaces that hide real work. Use before writing code when building a non-trivial feature, adding or reshaping a module, designing an API, schema or data model, planning a system, or restructuring code.
---

# Software design

The best design is the one where the next change touches one place, and a
caller gets a lot done while knowing very little. Follow the repo's existing
architecture, names, and decision records first. These are pointers for what
they don't settle. Scale the thinking to the change: a small fix needs none
of this written down.

## The feel

Someone reads the call site and gets it without opening the file behind it.
Simple means fewer things to know, not fewer lines or more files.

## Think first

- Read the code around the change. Reuse or extend what's there before
  adding something next to it.
- Start with the data: what exists, who owns it, what must always be true.
  With the right data model, most of the code becomes obvious.
- Write the call you wish you could make, then build what makes it work.
- For an interface that is hard to change later (a public API, a schema, a
  module many others call), sketch two really different versions and pick
  the one whose callers need to know less.
- Build for what's needed now. Leave out options, layers, and
  extension points nobody has asked for.

## Small interface, deep module

A module is anything with an inside and an outside: a function, class,
package, or service. Its interface is everything a caller must know: the
types, but also call order, errors, config, and what's slow.

- **Hide decisions.** Storage, formats, vendors, retries, and caching stay
  inside. `invoices.send(id)`, not load, render, connect, send, and mark as
  sent in every caller.
- **Few entry points, few parameters.** Make the common case trivial with
  good defaults. A boolean that switches behavior is usually two functions.
- **Take on the hard part.** If every caller must handle something the module
  could handle itself, move it in.
- **Make wrong use impossible.** Types that can't hold an invalid state beat
  a comment saying "call init first". Turn outside input into trusted types
  where it enters, and don't re-check the same shape in every layer. Access
  and business rules still get checked where they apply.
- **Design the failures.** Failures a caller should expect are part of the
  interface. Bugs fail loudly: don't catch them and return null, and don't
  leak raw database or HTTP errors.
- **Deletion test.** Imagine the module gone. If its complexity would spread
  across its callers, keep it. If it would just vanish, it was a pass-through:
  inline it.

## Where to split

- Keep together what changes together. Split by what a part knows ("billing"),
  not by step or kind of file ("validators", "helpers", "utils").
- Don't split because a file is long, or pull out a function only to test it.
  Many tiny modules that must be read together are harder than one deep one.
- One fact, one owner. Derive the rest instead of keeping copies in sync.
- One place decides how a record changes state, such as an invoice going from
  draft to sent. Callers ask for the change, they don't set the field.
- Dependencies point one way, without cycles. Business rules don't know about
  HTTP or the screen. Wrap the database only when you really need to swap it.
- Add a swappable interface only when two things really plug into it, such as
  Stripe in production and a fake in tests. With one, call it directly.
- Repeating yourself twice is cheaper than the wrong abstraction. Merge code
  that means the same thing, not code that looks alike.
- Stay in one process and one database until something real, such as load or
  separate deploys, forces a split.
- Across a network, plan for slow calls, partial failure, and retries up
  front: timeouts, calls that are safe to repeat, and who cleans up.

## Easy to test, easy to trust

- Keep decisions in plain functions and side effects at the edges.
- Pass in only what must vary, such as a payment provider or the clock in
  tests. Everything else stays inside, out of the caller's way.
- Test what callers can see, through the interface they use. If a test breaks
  when only the inside changed, either the test knows too much or the
  interface is the wrong shape.
- When modules merge, replace their old tests with tests of the new interface.

## Check

- Is each new module's interface clearly simpler than what it hides?
- Read only the call sites: is it clear what happens?
- Name a likely next change. How many files does it touch?
- What can be deleted, inlined, or made private now?
- If a real trade-off was made, tell the user in a line or two: what you
  chose, and what it costs.
