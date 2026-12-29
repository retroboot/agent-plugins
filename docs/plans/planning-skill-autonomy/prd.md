# PRD

## Problem

A plan written by the `planner` skills cannot be finished by an unattended session. Every slice
carries a mandatory hand-run **Verify** and `work-issue` refuses to mark a slice done until each
criterion has a recorded proof; the planner stops to confirm choices that have an obvious answer;
and a step only a person can do has no place except inside a coding issue.

## Users

- **The person who reviews plans:** when a plan reaches them, they want to be asked only what the
  code and their standing decisions do not already answer, with a recommendation, so they can
  answer once and let the rest run.
- **The agents that implement the issues:** when they take a slice, they want only work they can
  finish with the repository and CI, so they can open a PR without stopping.

## Goals and non-goals

- **Goals:** no hand-run verification in new plans; obvious choices decided and recorded; one ask,
  with a recommendation, for a choice that is not obvious; human and live steps filed apart from the
  slice queue; published packs unchanged in how they run.
- **Non-goals:** changing the factory's CI checks; editing published packs; changing
  `docs/verification.md` check 14; the discovery skill, research-scout, historian and skeptic.

## Stories

How a criterion is checked: this repository has no test runner, so a criterion is a statement
about a skill's text that the factory's checks (the repository's verify command and the PR review)
confirm. A Given / When / Then criterion states what the skill text instructs in that case.

### S-01 — Published packs run as they are; a new pack needs no Verify

As an implementing agent, I want `work-issue` to finish a slice that has no Verify and no proof
records, so that a new pack can be built unattended, while a pack published before this change
still runs the way it was planned.

- **S-01.1** Given a slice whose section has a `### Verify` heading, when `work-issue` Phase 8 runs
  in pack mode, then it runs that Verify and collects a proof for every acceptance and example ID,
  exactly as `pack-mode.md` **Proofs (Phase 8)** says today.
- **S-01.2** Given a slice with no `### Verify` heading, when Phase 8 runs, then it runs only
  Phase 8's existing verify procedure (`init/references/verify.md`, its missing and skipped rules
  unchanged), collects no per-ID proof, and does not report the missing Verify or proofs as a
  failure. The progress file's `done` is the executor's completion record, written before the PR;
  CI and the factory's checks on the PR are the proof merge waits on. Edge: with no verify command
  configured, the procedure reports it skipped, as today, and the slice still reaches its PR.
- **S-01.3** Given a pack whose README rule 7 lists no **Acceptance** section, when Phase 10 writes
  the progress file, then the file has only the sections rule 7 lists. Edge: when rule 7 lists
  **Acceptance** (a published pack), it is written with one proof row per ID, as today.
- **S-01.4** Failure case: given a slice with a `### Verify` heading whose command fails, Phase 8
  treats the slice as not done, as today; a present Verify is never skipped.

### S-02 — The plan format drops hand-run verification

As the person who reviews plans, I want new plans to rely on CI and the factory's checks, so that no
slice waits on a command, a dry run or a proof someone must run by hand.

- **S-02.1** `pack-format.md` §3 and §4, `templates/plan.md` and the size-S **Slice** in
  `templates/README.md` name the mandatory items as Outcome, Acceptance, Contracts and Stop
  conditions; neither template has a `### Verify` heading, and `pack-format.md` §2's Change row
  names no Verify.
- **S-02.2** The writing instructions in `skills/spec/SKILL.md`, `skills/slice/SKILL.md` and the
  templates (`templates/context.md` §4 included, which describes what CI and the factory's checks
  run rather than commands with expected output) prescribe no hand-run command, expected output to compare, dry run, screenshot,
  walkthrough or per-criterion proof record for a new pack.
