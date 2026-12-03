# deep-hunt — Design Note

## What it is
One skill that fuses the whole hunting method into a single end-to-end pipeline
for ONE target at a time: scope gate → attack-surface map → tool orchestration
→ manual multi-pass reasoning (in parallel, not after) → written hypotheses →
clean-room local-fork PoC (3x) → duplicate sweep → 6 gates → report standard →
evidence rule → method-gain re-pass + coverage accounting → keep hunting after
a finding. Sources: `<hunt-workspace>` (§1–§13),
`IMPROVEMENTS.md`, `skill-building/PATTERNS-LEARNED.md` (7 patterns folded in
as hypothesis seeds in SKILL.md §5).

## What it adds beyond the 22 cbh-* skills
The cbh skills are single-class tactics (one bug class per skill) plus recon,
triage, and reporting companions. None of them runs a target end to end.
deep-hunt adds the orchestration layer on top of them:

1. **End-to-end pipeline in one skill.** A fresh agent can run a target from
   SKILL.md alone: scope gate first, map before tools, hypotheses before
   testing, PoC before drafting, duplicate sweep before reporting. The cbh
   skills are called in at the step where their class applies (§2d) — deep-hunt
   decides *when*, the cbh skill supplies *how*.
2. **Orchestration across tools + manual lanes.** Static analysis (Slither,
   Aderyn, Semgrep), Foundry local-fork PoCs + invariant tests, and Web2 recon
   (subfinder → httpx → katana → paramspider → nuclei, fixed order) run
   ALONGSIDE an 8-pass manual reasoning lane (invariants, access control,
   precision, oracle, upgradeability, cross-chain, signature coverage,
   think-like-the-developer). Previously the manual lane was implicit; here it
   is a named phase with its own checklist.
3. **Method-gain re-pass rule.** A target is re-scanned only when the new method
   adds coverage it never had (a tool never run, new study patterns, this skill
   itself). Identical tree + identical method coverage = freshness proof and
   STOP — never redo identical work. This is what makes the full re-scan of old
   zero-result programs tractable instead of endless.
4. **Coverage accounting.** Per target, `COVERAGE.md` records how deep coverage
   went (map sections tested, tools + versions, manual passes, hypotheses tried)
   and what surface is still untested and why — so a "no bug found" is a
   measured statement, not a shrug, and the next pass knows exactly where to start.
5. **Finding-never-stops-hunt + blocked-never-dead.** After a verified finding,
   log it and keep hunting the same target with fresh hypotheses; a fee/KYC
   blocker tags a finding "Blocked", never kills it. Both rules were standing
   orders scattered across the playbook and improvements log; deep-hunt makes
   them structural steps (§8, §12) instead of reminders.
6. **Hypothesis seeds from skill-building.** The 7 patterns learned (ERC4626
   donation, fallback ownership, unsigned signature metadata, receiver-paid
   flash-loan fee, `_msgSender()` multicall spoof, typo'd constructor,
   refund-without-invalidation) are embedded as a checklist every target is
   tested against — study output feeds the hunt directly.

## cbh skills it builds on (called by name in SKILL.md §2d)
- Recon / triage: `cbh-web2-recon`, `cbh-recon-scope-triage`.
- Access control / auth / session: `cbh-hunt-idor`, `cbh-hunt-business-logic`,
  `cbh-hunt-ato`, `cbh-hunt-session`, `cbh-hunt-jwt-crypto`, `cbh-hunt-oauth`.
- API / SPA / GraphQL / leaks: `cbh-hunt-graphql`, `cbh-hunt-api-misconfig`,
  `cbh-hunt-spa-api`, `cbh-hunt-source-leak`.
- Injection / browser / race: `cbh-hunt-xss`, `cbh-hunt-cors`, `cbh-hunt-csrf`,
  `cbh-hunt-ssrf`, `cbh-hunt-file-upload`, `cbh-hunt-prototype-pollution`,
  `cbh-hunt-race-condition`.
- Validation / reporting / evidence: `cbh-triage-validation`,
  `cbh-bugcrowd-reporting`, `cbh-evidence-hygiene`, plus `duplicate-hard-gate`
  and `humanizer`.

## What it deliberately does NOT do
- It does not replace the `vulnerability-scanner` skill (FROZEN at e3c1c93c) and
  does not re-derive any cbh class tactic — it points at them.
- It does not invent tool versions: versions live in
  `<hunt-workspace>`, the source of truth. At build
  time that file did not exist yet, so SKILL.md says so explicitly and tells the
  runner to verify each tool before use.
- It does not authorise submission: no report is ever sent without the user's
  explicit per-report order, and the 6 gates still kill any finding that fails one.

## Open gaps (at build time, 2026-11-25 ~05:15 IST)
- `TOOLS-STATUS.md` did not exist — tool versions unverified; Echidna/Medusa
  fit for this VM unconfirmed (SKILL.md gates their use on that file).
- `duplicate_check.py` (bugbounty-lab101) path not confirmed in the workspace
  during this build — SKILL.md cites it by name as in the standing docs; the
  runner should locate it before relying on it as a duplicate-check input.
