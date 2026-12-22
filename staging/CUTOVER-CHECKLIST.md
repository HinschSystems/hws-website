# STG-02 — Production Cutover Checklist (PREPARED ONLY — do not execute under STG-02)

Execution requires founder decisions D-A, D-C, D-F and a separate release authorization. Any **HOLD** item failing stops the cutover; do not improvise around a failed gate.

## Gate 0 — Custody and decisions (all must be YES before scheduling)

- [ ] **D-A resolved:** the Cloudflare account holding the `hinschsystems.com` zone and registration is identified (registrar: Cloudflare, Inc.; domain expires 2027-08-07) and the production Worker will live in that same account. *A Worker Custom Domain cannot attach to a zone in a different account.*
- [ ] **D-C resolved:** legacy-route plan approved (`/capabilities` 308 → `/#capabilities`; `/company`, `/where-we-start` 308 → `/`; `/first-fix` retained unchanged).
- [ ] **D-B resolved or explicitly deferred with the page carried verbatim:** `/first-fix` conversion-credit language disposition.
- [ ] **D-F resolved:** release mechanism authorized (Workers Builds connection and/or manual gated deploy) and production Worker creation approved.
- [ ] PR #1 / STG-02 candidate reviewed and accepted by founder or authorized independent reviewer; release tag cut from the accepted commit.

## Gate 1 — Pre-cutover inventory (read-only, same day)

- [ ] Export/screenshot the full zone DNS record set from the zone-holding account; store privately.
- [ ] Record current values: apex A `216.150.1.1`; www CNAME `e3dae794fbea10df.vercel-dns-016.com`; MX (Google), SPF, `google._domainkey` DKIM, `_dmarc` (`p=quarantine`), both google-site-verification TXTs.
- [ ] Confirm the Vercel project is intact and serving (www returns `Server: Vercel`, Content-Length matches repo `index.html`), and will be **retained unchanged** for the whole verification window (minimum 7 days post-cutover). Vercel is not cancelled under any STG-02 authority.
- [ ] Verify the release bundle: per-file SHA-256 manifest matches `public-production/` at the release tag; confirm the bundle contains **no** noindex header/meta, no preview labels, and a byte-identical `first-fix.html` (SHA-256 `9ec4be9ebff5fd71a3dd20a7eaec2e3c0f06fbee641ad16df576e979aa0aa991` at STG-02 preparation; re-verify at release).

## Gate 2 — Production Worker creation (zone account)

- [ ] Create Worker `hws-website-production` from `wrangler.production.jsonc` (workers_dev disabled, no routes yet); deploy the release bundle; record the version ID.
- [ ] Smoke-test the `workers.dev`-equivalent internal URL is **not** public (workers_dev false); test via the version/preview URL inside the dashboard only.

## Gate 3 — Domain attach and DNS (the only DNS-touching step)

- [ ] Attach custom domain `www.hinschsystems.com` to the production Worker. Cloudflare will replace the existing www CNAME (currently pointing at Vercel) with its own proxied record — expect and accept **only** that change.
- [ ] Attach apex `hinschsystems.com`. Cloudflare flattens/replaces the apex A record (`216.150.1.1`) for the Worker route — expect and accept **only** that change. Verify the current apex→www 308 behaviour is preserved or replaced by an explicit redirect rule so both hosts land on the canonical host (www) over HTTPS.
- [ ] **Invariance check (HOLD if different):** re-read MX, SPF, DKIM, DMARC and verification TXT records and diff against Gate 1. Any mail-record change = stop and roll back.
- [ ] Confirm TLS: edge certificate issued for apex + www, HTTPS 200 on both, HSTS header present (`max-age=63072000`), HTTP → HTTPS upgrade working.

## Gate 4 — Post-cutover verification (same checks as staging, on production)

- [ ] `/` 200, correct title/canonical/OG; **no** noindex anywhere (response headers, meta, robots.txt allows all; sitemap.xml 200 and lists `/` and `/first-fix`).
- [ ] `/first-fix` 200 and byte-identical; LeadConnector embed present in served HTML (do **not** submit the form; a live submission test is a separate authorization).
- [ ] `/capabilities`, `/company`, `/where-we-start` return **308** to their approved targets.
- [ ] Custom 404 on an unknown path; mobile 390px and desktop 1280px spot checks; keyboard focus visible.
- [ ] Mail sanity: send/receive a test message on the domain mailbox through normal channels (founder's own action), confirm DMARC reports continue.

## Rollback (layered; use the first layer that restores service)

1. **Worker version rollback (preferred, no DNS change):** Workers → `hws-website-production` → Versions → deploy the previous version ID. Instant; use for content/config faults.
2. **DNS rollback (routing faults only):** remove the Worker custom domains and restore www CNAME → `e3dae794fbea10df.vercel-dns-016.com` and apex A → `216.150.1.1`. Valid **only because** Gate 0/1 verified zone custody in this account and Vercel retention; if either condition has changed since, treat rollback as a fresh DNS task, not a flip.
3. After any rollback: re-run Gate 4 checks against Vercel and record the incident in the release receipt.

## Fail / hold criteria

Zone account ≠ Worker account at Gate 0 · mail-record diff at Gate 3 · certificate not issued within the provider's normal window · `/first-fix` bytes differ · any noindex signal on production · Vercel project modified or deleted before cutover. On any of these: **stop, hold, report** — production stays on Vercel.
