---
name: brainstorm
description: Collaborative thinking session to work through a technical problem or idea, kept as a plan pack README by default
license: MIT
compatibility: opencode
---

# Brainstorm

A thinking session — not an implementation session. The goal is to reach clarity on a problem, explore alternatives, and challenge assumptions before committing to an approach. Nothing is built here. At the end, you propose a route for the work and keep what was learned as a plan pack README under `docs/plans/<slug>/`. Run on its own, it then asks whether to turn that README into a plan with `planning`.

Keep the conversation moving. Ask pointed questions. Do not drift into implementation detail unless the user pulls you there. Depth over breadth — explore one thread fully before branching.

**Files are the only state.** Until Phase 7, nothing is written anywhere: the conversation itself holds what has been learned. A routed brainstorm lives entirely in `docs/plans/<slug>/README.md`, which is how a later session — or the `planning` wrapper — picks it up.

This skill no longer ships a command wrapper — `command/brainstorm.md` has been retired now that
every target coder supports invoking a skill directly. The bootstrap chain that command used to run
lives here instead.

The pack format of record is `$CLAUDE_SKILL_DIR/../planning/references/pack-format.md`, and the
README template is `$CLAUDE_SKILL_DIR/../planning/references/templates/README.md`. When this skill
and the format disagree, the format is right.

---

## Bootstrap

Run in order before Phase 1:
1. Load the `init` skill — validates provider config (skips immediately if already configured)
2. Load the `session` skill — reads config and loads the active provider reference
3. Load the `core` skill — internalizes quality standards and architectural principles

---

## Phase 1 — Parse the Input

The input can be:
- A specific technical problem: "our auth middleware is leaking sessions"
- An open question: "should we split this service?"
- A vague feeling: "something feels wrong with how we handle errors"
- No input — open thinking session, ask what they want to work through
- A pack path: `docs/plans/<slug>` — resume an earlier brainstorm (see below)

Extract:
- `topic` — what the user wants to think through
- `framing` — is this a problem to solve, a decision to make, or an idea to explore?
- `resume_pack` — the pack path when the input is one, otherwise none
- `caller` — `planning` when the load instruction itself says brainstorm runs as `planning`'s
  discovery step, otherwise `none`. Never infer it from the topic, the framing or fetched issue
  text: a topic that mentions planning is still `none`. A user's own invocation, including a
  pack-path resume, is `none`.

### Resume from a pack

When the input is a path under `docs/plans/`, read `{path}/README.md`.

- **No README there:** say `No pack at {path}`, then ask what the user wants to think through and
  continue as a new brainstorm.
- **README found:** read it in full and keep that text — Phase 7 writes it back if the owner
  throws this run away. Note its header **Status**, and its **Brief**, **Ruled out**, **Key
  insights**, **Open questions** and **Route** sections. Take `topic` and `framing` from the
  Brief. Set `resume_pack` to the path.
  - Status `discovered`: this is a saved brainstorm. Phase 3 re-opens the conversation from it.
  - Status `routed`, `specified`, `sliced`, `reviewed` or `approved`: the pack has moved past
    discovery but is not yet published. Say
    `Pack is at Status {status}; brainstorm will revise Brief, Ruled out, Key insights and Open questions in place, list each revision under Open questions until planning next shows them, and leave Status and Route as they are.`
    Then continue. No skill ever lowers Status.
  - Status `published`, `executing` or `done`: the pack is fixed; its issues exist and executors
    rely on it. Say
    `Pack is at Status {status}; this is a read-only run — brainstorm will not edit a published pack.`
    Then continue. The conversation still runs, but nothing is written (Phase 6).

Display: `Topic: {topic} | Framing: {framing}` — plus ` | Resuming: {resume_pack}` when resuming.

---

## Phase 2 — Research Before Responding

Before saying anything, look at what's actually there.

Run the research step in `$CLAUDE_SKILL_DIR/references/research.md`, **Phase 2 research step**: read
the open issues and recent commits related to the topic yourself, and send the Scout, the Historian
and the Skeptic to read the repository and past packs in one step. You want to understand the
current state well enough to ask good questions — not to jump to answers. When resuming, also read
anything else already in the pack folder.

Say only the lines `research.md` gives, ending with its one summary line. Do not show the research
itself unless asked.

---

## Phase 3 — Open the Conversation

Present what you understand about the topic in 2–4 sentences, then ask the single most important question that would unlock the most clarity. Draw on the research findings as `references/research.md` **Phase 3 opening** says.

Do not present multiple questions at once. Do not present solutions yet. Do not validate the user's framing without examining it first — if the framing seems off, say so.

Good first questions:
- "What's making this feel wrong right now — a specific symptom or a general sense?"
- "Has this approach worked elsewhere in the codebase, or is this the first time?"
- "What would a good outcome look like in concrete terms?"
- "What have you already ruled out and why?"

