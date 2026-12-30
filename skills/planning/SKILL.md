---
name: planning
description: Guide a topic, issue or existing plan pack through discovery, routing, specification, slicing and a cold read to published issues and a pack PR, resuming from the pack's README Status
license: MIT
compatibility: opencode
---

# Planning

The wrapper over the planner's phase skills. It takes a topic, issue references or an existing plan
pack, and walks it through every planning phase to a **plan pack** under `docs/plans/<slug>/`, one
published issue per slice, and a pack PR. It composes `brainstorm`, `spec`, `slice` and `cold-read`
rather than doing their work, and it resumes from whatever the pack's README Status says.

Keep moving through the phases. Stop only at a checkpoint or where a phase says to.

The pack format of record is `$CLAUDE_SKILL_DIR/references/pack-format.md`, and the templates are in
`$CLAUDE_SKILL_DIR/references/templates/`. Read `pack-format.md` §2 (routing) and §3 (README
contract and Status) before Phase 3. When this skill and the format disagree, the format is right.
Publish's tracker detail is in `$CLAUDE_SKILL_DIR/references/publish.md`, and the rework steps
(Re-route, Re-slice, Revise spec) are in `$CLAUDE_SKILL_DIR/references/reroute.md`: where each is
offered, the Open questions lines it writes, and its steps. Read it before offering or running one.

Rules that hold in every phase:

- **Files are the only state.** Nothing is kept anywhere but the pack. Every phase skill writes its
  files before the checkpoint that shows them, so a session that ends at any checkpoint leaves the
  pack on disk with Status naming the last finished phase, and `planning docs/plans/<slug>` picks it
  up from there.
- **Each checkpoint lives in the skill that does the phase.** The wrapper sequences the phases and
  holds only Route and Approve, which decide and display rather than ask (`references/gates.md`
  **Obvious and not obvious**). It writes only the README parts `pack-format.md` §3
  gives it: the Discover-skip README, the decided Type, Size, Modifiers and **Route**, the Bug's
  **Repro and root cause**, an XL parent's **Child packs**, the `progress/` Read order entry at size
  S, the Issues row, the Status values for Route, a skipped phase, Approve and Publish, and an XL
  parent's closed-child mark, Retro and `done` at **XL close** (`pack-format.md` §3), and the
  removal from **Open questions** of the tracking lines its own phases clear (`Spec pending`,
  `Re-slice pending`, `Cold read pending`, `Revised by brainstorm`), with the "None." left when the
  list empties. It makes no other edit to **Open questions**.
- **No skill lowers Status.** The wrapper sets a Status only when the current one is immediately
  before it. The one exception is a Spike re-route, `specified` back to `routed` (Phase 4).
- **A skipped phase still passes through its Status.** When the route skips a phase, the wrapper
  sets that phase's Status without loading its skill, at the moment of the skip.
- **No code in a pack.** Nothing the wrapper writes holds implementation code; every fence is tagged
  `bash`, `sh`, `mermaid` or `text` (`pack-format.md` §6).
- **The pack stays untracked until Publish.** Do not stage or commit it before Phase 8.

---

## Bootstrap

Run in order before Phase 1:
1. Load the `init` skill — validates provider config (skips immediately if already configured)
2. Load the `session` skill — reads config and loads the active provider reference
3. Load the `core` skill — internalizes quality standards and architectural principles

---

## Reading a phase skill's result

Every phase skill ends with one JSON object as its entire final response. Capture it from the
skill's own completion and read only these fields:

| Field | Meaning |
|---|---|
| `status` | `{SKILL} COMPLETE` to advance; anything else is handled below |
| `pack` | The pack path, or bare `null` for a `brainstorm` with no pack |
| `pack_status` | README Status after the run, or bare `null` when the path has no README |
| extras | `brainstorm`: `route`. `spec`: `files`. `slice`: `slices`. `cold-read`: `model` (may be `null`), `rounds`, `blocking` |

- **`pack_status` is `null`:** stop. Say `No pack at {path}`. Never treat `null` as a Status. The
  exceptions are `BRAINSTORM DISCARDED` and `BRAINSTORM NOT ROUTED` with `pack` `null`: nothing was
  written, and Phase 2 gives each its own message.
