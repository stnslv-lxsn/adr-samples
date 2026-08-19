# 0002 — Alert on the transition, not the level

- Status: accepted
- Date: 2026-07

## Context

A health check that pages whenever something is broken pages *every run* while it stays broken. At a 5-minute interval, a cert expiring in 10 days would generate ~2900 identical alerts before anyone fixes it. High-volume identical alerts train the on-call to ignore the channel, which defeats the point of having it.

## Decision

Persist a small JSON state file between runs and page only on **state transitions**: `OK→FAIL` (page), `FAIL→FAIL` with a changed problem *set* (page: "changed"), `FAIL→FAIL` same problems (re-page at most every 6h), `FAIL→OK` (page once). The "same problem set" comparison uses a **signature** that strips volatile numbers (`re.sub(r"\d+", "#", problem)`), so a drifting counter doesn't read as a new problem.

## Alternatives considered

- **Page every run while failing.** Rejected: alert fatigue, as above.
- **External dedup/silence in the pager (e.g. Alertmanager grouping).** Reasonable, but heavier than the system warrants and pushes the dedup logic out of the thing that has the most context. For a single small fleet, a JSON file and a four-state machine is enough and has zero external dependencies.
- **Dedup on the exact problem string.** Rejected: a problem string containing a count ("10 commits unpushed") changes every run as the count grows, so exact-string dedup would still re-page seven times an hour. Hence the digit-stripping signature: the count is the *value* of a problem, not its *identity*.

## Consequences

- The on-call channel carries transitions only; steady-state failures are silent after the first page, with a 6-hour reminder if the *numbers* are escalating (cert "30 days" → "3 days" still surfaces).
- A genuinely new class of problem appearing always pages, because it changes the signature.
- **Trade-off:** the state file is now a correctness-critical artifact. A manual run that rewrites it can cause a phantom recovery — which is exactly why manual runs are read-only (ADR-0005).
