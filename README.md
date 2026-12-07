# 🎯 bugbounty-arsenal

A portable **Claude Code plugin** that carries my entire offensive bug-bounty workflow — slash-command orchestration, a full recon pipeline, and **348 offensive security skills** — to any machine with two commands.

> ⚠️ **Authorized testing only.** Everything here is for bug-bounty programs, engagements with a signed scope, CTFs, and labs you own. Only test targets you have explicit permission to test.

---

## Install

On **any** machine with Claude Code:

```
/plugin marketplace add Abdulrahman-Akkash/bugbounty-arsenal
```

```
/plugin install bugbounty-arsenal@bugbounty-arsenal
```

That's it — the 14 commands and 348 skills are now available everywhere you run Claude Code (CLI, desktop app, web).

### Update

```
/plugin marketplace update bugbounty-arsenal
```

### Uninstall

```
/plugin uninstall bugbounty-arsenal@bugbounty-arsenal
```

---

## What's inside

### Commands (15)

| Command | What it does |
|---|---|
| `/scope` | **Run this first.** Authorization pre-flight — confirms the target is in an authorized program/engagement, records the in-scope allowlist + prohibited techniques to `targets/<target>/SCOPE.md`, and gates every later request. No scope, no testing. |
| `/recon` | **The master.** Maps the whole attack surface (subdomains → live hosts → crawl → `gf` classify → nuclei → JS secrets → takeover → DNS/TLS → per-host fingerprint) and consolidates it into one ranked map: `recon/<target>/ATTACK_SURFACE.md` with a per-endpoint **Hunt Plan**. |
| `/hunt` | Executes the master map's Hunt Plan top-down. Two-track dispatcher — Red Team vs WAPT — loads the `hunt-*` skill each P1 item names. |
| `/surface` | View / refresh the master map's Hunt Plan (re-runs `recon-ranker` over cached recon + memory). P1 / P2 / Kill list. |
| `/autopilot` | Autonomous loop: scope → recon → **map** → hunt → validate. |
| `/chain` | Build an exploit chain — given bug A, find B/C to combine for higher severity. |
| `/triage` | Quick 7-Question Gate on a finding before you write it up. |
| `/validate` | Full validation — 7-Question Gate + 4-gate checklist. Kills weak findings. |
| `/report` | Submission-ready report (HackerOne / Bugcrowd / Intigriti / Immunefi formats). |
| `/intel` | On-demand intel for a target — CVEs, disclosed reports, new features. |
| `/token-scan` | Meme-coin / token security scan (rug-pull vectors, honeypot, mint). |
| `/web3-audit` | Smart-contract audit against a 10 bug-class checklist. |
| `/remember` | Log a finding or a winning pattern to hunt memory. |
| `/pickup` | Resume a previous hunt — history, untested endpoints, memory. |
| `/memory-gc` | Inspect / rotate the hunt-memory JSONL files. |

### Skills (348 offensive)

Curated from my local library — the offensive set only (detection, forensics, SOC, and compliance skills were deliberately excluded).

| Family | Count | Covers |
|---|---|---|
| `hunt-*` | 61 | Per-vuln-class hunting playbooks (IDOR, SSRF, XSS, SQLi, SSTI, GraphQL, OAuth, SAML, framework-specific…). |
| `exploiting-*` | 34 | Concrete exploitation (deserialization, prototype pollution, request smuggling, ADCS, Kerberoasting, Zerologon…). |
| `performing-*` | 96 | Pentests & assessments (web app, API, mobile, cloud, AD, k8s, wireless, IoT, OT). |
| `testing-*` | 23 | OWASP-style testing (access control, JWT, XXE, CORS, business logic, prompt injection…). |
| `conducting-*` | 15 | Full engagements (internal/external network, social engineering, red team, MITM). |
| recon / OSINT | 22 | Subdomain/vhost/ASN enum, OSINT, source-leak & secret hunting, visual recon. |
| other named | 97 | Named chains & tools — `web3-audit`, `jwt-attack`, `okta-attack`, `wordpress-*`, C2 (Sliver/Havoc), `reverse-engineer-anything`, and more. |