- **S-02.3** `templates/README.md` **How to execute this pack** says a slice is proven by CI and
  the factory's checks on its PR, which merge waits on, rule 4 says criteria are shown by tests in
  CI and the factory's checks, and rule 7 lists no **Acceptance** section; `templates/progress.md`
  has none, and `pack-format.md` §5's `done` transition is the executor's completion record (Phase
  8's procedure ran, the PR is ready) instead of proofs.
- **S-02.4** The `slice` **Headings** self-check expects the seven headings without Verify, and
  `cold-read` Phase 2 runs it unchanged by name; a new pack with no `bash` or `sh` fence passes the
  `slice` and `cold-read` fence reads.
- **S-02.5** The Test engineer checks that each criterion can be shown by a test in CI or the
  factory's checks and flags any step a person must run; no checklist item runs a pack command.
  The Planner's L2 asks that each slice's Outcome is proven by CI on its own merge.
- **S-02.6** This pack's ADR-001 is accepted, and the Status line of
  `docs/plans/planning-redesign/decisions/ADR-005-one-pack-for-every-executor.md` ends
  `; superseded by docs/plans/planning-skill-autonomy ADR-001` with nothing else in that file
  changed.
- **S-02.7** Edge: given a published pack whose slices hold `bash` fences under Verify, when the
  repository's verify command runs, then check 14 still passes it; `docs/verification.md` is
  unchanged.

### S-03 — An obvious choice is recorded; only a non-obvious one is asked

As the person who reviews plans, I want to be asked only what nothing already settles, once and
with a recommendation, so that I am not confirming answers I would accept anyway.

- **S-03.1** `gates.md` defines both classes once, and every decision site in `planning`, `spec`,
  `slice` and `cold-read` applies that definition (each checkpoint, the Discover skip, the optional
  files, the multi-slice Bug's `plan.md`, the UI modifier in `ux-checklist.md`, and the Trust
  reviewer's blocking Questionnaire rows): **obvious** when the code answers it, a standing
  decision covers it (the brief, an accepted ADR, the repository's agent guidance), or there is one
  sensible recommendation; **not obvious** when it changes the goal, the scope or what a user sees
  and nothing settles it.
- **S-03.2** Given a pack at `discovered`, when `planning` Phase 3 runs, then it decides type, size,
  modifiers and slug, writes each with its reason, displays the route and goes on without asking
  confirm, change or stop.
- **S-03.3** Given an author decision that changes neither the goal, the scope nor what a user
  sees, when `spec` Phase 5 writes its ADR, then the ADR is `accepted` with Proposed by
  `author (spec); decided as obvious: {reason}`, `pack-format.md` §1's table has that row, and the
  ADR checkpoint does not show it for approval; `templates/adr.md` says the same. Edge: an author
  decision that changes the scope and that nothing settles is `proposed` and asked.
- **S-03.4** Given a not-obvious choice, when its checkpoint runs, then it is asked once in that
  checkpoint's batch with the real alternatives and one recommendation, with answer or stop and no
  defer. Failure case: given the developer stops, the item stays held in its `handoff.md`
  **Gate pending** entry, so `planning` refuses Approve and Publish, on a resume too, and the resume
  brings the same held item back to its checkpoint until it is answered.
- **S-03.5** Given a checkpoint (acceptance, design or slice) with no not-obvious item, when it
  runs, then it displays what was decided and goes on without asking; `planning` Phase 7 shows the
  issue list, sets `approved` and goes to Publish without asking. Edge: a choice the
  brief settles counts as obvious even when it changes the scope, because a standing decision covers
  it.
- **S-03.6** `cold-read` marks an item developer-only only when it is a not-obvious choice;
  confirming an author ADR that changes neither goal, scope nor what a user sees is the author's
  fix; every **Developer batch** item carries a recommendation. A blocking Trust reviewer
  Questionnaire row stays blocking until resolved, and `gates.md` and `panel.md` send it to the
  developer only when it is not obvious; otherwise the author decides, records and fixes it.
- **S-03.7** `brainstorm` Phase 5 says `planning` decides the proposed route rather than confirming
  it, and every **Open questions** line `brainstorm` writes carries a recommendation.

### S-04 — A human or live step is its own issue, outside the slice queue

As an implementing agent, I want a deploy, a visual check, a credential or a live test kept out of
my slice, so that my issue and its merge never wait on a person.

- **S-04.1** `pack-format.md` and the `plan.md` and README templates define a **Human steps**
  section, outside every `## Slice N` heading (plan.md at size M and above, the README at size S),
  whose entries each give a name, an **Owner**, **What to check** and **Covers** (the slices it
  checks). With no human step the section says "None.".
- **S-04.2** `slice` and `spec` write any step that needs a person or a live system as a Human steps
  entry, never as a slice or inside one, and no slice's `Depends on:` names an entry.
- **S-04.3** Given a pack with Human steps entries, when `planning` Publish runs, then after the
  slice issues it files one issue per entry, labelled `verification` and never `factory`, whose
  body has no `Plan:` line and no `Depends on` line, and names the pack, the owner, what to check
  and the covered slices' issues; its reference is written on the entry at once, so a resumed
  Publish does not file it twice. Edge: a pack whose section says "None." files no extra issue.
  Failure case: a filing that fails is warned about by name, leaves the entry without a reference,
  and does not stop Publish or the pack PR; a `planning` resume at `published` or `executing`
  files each entry still without a reference.
- **S-04.4** `ship-issue` **Load the pack** says a Human steps entry is never a slice, never in its
  queue and never a prerequisite, and `pack-mode.md` **Pack files** says an open human step does not
  hold the Retro or Status `done`.
- **S-04.5** The Trust reviewer's T5 flags any operator or developer step that is not a Human steps
  entry with an owner, and any slice that depends on one.
