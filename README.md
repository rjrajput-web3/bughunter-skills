# bughunter-skills

**32 battle-tested bug-bounty hunting skills for AI agents** — web/API,
Web3 smart-contract audits, recon, triage, and reporting. Built from real
hunts: every skill carries the patterns, payloads, kill-signals, and
validation gates that separate a paid finding from a rejected one.

Works with any agent harness that loads `SKILL.md` files (Claude Code,
OpenCode, Codex CLI, Hermes, and compatible runtimes).

## What's inside

### Hunt skills — web & API (21)
| Skill | Covers |
|---|---|
| `cbh-hunt-idor` | IDOR/BOLA — two-account access-control matrix, mass-IDOR from specs |
| `cbh-hunt-xss` | XSS across 174 disclosed-report patterns |
| `cbh-hunt-ssrf` | SSRF incl. cloud-metadata chains |
| `cbh-hunt-ato` | Account takeover — 9 paths + chains |
| `cbh-hunt-auth-bypass` | Cross-protocol auth bypass, SAML/JWT confusion, legacy-protocol matrix |
| `cbh-hunt-oauth` | OAuth flow flaws, redirect_uri, token leakage |
| `cbh-hunt-jwt-crypto` | alg:none, RS256→HS256 confusion, weak secrets |
| `cbh-hunt-graphql` | GraphQL IDOR, batching, introspection abuse |
| `cbh-hunt-fintech-graphql` | Money-movement mutations, idempotency replay, rounding abuse |
| `cbh-hunt-business-logic` | Coupon races, negative amounts, workflow skips |
| `cbh-hunt-race-condition` | TOCTOU, parallel-request races |
| `cbh-hunt-file-upload` | Webshell, SVG XSS, XXE-in-DOCX, traversal |
| `cbh-hunt-api-misconfig` | Mass assignment, verb tampering, excessive data exposure |
| `cbh-hunt-shadow-api` | Shadow/zombie APIs (OWASP API9), version-surface diffing |
| `cbh-hunt-spa-api` | Hidden backend APIs from public JS bundles |
| `cbh-hunt-source-leak` | Source maps, build artifacts, .git exposure |
| `cbh-hunt-cors` | Origin reflection with credentials, null-origin trust |
| `cbh-hunt-csrf` | Modern CSRF variants, header-check bypasses |
| `cbh-hunt-session` | Fixation, invalidation, token entropy |
| `cbh-hunt-prototype-pollution` | JS prototype pollution (CWE-1321) |
| `cbh-exploit-completion` | Drive one exploit attempt all the way to proof |

### Web3 & code audit (3)
| Skill | Covers |
|---|---|
| `cbh-web3-audit` | 10 DeFi bug classes with grep patterns + Foundry PoC template |
| `vulnerability-scanner` | Codebase vulnerability review incl. LLM/agent/MCP apps |
| `deep-hunt` | End-to-end pipeline: scope gate → surface map → hypotheses → clean-room PoC → duplicate sweep → report |

### Recon, triage & reporting (8)
| Skill | Covers |
|---|---|
| `cbh-web2-recon` | Subdomain enum, live-host discovery, tech fingerprinting |
| `cbh-recon-scope-triage` | Ownership triage of recon output before testing |
| `cbh-regression-hunting` | Diff-based re-hunting: what changed since last time |
| `cbh-triage-validation` | 7-Question Gate + 4 pre-submission gates |
| `duplicate-hard-gate` | Hard stop: prove it is not a duplicate before drafting |
| `cbh-evidence-hygiene` | PoC capture & redaction discipline |
| `cbh-report-writing` | Platform templates, impact formulas, downgrade counters |
| `cbh-bugcrowd-reporting` | Bugcrowd VRT tactics |

### Methodology (`methodology/`)
- **`PATTERNS-LEARNED.md`** — an 11,000-line pattern library from disclosed
  reports, audits, and field hunts: root causes, fixes, and checklists.
- **`ISOBATH-APPROACH.md`** — scaled-vs-display rounding mismatch +
  boundary two-step hunting for lending/vault protocols.
- **`CLEAN-ROOM-POC.md`** — prove contract bugs without executing cloned code.
- **`BOTH-BRANCH-POC.md`** — prove a bug on the vulnerable branch and its absence on the fixed branch, control passing on both.
- **`MITIGATION-HUNT.md`** — trace the full flow and kill mitigated findings
  before they waste a submission.

## Quickstart

Copy the skills into your agent's skill directory:

```bash
git clone https://github.com/rjrajput-web3/bughunter-skills.git
cp -r bughunter-skills/skills/* ~/.claude/skills/   # or your harness path
```

Then describe what you're testing in plain language — the matching skill
loads by topic. Start every hunt with the scope gate in `deep-hunt`:
in-scope assets, out-of-scope list, and the severity table written down
verbatim **before** any testing.

## House rules baked into every skill

- **Fee/scope check first, hunt second.** Verify the exact submission fee
  and scope on the live program form before any hunting.
- **Mitigation hunt is compulsory.** Another layer blocks it = no report.
- **Duplicate check before drafting.** Audits, disclosed reports,
  known-issues lists.
- **Score before draft:** Impact / Proof / Duplicate-risk (1–5). Only
  Impact 4+ and Proof 4+ proceed. Low/Informational = no report.
- **Clean-room PoC for contracts.** Never execute cloned-repo code; never
  exploit on mainnet.
- **Own test accounts only** for web/API testing. Never touch real users'
  data or funds.

## Attribution

The `cbh-*` hunt skills are adapted from
[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
(MIT), extended with house rules from field use. `deep-hunt`,
`duplicate-hard-gate`, the methodology docs, and the pattern library are
original work from live bug-bounty hunts.

## License

MIT — see [LICENSE](LICENSE). Use only on assets you own or are authorized
to test (in-scope bug-bounty programs, your own infrastructure, CTFs).
