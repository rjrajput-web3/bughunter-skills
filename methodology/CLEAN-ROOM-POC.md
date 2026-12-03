# Clean-Room PoC Method

How to prove a smart-contract bug **without executing the target's cloned
code**. Cloned repos can carry malicious build scripts, poisoned dependencies,
or test harnesses that phone home. The clean-room method removes that risk
and produces a proof that stands on its own.

## The method

1. **Read, don't run.** Clone for static reading only. Never run `forge test`,
   `npm install`, or build scripts inside the cloned repo.
2. **Replicate the vulnerable logic** in your own workspace files, written
   from your static reading of the source. Copy the exact arithmetic of the
   affected functions; mock everything external (oracles, tokens, other
   protocols).
3. **Write the exploit as a test** against your replica, with explicit
   assertions for the claimed impact (balance changes, state changes). Every
   claim in the eventual report must map to an assertion in the test.
4. **Run it 3 times.** All runs must pass. Record the exact command and the
   raw output.
5. **Cross-check against live state** where possible with read-only calls
   (`eth_call`) so the replica's numbers match the deployed contract's
   numbers.
6. **Both-branch check** (when a fix exists on another branch): run the same
   PoC against the vulnerable logic (exploit passes) and the fixed logic
   (exploit fails), with a control test passing on both.

## Why it works
- Zero execution risk from untrusted code.
- The PoC is self-contained and reproducible by any reviewer with Foundry.
- If the replica and the live contract disagree, you find out before
  submitting — not after a triager rejects the report.

## Rules
- Local fork or replica only. **Never execute an exploit on mainnet.**
- Never touch real users' funds or data.
- The code in the final report is the exact code that was run. After any
  edit, re-run.
