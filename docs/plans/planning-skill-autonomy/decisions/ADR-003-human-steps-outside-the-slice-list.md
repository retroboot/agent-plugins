# ADR-003 — A human or live step is a Human steps entry and its own issue

**Status:** accepted

## Context

A deploy, a visual check, a credential or a live test has no place in the format today, so it sits
inside a coding issue and the session stops on it (`context.md` §3). The brief rules out a note to
skip it and rules out a slice: `ship-issue` queues every `## Slice N` heading and orders by
`Depends on:`, so a human slice would block the build.

## Options

1. **A note inside the coding slice.** Rejected by the brief: the session still stops.
2. **A slice of a new kind.** Rejected by the brief: `ship-issue` would queue it.
3. **A label that `ship-issue` filters on** to keep the issue out of its queue. Rejected: a
   filter the brief did not ask for, and a label lives outside the pack, so the queue would depend
   on tracker state rather than the pack.
4. **A Human steps section outside the slice list,** each entry with an owner, what to check and the
   slices it covers, filed by Publish as its own issue with no `Plan:` marker and no `Depends on`
   line. **Chosen.**

## Decision

Option 4. Because `ship-issue` and `work-issue` read only `## Slice N` headings and `Depends on:`
lines, an entry under `## Human steps` never enters the queue, a dependency gate or the last-slice
check by construction; Slice 4 states that in both executors so no later edit undoes it. The issue
is labelled `verification` (Publish creates the label when absent) with the type and priority
labels, never `factory`, so the factory never picks it up, and no size label; nothing reads the
label to build a queue. A failed filing warns and leaves the entry without a reference, which a
`planning` resume at `published` or `executing` files; it never stops Publish, so the build issues and the pack PR are not held by it. Its reference is written on the
entry's own line, as slice issues are, so Publish stays safe to resume.

## Consequences

- A human step can finish before, during or after the build; nothing waits on it.
- Its issue has no marker, so `work-issue` given it directly treats it as an ordinary issue; that
  is expected, since it is not a slice.
