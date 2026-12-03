# Mitigation Hunt — Prove Impact Before You Report

The single most common reason a technically-correct finding gets rejected:
**another layer already stops the attack.** A missing check in one component
means nothing if a hash binding, a keystore, an access-control layer, or an
off-chain guard blocks the end-to-end exploit.

## The compulsory flow trace

Before writing any report, trace the **full flow**:

1. **Where does the input come from?** Who can produce it, under what
   conditions?
2. **Everywhere it is used.** Follow the value through every function,
   contract, service, and storage layer it touches.
3. **What stops it on the way?** Look specifically for:
   - hash/context binding (AEAD associated data, domain separators)
   - signature verification over the exact bytes that matter
   - access control on the *consumer* side, not just the producer side
   - sanity bounds, rate limits, allowlists in a different module
   - front-end or off-chain guards that are actually enforced server-side
4. **End-to-end proof.** No report until an end-to-end exploit or concrete
   impact is demonstrated. "Missing check" + "mitigated elsewhere" = no
   report.

## The marginal-impact question
Ask before submitting: *"If this bug did not exist, does the attacker already
have a bigger attack?"* If yes, the finding adds nothing — do not report it.

## Scoring gate
Every finding is scored before a draft is written:
- **Impact (1–5)** — real funds/data/availability at risk, honestly estimated
- **Proof (1–5)** — working PoC demonstrating the impact, re-run 3×
- **Duplicate risk (1–5, lower is better)** — checked against disclosed
  reports, audits, known-issues lists, and public issues

Only Impact 4+ **and** Proof 4+ proceed. Low/Informational = no report.
