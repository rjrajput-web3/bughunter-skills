---
name: deep-hunt
description: "End-to-end bug-bounty deep-hunt pipeline for ONE target at a time: scope-verification hard gate (in-scope / out-of-scope / severity table written verbatim before any testing) → attack-surface map → tool-suite orchestration (Slither, Aderyn, Semgrep, Foundry local-fork PoCs + invariant tests, Web2 recon tools) running ALONGSIDE manual multi-pass reasoning → 3–5 written hypotheses from the map → local-fork PoC re-run 3x in a clean room → duplicate sweep before any report → report standard (plain English, no em dashes, no markdown in email bodies, no severity in subject or body) → evidence rule (command + raw output + timestamp in DAILY-LOG.md) → method-gain re-pass rule and coverage accounting. Use when starting or re-scanning ANY bug-bounty target (Solidity/Web3 or Web2), when a previous audit found nothing, or when a verified finding has been logged and the hunt must continue on the same target. Fuses a field playbook, an improvements log, and the patterns in methodology/PATTERNS-LEARNED.md into one runnable pipeline. $0 only; no submission ever without the user's explicit per-report order."
sources: tyson_playbook, improvements_log, skill_building_patterns, cbh_skills
---

# DEEP-HUNT — End-to-End Bug-Bounty Pipeline

One target at a time. One pipeline, in order, no step skipped. A finding never
stops the hunt and a deadline never lowers the bar: every finding still needs
its own 6 gates, its own duplicate sweep, its own PoC re-run 3x, and the user's
explicit per-report order before anything is submitted.

**Standing sources (read before a run if anything below is unclear):**
- The field playbook this skill fuses.
- The improvements log — process changes with evidence.
- `methodology/PATTERNS-LEARNED.md` — hypothesis seeds (§5 below).
- The tools-status file — **source of truth for tool versions
  and smoke-test results. Verify versions in TOOLS-STATUS.md before running any
  tool; do not guess version numbers.** At the time this skill was written
  TOOLS-STATUS.md did not exist yet — check whether it exists now, and if it
  still does not, record that gap in the target log and verify each tool's
  version by running it (`--version` / smoke test) before use.
- `<hunt-workspace>` — program statuses
  (Dead / Lead found / Reported / Blocked — needs KYC/fee).

**Hard constraints (never overridden by a deadline or a promising lead):**
- $0 only. No paid installs, no card, no API-key purchases. Missing tools may be
  installed only if free; record name, source, and version in the log.
- Do NOT update or replace the `vulnerability-scanner` skill — FROZEN at upstream
  commit `e3c1c93c` (verified latest; needs a fresh diff review + his approval first).
- No live mainnet testing. No unauthorized access. No DoS/stress testing without
  explicit permission. Nothing outside scope, however tempting.
- No submission ever without the user's explicit per-report order.
- TON self-check mandatory before any TON submission.
- Never fabricate, never inflate severity, never skip the duplicate check.

---

## Phase 0 — Scope-verification hard gate (playbook §12)

Do this FIRST. Do not run a single recon command or open a single source file
before it is written down.

1. Read the program's scope page AND the live submit form (fee, scope, KYC,
   reputation requirement — read on the LIVE form, never from memory or a
   listing page). Record the fee / KYC / reputation requirement exactly as shown.
2. Write, verbatim, into the target's working file (see Phase 8 for layout):
   - (a) Which repo / asset / domain is explicitly IN scope (copy-paste exact names).
   - (b) Which is explicitly OUT of scope (the known-exclusions list).
   - (c) The severity table — what the program calls High, what it calls
     Informative — and which impact classes the program actually PAYS for
     (a real bug in an unpaid class is still $0 — field lesson).
3. If any of (a), (b), or (c) has no clear answer from the scope page, DO NOT
   START. Clarify with the program or skip the target. Scope is verified on the
   exact submission surface, never assumed (field lesson).
4. Also read before testing: the program's disclosed reports / Hacktivity (which
   bug types get accepted, what is already duplicate), published audits, and the
   known-issues list. A root cause already covered in a published audit or on
   the known-issues list is dead before you start (field lessons).

