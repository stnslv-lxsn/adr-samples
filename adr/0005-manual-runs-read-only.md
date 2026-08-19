# 0005 — Manual runs of a stateful, paging job must be read-only

- Status: accepted
- Date: 2026-08

## Context

The health check is stateful (ADR-0002: it persists a state file to decide when to page) and it pages a human. A human will inevitably run it by hand to debug. Two shared resources — the state file and the pager — belong to the scheduled `systemd` run. If a manual run writes state or fires a page, it corrupts the scheduled run's view: a manual invocation that rewrites the state file to "healthy" causes the *next* scheduled run to see a phantom `FAIL→OK` transition and page "all clear" for an outage that never resolved. (Observed: a manual run from an environment that couldn't reach the origin reported false cert failures *and* flipped persisted state, priming a false recovery.)

## Decision

A manual run is **read-only by default**: it does not write the state file and does not send alerts. The script distinguishes a scheduled run from a manual one via `INVOCATION_ID` (set by systemd on every unit start, absent in an interactive shell). An explicit `--notify` flag opts back into paging when that's actually wanted.

## Alternatives considered

- **Always write state / always page.** Rejected: the phantom-recovery failure above.
- **A separate "dry-run" flag the human must remember to pass.** Rejected: the safe behavior must be the *default*, because the dangerous case is precisely the human who forgot. Defaulting to read-only and requiring `--notify` to page inverts the risk correctly.
- **A lock file to prevent concurrent runs.** Solves a different problem (concurrency), not this one (a manual run's writes being trusted by the scheduler). Orthogonal.

## Consequences

- Debugging by hand is safe: run it as often as you like, it only prints.
- The scheduled run remains the sole owner of state and the pager.
- **Trade-off:** if you *want* a manual page (e.g. testing delivery), you must pass `--notify` — a small, deliberate friction on the rare intentional case, in exchange for safety on the common accidental one.
