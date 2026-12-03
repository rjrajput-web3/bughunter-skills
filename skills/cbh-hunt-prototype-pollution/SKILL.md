---
name: hunt-prototype-pollution
description: Hunting skill for JavaScript prototype pollution (CWE-1321), built from TheXSSRat's "Two Underscores, Full Compromise" playbook (2026-11-21). Core idea: one attacker-controlled key (`__proto__`, or `constructor.prototype`) written through an unsafe merge/clone/assign or a query-string parser lands on Object.prototype, so EVERY object the app creates afterwards inherits the attacker's property — then a gadget (a property the app reads but never sets) turns that write into DOM XSS on the client or auth bypass / RCE on the server. Use when the target is JavaScript anywhere: Node/Express APIs merging JSON, SPAs parsing query strings or fragments into config objects, or bundles shipping lodash/jQuery/deep-merge utilities.
sources: thexssrat_blog, portswigger_web_security_academy, mdn
---

## The one idea to internalise

You do not break one request. You change the default every future object falls back to.

Every plain JS object inherits from `Object.prototype`. When code does a recursive merge of
attacker input and treats the key `__proto__` as an ordinary path segment, the write lands on
`Object.prototype` itself instead of on the target object. From that moment, `{}.anythingYouSet`
returns your value in that page (client-side) or that process (server-side) — until reload/restart.

**Two doors to the same room:**
- `__proto__` — the direct accessor: `{"__proto__": {"x": 1}}` merged deeply ⇒ `Object.prototype.x = 1`
- `constructor.prototype` — the long way round: `{"constructor": {"prototype": {"x": 1}}}` — use it when
  `__proto__` is filtered as a literal string but the merge still recurses through `constructor`.

