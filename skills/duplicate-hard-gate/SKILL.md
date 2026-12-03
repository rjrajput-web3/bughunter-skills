# Duplicate hard gate

## Run this gate before any report is drafted

- Compare the candidate's ROOT CAUSE (the underlying flaw, not the surface symptom or the affected function name) against every prior source: published audit reports, known-issue lists, public disclosures, GitHub issues, the program's own prior findings, and our own submitted reports (run bugbounty-lab101 `duplicate_check.py` as one input, never as the whole check).

- Classify the result into exactly one of three states and say the state out loud:
  - **Same root cause found** — the gate FAILS. Stop. Do not draft, do not build a PoC, do not polish the finding.
  - **Surface unknowable** — the program forbids public disclosure or publishes no disclosed-reports/known-issues list, so absence of evidence proves nothing. State the risk as OPEN, never as "clean" or "no duplicates found".
  - **Root cause confirmed new** — the sources above were actually read and none covers this root cause. Only now does drafting begin.

## Present a failed gate verdict-first

- When the gate fails, the first line to the user is the verdict in plain words: "Confirmed duplicate, do not submit" — followed by the one line of evidence (which audit/report, which root cause).

- Never bury a duplicate risk inside a long verification document, a later section, or a checklist. If the risk exists, it is the headline.

- If the user still orders the submission after seeing the headline, submit on his order — but the risk line stays as line 1 of the submission presentation, and the report body itself states the overlap honestly.

## Spend effort only where the gate passes

- Drafting, PoC runs, and second reviews are reserved for findings whose root cause is confirmed new.

- A finding killed by this gate is logged with its root cause so the same root cause is never re-presented as new work later.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pair this gate with the verify-before-report skill: the gate decides whether a finding may be drafted at all; verification decides whether its facts are true.

## Lessons from closures 2026-11-23

Every report below closed with $0. The root mistake of each is recorded so it is never repeated.

- **Nord (Bugcrowd, closed duplicate)** — the root cause matched the published Cure53 audit work (NOR-15-013/016). The overlap was known before submission, yet the report still went forward without that risk as the headline. Lesson: a root cause already covered in a published audit is dead, however the new report is framed.
- **LD-02 (Bugcrowd, closed duplicate)** — the program forbids public disclosure, so the duplicate surface was unknowable, but the check was reported as "CLEAN" instead of OPEN. Lesson: when the surface is unknowable, the state is OPEN risk, never clean, and the user hears that word before any drafting.
- **BENQI F-1 / F-2 (Immunefi, closed duplicates)** — both root causes sat on the program's own known-issue list. Lesson: read the program's known-issues and audit list before writing a single line of a report; that list is the first source checked, not the last.
- **XE-17696 / XE-17718 / XE-17719 (XE desk, all closed duplicate)** — three near-identical reports on ONE root cause (VM base image without integrity verification) were filed as separate reports, and the root cause had already been filed by someone else. Lesson: one root cause gets exactly one report. Variants, rewordings, and sibling functions are never separate reports; if the one report is a duplicate, three copies are three duplicates.
- **Rhino #100288 (Immunefi, closed as spam / "Irrelevant")** — the bug is real (live proof on five chains, passing Foundry PoC), but the original submission did not front-load that evidence, so a valid Low was read as spam. Lesson: the evidence pack, live probe results and PoC output, goes IN the first submission, in the report body, not in a follow-up after a closure. A Low with weak presentation gets marked spam; a Low is filed only with the strongest evidence pack we can build, or it is not filed at all.
- **Field case (rejected, $0)** — the team ruled the finding does not qualify for a reward: the impact class was not one the program pays for. Lesson: before filing, confirm on the live program page that this exact impact class is rewarded; a real bug in an unpaid class is still $0.
- **HackenProof ZK-1 (closed out of scope)** — the report targeted something outside the program's scope. Lesson: verify the exact in-scope asset on the live submit path before any work; scope read from memory or a listing page is not verification.

### Standing rules distilled from these closures

1. One root cause = one report. Never file variants of the same root cause as separate reports.
2. Evidence first, in the first submission: live proof results and real PoC output belong in the original report body. Nothing essential is held back for a reply, a mediation, or a second message.
3. The program's own known-issues list and published audits are checked before a single line is drafted, and the check result is stated in one of the three gate states (same root cause / surface unknowable / confirmed new).
4. Lows are held to the highest presentation bar, not the lowest: weak evidence pack = do not file. A spam closure costs account standing, not just one report.
5. Scope and paid-impact-class are verified on the live program/submit path before work starts; an out-of-scope or unpaid-class finding is dropped at the gate, however real it is.
