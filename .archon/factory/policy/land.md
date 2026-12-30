# Land policy: agent-plugins

The owner does not read code. The factory's own checks are the review, and a change that
passes them lands without asking. Ask the owner only when a line below does not hold.

## A ready change lands without an ask when all of these hold

- The `verify` CI check is green at the change's head.
- The factory's last check round approved that same head, and no commit came after it.
- It merges cleanly into `main` and is not a draft.
- No review on the pull request requests changes.
- No review thread is open except the factory's own. A thread the factory's check round opened
  counts as handled once a later check round approved the head, whether or not anyone marked it
  resolved on GitHub. Any other unresolved thread is asked about.
- It touches none of the protected paths below.

## Protected paths

A change that touches any of these is asked about, whatever else holds:

- `.github/workflows/` (CI is the proof; a change to it changes what proves everything else)
- `.archon/` (the factory's own settings and policies)
- Any `version` field in `.claude-plugin/marketplace.json` (the release version is the
  owner's). Other edits to that file, such as a plugin's description, are not protected.

## How it merges

As one squashed commit, then the head branch is deleted. Before merging, the host's checks at
the change's head are all that is read; there is no separate combined-tree command.

## After it lands

The `verify` run on `main` for the landed commit must pass. When it fails, leave an ask that
names the failing run, so the owner decides whether to revert.
