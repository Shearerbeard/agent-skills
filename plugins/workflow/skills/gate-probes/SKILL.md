---
name: gate-probes
description: |
  Use before git commit, gh pr create, or when the user says "ready to commit",
  "review this diff", "check before I push", or "run the gates". Also use when
  the user says "ensure proper gates", "verifiable checks", "ready for
  implementation", "plan with gates", or "scope this change". Run these
  universal gates before language-specific review skills (python-review,
  rust-review). Checks scope control, duplication, reviewability, verification,
  and residual risks.
compatibility: claude-code opencode
license: MIT
---

# Gate Probes

Run at every commit boundary, review gate, or plan review. Language-specific skills add their own probes after these.

After the universal probes, call the skill tool with the applicable ID below.
Reuse checks already completed for this diff. If called from a review already
in progress, return to it after the universal probes; do not call that review
again. Hand unavailable actions back to the parent rather than bypassing permissions.

- Python diffs (`.py`, `pyproject.toml`, `uv`, `ruff`, `pytest`, `click`): `python-review`
- Rust diffs (`.rs`, `Cargo.toml`, `clippy`): `rust-review`
- Rust module layout changes: `rust-modules`
- ADR / decision-record changes (`docs/adr/`, `DECISIONS.md`): `adr-review`
- Checked-in docs changes: `docs-bustest`
- User-facing prose without a docs structure review need: `prose-lint`; then call the skill tool with `humanizer` if the prose will be checked in, published, or sent on the user's behalf
- Writing the commit message itself: `git-commit`

## Quality probes

1. Are we sprawling code unnecessarily?
2. Did we reimplement something that already exists in the codebase?
3. Are we building god modules?
4. Will a developer be able to review and follow what we wrote?

## Surgical discipline

5. Every changed line traces directly to the user's request
6. Unrelated findings: mention, don't fix

## Coherence check

7. Re-read modified files in full after editing — diffs that look correct in isolation can create duplicated logic, inconsistent naming, orphaned imports, or functions that no longer fit the module's flow

## Test effectiveness: would this actually fail?

For each important behavior, name the smallest plausible bug the test
could miss. Keep every other input valid. Observe the result when the
bug would surface. A save can appear to work until you reopen the file.
A rejected command can fail for the wrong reason.

When authorized, start from a passing baseline in an isolated copy.
Inject one fault at a time, run the relevant tests, and restore the
baseline between faults. Check which assertion failed and why. A build
error or unrelated failure doesn't count. Try a harmless change too:
would renaming a button break a test for saving a file?

When reducing tests, run the same probes before and after. Keep distinct
failure cases, combine repetitive setup, and cut assertions that only
mirror the implementation. Report caught faults, missed faults, false
alarms and net test lines. Separate observed failures from predictions.
Read-only reviewers hand the probes to the owner. Reuse existing evidence.

## Plan-specific probes

Use these probes when reviewing a plan or implementation spec (not a code diff):

8. Does each step have verifiable exit criteria?
9. Are dependencies between steps explicit?
10. Is there a rollback procedure if a step fails?
11. Are the success criteria testable, not subjective?

## Report format

Present findings as a table. Block the gate on any FAIL:

```
## Gate Probe Results

| # | Probe | Status | Evidence |
|---|-------|--------|----------|
| 1 | Code sprawl | PASS | 3 files changed, all trace to user request |
| 2 | Duplication | FAIL | Reimplemented X; existing function at src/util.rs:42 |
| ... | ... | ... | ... |

### Gate verdict: PASS / FAIL
- Blocking findings: <list any FAIL items>
- Next step: <route to language-specific skill or proceed>
```
