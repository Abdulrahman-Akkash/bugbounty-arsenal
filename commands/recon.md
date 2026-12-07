---
name: recon
description: MASTER recon orchestrator. Maps the entire attack surface of a target (subdomains, live hosts, tech/WAF fingerprint, URLs, params, APIs, secrets, subdomain takeover, DNS/TLS, nuclei) and consolidates everything into ONE ranked master map — recon/<target>/ATTACK_SURFACE.md — with a per-endpoint Hunt Plan (weighted P1/P2/Kill + the exact hunt-* skill to run) that drives /hunt, /surface and /chain. Usage: /recon target.com
---

# /recon — the master map

Recon is the **source of truth** for a target. Every other command reads what recon produces:

```
/recon  ──writes──▶  recon/<target>/ATTACK_SURFACE.md   ◀──reads──  /hunt  /surface  /chain  /autopilot
         (map everything)        (the master map)                  (hunt the ranked plan)
```

The job of `/recon` is not just to collect — it is to **map everything into one ranked plan** so hunting is directed, not random. The deliverable is `ATTACK_SURFACE.md`: a consolidated catalog + a **Hunt Plan** that says, per endpoint, *what to test, why it ranks where it does, and which `hunt-*` skill to run.*

## What This Does

1. Enumerates subdomains (Chaos API + subfinder + assetfinder)
2. Resolves DNS and finds live hosts (dnsx + httpx with status/title/tech)
3. Crawls URLs (katana deep crawl + waybackurls + gau historical)
4. Classifies URLs by bug class (gf patterns)
5. Runs nuclei for known CVEs and misconfigs
6. Scans JS for secrets
7. Checks subdomain takeover + DNS/TLS hygiene
8. **Fingerprints every live host** (tech / framework / WAF / identity fabric)
9. **Consolidates all of the above into the master map** `ATTACK_SURFACE.md`
10. **Ranks the surface into a Hunt Plan** (weighted P1/P2/Kill, each item routed to a `hunt-*` skill) via the `recon-ranker` agent

## Usage

```
/recon target.com
```

Or with specific focus:
```
/recon target.com --focus api
/recon target.com --focus auth
/recon target.com --fast     (skip historical URLs)
```

## Steps

### Step 0: Scope Gate (mandatory — do not skip)

Recon is the first thing that touches the target, so authorization is enforced **here**, before a single DNS query. Require the scope file from `/scope`:

```bash
TARGET="$1"
# authorization guard — one grep, no custom tooling. /scope must have marked this target authorized.
if ! grep -qi '^authorized:[[:space:]]*YES' "targets/$TARGET/SCOPE.md" 2>/dev/null; then
  echo "[STOP] No authorized scope for $TARGET. Run /scope $TARGET first."
  echo "        Enumerating a target with no program/engagement is unauthorized access — not recon."
  exit 1
fi
echo "[+] Scope confirmed for $TARGET — enumerating in-scope assets only."
```

Scope is enforced with the recon tools themselves — `grep -E -f` against the allow/deny pattern files `/scope` wrote (Step 1), and each tool's native scope flag (katana `-fs rdn`, gau/subfinder `-d`/`--subs`). No bespoke script. Out-of-scope hosts never make it into `live-hosts.txt`, so nothing downstream probes them.

### Step 1: Subdomain Enumeration

```bash
TARGET="$1"
mkdir -p recon/$TARGET

# Chaos API (ProjectDiscovery — most comprehensive)
curl -s "https://dns.projectdiscovery.io/dns/$TARGET/subdomains" \
  -H "Authorization: $CHAOS_API_KEY" \
  | jq -r '.[]' > recon/$TARGET/subdomains.txt

# subfinder + assetfinder
subfinder -d $TARGET -silent | anew recon/$TARGET/subdomains.txt
assetfinder --subs-only $TARGET | anew recon/$TARGET/subdomains.txt

# keep only in-scope assets — plain grep against the patterns /scope wrote (deny wins over allow)
[ -s targets/$TARGET/scope-allow.txt ] && grep -E -f targets/$TARGET/scope-allow.txt recon/$TARGET/subdomains.txt > recon/$TARGET/.s && mv recon/$TARGET/.s recon/$TARGET/subdomains.txt
[ -s targets/$TARGET/scope-deny.txt ]  && grep -E -v -f targets/$TARGET/scope-deny.txt  recon/$TARGET/subdomains.txt > recon/$TARGET/.s && mv recon/$TARGET/.s recon/$TARGET/subdomains.txt

echo "[+] In-scope subdomains: $(wc -l < recon/$TARGET/subdomains.txt)"
```

