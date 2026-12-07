# Technical Debt

> Maintained by the `/backlog` skill. Items tagged 🤖 were proposed by automated
> review — review and edit them; they are suggestions, not facts.

## Tracked debt
<!-- Human-authored and code-comment-sourced items. -->

No code comments (`TODO`, `FIXME`, `HACK`) exist in the source. The debt below is
already tracked in [EPIC-01 § Inherited debt](EPIC-01_Total_Bint.md#inherited-debt):

- [ ] **Public fields** — `Bint` (`src/lib.rs:28-29`) and `BintCell::boundary`
      (`src/lib.rs:305`) keep illegal states constructible. EPIC-01 Phase 2.
- [ ] **Three normalization rules** — reset-to-0, remainder, and untouched-literal
      all live in the public API. EPIC-01 Phase 2, item 4.
- [ ] **Strict clippy gate fails** — `cargo clippy --all-targets -- -D warnings`
      fails on 24 `unwrap_used`. EPIC-01 Phase 0c.
- [ ] **Mutation testing stale** — `make mutants` not re-run since the `up()`
      collapse. EPIC-01 Inherited debt.

## 🤖 Automated review findings
<!-- Machine-proposed. Promote good ones up to "Tracked debt", delete the rest. -->

- [ ] 🤖 **`DrainableBintCell::up_x`/`down_x` are not atomic** — they loop `up()`/`down()`,
      so on exhaustion they return `None` after the value already moved and capacity
      was spent. `x == 0` returns `Some` at zero capacity. Suggested: check
      `capacity >= x` first, then apply one `Bint::up_x`/`down_x`; add a test.
      (`src/lib.rs:668-673`, `:722-727`)
- [ ] 🤖 **`DrainableBintCell` API gaps** — no `boundary()`/`capacity()` getters, no
      `set`, `Default`, `Display`, `From<Bint>`. Suggested: add them or document why not.
      (`src/lib.rs:603-733`)
- [ ] 🤖 **`From<&BintCell>` untested** — doctest calls `Bint::from(cell)`, not
      `Bint::from(&cell)`. Suggested: pass by reference. (`src/lib.rs:244-245`)
- [ ] 🤖 **Unit-test gaps** — no unit tests for `up_x`/`down_x` (Bint, BintCell),
      `new_with_value`, `set`, `static_up_x`/`static_down_x`, `From` impls, or the
      `boundary == 0` paths of `up_x`/`down_x`. Suggested: add edge-case tests.
      (`src/lib.rs:735-926`)
- [ ] 🤖 **Wrong doc on `static_down_x`** — copy-pasted "x number of spots up".
      `static_*` names suggest statics, but they are non-mutating peeks. Suggested:
      fix prose; consider `peek_*` names with a deprecation. (`src/lib.rs:453-455`, `:472-474`)
- [ ] 🤖 **Dead line in doctest** — unused `let actual = cell.static_up_x(3);`.
      (`src/lib.rs:484`)
- [ ] 🤖 **Doc comments are bare doctests** — most public items have no prose;
      `DrainableBintCell::new`, `BintCell::value`, `DrainableBintCell::value` and the
      `Display` impls have no docs. Suggested: one line of semantics each.
- [ ] 🤖 **Mixed receivers** — `up(&self)`/`down(&self)` vs `up_x(self)`/`down_x(self)` on a
      2-byte `Copy` type. Suggested: use `self` everywhere (breaking; note in CHANGELOG).
      (`src/lib.rs:86`, `:133`, `:102`, `:167`)
- [ ] 🤖 **`drain` is public** — lets callers burn capacity without moving the value;
      one-line doc only. Suggested: `pub(crate)` or document + doctest. (`src/lib.rs:676`)
- [ ] 🤖 **Wrong comment in `down()`** — typo "boundqry"; says zero boundary comes from a
      default `Bint`, but `Default` gives 255. (`src/lib.rs:134`)
- [ ] 🤖 **Misleading test names** — `up_default_defect` / `down_default_defect` use
      `Bint::new(0)`, not `Default`. Suggested: `up_zero_boundary_is_noop` etc.
      (`src/lib.rs:771`, `:801`)
- [ ] 🤖 **Free function in example** — `fn perms` breaks the no-free-functions rule;
      example has no header comment. Suggested: move into an `impl` on a unit struct.
      (`examples/double.rs:3`)
- [ ] 🤖 **Weak clippy target** — `cargo clippy -- -W clippy::pedantic` has no
      `--all-targets`, no `-D warnings`; `clippy-nightly` is `--lib` only. Lands with
      EPIC-01 Phase 0c. (`Makefile:108-109`, `:115`)
- [ ] 🤖 **Interactive Makefile prompts** — `read answer` hangs or aborts in CI;
      `build_test` runs `cargo clean` every time. Suggested: `[ -t 0 ]` guard; drop
      `clean` from `build_test`. (`Makefile:54-66`, `:81-93`, `:101`)
- [ ] 🤖 **Repo hygiene** — `.gitignore` misses `mutants.out.old/`; `Cargo.toml` has no
      `keywords`, `categories`, `documentation`, `exclude`; `rust-version = "1.56.0"` is
      not checked anywhere; no CI config. (`.gitignore:6`, `Cargo.toml:1-11`)