**Gate verdict:** write `SCOPE: PASS` (with the three verbatim answers) or
`SCOPE: FAIL — <reason>` and stop. A FAIL is a logged outcome, not wasted work.

---

## Phase 1 — Attack-surface map (written FIRST, before tools run)

Tools give DATA. The map is the thinking. Write it before running scanners;
the 3–5 hypotheses come from this map, not from scanner output.

Map, for the target, each of these (write "N/A — <why>" where a lane does not apply,
never leave it blank):
1. **Entrypoints** — every external function / endpoint / API route, and who can
   call each one (anyone, authenticated user, admin, keeper/bot, another contract).
2. **Auth boundaries** — every role (admin, normal user, guest, keeper), every
   place a role is checked, and every place it is NOT checked. Note
   `receive()` / fallback and any function that looks like a constructor.
3. **Invariants** — the properties that must always hold (share/balance accounting,
   total supply vs reserves, replay-guard consumption, fee attribution).
   Write each invariant as a sentence that can be turned into a Foundry
   invariant/property test.
4. **Oracle / price paths** — every price feed, oracle read, TWAP, and fee-on-transfer
   token interaction; note staleness windows and who can move the price.
5. **Upgrade paths** — proxy admin, implementation swaps, storage layout, initializer
   vs constructor, timelock / multisig gating.
6. **Cross-chain / bridge messages** — every inbound message handler: what is
   validated (source chain, sender, nonce, replay), what is trusted blindly.
7. **State lifecycle** — for every nonce / ref / id used as a replay guard, list
   EVERY terminal state (success, revert, refund, cancel, expiry, admin recovery)
   and whether each one consumes the guard.
8. **Money flows** — who pays each fee, who chooses each counterparty, where pooled
   funds sit, and what happens on a zero-amount / 1-wei call.

---

## Phase 2 — Tool-suite orchestration (runs ALONGSIDE manual reasoning, §3)

Automation and manual review run in PARALLEL, not in sequence. Scanner output
never becomes a report directly — every hit is a hypothesis to verify by hand.

### 2a. Tools-first check
Before scanning the target, verify the full tool stack is installed and working;
install whatever is missing ($0 only). Record each tool + version + smoke-test
result in `TOOLS-STATUS.md` (or the target log if that file does not exist yet).
No audit starts on an unverified toolchain.

### 2b. Solidity / Web3 lane
- **Static analysis:** Slither, Aderyn, Semgrep — run all three; triage every
  finding as (i) real candidate, (ii) false positive with reason, or
  (iii) by-design with the doc/NatSpec citation. Untriaged output is not a result.
- **Foundry:** `forge` (version per TOOLS-STATUS.md — verify before running;
  the task brief notes 1.9.0, confirm it is what is installed). Local-fork PoCs
  + invariant/property tests in isolated sandboxes. **Clean-room only: never
  execute tests inside a raw cloned repo** — copy the needed sources into a
  fresh sandbox directory first.
- **Fuzzing:** Echidna / Medusa ONLY if TOOLS-STATUS.md says they fit this VM
  (installed + smoke-tested). If TOOLS-STATUS.md does not exist or does not
  cover them, do NOT assume they work — record "Echidna/Medusa: fit unconfirmed"
  and proceed with Foundry invariant tests instead.

### 2c. Web2 recon lane (playbook §7–§8, fixed order)
1. Subdomain enumeration: `subfinder`, `amass`, `assetfinder`.
2. Live host check: `httpx` (status codes, tech stack).
3. Crawling / endpoint discovery: `katana` (JS-aware) + `gau` / `waybackurls`.
4. Parameter discovery: `paramspider`, `arjun`.
5. JS analysis: `linkfinder`, `getJS` (endpoints, leaked-key patterns).
6. Vulnerability scan: `nuclei` — starting hints ONLY; verify every result manually.
7. (Optional) `reconftw` — chains all of the above in one call.
8. Extra: `ffuf` / `dirsearch` (hidden dirs/files), GitHub dorking + `gitleaks`
   on public repos (found keys are evidence only — never use/test a key),
   cloud asset check (`s3scanner`), Burp Suite Community (manual request
   manipulation), JADX for `.apk`/`.ipa` in scope.
