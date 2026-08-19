# 0003 — Detect the consequence, not the cause, for "active but dead" timers

- Status: accepted
- Date: 2026-08
- Related: incident-reports/2026-08-02-dead-timer

## Context

A supervisory `.timer` was observed in `ActiveState=active`, `SubState=elapsed`, with **no next elapse scheduled**, firing never. `systemctl is-active` reported `active` — i.e. it lied. The condition to *enter* that state was not reproducible: four scratch timers with an identical spec all fired normally. Meanwhile a naive check trusting the active flag would call the dead timer healthy.

## Decision

Check the **consequence** — "is a next elapse scheduled?" — rather than trying to detect or prevent the cause. A timer is healthy iff `NextElapseUSecRealtime` or `NextElapseUSecMonotonic` indicates a scheduled fire (empty/`0` in both = dead), with the sole exception that a timer whose triggered service is still `running` legitimately has no next elapse computed yet.

## Alternatives considered

- **Reproduce and fix the root cause.** Rejected as the *primary* mechanism: not reproducible after real effort, and even a root-cause fix wouldn't detect a *future* different path into the same dead state. A consequence check catches all of them.
- **Trust `systemctl is-active`.** Rejected: demonstrated to return `active` for a timer that never fires. This is the whole point of the incident.
- **Parse `systemctl list-timers` output.** Workable but fragile against format changes and doesn't cleanly express "active but no next elapse"; querying the specific properties is more robust.

## Consequences

- The check is robust to *whatever* path leads into "active but dead", because it observes the outcome.
- **Trade-off:** it can't tell you *why* a timer died, only that it did — root-cause diagnosis is still manual. Acceptable: detection is the job; the alert points a human at the unit.
- Generalizes: "for a periodic job, the health question is *will it run again?*, not *does the supervisor say it's active?*"