### Agent

`recon-ranker` (`agents/recon-ranker.md`) — reads everything in `recon/<target>/` + hunt memory, scores the surface with the weighted model (RCE 10 · SSRF→IMDS 9 · no-auth 8 · brute 7 · data 6 · short-chain 5 · email 4 · super-admin 3), routes each item to a `hunt-*` skill, and writes the master map. Invoked by `/recon`, `/surface`, `/autopilot`.

### Recon pipeline script

`scripts/hunt.sh` — standalone recon driver used by `/recon` and `/autopilot`.

---

## Recon is the master

Recon is the source of truth. It maps everything into one ranked plan so hunting is directed, not random:

```
/recon target.com
   │  enumerate · probe · crawl · classify · nuclei · secrets · takeover · fingerprint
   ▼
recon/target.com/ATTACK_SURFACE.md   ◀── the master map ──┐
   │  exec summary · host+tech matrix · surface catalog    │ /surface  (refresh / re-rank)
   │  automated findings · HUNT PLAN (P1/P2/Kill)           │ /chain    (A→B from the map)
   ▼                                                        │ /autopilot
/hunt target.com   ── hunts the Hunt Plan top-down ─────────┘
   each P1 item already says: endpoint · signal · score · which hunt-* skill · first move
```

The Hunt Plan is authoritative for **where** to hunt; `/hunt`'s mode (Red Team vs WAPT) decides **how**; the `hunt-*` skills decide the probes. No map → run `/recon` first.

---

## Requirements

The commands orchestrate Claude; the **recon pipeline shells out to standard tooling** that must be on `PATH`. Install what you use:

- **Recon:** `subfinder`, `assetfinder`, `dnsx`, `httpx`, `katana`, `waybackurls`, `gau`, `gf`, `anew`
- **Scanning:** `nuclei` (+ `nuclei-templates`), `subzy`, `nmap`, `nikto`
- **Secrets:** `trufflehog`, [`SecretFinder`](https://github.com/m4ll0k/SecretFinder)
- **Misc:** `jq`, `dig`, `curl`

Optional API key for richer subdomains (ProjectDiscovery Chaos):

```bash
export CHAOS_API_KEY="your-key"
```

> One-shot installer for the ProjectDiscovery tools: `go install` each, or use `pdtm`. On Windows, run the pipeline from WSL2 / Git Bash.

### Optional: `rea` reverse-engineering MCP server

Not bundled (its paths are machine-specific). For binary/mobile/firmware targets, see [`mcp.example.json`](mcp.example.json) — install the `rea-agents` npm package, fill in the Ghidra / JDK / module paths, and drop the block into a `.mcp.json`.

---

## Authorization — read this

This is offensive tooling. It is legal to use **only** against targets you are authorized to test: assets explicitly in-scope on a bug-bounty program you're enrolled in, or covered by a signed engagement/SOW. "It's bug bounty" is not authorization — the program's published scope is. Unauthorized testing violates the CFAA, the Computer Misuse Act, and equivalents regardless of intent.

`/scope` enforces this: it refuses to proceed without a named program/engagement and writes an allowlist that `/recon`, `/hunt`, and `/autopilot` check before every request. Start every target with `/scope target.com`.

---

## Layout

```
bugbounty-arsenal/
├── .claude-plugin/
│   ├── plugin.json         # plugin manifest
│   └── marketplace.json    # marketplace entry (source: "./")
├── commands/               # 15 slash commands (start with /scope)
├── agents/
│   └── recon-ranker.md     # builds the master map (ATTACK_SURFACE.md)
├── skills/                 # 348 offensive skills (each a dir with SKILL.md)
├── scripts/
│   └── hunt.sh             # recon pipeline driver
├── mcp.example.json        # optional rea MCP template
├── .gitignore              # ignores targets/, recon/, creds
├── LICENSE
└── README.md
```

---

*Packaged for portability with Claude Code.*