9. Read the program's rate-limit rules before any automated mass scanning —
   heavy traffic itself can be a violation.

### 2d. Per-class specialist skills (the 22 cbh-* skills — use, do not re-derive)
When a hypothesis falls in one of these classes, read that skill's SKILL.md and
follow it; this skill orchestrates, the cbh skill supplies the class tactics:
- `cbh-web2-recon`, `cbh-recon-scope-triage` — recon + ownership triage.
- `cbh-hunt-idor`, `cbh-hunt-business-logic`, `cbh-hunt-ato`, `cbh-hunt-session`,
  `cbh-hunt-jwt-crypto`, `cbh-hunt-oauth` — access control / auth / session.
- `cbh-hunt-graphql`, `cbh-hunt-api-misconfig`, `cbh-hunt-spa-api`,
  `cbh-hunt-source-leak` — API / SPA / GraphQL / leaks.
- `cbh-hunt-xss`, `cbh-hunt-cors`, `cbh-hunt-csrf`, `cbh-hunt-ssrf`,
  `cbh-hunt-file-upload`, `cbh-hunt-prototype-pollution`, `cbh-hunt-race-condition`
  — injection / browser / race classes.
- `cbh-triage-validation`, `cbh-bugcrowd-reporting`, `cbh-evidence-hygiene` —
  validation, reporting, evidence. `duplicate-hard-gate` — the duplicate gate (§6).
- `humanizer` — humanizer pass on report prose before finalising.

---

## Phase 3 — Manual multi-pass reasoning (ALONGSIDE automation)

Do these passes over the code / app yourself while the tools run. A pass is a
deliberate re-read with ONE question in mind; do not merge passes.

1. **Business-logic invariants** — for each invariant in the map, ask: can one
   side of it change without the other? (Donations, force-feeds, fee-on-transfer,
   zero-amount calls.)
2. **Access-control boundaries** — enumerate EVERY function that writes a
   privileged role (owner/admin/keeper), including `receive()`/fallback and
   anything that looks like a constructor. Is any write reachable with weaker
   checks than the intended path?
3. **Precision / rounding** — share math, division before multiplication,
   1-wei / dust amounts, fixed fees on zero-amount operations, decimal mismatches.
4. **Oracle staleness / manipulation** — what happens with a stale price, a
   manipulated price, a missing feed? Who can move it, and at what cost?
5. **Upgradeability / storage collisions** — proxy storage layout, initializer
   callable twice, new implementation reusing a slot for a different type.
6. **Cross-chain / bridge message validation** — source chain, sender, nonce,
   replay: which are checked, which are trusted? What happens if the same
   message arrives twice, or from an unexpected chain?
7. **Signature coverage** — for every signature scheme, list every field parsed
   from the signed blob / calldata and verify EACH is inside the signed hash
   (EIP-712 domain, nonce, deadline, validUntil/validAfter, chainId). Mutate each
   field after signing: if the signature still verifies, that field is
   unauthenticated.
8. **Think like the developer** — "if I had built this feature, where would I
   slip?" That is where logic bugs live that scanners never catch.

---

## Phase 4 — Hypotheses (3–5 written, from the map — never from scanner output)

Write 3–5 specific hypotheses for the day, each in this form:
- **H:** <one sentence, specific endpoint/function + suspected flaw>
- **Why:** <map section / pattern that suggests it>
- **Test:** <exact check — command, call sequence, or Foundry test name>
- **Expected vs actual:** <what a bug looks like here>

One target per day. Switching programs repeatedly kills depth. Scanner-found
classes (XSS, open redirects, missing headers) are mostly duplicates — focus
manual-logic classes: IDOR / broken access control, business logic (price /
quantity / coupon manipulation), auth / password-reset / session bugs, plus
oracle, precision, upgradeability, and cross-chain classes (§3).

