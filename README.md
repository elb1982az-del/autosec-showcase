<div align="center">

<img src="assets/hero.svg" alt="Autosec — Exploit. Patch. Prove." width="100%">

<br>

[![Exploit AND Fix](https://img.shields.io/badge/loop-exploit_AND_fix-0E8F8F?style=flat-square)](#why-autosec)
[![Capability gated](https://img.shields.io/badge/engine-capability_gated-5FE1E1?style=flat-square)](#how-it-works)
[![Evidence backed](https://img.shields.io/badge/evidence-SHA--256-8B5CF6?style=flat-square)](#proof)
[![CI ready](https://img.shields.io/badge/CI-exit_codes-7EE787?style=flat-square)](#capabilities)
[![Node.js 22+](https://img.shields.io/badge/runtime-Node.js_22+-5FA04E?style=flat-square)](#about-this-repository)

### Security assessments that end in a verified patch.

**Autosec fingerprints the real stack, proves the exploit, patches an isolated copy, and re-tests the fix.** No screenshot theatre. No “we think it’s fixed.”

[**Quickstart**](#quickstart) · [How it works](#how-it-works) · [Proof](#proof) · [Capabilities](#capabilities) · [Guardrails](#guardrails)

</div>

---

## Why Autosec

Most security tools stop at the same place: **a finding and a screenshot**. The expensive part was never finding the bug. It is proving it, fixing it, proving the fix, and explaining it to someone who signs the release.

Autosec is built around that second half.

<table>
<tr>
<td width="50%" valign="top">
<h3>🔁 Exploit → Patch → Verify</h3>
<p>A live request proves the finding. The fix is applied to a copy, never production. The patched copy is tested for both the blocked exploit <em>and</em> the preserved normal path.</p>
</td>
<td width="50%" valign="top">
<h3>🎯 Precision, not spray</h3>
<p>Fingerprint first, then one capability-gated playbook: GraphQL, REST/OpenAPI or WebSocket. If the engine cannot identify the stack, it stops instead of guessing. No nmap. No port sweeps.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🧾 Evidence you can audit</h3>
<p>Every finding carries an evidence file and a SHA-256. Every verification check carries PASS or FAIL. Context is written once, atomically, so a run can be resumed and reviewed.</p>
</td>
<td width="50%" valign="top">
<h3>⚙️ Built for CI</h3>
<p><code>--ci</code> exits <b>1</b> on an unverified finding and <b>0</b> on a verified fix. Auth testing covers BFLA and cross-tenant BOLA. HTTP probes pause and resume on <b>429</b>.</p>
</td>
</tr>
</table>

> **The rule:** every claim is backed by an evidence file. Every fix is verified in an isolated copy. Every run can end in a machine-readable verdict.

---

## Quickstart

One command starts a surgical assessment. The scope gate is automatic.

```bash
autosec <target>
```

```bash
# full chain against a local app you are authorised to test
autosec http://127.0.0.1:8081 --source ./dvws-node

# deterministic mode — no external model calls
autosec 127.0.0.1:8081 --source ./dvws-node --no-ai

# plan only — print the playbook, send nothing
autosec 127.0.0.1:8081 --dry-run

# continue an interrupted run
autosec --resume .autosec/runs/<id>
```

<div align="center">
<img src="screenshots/autosec-run.png" alt="Autosec CLI running a surgical assessment" width="100%">
</div>

<details>
<summary><b>CLI options</b></summary>

| Flag | What it does |
|---|---|
| `--source DIR` | Local application source. Enables patch + verify for a real app. |
| `--no-ai` | Deterministic narrative and patch; no external model calls. |
| `--token JWT` | Low-privilege bearer token for BFLA testing. Never persisted. |
| `--other-tenant ID` | Second tenant for BOLA cross-tenant comparison. |
| `--ci` | Exit 1 when a finding is left unverified; 0 when the run is verified. |
| `--dry-run` | Prints the plan; sends nothing. |
| `--resume DIR` | Continues an existing run from its `context.json`. |
| `--report RUN` | Renders the executive brief from a run. |
| `--out FILE` | Output path for the brief. |

</details>

---

## The difference

| Without Autosec | With Autosec |
|---|---|
| Scanner noise and manual triage | Capability-detected, single playbook |
| “We think it’s fixed” | Baseline → exploit blocked → happy path → tests |
| Screenshots scattered across tickets | Evidence files with SHA-256 hashes |
| Engineering writes the executive summary | Brief generated from the run record |
| Weeks between finding and fixing | One command from target to verified patch |

---

## How it works

```mermaid
flowchart LR
    A[Target] --> B[Instant fingerprint]
    B --> C{Capability}
    C -->|GraphQL| D[Schema-driven probe]
    C -->|REST / OpenAPI| E[Spec-driven auth + parameter tests]
    C -->|WebSocket| F[Handshake + frame test]
    C -->|none| X[Stop: insufficient fingerprint]
    D --> G[Evidence + SHA-256]
    E --> G
    F --> G
    G --> H[Patch in isolated copy]
    H --> I[Baseline · blocked · happy path · tests]
    I --> J[Verdict + brief]
```

**Operating principle:** no nmap, no port sweeps, no blind fuzzing. Scope is the single host you name. If the engine cannot fingerprint a supported capability, it stops with a reason rather than inventing work.

---

## Proof

A real run against **DVWS-Node**, a deliberately vulnerable open-source Node.js lab.

```text
target    http://127.0.0.1:8081
mode      surgical  ·  authorised scope gate on
source    /opt/labs/dvws-node

✔ Recon complete — HTTP 200 · Express, Node.js
✔ Capabilities classified — graphql (introspection enabled)
✔ Plan: graphql.introspection
✔ Exploited — 2 finding(s), evidence saved
✔ Verification complete — 6/6 checks
PASS
```

<details>
<summary><b>Open the full proof: findings, exploit, diff and verification record</b></summary>

| # | Finding | CWE | Severity |
|---|---|---|---|
| F1 | GraphQL introspection exposed | CWE-200 | Medium |
| F2 | Unauthenticated GraphQL query exposes data (`userSearchByUsername`) | CWE-306 | **High** |

**Proof** — anonymous request, no token:

```graphql
{ userSearchByUsername(username: "admin") { username admin } }
```

```json
{"data":{"userSearchByUsername":[{"username":"admin","admin":true}]}}
```

**Fix** — applied to a copy, not production:

```diff
 src/server.js
-  introspection: true,
+  introspection: false,

 src/graphql/schema.js
   userSearchByUsername: async (parent, args, context, info) => {
+    if (typeof context.user == 'undefined') {
+      throw new Error('Missing JWT Auth Token');
+    }
     user = args.username;
```

**Verification**

| Check | Result |
|---|---|
| Baseline: introspection returns the schema | ✅ PASS |
| Baseline: anonymous query answers | ✅ PASS |
| Patched file passes `node --check` | ✅ PASS |
| Patched app still answers GraphQL | ✅ PASS |
| Patched app blocks introspection | ✅ PASS |
| Patched app blocks anonymous query | ✅ PASS |

Authorised flow was also re-tested: login → token → the same query returns the admin record; introspection is refused by Apollo.

</details>

---

## Capabilities

| Capability | What Autosec proves | CWE |
|---|---|---|
| **GraphQL** | Introspection exposure; query fields that answer without credentials | CWE-200, CWE-306 |
| **REST / OpenAPI** | Spec-declared auth that is not enforced; reflected XSS in documented parameters | CWE-306, CWE-79 |
| **WebSocket** | Anonymous upgrade that receives pushed frames | CWE-306 |
| **Auth testing** | BFLA with a low-privilege token; BOLA across tenants with an explicit second tenant | CWE-285, CWE-639 |
| **Resilience** | 429-aware pause/resume on every HTTP probe | — |
| **CI gate** | Exit 1 on an unverified finding; 0 on a verified fix | — |

<details>
<summary><b>Auth testing, backoff and CI details</b></summary>

### Low-privilege token → BFLA

```bash
autosec 127.0.0.1:3100 --token <low-priv-jwt> --ci
```

The REST playbook replays protected operations with the supplied token and reports `rest.bfla` when a viewer reaches admin data. The token stays in memory; it is never written to `context.json` or evidence.

<div align="center">
<img src="screenshots/auth-ci.png" alt="Low-privilege token reaches an admin endpoint, CI exits 1" width="100%">
</div>

### Cross-tenant token → BOLA

```bash
autosec 127.0.0.1:3200 --token <low-priv-jwt> --other-tenant org_2 --ci
```

The engine reads the token's tenant claim, reads its own tenant as the baseline, then rebuilds the operation for the other tenant. If both answer 200 and the second response carries different data, it reports `rest.bola` with both responses in evidence.

```text
org_1 → org_2 | own 200 · other 200
{"orgId":"org_2","seats":240,"spend":18200,"plan":"enterprise"}
```

### 429-aware backoff

Every HTTP probe honours `Retry-After` and `RateLimit-Reset`, pauses, retries with a cap, then continues the chain instead of collapsing on the first throttle.

<div align="center">
<img src="screenshots/rate-limit.png" alt="429 backoff pauses twice then resumes" width="100%">
</div>

### CI exit codes

| Run ends… | Exit |
|---|---|
| findings present, not verified | **1** |
| findings verified, exploit blocked, happy path preserved | **0** |
| blocked with no finding | 2 |

</details>

---

## Guardrails

- **Authorised by construction** — `--authorized` is mandatory; the wrapper adds it, the engine refuses without it.
- **Single-host scope** — the exact host in `--target`; no ranges, no scans.
- **Bounded requests** — one fingerprint, short timeouts, a request budget.
- **Stops on uncertainty** — “blocked: insufficient fingerprint” is a valid outcome.
- **No production edits** — patches are applied to an isolated copy and verified there.
- **Evidence, not adjectives** — every finding carries a SHA-256; every check carries PASS/FAIL.

> Only test systems you own or have explicit permission to test.

---

## Roadmap

### Shipped

- [x] GraphQL: introspection + unauthenticated query proof, app-aware patch/verify
- [x] REST: spec-aware auth bypass + bounded parameter fuzzing, HTML-escape patch
- [x] WebSocket: anonymous handshake proof, token-gate patch
- [x] BFLA testing with a supplied low-privilege token
- [x] BOLA cross-tenant comparison with a supplied token and tenant id
- [x] 429-aware pause/resume across every HTTP probe
- [x] CI mode: exit 1 on an unverified finding
- [x] One-command CLI with automatic scope gate

### Next

- [ ] BOLA tenant discovery without `--other-tenant`
- [ ] Auto-patch for access-control findings (role/tenant guards)
- [ ] CI artifacts: JUnit / SARIF for pipeline dashboards
- [ ] Authenticated REST workflow testing beyond single requests

---

## About this repository

This is a **public showcase**. It contains the story, the proof and the screenshots.

**The engine source remains private.** `src/`, `bin/`, `test-*`, fixtures, package manifests and runtime state are ignored by [`.gitignore`](.gitignore). The private source tree stays private.

<div align="center">

<br>

**Find it. Prove it. Fix it. Prove the fix.**

<sub>Autosec · Exploit AND Fix · authorised testing only</sub>

<br><br>

<sub>Executive brief (secondary): <a href="reports/autosec-boss-pitch.pdf">PDF · 4 pages</a></sub>

</div>