**Why it is harder in 2026 than the old write-ups suggest (the playbook's central warning):**
throwing `__proto__` at a login form and hoping is not hunting. Modern lodash (≥ 4.17.21),
jQuery (≥ 3.4.0), and most maintained merge libraries refuse these keys; many apps freeze
`Object.prototype`; `JSON.parse` alone never pollutes (you need a merge/assign step after it).
The bug lives in *custom* merge/clone code, old pinned dependencies, query-string parsers
(`qs`-style bracket parsing), and client-side config builders — hunt there, not at random forms.

## When to use this skill

- Node.js / Express / Nest / Fastify backend (JSON APIs, `X-Powered-By: Express`, Node stack traces)
- Any endpoint that accepts **nested** JSON and merges it into an existing object: profile/settings
  update, preferences, config, theme, feature flags, import/clone/duplicate features, template rendering
- SPAs that parse `location.search` / `location.hash` into an options/config object (analytics
  configs, search widgets, embed builders, A/B-test and consent tooling)
- JS bundles importing `lodash.merge`, `_.defaultsDeep`, `_.set`, `jQuery.extend(true, …)`,
  `deep-extend`, `hoek`, `minimist`, `qs`, or a hand-rolled recursive `merge`/`clone`/`extend`
- postMessage handlers that merge message data into page state

## Test workflow (in order)

### Phase 1 — Find candidate sources (do not spray yet)
1. Inventory inputs that become **objects**: JSON bodies with nesting, bracketed query params
   (`a[b]=1`), URL fragments the app parses, form fields with dot/bracket names, postMessage data.
2. Grep the JS bundle / source for merge sinks: `merge(`, `defaultsDeep`, `extend(true`, `assign(`,
   `set(`, `cloneDeep`, custom recursive copy loops. A parser alone is not a sink — you need
   parse **then merge/assign into an existing object**.
3. Check dependency versions if exposed (`package.json`, bundle banners): lodash < 4.17.21,
   jQuery < 3.4.0, minimist < 1.2.6, `qs` with deep parsing, `deep-extend`, `hoek` = priority.

### Phase 2 — Detect, client-side
1. Baseline first, in DevTools console on the target origin: `Object.prototype` — confirm your
   marker key is absent before testing.
2. Probe through the URL (the playbook's home ground — a single query parameter):
   ```
   /?__proto__[txxpp]=polluted
   /?__proto__.txxpp=polluted
   /?constructor[prototype][txxpp]=polluted
   #__proto__[txxpp]=polluted        (fragment variant, when the app parses the hash)
   ```
3. Confirm in console: `Object.prototype.txxpp` (or `{}.txxpp`) returns `polluted`. Use a unique,
   harmless marker name (`txxpp` style) — never a real app property at this stage.
4. Burp **DOM Invader** (Burp browser → DOM Invader → enable Prototype pollution) automates
   source-finding across the page; treat its hits as candidates, confirm manually in console.

### Phase 3 — Detect, server-side (blind by design)
Server-side pollution rarely echoes back in the same response. Pollute, then observe a
**separate, unrelated request**:
1. Send the probe to the merge endpoint (JSON body):
   ```json
   {"__proto__": {"txxpp": "polluted"}}
   {"constructor": {"prototype": {"txxpp": "polluted"}}}
   ```
2. Follow with an unrelated request and watch for side effects: changed defaults in responses,
   new keys appearing in serialised objects, altered status/headers, JSON spacing changes.
3. Behavioural oracles that prove process-wide pollution without seeing the property:
   - Pollute a property the app reads as a flag (e.g. a default option) and show behaviour flips.
   - Type-confusion probe: pollute a key with a value of the wrong type so a later, unrelated
     operation errors (500) — strong signal, but a *crash-only* result is DoS-grade impact;
     do not stop there if a gadget exists, and do not leave a shared process broken (see rules).
4. Remember persistence: server-side pollution survives across requests/users in the same
   process until restart — that is exactly what makes it serious, and what makes careless
   testing dangerous on shared infrastructure. Marker keys only, clean up by reporting fast.

### Phase 4 — Find the gadget (this is where the money is)
Pollution alone is a primitive, not a finding. A **gadget** is a property that app/library code
*reads* (falling back to the prototype) but does not *set* on the object itself:
- **Client-side:** hunt the loaded JS for reads of undefined-by-default config properties that
  feed DOM sinks: script `src` built from config (e.g. a `transport_url`-style option appended
  as `<script src=…>`), `innerHTML`, `srcdoc`, `href`, template options. DOM Invader's
  "Scan for gadgets" lists candidate sinks; verify each by reading the code path.
- **Server-side:** reads of option defaults in libraries the app calls with partially-filled
  option objects: template engines (EJS/Pug/Handlebars options), `child_process` spawn/fork
  defaults (`shell`, `env`, `argv0`-style options), HTTP client defaults, auth middleware flags
  (`isAdmin`-style checks where absence means "look it up" rather than explicit `false`).

### Phase 5 — Exploit the chain (proof, minimal)
- Client: pollute the gadget property to a `data:,alert(1)`-style value for a script-src gadget,
  or the exact value the sink needs; screenshot the execution on your own browser/session.
- Server auth bypass: pollute the flag the authorisation check falls back to (e.g. `isAdmin`)
  and show your own low-priv test account gaining the gated behaviour on a follow-up request.
- Server RCE: only through a documented gadget class (template-engine option injection,
  `child_process` default options) and only far enough to prove code execution (e.g. `id`
  output) on infrastructure the program scope explicitly allows. Never weaponise beyond proof.

## Payload bank

```
# Query string (client-side sources)
?__proto__[KEY]=VALUE
?__proto__.KEY=VALUE
?constructor[prototype][KEY]=VALUE
#__proto__[KEY]=VALUE

# JSON body (server-side merge endpoints)
{"__proto__": {"KEY": "VALUE"}}
{"constructor": {"prototype": {"KEY": "VALUE"}}}

# Filter-evasion variants (when __proto__ is string-blocked)
{"__pro" + "to__": …}            (only where the app itself concatenates keys)
constructor/prototype path instead of __proto__
nested double-encoding of brackets in query parsers that decode twice
```

## Confirmation rules (non-negotiable)

1. **Marker first, gadget second.** Confirm pollution with a unique inert key before touching
   any real property name. No marker confirmation = no finding.
2. **Fresh-object proof.** Show the property on an object you did not send: `{}.marker` in
   console, or a follow-up unrelated server request exhibiting the changed default.
3. **Baseline before and after.** Record the unpolluted baseline (property `undefined`,
   behaviour normal) and the polluted state, in the same session/process.
4. **Client-side self-only pollution is not a bug.** If the only victim is the attacker's own
   browser via a link they must open themselves with no delivery to another user, it is
   self-XSS-grade: noise, do not report (same class as the standing never-report list).
   Client-side PP becomes reportable when chained to a gadget that executes in **another
   user's** browser via a deliverable URL, or when the polluted property is stored/synced
   server-side and served to others.
5. **Server-side pollution affecting only your own test account's view of a per-request object**
   is not process pollution — re-check that the effect persists on a *fresh* request/object.

## Reportable impact vs noise

**Reportable (with gadget chain proven):**
- Client PP → DOM XSS in another user's browser (script-src / innerHTML / srcdoc gadget)
- Server PP → authentication/authorisation bypass (polluted flag flips a real gate)
- Server PP → RCE via a named library gadget (template engine, child_process defaults)
- Server PP → persistent app-wide behaviour change affecting other users (defaults, limits,
  pricing/feature flags read from prototype fallbacks)

**Noise / do not report:**
- "I set `Object.prototype.x` in my own console" — that is just JavaScript, not a vuln
- Pollution with no gadget and no observable app behaviour change (informational at best;
  most programs pay $0 — drop unless a chain is found)
- Crash-only DoS on a shared process without program permission for DoS testing
- Findings inside known-CVE library versions already covered by the program's known-issues
  or a prior audit — duplicate-check first, always

## Gate 0 validation

1. **What can the attacker DO right now?** Name the gadget and the end effect (script executes
   in a victim's browser / low-priv account passes the admin check / server runs attacker's
   command). "Prototype polluted" alone fails Gate 0.
2. **What does the victim LOSE?** Session/account integrity, data, server control. If the
   honest answer is "nothing yet", keep hunting for the gadget — do not draft a report.
3. **Reproducible in 10 minutes?** Marker probe + gadget trigger + fresh-object proof, from a
   clean session, with your own test accounts only.

## Standing-rules override

House rules override this skill everywhere: own test accounts only, never touch real users'
data, duplicate check before any draft, and **no submission without his explicit order** —
see PROVENANCE.md.

## Related skills

- **`hunt-xss`** — the client-side endgame: a PP gadget that reaches a DOM sink is delivered
  and evidenced like DOM XSS.
- **`hunt-api-misconfig`** — server-side merge endpoints usually live on the same JSON APIs.
- **`triage-validation`** — run the Pre-Severity Gate before drafting; PP without a gadget is
  the classic informational trap.
