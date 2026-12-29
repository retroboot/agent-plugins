# ADR-001 — CI and the factory's checks prove a slice; Verify leaves the format

**Status:** accepted

**Supersedes:** `docs/plans/planning-redesign/decisions/ADR-005-one-pack-for-every-executor.md`

## Context

ADR-005 of `planning-redesign` made **Verify** a mandatory item in every slice: exact commands with
expected output, plus dry runs for behavioural criteria. `work-issue` runs them and will not finish
a slice until every criterion and example row has a recorded proof (`context.md` §1). In practice
these commands repeat what CI and the factory's checks already run, the developer has been skipping
them, and they are the reason an unattended session cannot finish. The brief rules out filing them
as separate verification issues instead.

## Options

1. **Keep Verify mandatory.** Rejected: it is the force the brief names.
2. **Make Verify a guide item.** Rejected: an executor still reads commands to run and proofs to
   record, and `work-issue` would need a rule for when a guide Verify is skipped.
3. **Replace Verify with a Tests heading** saying what the tests must show. Rejected: the
   Acceptance criteria and the design's Test strategy already say it; a new heading is a mechanism
   the brief did not ask for.
4. **Drop Verify and the per-criterion proof records from new packs; CI and the factory's checks
   on the slice's PR prove it.** Old packs are told apart by the slice's own `### Verify`
   heading. **Chosen.**

## Decision

Option 4. The mandatory items become Outcome, Acceptance, Contracts and Stop conditions. The
progress file keeps its header, Preflight, Deviations, Decisions, Discoveries and Blocked on, and
loses the Acceptance proof table; `ship-issue` and the last-slice Retro still read its Status.
`work-issue` Phase 8 keeps its existing verify procedure, skip rules included, as a local check
before the PR; it is not the proof, since it runs before CI. The progress file's `done` is the
executor's completion record, and CI and the factory's checks on the PR are the proof merge waits
on.
`work-issue` keys on the slice text it already reads: a `### Verify` heading present means the pack
was planned under ADR-005, so it runs Verify and collects proofs as before; absent means neither,
and that is not a failure. A format version field was not added: every published pack already has
the heading, so its presence is the version.

## Consequences

- Published packs run unchanged; `docs/verification.md` check 14 still allows their `bash` fences.
- A new pack holds no `bash` or `sh` fence in normal use; the fence rule still allows them.
- ADR-005's Status line gains `; superseded by docs/plans/planning-skill-autonomy ADR-001` when
  Slice 2 lands, the only edit an accepted ADR takes. Its stop-conditions-are-mandatory part
  carries over unchanged in Option 4.
