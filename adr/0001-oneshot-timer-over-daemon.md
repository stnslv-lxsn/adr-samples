# 0001 — Health checks as oneshot units on a timer, not a long-running daemon

- Status: accepted
- Date: 2026-07

## Context

The system needs periodic health checks (endpoint reachability, cert expiry, unit/timer state, backup freshness). The obvious implementations are (a) a long-running daemon with an internal scheduler/sleep loop, or (b) a `oneshot` systemd unit driven by a `.timer`.

## Decision

Use a `oneshot` service plus a `.timer`. Each check run is a fresh process that exits.

## Alternatives considered

- **Long-running daemon with `while True: sleep(300)`.** Rejected: it owns its own liveness (if it wedges, nothing restarts it), accumulates state and memory across runs, and needs bespoke logging/crash handling. A hung daemon is invisible; a hung oneshot is `TimeoutStartSec` → `failed` → caught by the failed-unit check.
- **Cron.** Rejected: no `TimeoutStartSec`, weaker logging (journal integration), no `RandomizedDelaySec` phase-spreading, and cron's failure surface is email, which nobody reads.

## Consequences

- **Liveness is free.** A run that hangs hits `TimeoutStartSec` and lands in `failed`, which the monitoring itself reports. A missing/stopped timer is caught by the timer check (see ADR-0003).
- **No cross-run state leakage.** Each run starts clean; the only persisted state is a small explicit JSON file, by design (see ADR-0002).
- **`INVOCATION_ID` becomes available**, which the system uses to distinguish a real scheduled run from a manual debug run (see ADR-0005).
- **Trade-off:** process startup cost every interval. At a 5-minute cadence this is irrelevant; for sub-second cadence a daemon would win, but nothing here needs that.
