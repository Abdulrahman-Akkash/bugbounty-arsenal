---
name: surface
description: View / refresh the master map's Hunt Plan for a target. Reads recon/<target>/ATTACK_SURFACE.md produced by /recon; re-runs the recon-ranker agent over cached recon + hunt memory to re-rank. Usage: /surface target.com
---

# /surface

View (and refresh) the prioritized Hunt Plan from the master map — `recon/<target>/ATTACK_SURFACE.md`. `/surface` is the read/re-rank view; `/recon` is what builds the map in the first place.

## What This Does

1. Reads the master map `recon/<target>/ATTACK_SURFACE.md` if it exists.
2. Re-invokes the `recon-ranker` agent over cached `recon/<target>/` output + hunt memory to refresh the ranking (new memory, re-scored P1/P2, endpoints marked tested).
3. Writes the refreshed map back to `recon/<target>/ATTACK_SURFACE.md`.
4. Prints the Hunt Plan: P1 (start here), P2 (after P1), and Kill List (skip).

If `ATTACK_SURFACE.md` is missing but raw `recon/<target>/` data exists, it builds the map from scratch (same as `/recon` step 11). If there is no recon data at all, it prompts you to run `/recon` first.

## Usage

```
/surface target.com
```

## Prerequisites

Run `/recon target.com` first. If no recon data exists, you'll be prompted to run recon.

## Output

```
ATTACK SURFACE: target.com
═══════════════════════════════════════

Priority 1 (start here):
1. api.target.com/v2/users/{id} — IDOR candidate
   Tech: Express + PostgreSQL | First seen 12 days ago
   Suggested: numeric ID swap on GET/PUT/DELETE

2. api.target.com/graphql — introspection enabled, 47 mutations
   Suggested: field-level auth check on sensitive mutations

Priority 2 (after P1):
1. cdn.target.com:8443/upload — file upload endpoint
   Suggested: extension bypass, magic bytes

Kill List (skip):
- static.target.com — CDN only
- docs.target.com — third-party hosted

Memory:
- Pattern from alpha.com (same tech): auth bypass via method override ($800)
- 3 endpoints tested in previous session, 5 remain
```
