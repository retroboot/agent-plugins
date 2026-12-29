# ADR-002 — Decide what is obvious; ask what is not, once, with a recommendation

**Status:** accepted

## Context

The planner stops at the route, at each author ADR one at a time, and at every checkpoint, and its
questions list open options with no recommendation (`context.md` §2). The developer accepts the
obvious answer anyway. The brief defines the two classes and says a choice that is not obvious is
asked once, with a recommendation, and planning waits before filing the issues it affects.

## Options

1. **Keep every checkpoint as a question, add recommendations.** Rejected: still stops on choices
   with one sensible answer.
2. **Ask nothing; write every open choice to Open questions and publish.** Rejected: an issue that
   a scope or user-facing choice changes would be filed before that choice is made.
3. **Publish the unaffected issues and hold the affected ones.** Rejected: `ship-issue` stops a
   whole pack on a slice with no issue, so partial filing needs a new held-slice state.
4. **One rule in `gates.md`, applied at every checkpoint:** an obvious choice is decided and
   recorded with its reason, and the checkpoint goes on; a not-obvious one is asked once in the
   checkpoint's existing batch, with the alternatives and one recommendation, and the run waits
   there. **Chosen.**

## Decision

Option 4. Obvious: the code answers it, a standing decision covers it (the brief, an accepted ADR,
the repository's agent guidance), or there is one sensible recommendation; this includes the route
and an author ADR that changes neither goal, scope nor what a user sees, which is written
`accepted` with `decided as obvious: {reason}`. Not obvious: it changes the goal, the scope or what a
user sees, and nothing settles it. Because Publish is the last phase, waiting at the checkpoint
means no issue that choice affects is filed before the answer. Deferral does not hold Publish
today (an acceptance or design deferral passes its checkpoint), so a not-obvious item is not
deferrable: its checkpoint offers answer or stop. A stop leaves it held in `handoff.md`, whose
existing refusal keeps Approve and Publish from running, on a resume too, and the resume returns it
to its checkpoint. With every such choice answered there, Phase 7 Approve has nothing left to ask
and goes on to Publish. The same rule decides the other existing decision sites (the Discover skip,
optional files, the multi-slice Bug's `plan.md`, the UI modifier) and the Trust reviewer's blocking
Questionnaire rows, which stay blocking until resolved but go to the developer only when not
obvious.

## Consequences

- An unattended run with no not-obvious choice goes from Route to Publish without a question; the
  pack PR is where the person who reviews plans reads it, and `ship-issue` still needs it merged.
- `cold-read`'s developer-only class narrows to not-obvious choices.
- No new question class, mode or state.
