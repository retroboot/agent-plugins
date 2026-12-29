# Context

What exists today that this plan changes, and what a change here must respect. Paths are from the
repository root.

## 1. How a plan is checked and proven today

- **The slice contract** — `skills/planning/references/pack-format.md` §4 (line 256 on): eight
  headings, five mandatory (Outcome, Acceptance, Contracts, Stop conditions, **Verify**). Verify is
  "exact commands with expected output, plus the dry-run scenarios for behavioural criteria". At
  size S the README **Slice** carries the same items (§3, item 4).
- **The progress file** — §5 (line 283 on): its **Acceptance** section maps every criterion ID and
  example ID to a proof, and `done` with any ID lacking a proof is illegal.
- **Where that is taught** — `pack-format.md` §2's Change row ("README carries acceptance
  criteria and Verify"); `templates/context.md` §4 ("the exact commands … their expected output");
  `skills/planning/references/templates/plan.md` and
  `templates/README.md` (the size-S **Slice**, and **How to execute this pack** rules 3, 4 and 7);
  `templates/progress.md` (the Acceptance proof table); `templates/design.md` §6 Test strategy
  (a `dry run` level); `skills/spec/SKILL.md` (Phase 2 §4 verify commands, Phase 7 size-S Slice,
  Self-check); `skills/slice/SKILL.md` (Phase 2 **Each slice holds**, Sizing, Sources, Phase 4
  **Headings** self-check, which expects the eight headings, and the fence read that puts `bash`
  under Verify); `skills/cold-read/SKILL.md` Phase 2, which runs slice's Headings and Trace by
  name (`skills/slice/SKILL.md` line 236 says renaming them breaks cold-read).
- **The roles that enforce it** — `skills/planning/references/roles/test-engineer.md` V1–V6 run
  each Verify command and require a failing command or dry run per criterion;
  `roles/planner.md` L2 ("every slice's Verify proves its Outcome"); `roles/editor.md` and
  `roles/fact-checker.md` name Verify in passing.
- **The executor** — `skills/work-issue/SKILL.md` Phase 8 (line 276 on) and
  `skills/work-issue/references/pack-mode.md` **Proofs (Phase 8)** (line 87): run every Verify
  command, then collect a proof per acceptance and example ID; "an ID without a proof means the
  slice is not done". **Plan the slice** step 3 lists Verify as mandatory; **Pack files** writes the
  progress file from the executed pack's README rule 7.
- **The compatibility hook already there** — `pack-mode.md` **The contract**: "Where the executed
  pack's own README rules differ from what this skill says, follow the README: a pack is executed
  under the rules it was planned against." Every published pack has a `### Verify` heading in each
  slice (or in its size-S README Slice).
- **The decision being replaced** — `docs/plans/planning-redesign/decisions/ADR-005-one-pack-for-every-executor.md`:
  Verify is a mandatory item in every slice.

## 2. Where the planner asks today

- `skills/planning/SKILL.md` Phase 3 Route: proposes type, size, modifiers and slug, then asks
  **confirm**, **change** or **stop**. Phase 7 Approve asks **approve**, **change**, … before
  Publish.
- `skills/spec/SKILL.md` Phase 4 (acceptance) and Phase 8 (design) ask approve/change/stop;
  Phase 5 writes every author decision as a `proposed` ADR and the **ADR checkpoint** shows each one
  at a time. `pack-format.md` §1 ADR table has no row for an author decision that is accepted
  without the developer. §2 **Optional (O) files**: "The developer decides whether it is written."
- `skills/slice/SKILL.md` Phase 5 asks approve/change/stop; Phase 1 proposes `plan.md` for a
  Bug at size M or larger and asks.
- Other unconditional asks: `planning` Phase 2 asks **Skip discovery?** even when the input states
  problem, outcome and scope; `spec` Phases 1, 2 and 7 propose each optional file for acceptance;
  `ux-checklist.md` says "The developer confirms the modifier"; `templates/adr.md` makes every
  author decision `proposed`.
- `gates.md` **Deferral**: an acceptance or design deferral does not withhold that checkpoint's
  Approve. `planning` Phase 6 **Gate before Approve and Publish** (also on a resume at `approved`)
  checks the cold-read Result, `Cold read pending` lines and `handoff.md`, not deferred lines.