### Step 2: Live Host Discovery

```bash
# DNS resolve + HTTP probe with tech detection (subdomains.txt is already scope-filtered)
cat recon/$TARGET/subdomains.txt \
  | dnsx -silent \
  | httpx -silent -status-code -title -tech-detect \
  | tee recon/$TARGET/live-hosts.txt

echo "[+] Live hosts (in scope): $(wc -l < recon/$TARGET/live-hosts.txt)"
```

### Step 3: URL Crawl

```bash
# Active crawl — katana's own scope flag (-fs rdn) keeps the crawl on the target's root domain
cat recon/$TARGET/live-hosts.txt | awk '{print $1}' \
  | katana -d 3 -jc -kf all -fs rdn -silent \
  | anew recon/$TARGET/urls.txt

# Historical URLs
echo $TARGET | waybackurls | anew recon/$TARGET/urls.txt
gau $TARGET --subs | anew recon/$TARGET/urls.txt

echo "[+] Total URLs: $(wc -l < recon/$TARGET/urls.txt)"
```

### Step 4: Classify URLs

```bash
# Bug class classification — gf patterns
cat recon/$TARGET/urls.txt | gf xss       > recon/$TARGET/xss-candidates.txt
cat recon/$TARGET/urls.txt | gf ssrf      > recon/$TARGET/ssrf-candidates.txt
cat recon/$TARGET/urls.txt | gf idor      > recon/$TARGET/idor-candidates.txt
cat recon/$TARGET/urls.txt | gf sqli      > recon/$TARGET/sqli-candidates.txt
cat recon/$TARGET/urls.txt | gf redirect  > recon/$TARGET/redirect-candidates.txt
cat recon/$TARGET/urls.txt | gf lfi       > recon/$TARGET/lfi-candidates.txt
cat recon/$TARGET/urls.txt | gf rce       > recon/$TARGET/rce-candidates.txt
cat recon/$TARGET/urls.txt | gf ssti      > recon/$TARGET/ssti-candidates.txt
cat recon/$TARGET/urls.txt | gf interestingparams > recon/$TARGET/interesting-candidates.txt

# Open redirect params (extra patterns not in gf)
grep -E "(\?|&)(redirect|next|return|dest|destination|go|forward|target|redir|url|continue|returnTo|returnUrl|callback|out|link)=" \
  recon/$TARGET/urls.txt | anew recon/$TARGET/redirect-candidates.txt

# CORS check candidates
grep -E "(\?|&)(callback|jsonp|cb|_callback)=" recon/$TARGET/urls.txt \
  > recon/$TARGET/cors-jsonp-candidates.txt

# Host header / password reset candidates
cat recon/$TARGET/urls.txt | grep -E "/(forgot|reset|password|recovery)" \
  > recon/$TARGET/host-header-candidates.txt

# File upload candidates
cat recon/$TARGET/urls.txt | grep -E "/(upload|import|attach|file|document|image|avatar|profile)" \
  > recon/$TARGET/upload-candidates.txt

# API endpoints
cat recon/$TARGET/urls.txt | grep -E "/api/|/v1/|/v2/|/v3/|/graphql|/rest/|/gql" \
  > recon/$TARGET/api-endpoints.txt

# Auth/session endpoints
cat recon/$TARGET/urls.txt | grep -E "/(login|logout|signin|signup|register|auth|oauth|sso|token|session)" \
  > recon/$TARGET/auth-endpoints.txt

# Admin panels
cat recon/$TARGET/live-hosts.txt | awk '{print $1}' | while read host; do
  for path in /admin /admin/ /dashboard /wp-admin /jenkins /grafana /kibana /phpmyadmin /adminer; do
    STATUS=$(curl -s -o /dev/null -w "%{http_code}" --max-time 5 "$host$path")
    [ "$STATUS" != "404" ] && [ "$STATUS" != "000" ] && echo "$STATUS $host$path"
  done
done > recon/$TARGET/admin-panels.txt

echo "[+] IDOR candidates:    $(wc -l < recon/$TARGET/idor-candidates.txt)"
echo "[+] SSRF candidates:    $(wc -l < recon/$TARGET/ssrf-candidates.txt)"
echo "[+] LFI candidates:     $(wc -l < recon/$TARGET/lfi-candidates.txt)"
echo "[+] Redirect candidates:$(wc -l < recon/$TARGET/redirect-candidates.txt)"
echo "[+] Upload candidates:  $(wc -l < recon/$TARGET/upload-candidates.txt)"
echo "[+] API endpoints:      $(wc -l < recon/$TARGET/api-endpoints.txt)"
echo "[+] Auth endpoints:     $(wc -l < recon/$TARGET/auth-endpoints.txt)"
echo "[+] Admin panels found: $(wc -l < recon/$TARGET/admin-panels.txt)"
```