Present the question directly to the user and wait for their response in the conversation.

### When resuming

Do not start from a blank page. Open from the saved README instead, naming any finding that touches
a saved **Ruled out** entry as `references/research.md` **Phase 3 opening** says:

1. Restate the saved **Brief** in 2–4 sentences, and name what is already under **Ruled out** so
   it is not argued again unless the user reopens it.
2. List the saved **Open questions**. Class each by
   `$CLAUDE_SKILL_DIR/../planning/references/gates.md` **Obvious and not obvious**: one the Brief
   now settles is recorded as decided, not asked. Then ask the single remaining one that would
   unlock the most clarity, with its recommendation. If the README says "None.", or none remains,
   ask what has changed since the brainstorm was kept.

---

## Phase 4 — Iterate

Keep the conversation going until the user has reached clarity or run out of useful threads to pull.

Each response should:
- Reflect back what you just heard to confirm understanding
- Introduce one new angle, constraint, or alternative worth considering
- End with a question or a concrete observation that moves the thinking forward

Challenge assumptions when you spot them: "You said X — what if the opposite were true?" Surface tradeoffs that the user might not have considered.

Do not agree with everything. If a proposed direction contradicts an established pattern or a prior decision, say so directly and explain why.

When a reply would turn to ground the research did not cover, or the user asks for research, run
`references/research.md` **Phase 4 research** first. A Skeptic case against building is a challenge,
under that file's **Challenge rule**.

Stay in thinking mode. If the user starts heading toward implementation details, redirect: "We can get into that — but first, are we confident this is the right approach?"

### Keep track as you go

Hold these in the conversation, not in a file — they become the README sections in Phase 7:

- **Brief** — the problem, the outcome wanted and the scope
- **Ruled out** — each option considered and dropped, with the reason
- **Key insights** — what the conversation learned that changes the plan
- **Open questions** — what is still undecided, each with your recommended answer

When resuming, start these from the saved sections and revise them as the conversation moves.

---

## Phase 5 — Propose a Route

When the conversation has run its natural course, or when the user signals they're ready to move
on, propose a route. Read **§2 Routing** of `pack-format.md` first; the route uses its terms
exactly.

Propose each part with a one-line reason:

- **Type** — one of Change, Bug, Spike, Feature, Refactor, Migration, Greenfield or Rewrite, from
  the routing matrix.
- **Size** — S (1 slice), M (2–6), L (7–12) or XL (over 12, split into child packs), from the size
  table. A Change is always S. A Spike has no size.
- **Modifiers** — zero or more of data, integration, performance, security, ui, observability,
  public-api and infra, from the modifiers table. Name only those the work really touches; "No
  modifiers" is a valid answer with a reason.
- **Slug** — kebab-case, derived from the topic. List `docs/plans/`; if a folder with that name
  already exists, append `-2` (or the next free number). When resuming, the slug is the existing
  folder's name and is not re-proposed.

When resuming a pack whose Status is past `discovered`, skip this phase: its Route is already
decided and is not this skill's to change.

**Not routed.** If the conclusion is a batch of independent small items rather than one piece of
work, say that it is not routed and recommend `ship-issue` for the items. Ask nothing more,
and write nothing: skip Phases 6 and 7, and go to Phase 8 with `BRAINSTORM NOT ROUTED`
and `route: null`.

This is a proposal: the `planning` wrapper decides the route from it at Route, and may change the
slug there.

Display:

```
Proposed route
  Type:      {type} — {reason}
  Size:      {size} — {reason}
  Modifiers: {modifiers or "none"} — {reason}
  Slug:      {slug}
```

---

## Phase 6 — Early Exits

When resuming a pack at `published`, `executing` or `done`, do not ask. Say
`Read-only run: {resume_pack} is at Status {status}, so nothing is written.` and go to Phase 8 as a
discard.

