# Both-Branch PoC Method

When a fix exists on another branch, tag, or release, one PoC run is not
proof. Run the **same** PoC against both versions:

| Test | Vulnerable branch | Fixed branch |
|---|---|---|
| Exploit test | **Passes** (impact asserted in numbers) | **Fails / reverts** (attack blocked) |
| Control test | Passes (honest flow works) | Passes (honest flow still works) |

## Why

- Exploit passes on vulnerable + fails on fixed = the bug is real **and**
  the fix actually addresses it. A fix that does not stop the PoC is a
  finding of its own (incomplete fix — often the highest-value sibling).
- Control passing on both proves the fixed branch did not "fix" the bug
  by breaking the feature, and that your test harness is not the bug.
- It kills the most common triage rejection: "already fixed / not
  reproducible on current code." You arrive with both results.

## Procedure

1. **Pin both versions.** Record the exact commit SHA of the vulnerable
   branch and the fixed branch. Confirm which one is deployed in
   production (tag + SHA + where it runs). If the deployed release
   already has the fix, do not submit.
2. **One PoC, two targets.** Keep the exploit test identical; only the
   target under test changes (branch checkout, or replica pair in a
   clean-room setup). No assertion edits between runs.
3. **Run 3 times per branch.** All exploit runs pass on vulnerable, all
   fail on fixed, all control runs pass on both. Record exact commands
   and raw output.
4. **Read the fixed-branch failure.** It must fail because the fix blocks
   the attack path — not because of an unrelated revert (different
   interface, missing setup, changed constants). If the failure reason
   is unrelated, the comparison proves nothing; fix the harness.
5. **Report both results.** State: vulnerable @ SHA (exploit passes,
   numbers), fixed @ SHA (exploit fails, reason), deployed @ SHA (which
   one runs in production). Every claim maps to an assertion.

## Incomplete-fix hunting

The highest-value variant: the fix blocks the reported path but the same
PoC succeeds with a small mutation (different entry point, boundary
value one step past the fix, sibling function with the same flaw). When
the fixed-branch run fails, mutate the PoC along the fix's exact boundary
before concluding. Attack the latest fix at its boundary — that is where
the next finding lives.

## Rules

- Local fork or clean-room replica only. Never exploit on mainnet.
- The code in the report is the exact code that was run, on both branches.
  After any edit, re-run both.
- Deployed-version check first, always: a bug that exists only on an
  undeployed branch is not a finding.