- **`SPEC STOPPED`, `SLICE STOPPED` or `COLD READ STOPPED`:** a stop, not a failure. Do not advance.
  Show the developer the reason the skill gave (its last message before the JSON) and the unchanged
  Status. Files written so far stay on disk. Where the reason asks for a re-route (`slice`: over 12
  slices or a size mismatch), offer **Re-route**; where it asks to revise
  the spec (`slice`: a gap, an untouched map step, or a size mismatch), offer **Revise spec** (both
  in `reroute.md`); otherwise end with `Resume: planning {path}`. A `COLD READ STOPPED` round does
  not count as a cold read.
- **`COLD READ BLOCKED`:** handled in Phase 6.
- **`{SKILL} COMPLETE` with an unexpected `pack_status`:** stop and show both values. Never set
  the Status the skill did not. The expected value depends on the Status the run started at: the
  skill's own Status when it started at the one before (`spec` from `routed` gives `specified`,
  `slice` from `specified` gives `sliced`, `cold-read` from `sliced` gives `reviewed`), and the
  **unchanged** Status otherwise (`spec` Re-route or Revise spec, `slice` Re-slice, `cold-read`
  re-read, and a Spike outcome, which stays `specified`).

---

## Phase 1 — Parse the Input

The input is one of:

- **A topic:** freeform text — a feature, problem, question or idea.
- **Issue references:** `#N`, several (`#N #M`), or Linear identifiers. Fetch each with the **Get
  issue** command from the loaded reference. Their titles, bodies and acceptance criteria are folded
  into the Brief (Phase 2).
- **A pack path:** `docs/plans/<slug>`. Resume it (below).
- **A pack path and a rework step:** `docs/plans/<slug> {re-route | re-slice | revise spec}`. Run
  that step, where `reroute.md` allows it, instead of resuming.

A topic or issue references go on to Phase 2.

**Not routed (S-09.3).** When the input is a batch of small, independent items — several unrelated
issues, a list of lint findings, a set of one-line fixes — planning adds nothing. Say
`Not routed: these are independent small items; planning adds nothing. Run ship-issue {items} directly.`
Write nothing and stop.

### Resume

Read `{path}/README.md`.

- **No README there** (S-02.2.e4): say `No pack at {path}`, and offer to start a new one. On yes,
  ask for the topic and go to Phase 2 with `{slug}` proposed as the slug. On no, stop.
- **Handoff note** (`references/gates.md`, **Handoff**), before everything below: when
  `{path}/handoff.md` holds a `## Spec pending: {Id}` entry, resume at Phase 4, passing its answer
  as `spec`'s request. A `## Gate pending: {file}` entry resumes at the phase that owns its file,
  whatever the Status: Phase 3 for `README.md Route`, Phase 4 for `context.md`, `prd.md`,
  `design.md`, a no-prd `README.md` or a `decisions/` ADR, Phase 5 for `plan.md`. The phase skill
  re-runs that file's gate (Route, an ADR and `design.md` have none), its checkpoint removes the
  entry, and Status is unchanged. After a Route entry is answered, a pack at `discovered` goes on as
  Route; one past it goes on as `references/reroute.md` **Re-route** step 2.
- **XL parent:** when the Size row starts with `XL` and Status is `routed` or later, show **Child
  packs** with each child's Status (from its README, `closed` for a row marked
  `(closed, not planned)`, or `not started`), then run Phase 7 **Brainstorm revisions** on the
  parent README. This comes before the table, so a pack re-routed to XL
  past `routed` never reaches `slice`. At `routed`, when every child is `done` or `closed`, ask
  **Close the parent?** On yes, run **XL close** (`pack-format.md` §3): write the **Retro** rolled up
  from the children's, set Status `done`, and display
  `Pack closed: {path} (Status: done) — commit the README through a PR to keep it.` On no,
  or when any child is at another Status, stop. At `done`, the `done` row of the table applies.
  When the developer closes a child without planning it, write its closed-child mark (§3), then
  show **Child packs** again.
