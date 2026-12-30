# Plan

Four build slices, in order, and one human step (H1, under **Human steps** below, not a slice).
Each build slice is one issue and one PR, proven by CI and the factory's checks on that PR. The
slices merge in order, 1 to 4: Slice 1 first so that `work-issue` accepts a pack with no Verify
before any skill can write one, and Slices 2 to 4 one after another because they edit the same
files. Paths below are from the repository root; `templates/` and `roles/` are under
`skills/planning/references/`.

## Traceability

| Criterion | Slices |
|---|---|
| S-01.1, S-01.2, S-01.3, S-01.4 | 1 |
| S-02.1, S-02.2, S-02.3, S-02.4, S-02.5, S-02.6, S-02.7 | 2 |
| S-03.1, S-03.2, S-03.3, S-03.4, S-03.5, S-03.6, S-03.7 | 3 |
| S-04.1, S-04.2, S-04.3, S-04.4, S-04.5 | 4 |

Human step H1 covers Slices 2 to 4 and proves no criterion on its own.

---

## Slice 1 — work-issue runs a pack with or without Verify

Issue: #317 · Kind: build · Depends on: none · Stories: S-01

### Outcome

`work-issue` finishes a pack slice that has no `### Verify` heading without running a Verify or
collecting proofs, and still runs Verify and records proofs for a slice that has one.

### Acceptance

- **S-01.1**
- **S-01.2**
- **S-01.3**
- **S-01.4**
- **1.1** The repository's verify command passes in CI (check 4 included: no new line shared
  with `work-pr`), and the review finds both branches (Verify present, Verify absent) stated in
  Phase 8 and `pack-mode.md`, with the shared verify procedure and its skip rules unchanged.

### Contracts

- **`pack-mode.md` Proofs (Phase 8):** input the slice section. `### Verify` present: today's
  behaviour, unchanged. Absent: no Verify run and no proofs collected; Phase 8's existing procedure
  (`init/references/verify.md`, its missing and skipped rules included) runs as for any issue, and
  is the only local check. A missing Verify is never an error.
- **Plan the slice, step 3:** Outcome, Acceptance, Contracts and Stop conditions are mandatory;
  Verify is mandatory only when the slice has a `### Verify` heading.
- **Pack files (Phase 10):** the progress file's sections come from README rule 7, as today; the
  Phase 8 proofs are written only when rule 7 lists **Acceptance**. With no Verify, Status `done`
  in the progress file is the executor's completion record, written on the PR branch before the
  PR; it does not claim the slice is proven. CI and the factory's checks on the PR are the proof,
  and merge waits on them as it does today.

### Stop conditions

- Stop if a path or symbol `context.md` cites for this slice has drifted (preflight, README
  rule 2).
- Stop if Phase 8's shared verify procedure would have to change to accept a slice with no
  Verify: the plan keeps it unchanged.

### Files

`skills/work-issue/SKILL.md` (Phase 8), `skills/work-issue/references/pack-mode.md` (Plan the
slice, Proofs, Pack files).

---

## Slice 2 — The plan format drops Verify, dry runs and proof records

Issue: #318 · Kind: build · Depends on: Slice 1 · Stories: S-02

### Outcome

A pack written after this lands has no Verify, dry run or proof record in any slice or in its
context, its README rules say CI and the factory's checks are the proof, and ADR-001 replaces
`planning-redesign` ADR-005.

### Acceptance

- **S-02.1**
- **S-02.2**
- **S-02.3**
- **S-02.4**
- **S-02.5**
- **S-02.6**
- **S-02.7**
- **2.1** The repository's verify command passes, check 14 included, with `docs/verification.md`
  unchanged; a grep of the templates (`context.md` included), `pack-format.md` §2 to §5, `spec`
  and `slice` finds no `### Verify` heading, Verify requirement, expected-output or dry-run
  instruction for a new pack; `cold-read` Phase 2 still names the `slice` **Headings** and
  **Trace** commands.

### Contracts

- **Slice contract (`pack-format.md` §4):** headings Outcome, Acceptance, Contracts, Stop
  conditions (mandatory), Pattern to follow, Suggested path, Files (guide). A structural criterion
  is a plain statement, a behavioural one Given / When / Then; neither names a command.
- **README rules (`templates/README.md`):** rule 3 lists the four mandatory items; rule 4 says each
  criterion is shown by tests in CI and the factory's checks; rule 7's sections are Header,
  Preflight, Deviations, Decisions, Discoveries, Blocked on. Slice 1 reads these.