---

## Phase 5 — Hypothesis seeds (7 patterns from PATTERNS-LEARNED.md)

Before calling a finding real, check it against these. Each is also a seed for
a new hypothesis on every target — ask the checklist question even when the
target looks unrelated.

1. **ERC4626 share/balance mismatch (DVD "Unstoppable").** Any vault: list every
   place that reads `asset.balanceOf` directly; can donations / force-feeds /
   fee-on-transfer break share math? Test with a 1-wei direct transfer.
2. **`receive()`/fallback ownership takeover (Ethernaut "Fallback").** Enumerate
   ALL state-changing paths including `receive()`/fallback; does any write a
   privileged role with weaker checks than the intended path? Test ownership
   takeover by combining two cheap calls.
3. **Unsigned metadata appended to a signature (Code4rena Intuition, Critical).**
   For every signature scheme, verify every parsed field is covered by the
   signed hash; test by signing once, mutating each metadata field, and checking
   whether the signature still verifies.
4. **Fixed flash-loan fee charged to the receiver (DVD "Naive Receiver").** In
   any flash-loan / callback pattern, trace whose balance pays each fee and who
   picks the counterparty; test a zero-amount loan naming a third-party receiver.
5. **Trusted-forwarder `_msgSender()` spoof via multicall delegatecall
   (DVD "Naive Receiver").** Find every `_msgSender()` / calldata-suffix identity
   read; check whether multicall/batch/delegatecall preserves a trusted
   `msg.sender` while letting the caller craft trailing calldata bytes; test
   withdrawing as another account by appending its address to a batched call.
6. **Typo'd constructor (Ethernaut "Fallout").** Verify every "constructor" is
   really a constructor (correct keyword/name, runs at deploy); read the deployed
   `owner`/admin slot — `address(0)` on a supposedly-owned contract is a red
   flag; enumerate all public functions that write owner/admin roles.
7. **Refund that doesn't invalidate the spent credential (Sherlock OpenSouk M-2).**
   For every nonce/ref/id used as a replay guard, list every function that can
   end that id's lifecycle (refund, cancel, expiry, admin recovery) and verify
   each one marks it consumed; test the sequence refund-then-replay with a
   second user's funds in the pool.

New patterns learned later go into `PATTERNS-LEARNED.md` first, then feed new
hypotheses into every re-scan (method-gain rule, §9).

---

## Phase 6 — Local-fork PoC (every candidate, re-run 3x, clean-room only)

1. Build the PoC in a clean room: copy needed sources into a fresh sandbox
   directory. **Never execute inside a raw cloned repo.** No live mainnet
   testing, no real users' data — own test accounts only (where the program
   allows) or the program's test credentials.
2. PoC layout — one bug = one folder, `/poc/<program>/<short-bug-name>/`:
   - `steps.md` — the ONLY thing that goes into the report. Fixed format:
     1. Summary (1–2 lines)
     2. Steps to Reproduce (numbered, no assumptions, a new tester can follow)
     3. Proof of Concept (exact request/curl or forge command + expected vs actual)
     4. Impact (concrete: what the attacker can do, whose data/account is affected)
     5. Suggested Fix (optional)
   - `request.txt` — raw HTTP request (Burp/curl) — Web2.
   - `response.txt` — raw HTTP response — Web2.
   - `screenshot.png` — proof screenshot, REDACTED (§7) — Web2.
   - Foundry PoC: the test file + the exact run command, e.g.
     `forge test --match-contract <Contract> -vvv` — record the command in the draft.
3. **Re-run the PoC 3x. All runs must pass.** After ANY edit to the PoC code,
   re-run 3x again. The code in the final report must be the exact tested code.
4. Until `steps.md` is fully written (all sections filled), the bug is NOT
   submitted. An incomplete PoC is the biggest cause of the "spam" tag.