- **Rework in progress** (`reroute.md`, **Pending lines**), before the table; the first match wins:
  a `Spec pending …` line resumes at Phase 4, passing its request; a `Revised by spec …` line at
  Phase 4; a `Revised by slice …` or `Re-slice pending …` line at Phase 5; a `Revised by
  brainstorm …` line at Phase 7, through the Phase 6 gate, but only at Status `approved`, which
  would otherwise go straight to Publish. At an earlier Status a `Revised by brainstorm …` line
  triggers no resume: the table reaches Phase 7, or the Spike close, on its own. Then run on as
  usual.
- Otherwise read the header **Status**, **Type** and **Size**, and resume at the phase after the
  Status, without repeating a finished phase and without asking about the route (S-02.2):

| Status | Resume at |
|---|---|
| `discovered` | Phase 3, Route |
| `routed` | Phase 4, Specify |
| `specified` | Phase 5, Slice. Spike: Phase 4, **Spike outcome** |
| `sliced` | Phase 6, Cold read |
| `reviewed` | Phase 7, Approve, through the cold-read gate (Phase 6) |
| `approved` | Phase 8, Publish, through the same gate |
| `published` | **Human steps retry** (below), then: Pack on `{integration}`: Phase 9, display the Next line, then stop. Not there: offer `publish.md` step 4 again |
| `executing` | **Human steps retry** (below), then Phase 9: display each slice's progress status (below), then the same Next line, then stop |
| `done` | **Human steps retry** (below), then Phase 9: display the README **Retro** (a Spike: its outcome ADR), then stop |

Any other Status: stop with `Unknown Status {status} in {path}/README.md`.

**Pack on `{integration}`** means `git ls-tree origin/{integration} -- docs/plans/{slug}/README.md`
prints a line, after `git fetch origin {integration}`. At `published` without it, the commit, push or
pack PR never finished; say so and offer to run step 4 again, which skips what is done.

**Human steps retry.** Files each Human steps entry still on a bare `Issue: #`, and finishes each
`(label pending)` one, by running `publish.md` **File the Human steps**, whose rules it does not
restate. A Human steps entry never holds the close, so this runs at `done` too.

- **`published`, pack not on `{integration}`:** run it on the working-tree pack Resume read. The
  step 4 offer that follows commits the new references.
- **Otherwise** (the pack on `{integration}`, at `published`, `executing` or `done`): a reference
  reaches `{integration}` through a PR from `plan/{slug}-human-steps`, never a commit to it (`core`
  **Git Safety**). Below, `{retry}` is `origin/plan/{slug}-human-steps` when it exists, else
  `origin/{integration}`.
  1. `git fetch origin {integration}`, and `git fetch origin plan/{slug}-human-steps`, which fails
     harmlessly when that branch does not exist.
  2. **Push what only this checkout holds.** When a local `plan/{slug}-human-steps` has commits
     `{retry}` lacks (`git log {retry}..plan/{slug}-human-steps`), push them with
     `git push -u origin plan/{slug}-human-steps` and fetch again. When that push is refused, say
     `Human steps retry stopped: plan/{slug}-human-steps has commits its remote does not; reconcile it, then rerun.`
     and go on as the row says.
  3. **Read the entries** with `git show {ref}:docs/plans/{slug}/plan.md` (the README at size S),
     from `origin/{integration}` and from `{retry}`, never from the working tree. An entry needs
     filing when neither holds a reference for it, or when every reference they hold for it ends
     `(label pending)`.
  4. **When one needs filing,** rebuild the branch, with no merge commit (step 2 left nothing that
     only the local branch held):
     - when `origin/plan/{slug}-human-steps` holds an `Issue:` reference `origin/{integration}`
       lacks, and holds every entry step 3 selected:
       `git switch -C plan/{slug}-human-steps --no-track origin/plan/{slug}-human-steps`;
     - otherwise `git switch -C plan/{slug}-human-steps --no-track origin/{integration}`, then copy
       onto the same entries only the `Issue:` lines that the retry branch holds and integration
       lacks.

     Run the procedure there on the entries step 3 selected. When an entry's `Issue:` line changed
     (filed or copied), stage the pack file by name (`core` **Staging**), commit
     `docs(plans): file human steps for {slug}` through a file with `Refs {ref}` for each one, and
     push with `git push -u origin plan/{slug}-human-steps`. A branch rebuilt from integration over
     an existing remote branch replaces it, so push it with
     `--force-with-lease=plan/{slug}-human-steps:{sha}` (`{sha}` the fetched
     `origin/plan/{slug}-human-steps`); nothing is lost, since that branch's references are on
     integration or copied. When no line changed: no commit and no push. Switch back to the branch
     the developer was on.
  5. **When `origin/plan/{slug}-human-steps` holds a reference `origin/{integration}` lacks**, open
     a PR from it with `--base {integration}` unless one is open for that head, and display it.
     This is the only test for a PR, so a branch pushed by an earlier run that stopped before its
     PR gets one now, and a run that recorded nothing opens none.
  6. Go on as the row says.