### Step 5: Nuclei Scan

```bash
# Full severity scan
nuclei -l recon/$TARGET/live-hosts.txt \
  -t ~/nuclei-templates/ \
  -severity critical,high,medium \
  -o recon/$TARGET/nuclei.txt

# Focused CVE scan (critical/high CVEs only)
nuclei -l recon/$TARGET/live-hosts.txt \
  -t ~/nuclei-templates/cves/ \
  -severity critical,high \
  -o recon/$TARGET/nuclei-cves.txt

# Misconfiguration scan
nuclei -l recon/$TARGET/live-hosts.txt \
  -t ~/nuclei-templates/misconfiguration/ \
  -o recon/$TARGET/nuclei-misconfig.txt

# Exposed panels/services
nuclei -l recon/$TARGET/live-hosts.txt \
  -t ~/nuclei-templates/exposed-panels/ \
  -t ~/nuclei-templates/exposed-services/ \
  -o recon/$TARGET/nuclei-exposed.txt

echo "[+] Nuclei findings:      $(wc -l < recon/$TARGET/nuclei.txt)"
echo "[+] CVE findings:         $(wc -l < recon/$TARGET/nuclei-cves.txt)"
echo "[+] Misconfig findings:   $(wc -l < recon/$TARGET/nuclei-misconfig.txt)"
echo "[+] Exposed panel/svc:    $(wc -l < recon/$TARGET/nuclei-exposed.txt)"
```

### Step 6: JS Secret Scan

```bash
# Download and scan JS files for secrets
cat recon/$TARGET/urls.txt | grep "\.js$" | head -200 | \
  xargs -I{} curl -s "{}" | \
  grep -oE "(api_key|apikey|secret|password|token|access_key|aws_access|private_key|client_secret)['\"]?\s*[:=]\s*['\"]?[A-Za-z0-9+/=_\-]{10,}" \
  > recon/$TARGET/js-secrets.txt

# trufflehog on JS files
cat recon/$TARGET/urls.txt | grep "\.js$" | head -100 | while read jsurl; do
  trufflehog filesystem --json <(curl -s "$jsurl") 2>/dev/null
done >> recon/$TARGET/trufflehog-js.txt

# secretfinder
cat recon/$TARGET/urls.txt | grep "\.js$" | head -50 | while read jsurl; do
  python3 ~/tools/SecretFinder/SecretFinder.py -i "$jsurl" -o cli 2>/dev/null
done > recon/$TARGET/secretfinder.txt

echo "[+] Potential JS secrets: $(wc -l < recon/$TARGET/js-secrets.txt)"
```

### Step 7: Subdomain Takeover Check

```bash
# subzy for subdomain takeover
subzy run --targets recon/$TARGET/subdomains.txt \
  --output recon/$TARGET/subzy.txt

echo "[+] Takeover candidates: $(grep -i "VULNERABLE\|takeover" recon/$TARGET/subzy.txt | wc -l)"
```

### Step 8: Source Leak Quick Wins (30 seconds, often Critical)

