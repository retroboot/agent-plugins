# Slice 2 — The plan format drops Verify, dry runs and proof records

| | |
|---|---|
| **Status** | done |
| **Issue** | #318 |
| **PR** | this PR |
| **Executor model** | Claude Opus 5.5 (`claude-opus-5-5`), via Archon's software factory |
| **Date** | 2026-12-29 |

## Preflight

Checked on the branch's working tree (cut from `main` at `23043cf`) before any edit.

| Citation | Holds |
|---|---|
| `skills/planning/references/pack-format.md` §4: eight headings, five mandatory, Verify among them | yes |
| `pack-format.md` §5: the **Acceptance** proof row and the "`done` with any ID lacking a proof" illegal state | yes |
| `pack-format.md` §2 Change row ("README carries acceptance criteria and Verify") | yes |
| `templates/context.md` §4 ("the exact commands … their expected output") | yes |
| `templates/plan.md`, `templates/README.md` (size-S **Slice**, rules 3, 4 and 7), `templates/progress.md` (Acceptance table), `templates/design.md` §6 (`dry run` level) | yes |
| `skills/spec/SKILL.md` §4 verify commands, size-S Slice, Self-check | yes |
| `skills/slice/SKILL.md` **Each slice holds**, Sizing, Sources, **Headings** (eight headings), fence read | yes |
| `skills/cold-read/SKILL.md` Phase 2 runs slice's **Headings** and **Trace** by name | yes |
| `roles/test-engineer.md` V1–V6, `roles/planner.md` L2, `roles/editor.md`, `roles/fact-checker.md` | yes |
| `skills/work-issue/references/pack-mode.md` **Proofs (Phase 8)** | holds (changed by Slice 1): it now branches on the slice's own `### Verify` heading, so a slice without one runs as this slice's format expects |
| `docs/plans/planning-redesign/decisions/ADR-005-one-pack-for-every-executor.md` line 3: `**Status:** accepted (developer, 2026-11-13)` | yes |
| `docs/verification.md` check 14 allows `bash` and `sh` fences | yes; unchanged, so stop condition 2 did not trigger |

## Deviations

| Plan said | Reality | Why | Contract affected |
|---|---|---|---|
| Files: `skills/cold-read/SKILL.md` (Phase 2) | Phase 3's reader prompt also changed: it allowed shell commands only "under a Verify heading" | Left as it was, a reader would still teach that a slice's commands sit under Verify | n |
| Files: no `templates/prd.md` | Its guidance said criterion IDs are referenced "by progress files" | Progress files no longer list IDs; the clause went | n |
| `not_doing`: leave slice's Greenfield wording ("the verify command from `context.md` running green") | Changed to "the checks `context.md` §4 names (CI and the factory's checks) passing on its PR" | `context.md` §4 no longer holds a command, so the old wording pointed at nothing | n |
| Contracts: `cold-read` Phase 2 runs **Headings** unchanged | Its **Record only** paragraph now says the eight-heading layout with `### Verify` after Stop conditions is a pre-ADR-001 pack's layout, not a finding | Without it, a Record-only read of a published pack such as `planning-redesign` reported every slice as a blocking defect; the new-pack check is unchanged | n |

## Decisions

- `pack-format.md` §6 keeps `bash` and `sh` allowed (check 14 still allows them, and old packs hold
  them under Verify); it now says no slice carries a command to run, and names the pre-ADR-001
  packs that hold them as history, not as a rule.
- The Test engineer keeps six items with the same letters, so Output's `V1 to V6` holds: V1 now
  flags a step a person must run, V6 names the CI or factory test or check per criterion, and V2 to
  V5 keep their concerns, read from CI configuration instead of from Verify commands.
- `pack-format.md` §2's performance modifier ("measurement command", "benchmark command") is left
  alone: it describes how a baseline and target are measured in the design, not a slice's proof.

## Discoveries

- A Record-only cold-read of a pack written before this slice still gets a **Headings** line for
  each slice with `### Verify`; `cold-read` Phase 2 now reads that exact layout as valid, not as a
  finding. Any other heading difference in an old pack is still reported.
- This pack's own `plan.md` slices carry five headings (no guide headings), so the same check
  reports them too.
- `roles/trust-reviewer.md` line 20 still says "test commands (the Test engineer)", and its T5
  example names an "operator-only proof"; Slice 4 edits that file. `pack-format.md`'s performance
  modifier still names a "measurement command" and "benchmark command" (see Decisions).