**Progress status at `executing`.** Resolve `{integration}` as Phase 8 does, run
`git fetch origin {integration}`, and for each slice in `plan.md` (at size S, Slice 1) read the
Status line of `progress/slice-NN.md` with
`git show origin/{integration}:docs/plans/{slug}/progress/slice-NN.md`. A slice with no file there
is `not started`.

Display: `Pack: {path} | Status: {status} | Resuming at: {phase}`, or for new input
`Topic: {topic} | Source: {topic | issue refs}`.

---

## Phase 2 — Discover

**Discover skip (6.4).** When the input already states the problem, the outcome wanted and the
scope — for example an issue with acceptance criteria — skip discovery without asking: the input
settles it (`references/gates.md` **Obvious and not obvious**). Display
`Discovery skipped: {reason}`, and write the README yourself, without loading `brainstorm`:

1. Derive a kebab-case slug from the topic. List `docs/plans/`; if the folder exists, append `-2`
   (or the next free number).
2. Read `templates/README.md`. Run `git config user.name` for Owner and `date +%F` for Opened.
3. Write `docs/plans/{slug}/README.md` from the template, in its section order: the title line;
   the header with Status `discovered`, Type, Size and Modifiers `not yet routed`, Issues
   `not yet published`, Owner and Opened; **Brief** from the input (the problem, the outcome and
   the scope, citing each issue ref, closing with `Discovery skipped: {reason}.`); a **Route**
   section holding only `Not yet routed.`; **Read order** item 1 only; **How to execute this
   pack** verbatim with `<slug>` replaced; **Open questions** from the input, or "None.";
   **Retro** unchanged. Delete **Ruled out** and **Key insights** (Discover was skipped), and
   **Child packs**, **Question**, **Repro and root cause** and **Slice** (later phases add them).
   Remove every `_Guidance:` line.
4. Display `Pack written: docs/plans/{slug}/README.md (Status: discovered)` and go to Phase 3.

When the input does not state all three, load `brainstorm` below; it asks what is missing.

**Brainstorm.** Load the `brainstorm` skill with the topic, and the fetched issue text when there is
some. It holds its own conversation and asks keep or discard. Read its result (above):

- `BRAINSTORM COMPLETE` with `pack_status` `discovered`: go to Phase 3 with `pack` and `route`.
- `BRAINSTORM DISCARDED` with `pack` `null`: the developer threw the thinking away. Say
  `Brainstorm discarded: nothing written.` and stop.
- `BRAINSTORM NOT ROUTED` with `pack` `null`: the work is a batch of independent small items, so no
  pack was offered. Say `Not routed: planning adds nothing here.`, repeat brainstorm's `ship-issue`
  recommendation (its last message before the JSON, S-09.3), and stop.

---

## Phase 3 — Route

**Checkpoint (held here).** Read the README header and **Route** section, `pack-format.md` §2, and
brainstorm's proposed route if there is one. Decide each part with a one-line reason (S-09.1), by
`references/gates.md` **Obvious and not obvious**:

- **Type:** one of Change, Bug, Spike, Feature, Refactor, Migration, Greenfield or Rewrite.
- **Size:** S, M, L or XL, from the size table. A Change is always S; a Spike is `n/a`.
- **Modifiers:** zero or more of data, integration, performance, security, ui, observability,
  public-api and infra, `ui` as `references/ux-checklist.md` **When to Apply** says. "No
  modifiers" is valid, with its reason.
