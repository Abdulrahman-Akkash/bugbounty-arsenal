---
name: scope
description: Mandatory authorization pre-flight. Run BEFORE any recon or hunting. Confirms the target is covered by an authorized bug-bounty program or signed engagement, records the in-scope allowlist / out-of-scope deny list / prohibited techniques, and writes targets/<target>/SCOPE.md — the gate every other command checks before touching a host. No scope, no testing. Usage: /scope target.com
---

# /scope — authorization gate

**This is what makes the rest legal.** Not the word "bug bounty" — the *authorization*. `/scope` pins the whole session to assets you are actually allowed to test, and gives `/recon`, `/hunt`, and `/autopilot` an allowlist to check every request against.

> Unauthorized testing is a crime (CFAA, Computer Misuse Act, and equivalents) **regardless of intent or how good the finding is**. A program's published scope — or a signed engagement — is the only thing that authorizes a single packet. Recon surfacing an asset does not authorize touching it.

## Step 1 — establish authorization

Ask the operator (once):

```
question: "What authorizes testing {target}?"
header:   "authorization"
options:
  1. Public bug-bounty program   — list the program platform + URL
  2. Private program / invite     — platform + program handle
  3. Signed engagement / pentest SOW  — client + statement of work on file
  4. None of these
```

**If the answer is 4 (or the operator can't name a program/engagement): STOP.** Do not run `/recon`, do not probe, do not resolve hosts. Say plainly that there is nothing authorizing this target and that testing it would be unauthorized access. End here.

Do **not** prompt for, paste, log, or echo the SOW / engagement-letter text itself — only record *that* authorization exists and its type.

## Step 2 — capture the scope

Pull the scope from the program policy page (or the SOW summary the operator states). Record:

- **In scope** — exact domains, wildcards (`*.target.com`), IP/CIDR ranges, mobile apps, API hosts.
- **Out of scope** — explicitly excluded assets, third-party/hosted services, acquisitions not covered, internal/corp ranges.
- **Prohibited techniques** — per policy. Common bans: DoS / volumetric / stress testing, automated scanning above a rate, social engineering of staff or users, physical, spam/mass email, testing accounts you don't own, data exfiltration/retention (PoC only).
- **Rate limit** — requests/sec the program allows.
- **Special rules** — required test headers/markers, test accounts, disclosure terms.

## Step 3 — write the gate

Write a human-readable `targets/<target>/SCOPE.md` **and** machine allow/deny lists the other commands enforce. (`targets/` is `.gitignore`d — client/program data never leaves the box.)

```bash
TARGET="$1"
mkdir -p "targets/$TARGET"

# allowlist — grep -E patterns, one per line. `(^|\.)target\.com$` matches the apex
# and every subdomain. Edit to match the program's in-scope assets.
cat > "targets/$TARGET/scope-allow.txt" <<'EOF'
# in-scope (grep -E regex; lines starting with # are ignored)
(^|\.)target\.com$
EOF

# denylist — grep -E patterns for explicit out-of-scope; applied after the allowlist
cat > "targets/$TARGET/scope-deny.txt" <<'EOF'
# out-of-scope (grep -E regex)
(^|\.)corp\.target\.com$
^blog\.target\.com$
EOF

cat > "targets/$TARGET/SCOPE.md" <<EOF
# SCOPE — $TARGET
authorized: YES
program: <platform> — <program name / URL>
authorization_type: public-bounty | private-invite | signed-engagement
confirmed: $(date -u +%Y-%m-%dT%H:%MZ)

## Prohibited (per policy)
- [ ] DoS / volumetric / stress testing      (usually BANNED)
- [ ] social engineering of staff or users   (usually BANNED)
- [ ] physical intrusion                      (usually BANNED)
- [ ] automated scanning                      (rate: ___ req/s)
- [ ] testing accounts you do not own
- data handling: PoC only, no exfiltration / retention

## Rate limit
- ___ req/sec
EOF
echo "[+] Scope gate written -> targets/$TARGET/SCOPE.md"
```

## Step 4 — how the gate is enforced (tools, not a script)

No bespoke program. `grep` and the recon tools' own flags enforce scope straight from the files above — deny applied after allow:

```bash
# filter any host list to in-scope
grep -E -f targets/$TARGET/scope-allow.txt hosts.txt \
  | grep -E -v -f targets/$TARGET/scope-deny.txt
```

- `/recon` applies exactly this to the subdomain list in Step 1, so `live-hosts.txt` is in-scope by construction and everything downstream inherits it.
- Crawlers/scanners stay in bounds with their native flags: katana `-fs rdn` (or `-cs <regex>` / `-cos <regex>`), gau `--subs`, subfinder `-d`.
- Guard a one-off request inline: `grep -qE -f targets/$TARGET/scope-allow.txt <<<"$host" && curl ... "$host" || echo "SKIP: $host"`.

## Contract with the rest of the arsenal

- `/recon` Step 0 refuses to run unless `targets/<target>/SCOPE.md` says `authorized: YES`, then `grep -E -f` filters the subdomain list so out-of-scope hosts never reach httpx / nuclei.
- `/hunt` and `/autopilot` test only what is in `live-hosts.txt` / the master map's Hunt Plan — already scope-filtered. Out-of-scope assets sit on the Kill list, never probed.
- If scope is unknown mid-session, testing pauses here — it does not "try anyway."

## Privacy

`targets/<target>/` is git-ignored. Never commit it. Never store SOW/engagement text or credentials — only the asset lists and policy flags. At most, `SCOPE.md` says authorization exists and its type.
