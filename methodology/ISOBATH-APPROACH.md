# Isobath Approach — Rounding Mismatch & Boundary Two-Step Hunting

A field methodology distilled from real lending-protocol hunts (named after the
Isobath lending market, where it was proven). The core observation: in lending
and vault systems, most of the serious bugs that survive audits live in the gap
between **how a value is stored internally** and **how it is displayed or
compared externally** — and in the boundary states created by partial
operations.

## The 6 rules

### 1. Scaled-vs-display rounding mismatch
Find every place a value is computed two ways:
- internal scaled units with floor rounding vs display units with ceil rounding
- `debtOf` (display, rounds up) vs scaled debt (storage, rounds down)
- share price computed from `totalAssets` vs from a cached snapshot

Grep for: `scaled`, `floor`, `debtIndex`, `ray`, `wad`, rounding-direction
comments, `Math.mulDiv` with explicit rounding modes. Wherever two
representations of the same value exist, ask: *can an attacker make them
disagree by 1 unit in their favor, repeatedly?*

### 2. Boundary-sized partial operations + two-step sequences
Call `repay()` / `liquidate()` / `withdraw()` at **exact boundary values**:
- collateral == debt + liquidation bonus
- ±1 wei on both sides of the boundary
- amounts that make a health factor land exactly on 1.0

Never stop at one call. Run a **two-step sequence**: first a partial operation
at the boundary, then a second call that the new state should no longer allow.
After every boundary test ask: *"in this state, what extra does the next call
allow?"*

### 3. Prior-fix bypass chain
Read the audit history / SECURITY-REVIEW file. Fixes create new boundaries:
a fix for B-05 was bypassed by B-06, which was bypassed by B-09, which was
bypassed by B-10 — each time at the exact edge of the previous guard. Attack
the **latest fix** at the exact boundary where its guard is weakest.

### 4. Test team-flagged assumptions
Whatever the team calls "not reachable at live caps", test that assumption
with a PoC — construct the position above the cap if needed — and document
the fragility: cap raised by governance, depth/liquidity dropped, a parameter
changed. In known-weak-spot lanes, a new documented case with a working PoC
is often a paid lead even when the root cause is known.

### 5. Latest deployed version only
Bugs in retired versions are already fixed and already known. Verify the
deployed bytecode matches the source you are reading, then hunt only what is
live.

### 6. Specific status, always
Every hypothesis is logged as: tried what → found what, or why it died
(mitigation, duplicate, dust impact). Never a generic "searching".

## Where it applies
Lending markets, vaults (ERC-4626), staking with exchange rates, perpetuals
with funding indexes, any protocol with scaled accounting or partial
liquidations. See `skills/cbh-web3-audit/` for the full audit checklist and
`methodology/PATTERNS-LEARNED.md` for the pattern library this approach
draws from.