5. **Pre-submission live-operations check (fund-drain-only rule):** before filing
   ANY bug, verify on the LIVE chain whether the team's automated bots/keepers
   regularly call the affected function (if yes, any stall premise is unrealistic
   — do not file) and whether any gas/parameter limit was deliberately set for
   Safe multisig wallets or protocol design (if yes, it is by-design — do not
   file). From now on, submit ONLY concrete fund-drain, uncapped mint, or
   broken-invariant findings. NEVER submit a theoretical stall, minor, or
   by-design issue.

---

## Phase 7 — Duplicate sweep BEFORE any report (duplicate hard gate)

Run BEFORE drafting. One root cause = one report; variants, rewordings, and
sibling functions are never separate reports.

1. Program's known-issues list + published audits — FIRST source, not last.
2. Hacktivity search — the program's disclosed reports for the same endpoint /
   parameter / bug type.
3. Web search — `"[program name] + [bug type]"`; a blog post or writeup means
   already known.
4. `duplicate_check.py` (bugbounty-lab101) — path `<hunt-workspace>`  — one input, never the whole check.
5. Common-knowledge check — missing SPF, clickjacking on a non-sensitive page,
   self-XSS, rate-limiting on a non-critical endpoint: out-of-scope/informative
   on most programs, do NOT report.
6. Severity gut-check — if impact cannot be clearly demonstrated (no real data
   exposed, no real action performed), it is Low/informative: reconsider whether
   it is worth reporting at all.

Classify the result into exactly one state and state it out loud:
- **Same root cause found** — gate FAILS. Stop. Do not draft, do not build a
  PoC, do not polish. Log the reason, never retest that hypothesis.
- **Surface unknowable** — the program forbids public disclosure or publishes
  no disclosed-reports/known-issues list, so absence of evidence proves nothing.
  State the risk as OPEN, never as "clean" or "no duplicates found".
- **Root cause confirmed new** — the sources above were actually read and none
  covers this root cause. Only now does drafting begin.

If the gate fails, the first line to the user is the verdict in plain words,
followed by one line of evidence (which audit/report, which root cause). Never
bury a duplicate risk inside a long document.

---

## Phase 8 — The 6 gates (any one fail = DROP the finding)

Run per finding, in order. A finding that fails any gate is killed, however
clean its PoC:
- (a) Fee / scope / KYC / reputation read on the LIVE submit form — full
  submission path checked BEFORE auditing.
- (b) Duplicate sweep (§7) — root cause confirmed new.
- (c) Intended design — README / docs / NatSpec read first; by-design is not a bug.
- (d) Real-impact PoC — fund loss or lock, re-run 3x. Behaviour-showing is not a PoC.
- (e) Every code snippet compiled; all numbers matched to run output.
- (f) Second review, then submit (on his order only).

Also apply the tiered severity gate: where Low/Medium carry a GOOD CASH REWARD
and there is NO credit fee and NO single-submission limit, Low/Medium bugs are
also worked (through the 3 mandatory filters, brought to him for review). Where
a credit fee applies, OR only 1 submission is allowed, OR Low/Medium pay
nothing: ZERO time/slot on Low/Medium — High/Critical only. Weak/theoretical
Lows stay dropped outright.

**Blocked, never dead:** a verified bug is NEVER dead just because KYC or a fee
blocks it. Tag it `Blocked — needs KYC/fee` in PROGRAM-TRACKING-LOG.md with name,
program, prize pool, and the blocker's exact reason. Priority when free time /
credits appear: smallest fee/KYC first (unlocks fastest), then the big pools;
the moment credits arrive, submit the OLDEST verified-but-blocked bug first.
Never discard a verified finding because of a blocker.

---

## Phase 9 — Report standard (draft shown to him FIRST; send only on his "haan")

Before showing a draft, run this checklist yourself and show the TICKED
checklist WITH the draft. Run the `humanizer` pass on the prose before finalising.

- **Program rules fresh every time:** scope, out of scope, severity table,
  submission format, known issues/audits — read from the program's official
  page before writing. Never write from memory.
- **Format = whatever the program demands.** If the program does not open
  attachments/links, EVERYTHING goes in the email body, PoC code included.
  NEVER write "(attached)" when the code is in the body.
