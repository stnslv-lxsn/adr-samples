# adr-samples

Architecture Decision Records from a small production system I run solo, sanitized and generalized. An ADR captures *why* a decision was made — the forces, the alternatives considered, the trade-off accepted — at the moment it was made, so that six months later nobody (including me) has to reverse-engineer the reasoning from the code.

These are real decisions, rewritten to remove domain specifics. They're here as much to show *how I think about trade-offs* as to document any particular choice: each one names the alternatives that were rejected and *why*, because an ADR that only records the winning option is just a comment with extra steps.

Format is a lightweight [MADR](https://adr.github.io/madr/)-style: **Context → Decision → Alternatives considered → Consequences**.

## Records

- [**0001 — Health checks as oneshot units on a timer, not a long-running daemon**](adr/0001-oneshot-timer-over-daemon.md)
- [**0002 — Alert on the transition, not the level**](adr/0002-alert-on-transition.md)
- [**0003 — Detect the consequence, not the cause, for "active but dead" timers**](adr/0003-detect-consequence-not-cause.md)
- [**0004 — Derive the supervised set from disk, never a list in code**](adr/0004-supervised-set-from-disk.md)
- [**0005 — Manual runs of a stateful, paging job must be read-only**](adr/0005-manual-runs-read-only.md)

## Why keep ADRs at all for a solo system

The usual argument for ADRs is team communication, which doesn't obviously apply to a one-person project. It applies anyway, because **you are not the same person six months later** and the code alone never records what you *didn't* do. Every one of these decisions has a rejected alternative that looks reasonable in hindsight — and without the ADR, a future me (or a future maintainer) would "fix" the current design straight back into the bug it was chosen to avoid. Several of these ADRs exist specifically to stop that re-litigation.

The implementations these ADRs describe live in [monitoring-bundle](https://github.com/stnslv-lxsn/monitoring-bundle); the incidents that drove several of them are written up in [incident-reports](https://github.com/stnslv-lxsn/incident-reports).
