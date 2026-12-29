# Slice 1 — work-issue runs a pack with or without Verify

| | |
|---|---|
| **Status** | done |
| **Issue** | #317 |
| **PR** | this PR |
| **Executor model** | Claude Opus 5.5 (`claude-opus-5-5`), via Archon's software factory |
| **Date** | 2026-12-29 |

## Preflight

Checked on the branch's working tree (cut from `main` at `bf251fd`) before any edit.

| Citation | Holds |
|---|---|
| `skills/work-issue/SKILL.md` Phase 8 (line 276 on): the `verify.md` line, the self-review bullets, the **Pack slice (conditional)** paragraph | yes |
| `skills/work-issue/references/pack-mode.md` **The contract** (the README-wins sentence `context.md` §1 quotes) | yes |
| `pack-mode.md` **Plan the slice (Phase 6)** step 3, listing Verify as mandatory | yes |
| `pack-mode.md` **Proofs (Phase 8)** (line 87): run every Verify command, a proof per acceptance and example ID, "an ID without a proof means the slice is not done" | yes |
| `pack-mode.md` **Pack files (Phase 10)**: progress-file sections from the executed README's rule 7 | yes |
| `skills/init/references/verify.md`: absent `verify` → detection, `null` → `skipped`, failure retried then reported | yes; this slice leaves it unchanged, so stop condition 2 did not trigger |
| `docs/verification.md` check 4: `work-issue` and `work-pr` share no line over 60 characters outside the allowlist | yes |

## Deviations

| Plan said | Reality | Why | Contract affected |
|---|---|---|---|
| `context.md` §1: **Proofs (Phase 8)** at line 87, SKILL.md Phase 8 at line 276 | Both held at preflight; after this slice, **Proofs** still starts at line 88 and later `pack-mode.md` sections move down | The step 3 and Proofs rewrites add lines | n |
| Contracts: with `### Verify` present, "today's behaviour, unchanged" | The present branch now also says outright that a Verify command whose outcome differs from the expected one leaves the slice not done, and that an expected non-zero exit is not a failure | Today's text only said so for a missing proof; S-01.4 needs the failing-command case stated | n |

## Decisions

- The `### Verify` heading is read only from the slice section loaded in Phase 3 (the `plan.md`
  `## Slice N` section, or the size-S README **Slice**). A mention in prose, in another slice or in
  the README rules does not count.
- `pack-mode.md` **Proofs (Phase 8)** is the one owner of the branch and of the
  not-done/contract-stop rule; SKILL.md Phase 8 states both branches briefly and points there, and
  its copy of the stop sentence is gone.
- **Pack files (Phase 10)** names no sections of its own: proof rows are written only when rule 7
  lists **Acceptance**, so this pack's progress files carry exactly rule 7's five sections.

## Discoveries

- Slice 2: recheck `context.md` §1's line numbers for `pack-mode.md` before citing them; they drift
  after this slice.
- Slice 2: this pack's README rules 3 and 4 overrode Phase 8 for its own slices; after this slice
  they agree with the skill's no-Verify branch, so a pack written from the new templates needs no
  such override to skip Verify and proofs.