```bash
# Check highest-value forgotten files — run before any crawling
for PATH in "/.env" "/.env.production" "/.env.local" "/.git/HEAD" \
            "/swagger.json" "/api/swagger.json" "/openapi.json" "/api-docs" \
            "/v1/swagger.json" "/v2/swagger.json" "/api/v1/swagger.json" \
            "/.git/config" "/package.json" "/composer.json" \
            "/actuator" "/actuator/env" "/actuator/heapdump" \
            "/telescope" "/horizon" "/laravel-filemanager" \
            "/build-info.json" "/info.json" "/version.json" \
            "/.DS_Store" "/crossdomain.xml" "/clientaccesspolicy.xml"; do
  STATUS=$(curl -s -o /tmp/sl_recon -w "%{http_code}" --max-time 5 "https://$TARGET$PATH" 2>/dev/null)
  if [ "$STATUS" = "200" ]; then
    SIZE=$(wc -c < /tmp/sl_recon)
    echo "[+] HIT $STATUS ($SIZE bytes): https://$TARGET$PATH"
  fi
done > recon/$TARGET/source-leaks.txt 2>&1
cat recon/$TARGET/source-leaks.txt

# Check source maps on main JS bundles
BUILD_ID=$(curl -s "https://$TARGET/" 2>/dev/null | grep -oP '"buildId":"\K[^"]+')
[ -n "$BUILD_ID" ] && echo "[+] Next.js Build ID: $BUILD_ID" | tee -a recon/$TARGET/source-leaks.txt

# Grab main JS and check for sourceMappingURL
curl -s "https://$TARGET/" | grep -oP 'src="(/[^"]*\.js)"' | while read js; do
  MAP=$(curl -s "https://$TARGET${js}" 2>/dev/null | tail -1 | grep -oP 'sourceMappingURL=\K\S+')
  [ -n "$MAP" ] && echo "[+] Source map: $TARGET${js}.map" | tee -a recon/$TARGET/source-leaks.txt
done
```

### Step 9: DNS & TLS Quick Checks

```bash
# SPF / DMARC check (email spoofing potential)
dig TXT $TARGET +short | grep "v=spf1" | tee recon/$TARGET/spf.txt
dig TXT _dmarc.$TARGET +short | tee recon/$TARGET/dmarc.txt
[ -z "$(cat recon/$TARGET/dmarc.txt)" ] && echo "[!] MISSING DMARC: $TARGET" | tee -a recon/$TARGET/dns-issues.txt
grep -q "+all" recon/$TARGET/spf.txt && echo "[CRITICAL] SPF allows +all — email spoofing!" | tee -a recon/$TARGET/dns-issues.txt
grep -q "p=none" recon/$TARGET/dmarc.txt && echo "[HIGH] DMARC p=none — no enforcement" | tee -a recon/$TARGET/dns-issues.txt

# Zone transfer attempt
for NS in $(dig NS $TARGET +short 2>/dev/null); do
  AXFR=$(dig AXFR $TARGET @$NS 2>/dev/null | grep -v "^;" | grep -v "^$")
  [ -n "$AXFR" ] && echo "[CRITICAL] AXFR SUCCESS via $NS" | tee recon/$TARGET/axfr.txt && echo "$AXFR" >> recon/$TARGET/axfr.txt
done

# HSTS check on main domain
HSTS=$(curl -sI "https://$TARGET/" | grep -i "strict-transport-security")
[ -z "$HSTS" ] && echo "[!] MISSING HSTS: $TARGET" | tee -a recon/$TARGET/dns-issues.txt

echo "[+] DNS/TLS issues: $(wc -l < recon/$TARGET/dns-issues.txt 2>/dev/null || echo 0)"
```

### Step 10: Fingerprint Every Live Host (tech / framework / WAF / identity)

The Hunt Plan routes each host to a `hunt-*` skill based on its stack. Fingerprint **every** live host — follow redirects (`-L`), because identity/CDN signals (`login.microsoftonline.com`, `okta`, WAF banners) often sit behind a 30x — and pull body markers, not just headers.