- **Slug:** the folder's current name, with its reason. Rename it only on a collision
  (`pack-format.md` §1) or when the name clearly does not fit the topic. The developer may still
  ask for a rename later.

Then, by route:

- **Bug with an unknown cause (S-09.2):** load the `debug` skill with the symptom before
  specifying, when it is among the session's skills, and keep its root-cause report for the
  README. When it is not, tell the developer to run it and resume with `planning {path}`, then stop
  with Status unchanged.
- **XL (S-09.4):** decide the split into child packs, `docs/plans/{slug}-{part}/`, one per
  subsystem or independent outcome, each sized M or L, with its order and dependencies. Never one
  pack with more than 12 slices.
- **Not routed (S-09.3):** if routing shows a batch of independent small items, say so as Phase 1
  does and stop. The README stays on disk at `discovered`.

```text
Route
  Type:      {type} — {reason}
  Size:      {size} — {reason}
  Modifiers: {modifiers or "none"} — {reason}
  Slug:      {slug} — {reason}
  {Bug: debug — {run | not available}. XL: child packs — {order. slug: covers}}
```

Type, size and slug are decided, never asked. The one route part that may be asked is the `ui`
modifier, when `references/ux-checklist.md` **When to Apply** finds it not obvious: ask it once
under this display, with its alternatives and a recommendation (`gates.md` **Checkpoint batch**),
and the developer answers or stops. On a stop, write a **Gate pending: README.md Route** entry to
`handoff.md` (`gates.md` **Handoff**): one row holding the question, with the type, size and slug
decided so far in its Question cell. Leave the README and Status as they are and stop (S-02.3).
Resume reads the entry before the Status table and brings the same question back here, at a first
Route or in a re-route alike; the answer removes the entry. Otherwise go on without asking.

**Then** edit the README in place:

1. **Slug changed:** the pack is untracked, so rename the folder with
   `mv docs/plans/{old} docs/plans/{new}`, then replace `{old}` with `{new}` in the README's **How
   to execute this pack** rule 1.
2. **Header:** Type; Size as `S — 1 slice`, `M — 2–6 slices`, `L — 7–12 slices`,
   `XL — {n} child packs`, or `n/a` for a Spike; Modifiers, or `none`.
3. **Route section:** replace it with one bullet each for type, size, modifiers and slug, with its
   reason. Remove the line `Proposed by brainstorm; not yet confirmed.`, and `Not yet routed.`
4. **Bug:** write **Repro and root cause** from `templates/README.md`, in template order (after Brief
   and any Question; before Slice and Route): the steps to reproduce, expected versus actual, and the
   root cause, folding in the `debug` report when one was run.
5. **XL:** write **Child packs** from the template, after Brief, Ruled out and Key insights: one row
   per child, in order, with its pack path, what it covers and what it depends on. An XL parent has
   no Slice section.
6. **Status:** `routed`, when it was `discovered`. In a re-route, leave it (`reroute.md`).

Display `Pack routed: {path} (Status: {status})`.

**XL parent:** stop here. Each child is planned as its own run, in order:
`planning "{child scope}"`, whose Brief links `../{slug}/README.md`. The parent stays at `routed`,
and its README is committed with the first child's pack PR (Phase 8).

---

## Phase 4 — Specify

Load the `spec` skill with `docs/plans/{slug}` (with `: {request}` from a `Spec pending` line or
`handoff.md` entry). It holds the acceptance, ADR and design checkpoints and sets `specified` when
they pass. Read its result:
`SPEC COMPLETE` with the expected `pack_status` goes on, after removing any `Spec pending after …`
line from **Open questions**; a stop is handled as above (S-02.3.e1: a stop at the PRD checkpoint
leaves `prd.md` on disk and Status `routed`).

**Size S (Change included):** `spec` writes the README's single **Slice**. Nothing else is needed
here. **A Spike** follows the steps below instead of going on to Phase 5.

### Spike

A Spike skips Slice, Cold read, Approve and Publish for itself (S-03.5).

