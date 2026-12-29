# Planning skills that let a session finish on its own

| | |
|---|---|
| **Status** | proposed |
| **Type** | Refactor |
| **Size** | M — 4 build slices, 1 human step |
| **Modifiers** | none |
| **Issues** | not yet published |
| **Opened** | 2026-12-29 |

## Brief

The planning skills write plans and issues that force hand-run verification: every slice carries a
mandatory **Verify** of exact commands, expected output and dry runs, and `work-issue` refuses to
finish a slice until each criterion has a recorded proof. They also ask the developer to confirm
choices that already have an obvious answer (the route, every author ADR, each checkpoint), and
they have nowhere to put a step only a person can do except inside a coding issue, so an autonomous
session cannot finish. After this plan, a new plan has no hand-run commands, dry runs, screenshots
or per-criterion proof records, and done means CI and the factory's checks passed. An obvious
choice is decided and recorded; a choice that changes the goal, the scope or what a user sees, and
that nothing settles, is asked once with a recommendation, and planning waits for the answer before
it files the issues that choice affects. A deploy, visual check, credential or live test is its own
issue outside the slice queue, never a dependency; packs already published still run as they are.

## Route

- **Refactor:** the brief's type. The skills keep their phases and outputs; what changes is the
  rules they hold, and the one behaviour that must not change (a published pack still executes as
  it was planned) is Slice 1, in the place a Refactor puts its preservation work.
- **Size M:** the brief's size, four build slices; the person-run check the brief names is Human
  step H1 in `plan.md`, not a slice.
- **No modifiers:** the work is Markdown skill text; no data, interface, UI or infra change.
- **Slices:** the brief's four, unchanged in concern and order. One change: the brief's
  person-run check ("read one new plan…") is written as Human step H1 under `plan.md`'s
  **Human steps**, not as a numbered slice, because today's Publish files and `ship-issue` queues
  every `## Slice N`; it is filed as its own `verification`-labelled issue, never `factory`.

## Read order

1. This file, including **How to execute this pack** below
2. [`prd.md`](prd.md): the stories and acceptance criteria
3. [`context.md`](context.md): what exists today, with paths, and the constraints
4. [`decisions/`](decisions/): ADR-001 to ADR-003
5. [`plan.md`](plan.md): traceability and the slices

## Open questions

None.

## How to execute this pack

Each build slice is one issue and one pull request, built by the factory and proven by its tests in
CI and the factory's checks. Verification slices are done by a person, alongside the build; they
never block it. Here the one verification item is Human step H1 in `plan.md`: its own issue,
labelled `verification` and never `factory`, outside the slice queue, filed by the first
`planning docs/plans/planning-skill-autonomy` run after Slice 4 merges.
