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

# allowlist — one host or wildcard pattern per line (shell glob form)
cat > "targets/$TARGET/scope-allow.txt" <<'EOF'
# in-scope assets (edit to match the program)
target.com
*.target.com
api.target.com
EOF

# denylist — explicit out-of-scope, checked first
cat > "targets/$TARGET/scope-deny.txt" <<'EOF'
# out-of-scope / excluded
*.corp.target.com
blog.target.com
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

## Step 4 — the gate function

Every command that touches a host sources this. Deny wins over allow; unmatched hosts are **out of scope by default**.

```bash
in_scope() {   # usage: in_scope api.target.com
  h="$1"; T="${TARGET:?run /scope first}"
  [ -f "targets/$T/scope-allow.txt" ] || { echo "NO SCOPE FILE — run /scope $T"; return 2; }
  # deny first
  while read -r p; do case "$p" in ''|'#'*) continue;; esac; case "$h" in $p) return 1;; esac; done < "targets/$T/scope-deny.txt" 2>/dev/null
  # then allow
  while read -r p; do case "$p" in ''|'#'*) continue;; esac; case "$h" in $p) return 0;; esac; done < "targets/$T/scope-allow.txt"
  return 1   # default: out of scope
}
# example: in_scope "$host" && curl ... "$host" || echo "SKIP (out of scope): $host"
```

## Contract with the rest of the arsenal

- `/recon` runs its **Step 0 scope gate** — refuses to enumerate/probe unless `targets/<target>/SCOPE.md` exists with `authorized: YES`, and filters discovered hosts through `in_scope` before any request.
- `/hunt` and `/autopilot` check `in_scope` before every HTTP touch; out-of-scope hosts go to the Kill list, never tested.
- If scope is unknown mid-session, testing pauses here — it does not "try anyway."

## Privacy

`targets/<target>/` is git-ignored. Never commit it. Never store SOW/engagement text or credentials — only the asset lists and policy flags. At most, `SCOPE.md` says authorization exists and its type.
