---
name: rust-review
description: |
  Use for Rust reviews: .rs diffs, PRs with Rust changes, Cargo.toml changes,
  and clippy/pre-commit checks. Run gate-probes first for universal checks, then
  these Rust-specific probes. Always load before presenting Rust code review
  findings to the user.
compatibility: claude-code opencode
license: MIT
---

# Rust Review Gates

If universal checks have not run for this diff, call the skill tool with
`gate-probes` for those checks, then resume this review without routing back
into it. Before applying Rust probes, call the skill tool with `rust-quality`
for the underlying rules unless already loaded in this task.

If the diff changes public docs, public API doc comments, README content, release
notes, or PR prose, call the skill tool with `prose-lint` for changed prose only.
For doc comments, pass the changed text via stdin. If the skill or its checks
are unavailable, report the unfinished check to the parent.
Read-only reviewers hand edits and publishable prose rewriting to the parent;
an authorized writer calls the skill tool with `humanizer` for that rewriting.

## Trace an invariant through its callers

For changes to state or ownership, load `rust-design` if needed. Start
with a rule the caller relies on. Try to break it with a legal sequence
of calls. Separate a reachable bug from a type that merely permits misuse.

Follow the rule from construction through updates and recovery. Check
what survives conversion or replay. Find every place a caller has to
restore agreement between fields, including test builders. Show where
two paths disagree or where the same guard keeps turning up.

Compare the smallest repair with the current callers. Name the checks
and setup it removes and any work it moves elsewhere. Keep distinctions
that change what a caller can do. Avoid a new type that only renames
the obligation.

For important tests, apply the `gate-probes` effectiveness check. Give
a specific wrong implementation the fixture admits and the smallest
change that would distinguish it. Label unrun probes as predictions.

## Rust probes

1. **Clone escape?** — Did we `clone()` to satisfy the borrow checker instead of restructuring ownership?
2. **Wildcard enum?** — Any `_ =>` that will silently absorb future enum variants?
3. **Transitive deps?** — Any `use` of a crate not in `[dependencies]`? Compiling via transitive dep is fragile.
4. **Redundant closure?** — Any `.map_err(|e| Variant(e))` where `Variant` has `#[from]` and `.map_err(Variant)` works?
5. **Type complexity suppressed?** — Any `#[allow(clippy::type_complexity)]` that should be a type alias?
6. **Single-arm match?** — Any `match` with one arm + `_ => {}` that should be `if let`?
7. **Nested match over combinators?** — Nested `match` on `Option`/`Result` where `.map()`, `.and_then()`, `.map_err()` would be flatter and clearer?
8. **Comment policy?** — Check added or touched permanent comments against the policy loaded by `rust-quality`.
