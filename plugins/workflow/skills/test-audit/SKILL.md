---
name: test-audit
description: >
  Use to audit tests for gaps, duplication or brittle assertions, prove
  whether a test catches a bug, or simplify a test suite. Triggers include
  "what would these tests miss?", "which tests are redundant?", "inject a
  fault" and "optimize these tests". Works on one test, a module, a PR or
  a whole repository in any language. No diff required.
---

# Test audit

Start with the requested operation. Default to Audit. Reuse evidence for
the same revision. If you lack permission to run a probe, give the owner
the fault to try, the test to run and the assertion you expect to fail.
Keep predictions separate from observations.

## Audit

Work read-only. Name the scope you examined and what remains unexamined.
Group tests by the behavior they protect. For each group:

- Trace the path from the caller to the assertion. What does the fixture
  bypass? Check the real client or framework when the claim depends on it.
- Give a plausible wrong implementation that would pass. Make the two
  implementations disagree: to test "most recent", put the newest item
  second. Keep other inputs valid so a rejection has only one cause.
- Observe the result when the fault would surface. After a timeout,
  release the blocked dependency. Check how the operation ends and what
  it persisted. Reopen and inspect the next request where relevant.
- What failure would escape if you deleted this test or assertion?
  Identify repeated setup and checks that break on harmless changes.

Report distinct behaviors, gaps and redundant checks with test locations.
An untested fault is a gap in evidence, not a demonstrated product bug.

## Prove

For authorized experiments, start with the relevant tests passing in an
isolated copy. Inject one plausible fault at a time. Run the same tests
and record the failing assertion and why it failed. A build error or
unrelated failure is inconclusive. A passing run missed the fault.

Restore the baseline between probes. Try a harmless change too: does
renaming a button break a test for saving a file? Record false alarms.
Undo the control and confirm the original tests pass again.

## Optimize

Edit only the tests in scope. Try deleting redundant assertions and
sharing setup. Use the lowest layer that still exposes each distinct
failure. Keep boundary tests where a direct call would bypass the fault.
Keep the original if a cut loses a behavior.

Compare the same tests' intended behaviors before and after. With
permission, run the same faults and harmless controls from Prove against
both versions in isolated copies. Otherwise state what remains unverified.
Report faults caught and missed, inconclusive runs and false alarms on
each side. Count repeated setup and assertions removed. Show test and
production line counts separately, net test lines and comparable runtimes
if measured. There is no reduction target.
