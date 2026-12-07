# Backlog

> Refreshed by `/backlog` on 2026-12-06. Items tagged 🤖 are machine-suggested.
> Debt detail lives in [docs/TECHNICAL_DEBT.md](docs/TECHNICAL_DEBT.md).

Sources scanned: `docs/EPIC-*`, code comments (none found), `CHANGELOG.md` (absent),
GitHub issues (none open).

## EPIC / Feature

**[EPIC-01: Total Bint](docs/EPIC-01_Total_Bint.md)** — in progress (Phases 3–4 done at `5477aad`)

- [ ] Phase 0 — Lint gating: `forbid(unsafe_code)`, `arithmetic_side_effects`, all-targets clippy
- [ ] Phase 1 — `Boundary` newtype — *deferred*
- [ ] Phase 2 — Encapsulation: private fields, `Bint::at()`, one normalization rule
- [ ] Phase 4, item 14 — Cross-type property test (`Bint` / `BintCell` / `DrainableBintCell`)
- [ ] Phase 5 — `examples/bint_tour.rs`, `docs/demos/`, README update

## Bug

- [ ] 🤖 `DrainableBintCell::up_x`/`down_x` apply partly, then return `None` on exhaustion (`src/lib.rs:668`, `:722`)

## Tech debt / Refactor

See [docs/TECHNICAL_DEBT.md](docs/TECHNICAL_DEBT.md) — 4 tracked (from EPIC-01), 14 more 🤖 findings:
test gaps, doc fixes, `DrainableBintCell` API gaps, Makefile CI-safety, repo hygiene,
free fn in `examples/double.rs`.

## Recently completed

- EPIC-01 Phase 3 — total arithmetic, `up()` at 255 no longer panics (`5477aad`)
- EPIC-01 Phase 4 — cell parity, items 11–13 (`5477aad`)