- **Progress file (`pack-format.md` §5):** the same sections; `done` is the executor's completion
  record (Phase 8's procedure ran and the PR is ready), not a proof. CI and the factory's checks on
  the PR prove the slice.
- **Routing table (`pack-format.md` §2):** the Change row reads "README carries acceptance criteria
  and the Slice; always size S", with no Verify.
- **Context template (`templates/context.md` §4):** "How verification works here" names what CI and
  the factory's checks run and where, not commands and expected output for a slice to run.
- **Old ADR:** one Status clause appended, nothing else.

### Stop conditions

- Stop if a path or symbol `context.md` cites for this slice has drifted (preflight, README
  rule 2).
- Stop if dropping Verify would need `docs/verification.md` (check 14) to change.

### Files

`skills/planning/references/pack-format.md` (§2 Change row, §3, §4, §5, §6); under
`skills/planning/references/templates/`: `README.md`, `context.md` (§4), `plan.md`,
`progress.md`, `design.md` (§6 Test strategy); `skills/spec/SKILL.md`, `skills/slice/SKILL.md`,
`skills/cold-read/SKILL.md` (Phase 2); under `skills/planning/references/roles/`:
`test-engineer.md`, `planner.md` (L2), `editor.md`, `fact-checker.md`;
`docs/plans/planning-redesign/decisions/ADR-005-one-pack-for-every-executor.md` (Status line).

---

## Slice 3 — Obvious choices are recorded; only a non-obvious one is asked

Issue: #319 · Kind: build · Depends on: Slice 2 · Stories: S-03

### Outcome

A planning run asks only a choice that changes the goal, the scope or what a user sees and that
nothing settles, once and with a recommendation; every other checkpoint, the route and author ADRs
included, is decided, recorded with its reason and passed.

### Acceptance

- **S-03.1**
- **S-03.2**
- **S-03.3**
- **S-03.4**
- **S-03.5**
- **S-03.6**
- **S-03.7**
- **3.1** The repository's verify command passes in CI (check 7: phase headings still run 1..N);
  the review finds the definition once in `gates.md`, each decision site named above pointing to
  it, no confirm/change/stop left on the route or at Phase 7, and no defer offered for a not-
  obvious item.

### Contracts

- **`gates.md` Checkpoint batch:** defines obvious and not obvious (ADR-002). Holds only
  not-obvious items, each with its alternatives and one recommendation. With none, the checkpoint
  displays what was decided and goes on. A not-obvious item cannot be deferred: its checkpoint
  offers answer or stop. A stop leaves the item held in its **Gate pending** entry in `handoff.md`,
  as a stop does today, so the existing refusal of Approve and Publish while `handoff.md` exists
  holds Publish, on a resume too; the resume brings the same held item back to its checkpoint,
  where it is answered and the entry removed (**Answer**, **Handoff**). That is the one ask still
  pending, not a second one. **Deferral** stays as it is for an item not in that class. The
  developer-only and blocking-Questionnaire collection (line 66) applies the same rule.
- **ADR Status (`pack-format.md` §1 table):** new row, `accepted` / `author (<skill>); decided as
  obvious: <reason>`. §2 Optional files: the author decides by the same rule.
- **`planning` Phase 2 Discover skip:** when the input states the problem, outcome and scope,
  discovery is skipped and the reason recorded, without asking; `brainstorm` still runs, and asks
  what it needs, when one is missing. **Phase 3:** route decided and displayed, not asked; a Bug
  with an unknown cause runs `debug` when the session has it. **Phase 7:** shows the issue list
  as today, sets Status `approved` and goes to Phase 8 without asking; every not-obvious choice was
  answered at its own checkpoint, and the Phase 6 gate still runs first. The pack PR is where the
  person who reviews plans reads it.
- **Optional files (`spec` Phases 1, 2 and 7; `pack-format.md` §2):** the author writes an optional
  file when the work needs it and records why, without asking. **`slice` Phase 1:** a Bug at size
  M or larger with more than one slice gets `plan.md`, recorded, without asking.
- **UI modifier (`ux-checklist.md`):** added when the work changes what a user sees and recorded;
  asked only when that is not obvious. A keyword alone still never adds it.
- **ADR template (`templates/adr.md`):** an author decision that is obvious is `accepted` with
  `decided as obvious: {reason}`; only a not-obvious one is `proposed`.
- **`cold-read` developer-only:** a not-obvious choice only; each Developer batch item carries a
  recommendation.
- **Trust reviewer blocking test (`roles/trust-reviewer.md`) and panel collection (`panel.md`
  steps 6 and the Developer batch):** a blocking Questionnaire row stays blocking until resolved,
  but only a not-obvious one goes to the developer; an obvious one is decided by the author,
  recorded with its reason and fixed.

### Stop conditions

- Stop if a path or symbol `context.md` cites for this slice has drifted (preflight, README
  rule 2).
- Stop if a decision site cannot apply the `gates.md` rule without a new mode, state or question
  class.

### Files

`skills/planning/references/gates.md`, `skills/planning/SKILL.md` (Phases 2, 3 and 7),
`skills/spec/SKILL.md` (Phases 1, 2, 4, 5, 7 and 8), `skills/slice/SKILL.md` (Phases 1 and 5),
`skills/cold-read/SKILL.md` (Phases 4 and 5), `skills/cold-read/references/panel.md` (step 6 and
the Developer batch), `skills/planning/references/pack-format.md` (§1, §2),
`skills/planning/references/ux-checklist.md`, `skills/planning/references/templates/adr.md`,
`skills/brainstorm/SKILL.md` (Phase 5, Open questions), and under
`skills/planning/references/roles/`: `dispatch.md`, `planner.md` (L3), `analyst.md`,
`architect.md`, `scout.md` (open points carry a recommendation), `trust-reviewer.md` (Blocking
test).

Slice 3 depends on Slice 2 because both rewrite `pack-format.md` §2, `spec`, `slice` and
`cold-read`.

---

## Slice 4 — A human or live step is its own issue, outside the slice queue

Issue: #320 · Kind: build · Depends on: Slice 2, Slice 3 · Stories: S-04

### Outcome

A step that needs a person or a live system is written under **Human steps**, filed as its own
issue with no marker and no dependency, and neither `ship-issue` nor `work-issue` lets it hold a
slice, a merge or the pack's close.

### Acceptance

- **S-04.1**
- **S-04.2**
- **S-04.3**
- **S-04.4**
- **S-04.5**
- **4.1** The repository's verify command passes in CI; the review finds the section in
  `pack-format.md` and both templates, the Publish step with its labels and its warn-and-continue
  failure, the Resume rows that file a missing entry, and the not-a-slice sentences in
  `ship-issue` and `pack-mode.md`.

### Contracts

- **Human steps section:** `## Human steps` in `plan.md` after the last slice (the README at size
  S); one `### H<n> — <name>` entry each, with an `Issue: #` line, then **Owner**, **What to check**
  and **Covers** (slice numbers). "None." when empty.
- **Publish, after Step 1's slice issues:** one issue per entry, title `{pack title} — Human step:
  {name}`, labels `verification` (when absent, created first with
  `gh label create "verification" --color "fbca04" --description "Done by a person, not the factory" --force`),
  the pack's type and priority, never `factory`, no size label; body names the pack path, owner, what to check
  and the covered slices' issues, with no `Plan:` line and no `Depends on` line. Reference written
  on the entry at once; an entry with one is skipped on resume. Phase 7 lists the entries.
- **A human-step filing fails:** warn, naming the entry, leave its `Issue: #` empty and continue
  Publish; the build issues and the pack PR are not held.
- **Retry (`planning` Resume table):** at Status `published` or `executing`, before its existing
  row, Resume files each Human steps entry whose `Issue:` line is still empty, by the same Publish
  step, writes the reference into the pack and commits it to the integration branch, then goes on
  as today. `init/references/labels.md` is not changed (`init` is out of scope).
- **Executors:** `ship-issue` and `pack-mode.md` count only `## Slice N` headings.

### Stop conditions

- Stop if a path or symbol `context.md` cites for this slice has drifted (preflight, README
  rule 2).
- Stop if `ship-issue` or `pack-mode.md` would need to read a label or tracker state to keep a
  Human steps entry out of the queue.

### Files

`skills/planning/references/pack-format.md` (§1, §3, §4),
`skills/planning/references/templates/plan.md`, `skills/planning/references/templates/README.md`,
`skills/slice/SKILL.md`, `skills/spec/SKILL.md` (size-S Slice), `skills/planning/SKILL.md`
(Resume, Phase 7), `skills/planning/references/publish.md`, `skills/ship-issue/SKILL.md` (Load the
pack), `skills/work-issue/references/pack-mode.md` (Pack files),
`skills/planning/references/roles/trust-reviewer.md` (T5).

Slice 4 depends on Slice 2 because it adds to the same template and §4 text Slice 2 rewrites, and
on Slice 3 because both edit `pack-format.md` §1, `planning/SKILL.md` and `trust-reviewer.md`.

---

## Human steps

Not a slice: `ship-issue` does not queue it and no slice depends on it.

### H1 — Read a new plan for hand-run work in coding issues

Issue: #

**Owner:** the person who reviews plans (the repository owner).

**What to check:** after Slices 2 to 4 merge, read the first plan pack the `planner` skills write
and its published coding issues. None holds a hand-run command, expected output, dry run,
screenshot or proof record. Anything found is a new issue against the skill that wrote it.

**Covers:** Slices 2, 3 and 4. It blocks none of them and no merge.

**Filing:** whoever files this pack's slice issues files H1 at the same time, labelled
`verification`, never `factory`, with no `Plan:` or `Depends on` line, and writes its reference on
the `Issue:` line above. If it is left unfiled, the first `planning docs/plans/planning-skill-autonomy`
run after Slice 4 merges files it through Slice 4's Resume retry (Status `executing`, or `done` once the pack closes).
