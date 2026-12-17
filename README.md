<div align="center">

<img src="assets/hero.svg" alt="Autosec — Exploit. Patch. Prove." width="100%">

<br>

[![Exploit AND Fix](https://img.shields.io/badge/loop-exploit_AND_fix-0E8F8F?style=flat-square)](#why-autosec)
[![Approval gated](https://img.shields.io/badge/gates-plan_%2B_patch-5FE1E1?style=flat-square)](#approval-gates)
[![Evidence backed](https://img.shields.io/badge/evidence-SHA--256-8B5CF6?style=flat-square)](#proof)
[![Mobile ready](https://img.shields.io/badge/dashboard-mobile_ready-7EE787?style=flat-square)](#management-console)
[![Node.js 22+](https://img.shields.io/badge/runtime-Node.js_22+-5FA04E?style=flat-square)](#about-this-repository)

### Security assessments that end in a verified patch.

**Autosec fingerprints the real stack, proves the exploit, patches an isolated copy, and re-tests the fix.**

[**Quickstart**](#quickstart) · [Dashboard](#management-console) · [Approval gates](#approval-gates) · [Proof](#proof) · [Capabilities](#capabilities)

</div>

---

# ⚠️ WARNING — AUTHORIZED USE ONLY

> **Autosec is intended exclusively for authorized security testing on systems you own or have explicit written permission to test.**
>
> Unauthorized scanning, probing, or exploitation may be illegal and can cause damage. You are solely responsible for obtaining proper authorization and complying with all applicable laws before using this tool. The author assumes no responsibility or liability for misuse or any damage caused by this software. **Do not use Autosec against any system you do not own or have written permission to test.**

---

## Screenshots & evidence

### Management dashboard (desktop)

![Autosec management dashboard](screenshots/dashboard-desktop.png)

### Management dashboard (phone / narrow terminal)

![Autosec dashboard mobile layout](screenshots/dashboard-mobile.png)

### Management menu

![Autosec management menu](screenshots/management-menu.png)

### Two go/no-go approval gates

![Plan approval and patch approval gates](screenshots/approval-gates.png)

The dashboard is built directly from the saved run (`context.json` + evidence files), not a hand-written summary:

- boxed, colored **Findings by severity** table with distribution bars and verified count
- **verified status on every finding** (`yes — all N/N verification checks passed`, or `no — state: …`)
- **full evidence output** per finding — ID, class, CWE, confidence, endpoint/file, description, evidence path, SHA-256 and the actual saved evidence file contents
- **Stages / Operators** table: Recon, Classifier, Planner, Exploiter, Narrator, Patcher, Verifier, Analyst
- responsive layout: wide terminals get boxed tables; narrow/phone terminals switch to a compact key:value layout with 2-space continuation indent and hard-wrapped long URLs/JSON, so nothing overflows horizontally
- `--width <n>` or `AUTOSEC_WIDTH` overrides the detected width

---

## Quickstart

One command starts a surgical assessment. The scope gate and approval gates are automatic.

```bash
# full chain against a local app you are authorised to test
autosec http://127.0.0.1:8081 --source ./app

# deterministic mode — no external model calls
autosec 127.0.0.1:8081 --source ./app --no-ai

# plan only — print the plan preview, send nothing
autosec 127.0.0.1:8081 --dry-run

# management console: Start New Operation / View Status / Stop Operation / Exit
autosec menu

# full evidence dashboard for a saved run (or latest)
autosec status
autosec status .autosec/runs/<id> --width 40
```

Every run shows the plan preview first and waits for explicit approval:

```text
Approve this plan? [y/N]
```

After exploitation, the proposed patch is shown as a diff and waits for a second explicit approval:

```text
Approve patch? [y/N]
```

Declining the plan sends no requests (`Plan not approved. No requests were sent.`). Declining the patch applies no fix (`Patch not approved. No fix was applied.`). Nothing auto-runs; nothing is patched or pushed without your approval.

### CLI options

| Flag | What it does |
|---|---|
| `--source DIR` | Local application source. Enables patch + verify for a real app. |
| `--no-ai` | Deterministic narrative and patch; no external model calls. |
| `--token <jwt>` | Low-privilege bearer token for BFLA testing. Never persisted. |
| `--other-tenant ID` | Second tenant for BOLA cross-tenant comparison. |
| `--ci` | Exit 1 when a finding is left unverified; 0 when the run is verified. |
| `--dry-run` | Prints the plan preview; sends nothing. |
| `--resume DIR` | Continues an existing run from its `context.json` (still asks approval first). |
| `--report RUN` | Renders the executive brief from a run. |
| `--out FILE` | Output path for the brief. |
| `menu` / `dashboard` | Interactive management console (Start / View Status / Stop / Exit). |
| `status [run] [--width n]` | One-shot full-evidence dashboard for a run. |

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
<h3>✋ You stay in control</h3>
<p>The plan is shown before any request and the fix diff is shown before any patch. Both wait for your explicit <b>y/N</b>. Nothing auto-runs or auto-pushes.</p>
</td>
</tr>
</table>

> **The rule:** every claim is backed by an evidence file. Every fix is verified in an isolated copy. Every run can end in a machine-readable verdict.

---

## How it works

```mermaid
flowchart LR
    A[Target] --> P[Plan preview + y/N]
    P --> B[Instant fingerprint]
    B --> C{Capability}
    C -->|GraphQL| D[Schema-driven probe]
    C -->|REST / OpenAPI| E[Spec-driven auth + parameter tests]
    C -->|WebSocket| F[Handshake + frame test]
    C -->|none| X[Stop: insufficient fingerprint]
    D --> G[Evidence + SHA-256]
    E --> G
    F --> G
    G --> H[Patch preview + y/N]
    H --> I[Baseline · blocked · happy path · tests]
    I --> J[Verdict + dashboard + brief]
```

**Operating principle:** no nmap, no port sweeps, no blind fuzzing. Scope is the single host you name. If the engine cannot fingerprint a supported capability, it stops with a reason rather than inventing work.

---

## Proof

A real run against a deliberately vulnerable local GraphQL lab.

```text
target    http://127.0.0.1:8081
plan      graphql.introspection
findings  F1 GraphQL introspection exposed (CWE-200, Medium)
          F2 Unauthenticated GraphQL query exposes data (CWE-306, High)
verified  yes — 6/6 verification checks passed
```

**Proof** — anonymous request, no token:

```graphql
{ userSearchByUsername(username: "admin") { id username password admin } }
```

```json
{"data":{"userSearchByUsername":[{"username":"admin","admin":true}]}}
```

**Fix** — applied to an isolated copy only after approval:

```diff
-export const INTROSPECTION_ENABLED = true;
+export const INTROSPECTION_ENABLED = false;
```

**Verification** — 6/6 checks:

| Check | Result |
|---|---|
| Baseline: introspection returns the schema | ✅ PASS |
| Baseline: anonymous query answers | ✅ PASS |
| Patched file passes `node --check` | ✅ PASS |
| Patched app still answers GraphQL | ✅ PASS |
| Patched app blocks introspection | ✅ PASS |
| Patched app blocks anonymous query | ✅ PASS |

The full dashboard shows every finding with its verified status and complete evidence file contents — run it with:

```bash
autosec status .autosec/runs/<id>
```

---

## Management console

```bash
autosec menu
```

| Option | What it does |
|---|---|
| **1) Start New Operation** | Ask for target/source, show the plan preview, wait for **y/N**, ask for **patch approval (y/N)**, then launch the operation in the background. |
| **2) View Status** | Full evidence dashboard for the active/latest run (Operators, Findings by severity, full evidence, verified status). |
| **3) Stop Operation** | Stop the active background operation. |
| **4) Exit** | Leave the console (confirms if an operation is still running). |

The same dashboard is available non-interactively:

```bash
autosec status
autosec status --width 40
```

### Findings by severity — boxed and colored

- Critical / High / Medium / Low / Info rows with color, counts and distribution bars
- Total and verified counts
- Each finding has its own verified badge and its full evidence content

### Verified status on every finding

Each finding card states exactly what was verified, e.g.:

```text
Verified: yes (all 6/6 verification checks passed)
```

or, for a detection-only or unverified run:

```text
Verified: no (state: exploited)
```

---

## Capabilities

| Capability | What Autosec proves | CWE |
|---|---|---|
| **GraphQL** | Introspection exposure; query fields that answer without credentials | CWE-200, CWE-306 |
| **REST / OpenAPI** | Spec-declared auth that is not enforced; reflected XSS in documented parameters | CWE-306, CWE-79 |
| **WebSocket** | Anonymous upgrade that receives pushed frames | CWE-306 |
| **Auth testing** | BFLA with a low-privilege token; BOLA across tenants with an explicit second tenant or automatic tenant discovery | CWE-285, CWE-639 |
| **Access-control patching** | Deterministic BFLA role guards and BOLA tenant guards, verified in an isolated copy | CWE-285, CWE-639 |
| **Authenticated workflows** | Multi-step REST flows (collection → item) chained with the supplied token and saved as evidence | — |
| **Resilience** | 429-aware pause/resume on every HTTP probe | — |
| **CI gate & artifacts** | Exit 1 on an unverified finding; JUnit XML and SARIF 2.1.0 from the run context | — |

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

## Approval gates

- **Plan approval is mandatory** — the plan preview is shown first and the engine waits for `y`/`yes`; denial or EOF sends **no requests**.
- **Patch approval is mandatory** — the proposed fix diff is shown and the engine waits for `y`/`yes`; denial applies **no patch** and skips verification.
- **Menu operations** ask both questions before launching: plan approval and patch approval. Declining patch runs detection only.

## Guardrails

- **Authorised by construction** — `--authorized` is mandatory; the wrapper adds it, the engine refuses without it.
- **Single-host scope** — the exact host in `--target`; no ranges, no scans.
- **Bounded requests** — one fingerprint, short timeouts, a request budget.
- **Stops on uncertainty** — “blocked: insufficient fingerprint” is a valid outcome.
- **No production edits** — patches are applied to an isolated copy and verified there.
- **Evidence, not adjectives** — every finding carries a SHA-256; every check carries PASS/FAIL.
- **Nothing auto-runs or auto-pushes** — no automatic execution or publishing without explicit approval.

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
- [x] Plan approval y/N gate and patch approval y/N gate
- [x] Management console (`menu`), full-evidence dashboard (`status`), mobile layout
- [x] BOLA tenant discovery without `--other-tenant`
- [x] Auto-patch for access-control findings (role/tenant guards)
- [x] CI artifacts: JUnit / SARIF for pipeline dashboards
- [x] Authenticated REST workflow testing beyond single requests

### Next

- [ ] More authenticated workflow shapes (write operations, pagination, dependent resources)
- [ ] CI annotations directly on pull requests
- [ ] SARIF rule metadata catalogue and baseline suppression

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