- `roles/trust-reviewer.md` **Blocking test** makes every blocking Questionnaire row
  developer-only, and `gates.md` (line 66) and `cold-read/references/panel.md` (step 6) collect
  those rows for the developer apart from triage.
- `skills/planning/references/gates.md` **Checkpoint batch** (line 82): each held item is shown
  "with … the options the pack leaves open" — no recommendation. "A deferred item is never asked
  again." Deferral writes a README **Open questions** line.
- `skills/cold-read/SKILL.md` Phase 4 (line 239) marks developer-only "a product decision (scope,
  a goal or non-goal, what a user sees), or confirming, changing or reversing an ADR"; Phase 5
  **Developer-only first** sends the **Developer batch** (`skills/cold-read/references/panel.md`
  line 39) with "the options the pack leaves open".
- `skills/brainstorm/SKILL.md` Phase 5 proposes a route "the `planning` wrapper confirms".
- Drafting roles raise open points "only the developer can make" (`roles/planner.md` L3, and the
  analyst, architect and scout cards), collected by `roles/dispatch.md` **Draft completeness check**.

## 3. Where a human step would go today

Nowhere. No skill or template names a step a person must do. `roles/trust-reviewer.md` T5 lists
operator or developer steps and checks "no slice marked done depends on it and … each has a named
owner", but the format has no place to record one, so it ends up inside a slice.

- `skills/planning/references/publish.md` Step 1 creates one issue per `## Slice N`, first line
  `Plan: docs/plans/{slug} · Slice: {N}`, then adds `Depends on #N` lines. A failed create stops
  Publish; Step 3's tracker calls warn and continue instead.
- `skills/ship-issue/SKILL.md` **Load the pack** (line 61) builds its queue from `## Slice N — …`
  headings in `plan.md` (or Slice 1 at size S) and orders by their `Depends on:` field; a slice with
  no issue stops the whole run ("publish the pack first").
- `pack-mode.md` **Pack files** step 3 writes the Retro and Status `done` when every other slice
  listed in `plan.md` has a `done` progress file.

## 4. Conventions and the factory's checks

- **Local verify is not the proof.** `work-issue` Phase 8 runs the verify procedure
  (`skills/init/references/verify.md`) before the commit and PR, and that procedure allows a
  missing or skipped command. CI and the factory's checks on the PR come after it.
- **Labels.** `init` bootstraps a core label set (`skills/init/references/labels.md`) that has no
  `verification` label; `factory` is the factory's own label, which nothing here applies.
- **No test runner.** The product is Markdown and JSON. The factory's checks are the repository's
  verify command — the fenced block in `docs/verification.md`, which `.agent-plugins.json`
  `verify.test` runs (fifteen checks) — and the PR review. A criterion about a skill is a statement
  about its text that the review and a grep confirm.
- **Check 14** (`docs/verification.md`, "every plan pack under docs/plans/ has a README …") allows
  `bash`, `sh`, `mermaid` and `text` fences. It is out of scope and stays as it is: it allows old
  packs' Verify fences, it does not require them.
- **Check 7**: every skill's `## Phase N` headings run 1..N. A slice that adds or removes a phase
  must renumber and keep any stated count right.
- **Check 4**: `work-issue` and `work-pr` share no line over 60 characters outside
  `docs/shared-lines-allowlist.txt`.
- **Executors never read `pack-format.md`** (its own preamble). Anything `work-issue` or
  `ship-issue` needs from a new pack travels in that pack's README **How to execute this pack**.
- **Accepted ADRs are never edited** except to append a `; superseded by …` or `; amended by …`
  clause to the Status line (`pack-format.md` §1 Lifecycle).
- `CLAUDE.md`: a change to any `SKILL.md` is a behaviour change; verification is not skipped on it.

## 5. Constraints

- A pack published before this plan keeps running unchanged: its Verify runs, its proofs are
  recorded, its progress file keeps the sections its own README rule 7 lists.
- No new labels, issue types, structural checks, modes or files beyond what each slice names.
- Out of scope: the factory's CI checks, published packs' files (apart from the one Status clause
  on the superseded ADR), `docs/verification.md` check 14, the planner profile's discovery skill,
  and the research-scout, historian and skeptic roles.
