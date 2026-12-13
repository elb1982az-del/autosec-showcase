<div align="center">

<pre>
█████╗ ██╗   ██╗████████╗ ██████╗ ███████╗███████╗ ██████╗
██╔══██╗██║   ██║╚══██╔══╝██╔═══██╗██╔════╝██╔════╝██╔════╝
███████║██║   ██║   ██║   ██║   ██║███████╗█████╗  ██║
██╔══██║██║   ██║   ██║   ██║   ██║╚════██║██╔══╝  ██║
██║  ██║╚██████╔╝   ██║   ╚██████╔╝███████║███████╗╚██████╗
╚═╝  ╚═╝ ╚═════╝    ╚═╝    ╚═════╝ ╚══════╝╚══════╝ ╚═════╝
</pre>

### Exploit **AND** Fix.

**Surgical security assessments that end in a verified patch — not another scanner report.**

[![Public showcase](https://img.shields.io/badge/status-public_showcase-7ee787?style=flat-square)](#)
[![Node.js 22+](https://img.shields.io/badge/runtime-Node.js_22+-5fa04e?style=flat-square)](#)
[![GraphQL · REST · WebSocket](https://img.shields.io/badge/playbooks-GraphQL_·_REST_·_WebSocket-5fe1e1?style=flat-square)](#)
[![Evidence backed](https://img.shields.io/badge/evidence-SHA--256-8b5cf6?style=flat-square)](#)
[![Verified fix](https://img.shields.io/badge/output-verified_fix-7ee787?style=flat-square)](#)

[The Boss Pitch](#-the-boss-pitch) · [How it works](#-how-it-works) · [Usage](#-usage) · [Sample run](#-sample-run)

</div>

---

## The gap this closes

Most security tools stop at the same place: **a finding and a screenshot.**

The expensive part was never finding the bug. It is proving it, fixing it, proving the fix, and explaining it to someone who signs the release. Autosec is built around that second half.

> **Every claim is backed by an evidence file. Every fix is verified in an isolated copy. Every run ends with a brief a non-engineer can read.**

<div align="center">

| Without Autosec | With Autosec |
|---|---|
| Scanner noise, manual triage | Capability-detected, single playbook |
| “We think it’s fixed” | Baseline → exploit blocked → happy path → tests |
| Screenshots scattered in tickets | Evidence files with SHA-256 hashes |
| Engineering writes the exec summary | Three-page PDF generated from the run |
| Weeks between find and fix | One command from target to verified patch |

</div>

---

## ✨ The business value: **Exploit AND Fix**

Autosec is not a scanner with an AI chat box. It is a **closed loop**:

1. **Exploit** — fingerprint the real stack, pick the exact playbook for it, and prove the finding with a live request.
2. **Fix** — patch the application in an isolated copy. No production edits, no guesswork.
3. **Verify** — re-run the exploit against the patched copy, prove it is blocked, prove the normal path still works.
4. **Brief** — turn the run into an executive PDF with risk, impact, evidence hashes and the verification record.

For a CTO, that is **mean time to a verified fix**. For a founder, it is **a security story you can show a customer**. For an engineer, it is **a reproducible artifact instead of a ticket**.

---

## 🔭 How it works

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
    I --> J[Boss Pitch PDF]
```

**Operating principle:** no nmap, no port sweeps, no blind fuzzing. If the engine cannot fingerprint a supported capability, it stops instead of guessing. Scope is the single host you name.

---

## 🖥️ The CLI

One command. The scope gate is automatic.

```bash
autosec <target>
```

<div align="center">
<img src="screenshots/autosec-run.png" alt="Autosec CLI running a surgical assessment" width="100%">
</div>

<br>

<div align="center">
<img src="screenshots/autosec-help.png" alt="Autosec help menu" width="100%">
</div>

---

## 🚀 Usage

```bash
# the short form: surgical + authorised flags are applied for you
autosec http://127.0.0.1:8081 --source ./dvws-node

# deterministic mode (no external model calls)
autosec 127.0.0.1:8081 --source ./dvws-node --no-ai

# plan only, send nothing
autosec 127.0.0.1:8081 --dry-run

# resume a run from its context directory
autosec --resume .autosec/runs/<id>

# turn any completed run into the executive PDF
autosec report .autosec/runs/<id> --out reports/brief.pdf
```

| Flag | What it does |
|---|---|
| `--source DIR` | Local application source. Enables patch + verify for a real app. |
| `--no-ai` | Deterministic narrative and patch; no external model calls. |
| `--token JWT` | Low-privilege bearer token for BFLA testing. Never persisted. |
| `--other-tenant ID` | Second tenant for BOLA cross-tenant comparison. |
| `--ci` | Exit 1 when a finding is left unverified; 0 when the run is verified. |
| `--dry-run` | Prints the plan; sends nothing. |
| `--resume DIR` | Continues an existing run from its `context.json`. |
| `--report RUN` | Renders the Boss Pitch PDF from a run. |
| `--out FILE` | PDF output path. |

---

## 🧪 Auth testing, backoff and CI

Three things stop a finding from being a one-off demo.

### Low-privilege token → BFLA

```bash
autosec 127.0.0.1:3100 --token <low-priv-jwt> --ci
```

The REST playbook replays protected operations with the supplied token and reports
`rest.bfla` when a viewer reaches admin data. The token is used in memory only — it is
never written to `context.json` or the evidence files.

<div align="center">
<img src="screenshots/auth-ci.png" alt="Low-privilege token reaches an admin endpoint, CI exits 1" width="100%">
</div>

### Cross-tenant token → BOLA

```bash
autosec 127.0.0.1:3200 --token <low-priv-jwt> --other-tenant org_2 --ci
```

The engine reads the tenant claim from the token, reads the token's own tenant as a
baseline, then rebuilds the same operation with the other tenant id. If both answer
200 and the second response carries different data, it reports `rest.bola`
(CWE-639) with both responses in evidence.

```
org_1 -> org_2 | own 200 other 200
{"orgId":"org_2","seats":240,"spend":18200,"plan":"enterprise"}
```

### 429-aware backoff

Every HTTP probe honours `Retry-After` and `RateLimit-Reset`, sleeps, retries with a
cap, then continues the chain instead of collapsing on the first throttle.

<div align="center">
<img src="screenshots/rate-limit.png" alt="429 backoff pauses twice then resumes" width="100%">
</div>

### The CI gate

`--ci` turns the run into a pass/fail signal:

| Run ends… | Exit |
|---|---|
| findings present, not verified (e.g. BFLA detection, no role patch) | **1** |
| findings verified, exploit blocked, happy path preserved | **0** |
| blocked with no finding | 2 |

---

## 🎯 Sample run

Against **DVWS-Node** — a deliberately vulnerable, open-source Node.js lab with REST, GraphQL, SOAP and WebSocket interfaces.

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

| # | Finding | Class | Severity |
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

---

## 📦 What a run produces

```text
.autosec/runs/<timestamp>/
├── context.json                     # shared state: recon → capabilities → plan → findings → verification
└── evidence/
    ├── graphql-introspection.json
    └── graphql-unauth-userSearchByUsername.json
```

Plus, when `--source` is supplied:

- a patched copy under `.autosec/work/…`
- a unified diff for review
- a verification record with every check and its result
- an executive PDF (`autosec report …`)

Agents and reports read **sanitised state**: endpoints, capability flags, finding summaries, evidence hashes. Raw bodies are kept in evidence files, not in the prompt.

---

## 🧠 Playbooks

| Capability | What the engine proves | Typical CWE |
|---|---|---|
| **GraphQL** | Introspection exposure; Query fields that answer without credentials | CWE-200, CWE-306 |
| **REST / OpenAPI** | Spec-declared auth that is not enforced; reflected XSS in documented parameters | CWE-306, CWE-79 |
| **WebSocket** | Anonymous upgrade that receives pushed frames | CWE-306 |

A capability either maps to an allowlisted playbook or the chain stops. There is no “try everything” mode.

---

## 🛡️ Guardrails

- **Authorised by construction** — `--authorized` is mandatory; the wrapper adds it, the engine refuses without it.
- **Single-host scope** — the exact host in `--target`; no ranges, no scans.
- **Bounded requests** — recon is one fingerprint; classification and probes have short timeouts and a request budget.
- **Stops on uncertainty** — “blocked: insufficient fingerprint” is a valid outcome.
- **No production edits** — patches are applied to an isolated copy and verified there.
- **Evidence, not adjectives** — every finding carries a SHA-256; every check carries PASS/FAIL.

> Only test systems you own or have explicit permission to test.

---

## 🎤 The Boss Pitch

The output is not a JSON file. It is a **three-page executive brief**: verdict, business impact, findings, evidence hashes, verification record, and a reproduction command.

<div align="center">

<a href="reports/autosec-boss-pitch.pdf">
<img src="screenshots/boss-pitch-cover.png" alt="Boss Pitch PDF cover — FIXED & VERIFIED" width="620">
</a>

### [📄 Download the Boss Pitch PDF](reports/autosec-boss-pitch.pdf)

</div>

More examples:

- [REST reflected-XSS brief](reports/brief-rest-xss.pdf)
- [WebSocket handshake brief](reports/brief-websocket.pdf)

---

## 🗺️ Roadmap

### Shipped

- [x] GraphQL: introspection + unauthenticated query proof, app-aware patch/verify
- [x] REST: spec-aware auth bypass + bounded parameter fuzzing, HTML-escape patch
- [x] WebSocket: anonymous handshake proof, token-gate patch
- [x] Executive PDF from any run
- [x] One-command CLI with automatic scope gate
- [x] BFLA testing with a supplied low-privilege token
- [x] BOLA cross-tenant comparison with a supplied token and tenant id
- [x] 429-aware pause/resume across every HTTP probe
- [x] CI mode: exit 1 on an unverified finding

### Next

- [ ] BOLA tenant discovery without `--other-tenant`
- [ ] Auto-patch for access-control findings (role/tenant guards)
- [ ] CI artifacts: JUnit / SARIF for pipeline dashboards
- [ ] Authenticated REST workflow testing beyond single requests

---

## 🔒 About this repository

This is a **public showcase**. It contains the story, the briefs and the screenshots.

**The engine source remains private.** `src/`, `bin/`, `test-*`, fixtures, package manifests and runtime state are ignored by [`.gitignore`](.gitignore). The private source tree stays private.

<div align="center">

**Find it. Prove it. Fix it. Prove the fix.**

<sub>Autosec · Exploit AND Fix · authorised testing only</sub>

</div>