- **Always include:** reproduction steps, impact, PoC, payout address (his own),
  honest severity assessment (in the form's severity selector ONLY — see below).
- **Honesty:** never inflate severity; every claim must be proven by a test and
  MATCH the PoC code (report says "balance unchanged" → test has that assertEq;
  report says "normal user can claim" → test has that control claim). Cite
  docs/sources only when verified with a link, else delete the line. Include ALL
  facts, including the ones that pull severity DOWN (whitelisting requirements,
  preconditions, workarounds) — never write only what makes the report look strong.
- **Live deployment (Rule 17–18):** find the REAL deployment first — the live
  deployed instance (address + chain) of the buggy contract, checked via
  Etherscan / block explorer / Sourcify / docs. If found, put address + chain in
  the mail and confirm the vulnerable code is what actually runs there; if none
  is found, keep the honest "Note on scope" line in the mail.
- **Every claim carries its exact link or proof alongside (Rule 19); no link =
  delete or soften the claim.** State in one line what was newly checked and what
  was NOT found (Rule 21); never hide a negative result. Keep "I read it" and
  "I ran it" separate: show the real forge output, never just the word "pass"
  (Rule 22).
- **Human style:** plain, direct English. NO em dashes (use commas / short
  sentences). NO raw markdown symbols (`#`, `**`, `*text*`, ```` ``` ````) in an
  email body. No stray words from stripped code fences. No over-polished AI
  phrasing ("not a matter of...", "it is worth noting").
- **NO severity in subject or body text (his order 2026-11-22):** the subject
  line carries NO severity prefix, and the report text carries NO written
  severity grade or self-assessment at all — the team decides. Severity is
  chosen only in the form's severity selector; the body states facts and
  limitations without grading them.
- **Footer:** payout address, name/handle, one line of thanks only.
- **Evidence first, in the first submission:** live probe results and PoC output
  go IN the original report body, not in a follow-up. Nothing essential is held
  back for a reply, mediation, or second message.
- **Titles:** clear and specific ("Reflected XSS in /search via `q` param",
  never generic "XSS found").

**Final checklist (show ticked with every draft):**
[ ] program rules read (scope, format, severity) · [ ] everything in body, no
attachment · [ ] repro steps + PoC + impact + payout address · [ ] every claim
matches code · [ ] no unverified docs claim · [ ] tests passed 3–5x · [ ] no em
dashes, no markdown junk · [ ] no severity in subject or body · [ ] waiting for
his approval.

**Data rule (HARD, before every submission):** no real personal data / tokens /
keys in reports or screenshots — redact everything (test@example.com,
+91-XXXXXXXXXX, [REDACTED]); own test accounts only. Before a screenshot: close
browser tabs, notifications, personal files — only the relevant window visible.

**Communication etiquette:** talk to triagers politely; on a "duplicate" /
"informative" verdict, do not argue without strong reasoning. If the triager
genuinely looks wrong, ask ONCE, calmly, with evidence, for reconsideration —
never push repeatedly.

---

## Phase 10 — Evidence rule + daily log (mandatory, every day)

"Checked, found nothing" alone is NEVER accepted. Every check needs all 3,
or it counts as NOT done:
1. The exact command / tool run, raw copy-pasteable text (e.g. `subfinder -d target.com`).
2. The raw output it gave, even if empty — show exactly that.
3. The timestamp it ran.

Daily log format (mandatory at the end of every day), in the target's
`DAILY-LOG.md`:
`Date / Target / Commands run [list] / Raw outputs [attach/paste] / Hypotheses
tried [list] / Result [found / not found, with evidence]`.
If the log does not come in this format, assume NO work happened that day.

**Target working files** (under `<hunt-workspace><target>/`):
- `SCOPE.md` — Phase 0 verbatim answers + fee/KYC/rep from the live form.
- `ATTACK-SURFACE.md` — Phase 1 map.
- `HYPOTHESES.md` — Phase 4 list with test + result per hypothesis.
- `DAILY-LOG.md` — Phase 10 evidence log.
- `COVERAGE.md` — Phase 11 coverage accounting.
- `poc/<short-bug-name>/` — Phase 6 PoC folders.

---

## Phase 11 — Method-gain re-pass rule + coverage accounting

**Re-scan a target only when the new method adds coverage it never had:**
a tool never run on it, new hypotheses from study patterns (§5), or this skill
itself. Prioritise re-scans by METHOD GAIN, not by age.

**Identical tree + identical method coverage = freshness proof and STOP.**
Where the code tree AND the method coverage are identical to the last audit,
record the freshness proof and STOP — never redo identical work. New study
learning feeds new hypotheses into every re-scan.

**Coverage accounting (write in `COVERAGE.md` per target):**
- How deep coverage went: which map sections (§1) were tested, which tools ran
  (with versions + smoke results), which manual passes (§3) were done, which
  hypotheses were tried and their outcomes.
- What surface is still untested and WHY (out of scope, tool gap, time, needs
  his step, needs a feature that does not exist yet).
- Freshness proof: tree hash / commit / scope-page date checked, and the date
  of the last audit with identical coverage.

**Program tracking (PROGRAM-TRACKING-LOG.md):**
- ❌ Dead — full scope covered, no valid lead → never return unless scope/app
  gains a new feature.
- 🟡 Lead found — something suspicious but not fully verified, or a duplicate
  whose neighbouring area may hold more → revisit FIRST, on priority. On
  return: re-check the same area deeper (different parameter, different role,
  chained attack); apply an attack class not tried the first time; run the new
  recon tools for new endpoints/features — new code = new bugs.
- ✅ Reported — submitted, awaiting result.
- Blocked — needs KYC/fee (§8).

---

## Phase 12 — Finding never stops the hunt (playbook §13)

After a verified finding on a target, do NOT close that target. Log the finding
(PoC + duplicate check + evidence), bring it to him, and KEEP hunting the SAME
target with fresh hypotheses for the next bug. One bug per target is not the
limit. Likewise, finishing one target does not end the cycle — move to the next
target in the queue and keep going continuously. The cycle ends only when the
queue is exhausted or a target is fully covered (coverage + freshness recorded
in `COVERAGE.md`).

Each finding still goes through its own 6 gates, its own PoC re-run 3x, its own
duplicate sweep, and no submission happens without his explicit per-report
order — finding more bugs never shortcuts verification.

**Deadlines do not lower the bar.** If the deadline hits with no verified bug:
STOP and report honestly — every method tried, every target covered, what
remains untested. A forced, weak, or unverified finding is worse than an honest
zero. Report IMMEDIATELY the moment a verified bug is found; report back by the
deadline regardless of outcome. If a target or method is exhausted, pivot
IMMEDIATELY — never stall on a dry target.

---

## Quick-start checklist (one target, in order)

- [ ] Phase 0: scope gate written verbatim (in / out / severity + paid classes + fee/KYC/rep from live form). Unclear = stop.
- [ ] Phase 1: attack-surface map written (8 sections).
- [ ] Phase 2: tools verified (TOOLS-STATUS.md) → static + recon run; cbh skills pulled in per class.
- [ ] Phase 3: manual multi-pass reasoning running alongside tools.
- [ ] Phase 4: 3–5 hypotheses written from the map.
- [ ] Phase 5: 7 pattern seeds checked against the target.
- [ ] Phase 6: each candidate verified with a clean-room local-fork PoC, re-run 3x.
- [ ] Phase 7: duplicate sweep, state declared (same root cause / surface unknowable / confirmed new).
- [ ] Phase 8: 6 gates passed; blocked findings tagged, never dropped.
- [ ] Phase 9: draft + ticked checklist shown to him; send only on his "haan".
- [ ] Phase 10: evidence log complete (command + raw output + timestamp).
- [ ] Phase 11: coverage accounting written; method-gain decision recorded.
- [ ] Phase 12: keep hunting the same target with fresh hypotheses; move on only when the queue / coverage says so.