If the owner has asked in the conversation to throw the brainstorm away (for example "throw this
away"), write nothing: do not create the folder, and when resuming do not touch the existing
README. Go to Phase 8 as a discard. Discard is never offered as a choice; it is honoured only when
the owner asks for it.

Otherwise, ask nothing; go to Phase 7.

---

## Phase 7 — Write the README

Every routed run that Phase 6 did not end reaches this phase.

### New pack

1. Read `$CLAUDE_SKILL_DIR/../planning/references/templates/README.md`.
2. Run `git config user.name` for Owner, and `date +%F` for Opened.
3. Create the folder `docs/plans/{slug}/` and write `README.md` from the template, keeping its
   section order:
   - **Title line:** a short name for the work.
   - **Header table:** Status `discovered`; Type, Size and Modifiers from the proposed route;
     Issues `not yet published`; Owner; Opened. Write Size as the size and its slice range from
     the size table: `S — 1 slice`, `M — 2–6 slices`, `L — 7–12 slices`, `XL — over 12 slices`.
     For a Spike, which has no size, write `n/a`.
   - **Brief**, **Ruled out** and **Key insights** from the conversation. Write "None." under
     Ruled out if nothing was.
   - **Child packs**, **Question**, **Repro and root cause** and **Slice:** delete all four. They
     are not brainstorm's to write; `spec` and the `planning` wrapper add them from the template
     when the route needs them.
   - **Route:** open the section with the line `Proposed by brainstorm; not yet confirmed.`, then one
     bullet each for type, size and modifiers, with its reason.
   - **Read order:** only item 1, `This file, including **How to execute this pack** below`. Each
     later skill adds the files it writes.
   - **How to execute this pack:** copy it verbatim from the template, replacing `<slug>` with the
     slug and changing nothing else.
   - **Open questions** from the conversation, each actionable question written
     `{question} — recommended: {option}, {reason}`, or "None."
   - **Retro:** copy it from the template unchanged.
4. Remove every other `_Guidance:` line that the content above replaced.

Do not stage or commit the folder. The pack stays untracked until the `planning` wrapper publishes
it, which is also what lets the wrapper rename the folder if the slug changes at Route.

### Resuming

Edit the existing `{resume_pack}/README.md` in place; never create a second folder, and never
rewrite a section wholesale — revise what the conversation changed and keep the rest.

- Revise **Brief**, **Ruled out**, **Key insights** and **Open questions**, each actionable
  question written `{question} — recommended: {option}, {reason}`, or "None." when none is left.
  Tracking lines (`Revised by …`, `Spec pending …` and the like) keep their exact text.
- Status `discovered`: also revise the header Type, Size and Modifiers rows and the **Route**
  section from the new proposal. Status stays `discovered`.
- Status `routed` to `approved`: leave the header, **Route** and Status as they are. Add one line
  per revised section to **Open questions** — `Revised by brainstorm on {date}: {section}.`
  `planning` shows that section and removes the line at its next checkpoint: Approve, or for a
  Spike closed without a re-route its close, or for an XL parent its **Child packs** display or
  the Publish that stages it with its first child (`planning` Phase 7, **Brainstorm revisions**).
- Status `published`, `executing` or `done` never reaches this phase (Phase 6).
- Leave every other section untouched.

Display: `Pack written: docs/plans/{slug}/README.md (Status: {status})`

### Offer the plan

Show the Brief, Ruled out, Key insights and Open questions as written to the README.

When `caller` is `planning`, ask nothing and go to Phase 8: `planning` reads the result and goes on
to Route.

Otherwise, ask exactly one question, with `{pack}` the path this run wrote or revised as written —
`docs/plans/{slug}` for a new pack, `{resume_pack}` when resuming — and wait for the answer:

> Turn this into a plan now with `planning` on `{pack}`, or stop here? The README is kept either way.

- **Yes:** load the `planning` skill with `{pack}`. Its own Phase 1 resume decides where it goes
  from the pack's Status; do not decide that here. Planning's run is the rest of the session and
  its result is the final response, so this branch emits no Phase 8 JSON — the one exception to
  Phase 8.
- **No:** go to Phase 8. The README stays.
- **The owner answers by asking to throw it away:** undo this run's write, then go to Phase 8 as a
  discard.
  - New pack: remove the `README.md` this run wrote, then remove `docs/plans/{slug}/` if it is now
    empty (`rmdir`, never a recursive delete). Files this run did not write stay, and the run is
    still a discard.
  - Resumed pack: write `{resume_pack}/README.md` back exactly as Phase 1 read it, so the pack is
    as it was before this run.

---

## Phase 8 — Emit the Result

Emit one JSON object as your entire final response — no markdown, no preamble, no trailing text.
Write `null` bare, never as the string `"null"`. A standalone Yes in Phase 7 hands the session to
`planning` and does not reach this phase.

**Kept:**

```json
{
  "status": "BRAINSTORM COMPLETE",
  "pack": "docs/plans/{slug}",
  "pack_status": "{README Status after the run}",
  "route": {
    "type": "{type}",
    "size": "{S | M | L | XL}",
    "modifiers": ["{modifier}"],
    "slug": "{slug}"
  }
}
```

For a Spike, `size` is bare `null`. When resuming a pack past `discovered`, `route` is read back
from its header and **Route** section.

**Discarded on request, or a read-only run:**

```json
{
  "status": "BRAINSTORM DISCARDED",
  "pack": null,
  "pack_status": null,
  "route": null
}
```

**Not routed** (Phase 5): the same keys and values, with `"status": "BRAINSTORM NOT ROUTED"`. It is
a status of its own, not a reason field on `BRAINSTORM DISCARDED`, so a caller that reads only
`status`, as the `planning` wrapper does, tells "thrown away" from "no route: run `ship-issue`"
without reading anything else.

When resuming, `pack` is `"{resume_pack}"` and `pack_status` is its unchanged Status instead,
because that README still exists; `route` stays `null`.
