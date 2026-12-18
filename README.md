<div align="center">

<img src="assets/hero.svg" alt="Autosec — Exploit. Patch. Prove." width="100%">

<br>

[![Exploit AND Fix](https://img.shields.io/badge/loop-exploit_AND_fix-0E8F8F?style=flat-square)](#why-autosec)
[![Approval gated](https://img.shields.io/badge/gates-plan_%2B_patch-5FE1E1?style=flat-square)](#approval-gates)
[![Evidence backed](https://img.shields.io/badge/evidence-request_%2B_response-8B5CF6?style=flat-square)](#strict-two-request-verification)
[![Mobile ready](https://img.shields.io/badge/dashboard-mobile_ready-7EE787?style=flat-square)](#management-console)
[![Node.js 22+](https://img.shields.io/badge/runtime-Node.js_22+-5FA04E?style=flat-square)](#about-this-repository)

### Security assessments that end in a verified patch or verified evidence.

**Autosec fingerprints the real stack, proves the exploit with raw request/response evidence, patches an isolated copy when source is available, and re-tests the fix.**

[**Quickstart**](#quickstart) · [Management console](#management-console) · [Baseline + deeper checks](#baseline--deeper-checks) · [Strict verification](#strict-two-request-verification) · [CI](#ci-junit--sarif)

</div>

---

# ⚠️ WARNING — AUTHORIZED USE ONLY

> **Autosec is intended exclusively for authorized security testing on systems you own or have explicit written permission to test.**
>
> Unauthorized scanning, probing, or exploitation may be illegal and can cause damage. You are solely responsible for obtaining proper authorization and complying with all applicable laws before using this tool. The author assumes no responsibility or liability for misuse or any damage caused by this software. **Do not use Autosec against any system you do not own or have written permission to test.**

---

## Screenshots & evidence

> Real screenshots will be refreshed after live results are captured. This README does not add synthetic or mocked screenshots.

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
- **per-finding verified status**, derived from that finding's own strict verification result
- **full evidence output** per finding — ID, class, CWE, confidence, endpoint/file, description, evidence path, SHA-256, proof summary and the saved evidence file contents (request, response, status, second request, second response)
- **Operators / stages** table with live status derived from the run context
- responsive layout: wide terminals get boxed tables; narrow/phone terminals switch to a compact key:value layout with short wrapped lines, so nothing needs horizontal scrolling
- `--width <n>` or `AUTOSEC_WIDTH` overrides the detected width

---

## Quickstart

One command starts a surgical assessment. The scope gate and approval gates are automatic.

```bash
# full chain against a local app you are authorised to test
autosec http://127.0.0.1:8081 --source ./app

# deterministic mode — no external model calls
autosec 127.0.0.1:8081 --source ./app --no-ai

# public authorised target — baseline + deeper web/network checks (no local source needed)
autosec https://example.com --no-ai

# baseline checks with CI artifacts
autosec https://example.com --no-ai --junit out/junit.xml --sarif out/autosec.sarif --ci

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

After exploitation, when the finding is patchable and local source is available, the proposed patch is shown as a diff and waits for a second explicit approval:

```text
Approve patch? [y/N]
```

Declining the plan sends no requests (`Plan not approved. No requests were sent.`). Declining the patch applies no fix (`Patch not approved. No fix was applied.`). Nothing auto-runs; nothing is patched or pushed without your approval. Baseline findings are verified reproducible evidence and are reported with **no automatic source patch** and no patch prompt.

New runs are **never auto-saved**. The working state lives in a temporary directory until the run ends, then the engine always asks:

```text
Save this run? [y/N]
```

Answering `y` copies the context + evidence into a unique `.autosec/runs/<timestamp>/` directory; answering `n` or EOF discards the working state and writes no run directory. `--resume` continues the explicitly resumed saved run.

### CLI options

| Flag | What it does |
|---|---|
| `--source DIR` | Local application source. Enables patch + patch verification for a real app. |
| `--no-ai` | Deterministic narrative and patch logic; no external model calls. |
| `--token <jwt>` | Low-privilege bearer token for BFLA / IDOR testing. Never persisted. |
| `--other-tenant ID` | Second tenant for BOLA cross-tenant comparison. |
| `--ci` | CI gate: exit 1 when a finding is left unverified; 0 when verified/clean. |
| `--junit FILE` | Write JUnit XML from the run context (finding + verification testcases). |
| `--sarif FILE` | Write SARIF 2.1.0 from the run context for code-scanning pipelines. |
| `--dry-run` | Prints the plan preview; sends nothing. |
| `--resume DIR` | Continues an existing run from its `context.json` (still asks approval first). |
| `--report RUN` | Renders the executive brief from a run. |
| `--out FILE` | Output path for the brief. |
| `--target URL` | Explicit target form (same as positional target). |
| `menu` / `dashboard` | Interactive management console (Start / View Status / Stop / Exit). |
| `status [run] [--width n]` | One-shot full-evidence dashboard for a run. |

---

## Why Autosec

Most security tools stop at the same place: **a finding and a screenshot**. The expensive part was never finding the bug. It is proving it with raw evidence, fixing it when source is available, proving the fix, and explaining it to someone who signs the release.

Autosec is built around that second half, and around a strict rule: **a finding is only marked verified when the saved evidence contains the real request and the real response showing the proof.**

<table>
<tr>
<td width="50%" valign="top">
<h3>🔁 Exploit → Patch → Verify</h3>
<p>A live request pair proves the finding. When local source is supplied, the fix is applied to a copy, never production. The patched copy is tested for both the blocked exploit <em>and</em> the preserved normal path.</p>
</td>
<td width="50%" valign="top">
<h3>🎯 Capability first, bounded baseline fallback</h3>
<p>Fingerprint first, then run one capability playbook: GraphQL, REST/OpenAPI or WebSocket. If none is usable, Autosec does not stop as BLOCKED — it runs the bounded <code>web.baseline</code> playbook (web + network) against the same single host.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🧾 Evidence you can audit</h3>
<p>Every finding carries an evidence file with its SHA-256, raw request, real response status/headers/body, second request and second response, and a proof summary. Verified is computed from those raw observations, never from a hardcoded label.</p>
</td>
<td width="50%" valign="top">
<h3>✋ You stay in control</h3>
<p>The plan is shown before any request and the fix diff is shown before any patch. Both wait for your explicit <b>y/N</b>. Nothing auto-runs or auto-pushes.</p>
</td>
</tr>
</table>

> **The rule:** every claim is backed by an evidence file containing the real request and response. Every fix is verified in an isolated copy. Every run can end in a machine-readable verdict.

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
    C -->|none usable| G0[web.baseline: deeper web checks + DNS + ports]
    D --> G[Strict two-request verification + raw evidence]
    E --> G
    F --> G
    G0 --> G
    G --> H{Local source available?}
    H -->|yes| H1[Patch preview + y/N]
    H1 --> I[Baseline · blocked · happy path · tests]
    H -->|no| H2[Stop at verified evidence; no automatic patch]
    I --> J[Verdict + dashboard + brief + JUnit/SARIF]
    H2 --> J
```

**Operating principle:** capability-specific playbooks run first. If GraphQL, OpenAPI or WebSocket is missing or unusable, `web.baseline` runs bounded checks against the single named host: a small same-origin crawl/script scan, common config paths, common security headers, and DNS plus a small common-port list. No ranges, no broad sweeps, no blind fuzzing beyond the fixed bounded baseline budget.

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
| **1) Start New Operation** | Ask for target/source, show the plan preview, wait for **y/N**, ask for **patch approval (y/N)** when patchable, then launch the operation in the background. |
| **2) View Status** | Full evidence dashboard for the active/latest run (Operators, Findings by severity, full evidence, per-finding verified status). |
| **3) Stop Operation** | Stop the active background operation. |
| **4) Exit** | Leave the console (confirms if an operation is still running). |

The same dashboard is available non-interactively:

```bash
autosec status
autosec status --width 40
```

### Operator statuses

The dashboard shows the Autosec operators with status and progress derived from the saved run context (`context.json`), not hand-written:

| Operator | Responsibility |
|---|---|
| **Recon** | Target fetch / fingerprint |
| **Classifier** | Capability discovery (GraphQL / OpenAPI / WebSocket) |
| **Planner** | Playbook selection (capability playbook or `web.baseline`) |
| **Exploiter** | Bounded probes, deeper checks, raw evidence capture |
| **Narrator** | Agent A plain-English explanation and PoC |
| **Patcher** | Agent B isolated-copy patch (only with local source + approval) |
| **Verifier** | Patch verification: exploit blocked, happy path preserved |
| **Analyst** | Final verdict and report artifacts |

States are derived from the context: completed stages show **DONE**, the active/current stage shows **ACTIVE**, a blocked stage shows **BLOCKED**, and stages not reached show **IDLE**. A blocked run is reported honestly (for example Recon/Classifier DONE, Planner BLOCKED, remaining operators IDLE) instead of showing every operator as idle.

### Findings by severity — boxed and colored

- Critical / High / Medium / Low / Info rows with color, counts and distribution bars
- Total and verified counts
- Each finding has its own verified badge and its full evidence content
- Works in wide desktop terminals and narrow phone terminals (`--width` / `AUTOSEC_WIDTH`)

### Verified status on every finding

Each finding card states its own verification result. For a baseline finding, verified is only shown when the evidence proves it on two real requests:

```text
Verified: yes (reproduced on 2 independent requests; raw request + response saved)
```

For a finding that was not verified:

```text
Verified: no
```

---

## Baseline + deeper checks

When no usable GraphQL, OpenAPI or WebSocket capability is fingerprinted, Autosec no longer stops as `BLOCKED`. The planner selects `web.baseline`, which performs bounded discovery against the single target host and runs the deeper checks below.

### Discovery

- fetches the target root and a bounded same-origin crawl of links/forms (page cap)
- **fingerprint probes before stopping**: probes known routes/API endpoints, `/robots.txt`, OpenAPI/Swagger paths (`/openapi.json`, `/swagger.json`) and `/graphql`/`/api/graphql` from the fingerprint before concluding there is no concrete lead; successful responses are mined for routes (robots.txt rules, sitemap entries, OpenAPI paths) and registered as candidate targets
- fetches a small set of same-origin script bundles (prioritizing main/app/bundle scripts) and parses minified SPA bundles for:
  - quoted endpoint paths
  - template-literal endpoints and query parameter names (for example `` `/rest/products/search?q=${term}` ``)
  - dynamic file route directories (for example `/ftp/order_${id}.pdf` → `/ftp/`)
- prioritizes likely injectable parameters (`q`, `query`, `search`, `id`, `file`, `path`, etc.) for SQLi and error-leak checks
- collects config/sensitive paths into auth-bypass candidates
- seeds numeric-ID probes for discovered REST collection endpoints for IDOR testing
- enforces a strict HTTP request budget (110 requests) and short per-request timeouts

### Finding classes

| Class | What is checked | CWE | Severity |
|---|---|---|---|
| `web.sqli` | SQL injection: quote payload on discovered params/forms compared with a benign baseline; SQL error signature (or bounded boolean difference) must reproduce | CWE-89 | high |
| `web.auth-bypass` | Anonymous access to sensitive/admin/config paths returning sensitive data, and forged `alg:none` JWT (`sub=admin`, `role=admin`, `admin=true`) accepted where anonymous was 401/403 | CWE-306 / CWE-347 | high |
| `web.idor` | IDOR / broken access control: two distinct object IDs (from discovered paths or seeded collection paths like `/api/Users/{id}`) return HTTP 200 with different object bodies, reproduced on a second round | CWE-639 / CWE-285 | high |
| `web.path-traversal` | Path traversal and filter bypass on params/paths: `../../../../etc/passwd`, `%2f` variants, `WEB-INF/web.xml`; null-byte/filter-bypass payloads (`%2500.md`, `%00.md`) against a forbidden file/path that returns 403 raw but 200 with leaked content | CWE-22 | high |
| `web.config-exposure` | Unauthenticated config exposure on common paths (`/.env`, `/config.json`, `/rest/admin/application-configuration`, `/api/config`, `/actuator/env`, `/.git/HEAD`, `/server-status`) with strong config-content signatures | CWE-200 | high/critical |
| `web.error-leak` | Verbose error and stack-trace leaks: malformed inputs producing SQL errors, stack traces, framework/exception detail | CWE-209 | medium |
| `web.headers` | Missing security headers (CSP, HSTS on HTTPS, X-Content-Type-Options, X-Frame-Options unless CSP `frame-ancestors`, Referrer-Policy, Permissions-Policy) and insecure cookie flags (Secure, HttpOnly, SameSite) | CWE-693 / CWE-614 | medium/low |
| `network.dns` | DNS findings for the target host (A, AAAA, CNAME records) via real lookups | — | info |
| `network.port` | Bounded TCP port findings for the target host: common ports plus explicit target port (80, 443, 8080, 8443, 3000, 8000, 22, 3306, 5432, 6379) with short connect timeout | — | info (sensitive ports medium) |

Baseline findings are reported with **no deterministic source patch** (there is no local source) and no patch approval prompt. The run state is `verified` when all findings pass strict verification.

---

## Strict two-request verification

A finding is **never** marked verified because a check "should" have worked, because a label was hardcoded, or because a body was merely empty or reflected. The rule is enforced in code for baseline findings:

1. **First real request** is sent; the raw request and real response (status, headers, body) are captured.
2. **Second independent request** with the same payload is sent.
3. A **proof predicate** is evaluated against the raw response data for both attempts. Examples:
   - SQLi: the SQL error signature must be present in the raw response body on both attempts
   - config exposure: config signature must match (`.env` KEY=VALUE lines, JSON config keys, git HEAD ref, actuator propertySources) on both
   - JWT forgery: the request Authorization header must be the forged `alg:none` token and the response must be 200 with a non-error sensitive body on both
   - IDOR: both IDs return HTTP 200 with different object bodies on the first round and again on the second round
   - path traversal/filter bypass: the exact leaked snippet (`root:x:0:0`, package manifest, web.xml) must be present on both
   - error leak: the same stack-trace/SQL-error snippet must appear on both
   - headers: the header/flag absence must be present on both responses
   - DNS/ports: a second real DNS lookup/TCP connect must reproduce the records/open port
4. If the second response does not reproduce the proof, **no finding is emitted and no evidence file is saved** for it. A flaky endpoint that changes between attempts, or a mismatch, cannot produce a verified finding.
5. Evidence JSON stores **both attempts**:
   - `request` (method, URL, headers/body where applicable)
   - `response` (real status, headers, body/body_excerpt with proof preserved)
   - `second_request`
   - `second_response` (real status, headers, body/body_excerpt)
   - `status`, `reproducible`, `verification: { attempts: 2, reproduced, statuses: [first, second], checked_at }`
   - a `proof` summary with the exact matched raw snippet/header/records/status
6. The finding object carries `verified` / `reproducible` computed from those real responses, plus `request`, `response_status`, `response_excerpt`, `verification` and `proof`.

Tests cover both positive and negative cases: every finding class must save raw evidence, and direct/flaky mismatches must emit no verified finding.

### Evidence shape

```json
{
  "class": "web.sqli",
  "request": { "method": "GET", "url": "https://target/rest/products/search?q=%27", "headers": {} },
  "response": {
    "status": 500,
    "headers": { "content-type": "text/html; charset=utf-8" },
    "body": "Error: SQLITE_ERROR: near \"'\": syntax error ...",
    "body_excerpt": "Error: SQLITE_ERROR: near \"'\": syntax error ..."
  },
  "second_request": { "method": "GET", "url": "https://target/rest/products/search?q=%27", "headers": {} },
  "second_response": {
    "status": 500,
    "headers": { "content-type": "text/html; charset=utf-8" },
    "body": "Error: SQLITE_ERROR: near \"'\": syntax error ...",
    "body_excerpt": "Error: SQLITE_ERROR: near \"'\": syntax error ..."
  },
  "status": 500,
  "reproducible": true,
  "verification": { "attempts": 2, "reproduced": true, "statuses": [500, 500], "checked_at": "..." }
}
```

---

## Kali tool arsenal (`autosec tools`)

Autosec can also drive the real local Kali tools through strict two-run verification:

```bash
autosec tools https://example.test --tool nikto,whatweb,httpx,ffuf,nuclei
autosec tools https://example.test --tool sqlmap,katana,searchsploit --timeout 20000
```

Adapters: `nikto`, `sqlmap`, `whatweb`, `wpscan`, `ffuf`, `gobuster`, `dirb`, `hydra`, `nuclei`, `subfinder`, `httpx`, `katana`, `dnsx`, `tlsx`, `amass`, `masscan`, `searchsploit`, `msfconsole`.

- shows a plan preview with adapter availability and waits for **y/N** before any tool runs; declining runs nothing
- runs each selected adapter twice with bounded `execFile` arguments and a timeout (no shell)
- records a `tool.<name>` finding only when the same proof snippet appears in the raw tool output of BOTH runs; otherwise the finding is dropped
- saves an evidence file containing the real command/args, first and second raw outputs, exit codes, matched proof snippet and `verification.raw` (first/second request+response)
- missing tools are reported cleanly as skipped; hydra requires explicit username/userlist + password/passwordlist options and is never guessed; secrets are redacted

## CI, JUnit & SARIF

Autosec can run non-interactively with CI artifacts generated from the same saved run context.

```bash
autosec https://example.com --no-ai --ci \
  --junit out/junit.xml \
  --sarif out/autosec.sarif
```

- **JUnit XML** — one testcase per finding plus verification checks; findings that are not verified are marked failed/skipped according to run state
- **SARIF 2.1.0** — code-scanning results with rule metadata (CWE/class), severity level (critical/high → `error`, medium → `warning`, low/info → `note`), finding class, endpoint, evidence path and evidence SHA-256, plus `verified` per finding

### CI exit codes

| Run outcome | Exit |
|---|---|
| Verified run / exploit blocked and happy path preserved / all baseline findings verified | **0** |
| Finding left unverified (CI gate) or baseline verification failure | **1** |
| Blocked with no usable finding, invalid target/usage, or target unreachable before a finding | **2** |
| Refused by authorization or scope gate (for example missing `--authorized` or resume target host mismatch) | **3** |

With `--ci`, the result is suitable for a pipeline gate: unverified findings fail the job, verified fixes or verified reproducible baseline findings pass.

---

## Approval gates

- **Plan approval is mandatory** — the plan preview is shown first and the engine waits for `y`/`yes`; denial or EOF sends **no requests**.
- **Patch approval is mandatory** — the proposed fix diff is shown and the engine waits for `y`/`yes`; denial applies **no patch** and skips verification. Baseline findings have no automatic patch and do not ask for patch approval.
- **Save prompt is mandatory** — new runs keep working state in a temp directory and always ask `Save this run? [y/N]`; only `y`/`yes` writes the run into `.autosec/runs/`, while `n`/EOF discards it. Nothing is auto-saved.
- **Menu operations** ask before launching: plan approval, patch approval when a patchable local-source finding is in play, and whether to save the run at the end. Declining patch runs detection only.
- **Nothing auto-runs or auto-pushes** — no automatic execution, committing, or publishing without explicit approval.

## Guardrails

- **Authorised by construction** — `--authorized` is mandatory at engine level; the wrapper adds it, the engine refuses without it.
- **Single-host scope** — the exact host in `--target`; no ranges or broad sweeps. Baseline network checks are limited to DNS records and a small common-port list for that same host.
- **Bounded requests** — short timeouts, capped page/script discovery, a fixed HTTP request budget.
- **Bounded AI budget** — per-run DeepSeek calls and tokens are hard-capped: `AUTOSEC_AI_MAX_CALLS` can lower the cap (hard maximum `8`; larger values and `Infinity` clamp to `8`) and `AUTOSEC_AI_TOKEN_BUDGET` bounds total tokens (default `200000`, always finite). When exhausted, the engine falls back to the offline template/patch instead of calling the model again; budget + `stopReason` are recorded in `context.telemetry`.
- **Fingerprint probes before stopping** — baseline probes known routes/API endpoints, robots.txt, OpenAPI/Swagger and GraphQL paths and mines discovered routes before declaring `no_concrete_lead`.
- **No production edits** — patches are applied to an isolated copy and verified there.
- **Evidence, not adjectives** — raw request/response evidence with SHA-256; verified only from real reproduced proof.
- **Stops on uncertainty** — missing local source stops auto-patching, and failed second-request reproduction drops the finding rather than guessing.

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
- [x] Operator statuses derived from run context (blocked runs reported honestly)
- [x] BOLA tenant discovery without `--other-tenant`
- [x] Auto-patch for access-control findings (role/tenant guards)
- [x] CI artifacts: JUnit XML / SARIF 2.1.0 for pipeline dashboards
- [x] Authenticated REST workflow testing beyond single requests
- [x] Baseline fallback playbook (`web.baseline`) instead of stopping BLOCKED when GraphQL/OpenAPI/WebSocket is absent
- [x] Deeper baseline checks: SQLi, auth bypass/JWT forgery, IDOR/broken access control, path traversal/filter bypass, unauthenticated config exposure, verbose error/stack leaks, missing security headers/cookie flags, DNS and port findings
- [x] Strict two-request verification: real request + real response evidence with proof predicate; no hardcoded verified labels
- [x] Per-run AI call/token hard budget (`AUTOSEC_AI_MAX_CALLS`, `AUTOSEC_AI_TOKEN_BUDGET`) with offline fallback and telemetry
- [x] Fingerprint probes for robots.txt, OpenAPI/Swagger, GraphQL and known API paths before stopping with `no_concrete_lead`
- [x] No auto-save: temp working state + mandatory `Save this run? [y/N]` prompt (menu asks save choice too)

### Next

- [ ] More authenticated workflow shapes (write operations, pagination, dependent resources)
- [ ] CI annotations directly on pull requests
- [ ] SARIF rule metadata catalogue and baseline suppression
- [ ] Refreshed real live-result screenshots in this README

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