1. **Question.** At `routed`, `spec` writes the **Question** and timebox and sets `specified`. Stop:
   `Spike: run the spike within its timebox, then planning docs/plans/{slug}.` A Spike publishes no
   issues.
2. **Spike outcome** (resume at `specified`). If `decisions/` already holds an `accepted` outcome
   ADR, go to step 3 without loading `spec`. Otherwise load `spec` again; it writes the outcome as
   the next ADR (a `proposed` one is asked at its checkpoint). Go on only on `SPEC COMPLETE`.
3. **Offer a re-route** of the same pack, naming the type the outcome suggests (for example "use
   library X" suggests a Feature).
   - **Re-route:** run Phase 3 for the new type, then set Status `routed` (the one
     lowering allowed). The Question section and the ADR stay, the ADR unedited (`pack-format.md`
     §1, Lifecycle). Continue at Phase 4.
   - **No re-route:** run Phase 7 **Brainstorm revisions** on the README, then set Status `done`
     and display the outcome ADR. The pack is not published; say
     `Spike closed: docs/plans/{slug} is untracked — commit it through a PR to keep it.` Stop.

---

## Phase 5 — Slice

**Size S:** skip `slice`. Set Status `sliced` (from `specified`), and add the template's `progress/`
entry to the README **Read order**, renumbering it. Go to Phase 6.

Otherwise load the `slice` skill with `docs/plans/{slug}`. It holds the slice checkpoint and sets
`sliced` when it passes (a Re-slice leaves Status unchanged). On any `SLICE COMPLETE` with the
expected `pack_status`, update the README Size row to `{size} — {slices} slices` and remove any
`Re-slice pending after …` line from **Open questions**. A stop is handled as above; `slices` over
12 means the draft needs child packs, so offer a re-route to XL (S-09.4).

---

## Phase 6 — Cold read

Load the `cold-read` skill with `docs/plans/{slug}`. It runs up to three rounds and sets `reviewed`
on a pass from `sliced`. Read its `status`, not only `pack_status`:

- **`COLD READ COMPLETE`:** remove any `Cold read pending after …` line from **Open questions**
  (write "None." if the list is then empty) and go to Phase 7. At `sliced` the Status is now
  `reviewed`.
- **`COLD READ BLOCKED` (S-05.3):** do not publish. Show the remaining questions from the closing
  **Result** of `cold-read.md`, each with its Resolution, and `blocking`. Status stays where it was
  (`sliced` on a first read). When a Resolution names a re-slice, re-route or spec revision, offer
  that step (`reroute.md`). On no, or when none is named, say
  `Answer these, then planning docs/plans/{slug} to run the cold read again.` and stop.
- **`COLD READ STOPPED`:** handled as above. It does not count as a cold read.

**After a rework step past `sliced`** (Status `reviewed` or `approved`), the cold read that passed
saw the old plan, and Status no longer shows it. The step therefore writes a `Cold read pending
after …` line to **Open questions** (`reroute.md`), and this phase runs `cold-read` again; it fixes
the pack but leaves Status as it is.

**Gate before Approve and Publish.** Phases 7 and 8, including on a resume, run only when
`cold-read.md`'s closing **Result** says `Pass after …` and **Open questions** holds no
`Cold read pending after …` line. Otherwise run this phase first. While `{path}/handoff.md` exists,
refuse each of them, naming every entry:
`Refused: handoff.md holds {entry}; run planning {path} to finish it.`

---

## Phase 7 — Approve

**Held here.** Publish needs Status `reviewed` (or `approved` after a re-read) and the Phase 6
gate; never approve a pack at `sliced`. Read `plan.md`, or at size S the README **Slice** and
**Human steps**, and show:

```text
Approve for publish: docs/plans/{slug}
  {Epic: {title} — labels {labels}}          (only when an epic applies; publish.md)
  1. {issue title} — labels {labels} — depends on: none
  2. {issue title} — labels {labels} — depends on: Slice 1
  H1. {human-step title} — labels verification, {type}, {priority} — not a slice
Creating {n} issue(s){ + 1 epic}{ + h human-step issue(s)} in {tracker}, then the pack PR.
```

- **Issue title:** `{pack title} — Slice {N}: {slice name}`; at size S, the pack title. Drop any
  backtick, `$`, `"` or `\` from every title Publish builds, including the epic and the `Plan:` PR
  title: the **Create** commands pass titles in double quotes, where each of these expands or breaks
  the quoting. The session references state the same rule for every title.
- **Labels:** from `$CLAUDE_SKILL_DIR/../init/references/labels.md`: one type label that fits the
  route (`feature`, `bug`, `refactor`, `enhancement`, `chore`, `documentation`, `security`), a
  priority `P0`–`P3`, and, for a slice only, its size label `size:xs`–`size:l` (as estimated by
  `slice`; no slice is larger).
- **Epic:** as `publish.md` **Epic** says.
- **Human steps:** one `H{n}` line per entry, with the title and labels `publish.md` **File the
  Human steps** gives it; none when the section is absent or reads `None.`.

Display it, and ask nothing: every not-obvious choice was answered at its own checkpoint
(`references/gates.md` **Obvious and not obvious**), and the Phase 6 gate has run. At `reviewed`,
set Status `approved`; at `approved` (a re-read), leave it. Then run **Brainstorm revisions** (below)
on the README, and, for the first child of an XL parent (its Brief links `../{parent}/README.md`)
when that parent README is untracked or changed (`publish.md` step 4.3), on the parent README too,
so it ships clean in this pack PR. Go to Phase 8. The pack PR is where the person who reviews plans
reads it.

**Brainstorm revisions.** `brainstorm` revises a pack past `discovered` in place and writes
`Revised by brainstorm on {date}: {section}.` to **Open questions** for each section it revised.
This block is where those lines are shown and removed; Approve, the Spike's **No re-route** close
(Phase 4) and the **XL parent** display (Phase 1, Resume) run it on a README:

- Collect every line in that README's **Open questions** that starts with `Revised by brainstorm`.
  When there is none, show nothing and write nothing.
- For each distinct section the lines name (Brief, Ruled out, Key insights or Open questions), show
  `Revised by brainstorm: {section}`, then that section's current text, once however many lines
  name it. Show **Open questions** without its tracking lines (`Revised by …`, `Spec pending …`,
  `Cold read pending …` and the like): they are not questions. A section with no heading in the
  README shows as `Revised by brainstorm: {section} (no such section)`.
- Then remove every `Revised by brainstorm …` line from **Open questions**, leaving every other
  line as it is; write "None." if the list is then empty. Change nothing else in the README.
- A run that stops before the point that runs this block (a gate or `handoff.md` refusal, a
  declined offer, a session that ends) leaves the lines in place, and the next run shows them.
- It displays and asks nothing.

---

## Phase 8 — Publish

Follow `$CLAUDE_SKILL_DIR/references/publish.md`, its five steps in order (6.1): one issue per
slice with its marker, then its `Depends on #N` lines, then one issue per Human steps entry; the
issue numbers written into the pack; the epic, hierarchy, board and Linear behaviours (6.2); Status
`published` and the pack PR from `plan/{slug}`; then `ship-pr` offered on that PR.

**Integration branch.** `branches.integration` from `.agent-plugins.json`, then the repository default
branch, then `origin/HEAD`, then `main`.

A tracker or board failure never loses pack files: the pack is on disk before Publish starts, and
`publish.md` says where each failure warns and continues and where it stops.

---

## Phase 9 — Done

Display:

```text
PLANNING COMPLETE
─────────────────
Pack:     docs/plans/{slug} (Status: {status})
Issues:   {#N — title, one per line | none created}
Epic:     #{epic} — {n}/{total} children attached | not applicable
Linear:   {identifiers | not configured}
Board:    {n}/{total} added as Todo | not configured
Human steps: {ref — title, one per line | H{n} not filed: run planning docs/plans/{slug} to retry | none}
Pack PR:  {url | none}

Next: ship-issue docs/plans/{slug}
```

The Next line is the same with Linear as the slice tracker (`publish.md`, **Linear**). On a resume
at `published` or later, Phase 1 says what to display instead. Return control to the developer.
