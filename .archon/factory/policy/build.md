# Build policy: agent-plugins

This adds to the pack's default build policy and to `CLAUDE.md`. Where a line here differs from the default, this line holds.

## Git

The checkout a build works in may not be the only thing writing to it.

- **Stage only the files this change touched, by name.** Never `git add -A`, `git add .` or `git commit -a`.
- **Read the index back before committing.** Run `git status --short` after staging. A staged or untracked (`??`) path this build did not create, and that was not there when the build started, means something else is writing to the checkout: stop and ask. Do not unstage it, delete it or commit around it.
- **Write the commit message to a file, never `git commit -m "..."`.** Messages here name skills, paths and flags in backticks, which the shell would run inside double quotes. Write the message with a single-quoted heredoc to a file outside the checkout, commit with `-F`, then remove the file, in one shell call. Use the delimiter `AGENT_PLUGINS_COMMIT_7f3a`, not `EOF`.
- **Push only the change's own branch.** Never push to `main`, never force-push any branch but the change's own, and never delete a branch. The land stage merges; the build does not.
- **Commit messages follow the history:** conventional commits (`feat:`, `fix:`, `docs:`, `chore:`), saying what changed and why.

## Proof

- **The proof is the structural checks.** Run the `test` command in `.archon/environment.yaml` and paste what it printed: `structural checks pass`, or the failing lines. CI runs the same checks on the pull request.
- **A change to any `SKILL.md`, reference file or `marketplace.json` is a behaviour change**, not a docs change (`CLAUDE.md`, **Verification**). Never skip the checks on one.
- **There is no test runner.** An acceptance criterion about a skill is shown by the skill's text: quote the lines that satisfy it in the pull request description.

## What this project holds a change to

- **A plan slice runs by its pack.** An issue whose body starts `Plan: docs/plans/<slug> · Slice: N` is one slice of that pack: read the pack's `README.md` (its **How to execute this pack** rules are the contract), `context.md` and the slice in `plan.md` before editing, and keep to the slice's scope and stop conditions.
- **Published plans are records.** Never edit another pack under `docs/plans/`, or an accepted ADR, except as the slice says (an accepted ADR takes only a `; superseded by …` or `; amended by …` clause on its Status line).
- **Numbers held by the checks move with what they count.** Adding or removing a phase renumbers `## Phase` headings `1..N` and updates any stated count; adding a check updates the count in `CLAUDE.md`'s **Verification** sentence.
- **No release work.** Never change `metadata.version` in `.claude-plugin/marketplace.json` or tag a release: releases are their own `chore(release)` pull requests, made by the owner.
- **No shell scripts** (`CLAUDE.md`, script policy): procedure goes in the skills as explicit steps.
