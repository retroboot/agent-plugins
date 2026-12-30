# Slice 4 — A human or live step is its own issue, outside the slice queue

| | |
|---|---|
| **Status** | done |
| **Issue** | #320 |
| **PR** | this PR |
| **Executor model** | Claude Opus 5.5 (`claude-opus-5-5`), via Archon's software factory |
| **Date** | 2026-12-30 |

## Preflight

Checked on the branch's working tree (cut from `main` at `e5b8fe8`, with Slices 1 to 3 on it)
before any edit.

| Citation (`context.md` §3 and §4) | Holds |
|---|---|
| `roles/trust-reviewer.md` T5: "no slice marked done depends on it and … each has a named owner" | yes |
| `publish.md` Step 1: one issue per `## Slice N`, marker first line, then `Depends on #N` lines; a failed create stops Publish; Step 3 warns and continues | yes |
| `ship-issue` **Load the pack**: queue from `## Slice N — …` headings (or Slice 1 at size S), ordered by `Depends on:`; a slice with no issue stops the run | yes |
| `pack-mode.md` **Pack files** step 3: Retro and Status `done` when every other slice in `plan.md` has a `done` progress file | yes |
| `init/references/labels.md` has no `verification` label | yes; unchanged |
| Executors never read `pack-format.md` (its preamble) | yes |
| Check 7 (`## Phase N` runs 1..N) | yes; no phase heading added |

No stop condition triggered: neither executor reads a label or tracker state to keep a Human steps
entry out of its queue; both already read only `## Slice N` headings, and now say so.

## Deviations

| Plan said | Reality | Why | Contract affected |
|---|---|---|---|
| Contracts: the label command `gh label create "verification" --color … --force` | Written with `--repo {OWNER}/{REPO}` added | Every `gh` command in the skills names the repo, as `init` Phase 2's label command does | n |
| Contracts: labels "the pack's type and priority" | The type and priority labels of the entry's first covered slice, read back with **Get** on a Resume retry | A pack records no priority; Phase 7 gives one to each slice issue, and that is the only stored source | n |
| Contracts: the retry "commits it to the integration branch" | It commits on `plan/{slug}-human-steps` and opens a PR against `{integration}` | `core` **Git Safety** forbids committing to a protected branch; the reference still reaches `{integration}` when that PR merges | n |
| Files: not `publish.md` Step 3 and Step 4 | Board and the Linear mirror are scoped to slice issues and the epic; Step 4's rerun commits pack changes made since its first commit | With a second issue class, "each created issue" took in human-step issues; and the rerun skip would have dropped references a retry wrote | n |
| Contracts: the retry runs "at Status `published` or `executing`" | It also runs at `done` | An entry never holds the close, so a pack can reach `done` with one unfiled, as this pack did; without it nothing could file H1 | n |
| Contracts: the label applied at filing | On Linear, a Label that fails after Create records `Issue: {ref} (label pending)`, which a later run finishes with Label alone | Linear creates and labels in two calls; a bare reference would have left the issue unlabelled for good | n |
| README Issues row and `plan.md` slice `Issue:` lines bare ("not yet published") | Written as #317 to #320, the issues each progress file records | Publish names each covered slice's issue in a human-step body; with bare lines H1 could not link Slices 2 to 4 | n |
| `plan.md` H1 **Filing**: the retry runs at "Status `executing`" | Now reads "Status `executing`, or `done` once the pack closes" | This slice closes the pack, so the sentence was false as written | n |
| Files: not `.claude-plugin/marketplace.json`, `CLAUDE.md`, `README.md` | The `planner` description and both README rows now say Publish files one issue per human step too | Publish files a second class of issue; the descriptions said only slices | n |
| Files: `skills/spec/SKILL.md` (size-S Slice) | Also `spec` Phase 3's rules, a Phase 7 **Human steps** subsection, and `spec/references/design.md`'s Test strategy bullet. At size M+ they write a `Human step:` line for `slice` to carry, in `design.md`'s Test strategy, or in `prd.md`'s Success measures when the route has no `design.md` | At M+ `spec` writes no Human steps section, and an M+ Bug may have no `design.md`; Phase 7 also collects live actions its modifier sections name | n |
| Files: `trust-reviewer.md` T5 | Its Job line's "test commands (the Test engineer)" now reads "the tests and checks that prove a slice" | Slice 2's discovery: no slice carries a test command any more | n |

## Decisions

- **One filing procedure.** `publish.md` Step 1 **File the Human steps** is the only text that says
  how an entry is filed; `planning`'s **Human steps retry** calls it and restates nothing.
- **Whether an entry is filed has one source:** its `Issue:` line. Before the pack is on
  `{integration}` that is the working tree; after, it is filed when either `origin/{integration}`
  or `origin/plan/{slug}-human-steps` holds a reference. A local retry branch is pushed first and
  then rebuilt from the remote retry branch (or `origin/{integration}` when there is none), with no
  merge, so a run that files nothing leaves no commit. A retry PR is opened whenever the remote
  retry branch holds a reference integration lacks, whichever run pushed it. No tracker search is a
  second source.
- **No `factory` on a human-step issue, and no `Plan:` or `Depends on` in its body:** copied entry
  text is `> `-quoted and `Depends on` becomes `needs`, so neither the executors' marker match nor
  legacy `Depends on #N` ordering can see it.
- Human-step issues are not on the board, an epic or the Linear mirror; nothing asks for them there.

## Discoveries

- This pack's README Status was `proposed`, not `published` or `executing`: its slice issues were
  filed by the factory, not by `planning` Publish, so its Issues row and `plan.md` `Issue:` lines
  were never written. This slice writes them (#317 to #320, from the progress files), so H1's
  Covers resolve to real issues when the retry files it.
- **H1 is unfiled.** The next `planning docs/plans/planning-skill-autonomy` run after this PR merges
  files it, through the **Human steps retry** at Status `done`; the `verification` label already
  exists in this repository.