```bash
: > recon/$TARGET/fingerprint.txt
HOSTS=$(awk '{print $1}' recon/$TARGET/live-hosts.txt 2>/dev/null); [ -z "$HOSTS" ] && HOSTS="https://$TARGET"
for H in $HOSTS; do
  echo "=== $H ===" >> recon/$TARGET/fingerprint.txt
  curl --max-time 30 --connect-timeout 10 -sSL -D - -o /tmp/fp_body "$H" 2>/dev/null | tr -d '\r' \
    | grep -iE "^(server|x-powered-by|via|cf-ray|x-amz|x-azure|set-cookie|www-authenticate|location):" >> recon/$TARGET/fingerprint.txt
  grep -aoE '__NEXT_DATA__|/_next/|VIEWSTATE|rO0[AB]|laravel_session|Ignition|Telescope|Whitelabel|/actuator|application/grpc|socket\.io|swagger|\.js\.map|wp-content|Drupal|okta|auth0|login\.microsoftonline\.com' \
    /tmp/fp_body 2>/dev/null | sort -u >> recon/$TARGET/fingerprint.txt
done
rm -f /tmp/fp_body
echo "[+] Fingerprinted $(echo "$HOSTS" | wc -w) host(s) -> recon/$TARGET/fingerprint.txt"
```

### Step 11: Consolidate Into the Master Map (ATTACK_SURFACE.md)

This is the point of `/recon`. Invoke the **`recon-ranker`** agent to read every file in `recon/$TARGET/` and the target's hunt memory, then write the single authoritative master map:

```
recon/<target>/ATTACK_SURFACE.md
```

The agent produces:
1. **Executive summary** — tech stack, immediate risks, one-line verdict.
2. **Host & tech matrix** — each live host with status/title/tech/WAF/identity fabric (from `fingerprint.txt`).
3. **Surface catalog** — every bug-class candidate file summarized (count + top entries): IDOR, SSRF, XSS, SQLi, LFI, RCE, SSTI, redirect, CORS, host-header, upload, API, auth, admin panels.
4. **Automated findings** — nuclei (by severity), JS secrets, subdomain takeover, DNS/TLS issues, source leaks.
5. **HUNT PLAN** — the ranked kill-list. Each entry carries: `endpoint/host · signal · weighted score · hunt-* skill · suggested first move`. Ordered **P1 (start here) → P2 → Kill list (skip)**.
6. **Memory cross-ref** — patterns from same-tech targets, endpoints already tested.

Run it:

```
Use the recon-ranker agent on recon/<target>/ to generate recon/<target>/ATTACK_SURFACE.md
```

`recon-ranker` scores with the weighted model (RCE path 10 · SSRF→IMDS 9 · no-auth 8 · brute-force surface 7 · data value 6 · short chain 5 · email leak 4 · super-admin 3) and routes each item to a skill using the hunt-dispatch signal table. **Single-vector exploitation outranks any multi-step chain.**

## Output

After running, `recon/<target>/` contains the raw layers **and** the master map that ties them together:

```
★ ATTACK_SURFACE.md          # THE MASTER MAP — catalog + ranked Hunt Plan. Read this first.

subdomains.txt               # All discovered subdomains
live-hosts.txt               # Live hosts with status/title/tech
fingerprint.txt              # Per-host tech / framework / WAF / identity signals
urls.txt                     # All crawled URLs

# Classified attack surface:
idor-candidates.txt  ssrf-candidates.txt  xss-candidates.txt  sqli-candidates.txt
lfi-candidates.txt   rce-candidates.txt   ssti-candidates.txt redirect-candidates.txt
cors-jsonp-candidates.txt    host-header-candidates.txt       upload-candidates.txt
interesting-candidates.txt   api-endpoints.txt  auth-endpoints.txt  admin-panels.txt

# Automated findings:
nuclei.txt  nuclei-cves.txt  nuclei-misconfig.txt  nuclei-exposed.txt
js-secrets.txt  trufflehog-js.txt  secretfinder.txt  subzy.txt
source-leaks.txt  spf.txt  dmarc.txt  dns-issues.txt  axfr.txt
```

## What to Do Next

**Open `recon/<target>/ATTACK_SURFACE.md` — it is the plan.** Then:

1. `/surface target.com` — re-rank / refresh the Hunt Plan (re-runs recon-ranker over cached data + memory).
2. `/hunt target.com` — hunt executes the Hunt Plan top-down: each P1 item already names the `hunt-*` skill and first move.
3. `/chain` — when a finding lands, check the map for an A→B combination to raise severity.
4. `/autopilot target.com` — run the whole loop (recon → map → hunt → validate) hands-off.

## 5-Minute Rule

If the master map comes back with:
- All hosts 403 / static, no interesting params, no API endpoints
- nuclei 0 medium/high, no source leaks, no takeover
- Hunt Plan P1 list empty

**→ Move on to a different target.**
