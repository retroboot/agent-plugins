# Planning skills that let a session finish on its own

| | |
|---|---|
| **Status** | done |
| **Type** | Refactor |
| **Size** | M — 4 build slices, 1 human step |
| **Modifiers** | none |
| **Issues** | #317–#320 (Slices 1–4) |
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

These rules are the contract for this pack. They follow the template's rules with the changes this
pack makes (ADR-001): slices carry no **Verify**, and CI and the factory's checks on each PR are
the proof. Slice 1 runs under them before the skills it changes do.

1. **Work one slice at a time.** A slice is one issue and one PR. Its issue body carries a line
   `Plan: docs/plans/planning-skill-autonomy · Slice: N`.
2. **Preflight before editing.** Confirm that every path and symbol `context.md` cites, and that
   your slice touches, still exists as described. Record anything that differs in your slice's
   progress file as a deviation. If the difference touches your slice's **Contracts**, stop.
3. **Mandatory beats guide.** In `plan.md`, every slice's **Outcome**, **Acceptance**,
   **Contracts** and **Stop conditions** are mandatory. **Files** is guidance. A slice has no
   **Verify**; its absence is not a gap.
4. **Acceptance is shown by CI and the factory's checks.** Each criterion is a statement about the
   skills' text. The repository's verify command, run in CI and by the factory, and the PR review
   show it holds. Run the repository's verify procedure before the PR as for any issue; record no
   per-criterion proof.
5. **Stop conditions are hard stops.** When one triggers, stop, leave the branch intact, write the
   blocking question into your progress file with status `blocked`, and report. Do not work around it.
6. **Do not silently edit the plan.** If the PRD, an ADR or another slice turns out to be wrong,
   record it as a deviation. If it changes a contract, that is a stop.
7. **Write your progress file** at `progress/slice-NN.md` (`NN` is the slice number, zero-padded)
   and commit it in the same PR as the slice. Give it these sections, in order:
   - **Header:** Status (`in-progress`, `blocked` or `done`), Issue, PR, Executor model if known,
     Date. `done` is the executor's completion record; the PR's checks are the proof.
   - **Preflight:** each citation checked, and whether it holds.
   - **Deviations:** a table of plan said / reality / why / contract affected (y/n).
   - **Decisions:** choices the plan left open.
   - **Discoveries:** what the next slice or the retro should know.
   - **Blocked on:** only when blocked; the question and the stop condition that triggered.

   If this README's Status is `published`, change it to `executing` in the same commit.
8. **Close the pack when you finish the last slice.** If every other slice's progress file says
   `done`, add a **Retro** section to this README in the same PR and set **Status** to `done`. An
   open Human steps entry does not hold this.

A **Human steps** entry is done by a person, alongside the build: it is not a slice, is never
queued, and never blocks a slice or a merge. This pack has one, H1 in `plan.md`: its own issue,
labelled `verification` and never `factory`, with no `Plan:` or `Depends on` line.

## Retro

No `cold-read.md` is tracked for this pack, so there is no cold-read prediction to compare against;
the rows compare the plan with what the progress files recorded.

| Cold read predicted | What diverged | Slice | Lesson for the next pack |
|---|---|---|---|
| none tracked | Line numbers `context.md` §1 cited for `pack-mode.md` drifted once Slice 1 added text | 1 | Cite a section by name, not a line, when an earlier slice edits the same file |
| none tracked | Most deviations were files outside **Files** that still taught the old rule (`cold-read` Phase 3's reader prompt, `templates/prd.md`, `reroute.md`, `reslice.md`, `handoff.md`) | 2, 3 | A rule change needs a repo-wide grep for the old rule at slice time, not only the files the plan names |
| none tracked | A Record-only cold-read of a published pack would have flagged every old slice's `### Verify` | 2 | Each format change needs its compatibility path stated for the readers of old packs, not only the executors |
| none tracked | Slice 4's contract said the retry "commits it to the integration branch"; it goes through a PR | 4 | Check a contract's git steps against `core` **Git Safety** when it is written |
| none tracked | This pack's issues were filed by the factory, not `planning` Publish, so Status stayed `proposed` and its own H1 was never filed | 4 | A pack published outside Publish needs its Issues row and `Issue:` lines written by hand (Slice 4 wrote them); its Human steps are then filed by the `planning` retry |
