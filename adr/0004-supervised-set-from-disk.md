# 0004 — Derive the supervised set from disk, never a list in code

- Status: accepted
- Date: 2026-08

## Context

Several checks need to know "the set of things that should exist" — e.g. the set of timers that ought to be enabled and firing. That set can be a hardcoded list in the monitoring code, or derived at runtime from the system itself (e.g. globbing `*.timer` in the unit directory).

## Decision

Derive the expected set from disk at runtime (`glob` the unit directory). Do not maintain a parallel list in the checker.

## Alternatives considered

- **Hardcoded list in the monitoring script.** Rejected: it drifts. Every time a new timer is added to the fleet, someone must remember to also add it to the checker's list — and the failure mode of forgetting is *silent*: the new unit simply isn't supervised, which is exactly the gap monitoring exists to close. The directory can't drift from itself.
- **A separate manifest/config listing expected units.** Better than an in-code list, but still a second source of truth that can fall out of sync, and still requires a human step per change. The disk *is* the manifest.

## Consequences

- A newly added timer falls under supervision **automatically**, with no code change and no way to forget to register it.
- Deliberate exceptions (a legitimately parked unit) are expressed as a small explicit exception set, and the *reason* for each exception is documented at the exception — so an exception can't quietly become a permanent hole.
- **Trade-off:** the check now depends on the on-disk layout being the source of truth. If units are ever managed some other way (e.g. transient units created at runtime), the glob would miss them — acceptable here because everything is a persistent unit file.
