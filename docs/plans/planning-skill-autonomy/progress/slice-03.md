# Slice 3 — Obvious choices are recorded; only a non-obvious one is asked

| | |
|---|---|
| **Status** | done |
| **Issue** | #319 |
| **PR** | this PR |
| **Executor model** | Claude Opus 5.5 (`claude-opus-5-5`), via Archon's software factory |
| **Date** | 2026-12-29 |

## Preflight

Checked on the branch's working tree (cut from `main` at `31400f6`, with Slices 1 and 2 on it)
before any edit.

| Citation (`context.md` §2) | Holds |
|---|---|
| `planning` Phase 3 Route asks confirm, change or stop; Phase 7 Approve asks approve, change, … | yes |
| `spec` Phases 4 and 8 ask approve/change/stop; Phase 5 writes every author decision `proposed`; the ADR checkpoint shows each one at a time | yes |
| `pack-format.md` §1 ADR table has no row for an obvious author decision; §2 Optional files: "The developer decides whether it is written." | yes |
| `slice` Phase 5 asks approve/change/stop; Phase 1 proposes `plan.md` for a Bug at M+ and asks | yes |
| `planning` Phase 2 asks **Skip discovery?**; `spec` Phases 1, 2 and 7 propose optional files; `ux-checklist.md` "The developer confirms the modifier"; `templates/adr.md` makes every author decision `proposed` | yes |
| `gates.md` **Deferral** does not withhold Approve at acceptance and design; `planning` Phase 6 gate checks `handoff.md` | yes |
| `roles/trust-reviewer.md` **Blocking test** makes every blocking row developer-only; `gates.md` Held and `panel.md` step 6 collect them apart from triage | yes |
| `gates.md` **Checkpoint batch** shows "the options the pack leaves open", no recommendation | yes |
| `cold-read` Phase 4 developer-only rule; Phase 5 **Developer-only first**; `panel.md` **Developer batch** | yes |
| `brainstorm` Phase 5 "the `planning` wrapper confirms it" | yes |
| `roles/planner.md` L3, `analyst.md` N3, `architect.md` R4, `scout.md` S3 "only the developer can …"; `dispatch.md` **Draft completeness check** | yes |

No stop condition triggered: every decision site applies the `gates.md` rule with the existing
checkpoint batch, Gate pending entry, Deferral line and stops; no new mode, state or question class.

## Deviations

| Plan said | Reality | Why | Contract affected |
|---|---|---|---|
| Files: not `reroute.md` | Its Route and Approve offers removed; "Route checkpoint" became "Route" | Route and Approve no longer ask, so offering rework there would be a prompt with nowhere to run | n |
| Files: not `publish.md` | Its opening says Publish runs on the issue list Phase 7 displayed and approved | It said "what the developer approved in Phase 7" | n |
| Files: not `templates/handoff.md`, `templates/README.md` | Options guidance puts the recommendation first, `(recommended)`; the handoff names a `proposed` ADR entry; Open questions guidance no longer says "until the developer approves it" | Gate pending now covers a `proposed` ADR, so its stop has a resume | n |
| Files: not `slice/references/reslice.md`, `spec/references/reroute.md` | "Awaiting approval" and "on approval" became "Shown at the next checkpoint" and "passes" | No checkpoint approves any more; it passes | n |
| Files: `cold-read` Phases 4 and 5 | Phase 2's held-fix rule and Phase 1's "do not read earlier questions" note changed too | Phase 2 held a second copy of the developer-only rule; Phase 1 now names the one read that `panel.md` **Collect** makes, of the last round's unanswered developer-only rows, which never reach a reader | n |
| Files: not `templates/cold-read.md` | Its Contradictions row shows the optional `developer-only` marker | Collect has to find a stopped developer-only contradiction | n |
| Files: `slice` Phases 1 and 5 | Phase 7's stop list lost "Bug plan declined"; `planning`'s re-route reasons lost "a Bug's plan declined" | The Bug `plan.md` is no longer asked, so it cannot be declined | n |
| Files: `spec` Phases 1, 2, 4, 5, 7 and 8 | Phase 3's missing-edge-row question changed too, and both skills' frontmatter descriptions say "behind a checkpoint" rather than "behind a developer checkpoint" | Phase 3 asked unconditionally; the descriptions described a checkpoint that always asked | n |

## Decisions

- **Only the Facilitator classifies.** Roles still mark blocking and give a recommended option; the
  rule is applied at triage and at the checkpoint, so `dispatch.md`'s prompt frame is unchanged and
  no role card is given `gates.md`.
- **An obvious blocking Questionnaire row is a blocking finding, fixed at the gate** (`gates.md`
  **Fix**), rather than a held item, so its fix goes through the gate's re-check like any other.
- **Deferral is the author's.** Its format and consequences stay; it is applied by the author to an
  obvious item it cannot resolve at the checkpoint (a held fix outside its write authority, a
  re-check failure), never to a not-obvious one.
- **Only the `ui` modifier can be asked at Route** (the slice's UI-modifier contract). Type, size
  and slug are always decided. A stop on that question writes a **Gate pending: README.md Route**
  entry, so a resume brings it back on a first Route and in a re-route at `reviewed` or `approved`
  alike, and the `handoff.md` refusal holds Approve and Publish meanwhile. Status alone could not
  hold it in a re-route, because Status is already past `discovered` there.
- **The ADR checkpoint classes every `proposed` ADR on disk**, including ADRs an earlier run left,
  so an older pack's routine author ADR is recorded as obvious and not asked.
- **A blocking Questionnaire row is never deferred.** When the re-check reports it again, its
  checkpoint stops with the Gate pending entry kept, so the gate runs again on a resume.
- **A developer-only contradiction carries the marker in its Item** (`aC1 (editor,
  developer-only)`), and panel **Collect** reads Contradictions rows as well as Questions rows.
- **A `proposed` ADR gets a Gate pending entry** with Id `ADR-NNN`, and a resume goes straight to
  the ADR checkpoint — the existing entry kind, extended to one more file.
- **The `Proposed by brainstorm; not yet confirmed.` marker stays word for word**: packs at
  `discovered` carry it, and Phase 3 removes it by its exact text.

## Discoveries

- Nothing removes a `Revised by brainstorm …` Open questions line; it was so before this slice.
- Slice 4 edits `roles/trust-reviewer.md` T5, `pack-format.md` §1 and `planning` Phase 7, which this
  slice also changed; its Phase 7 change adds the Human steps list to the display, which now asks
  nothing.
