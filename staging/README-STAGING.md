# HWS Website — Cloudflare Staging (STG-01)

Staging-only implementation of the founder-approved simplified HWS homepage
(copy v2.0, SHA-256 47f5894ab25ee294ec712efba7105b1b2cfb1dec16fe7dee537f6017d82f3e3f;
visual preview SHA-256 03d88fe776930540ee0da7b371b247dc8b779ad7cbddd269368c17d61fd4844a).

- Worker: `hws-website-staging` (Cloudflare Workers with Static Assets)
- No routes or custom domains. workers.dev / preview URLs only.
- Production (Vercel, `main`) is untouched by this directory.
- `_redirects` preserves the existing vercel.json redirects (/company, /where-we-start -> /, 301).
- `_headers` and page metadata set noindex/nofollow on the staging preview.
- Contact is mailto:alex@hinschsystems.com per approved copy v2.0.
  The legacy First Fix page/form (first-fix.html, LeadConnector form
  1x2zfrCs179rGyStkAfH) is NOT carried into this staging homepage and is NOT
  retired by this branch; any production decision about it requires separate
  founder approval at migration time.
- Deploy (from this directory, in the verified HWS Cloudflare account):
  `npx wrangler deploy`

## STG-02 additions (Dec 22, 2026 — branch `staging/cloudflare-stg02-20261222`)

- `public/index.html` — STG-02 accessibility patch appended to the CSS (search `STG-02 accessibility patch`): all four nav links remain visible on mobile (header wraps to two rows), and nav links, the wordmark, expander summaries and mailto links all have ≥44px touch height. **No copy text changed** (verified: extracted visible text is identical to the STG-01 deployed page).
- `wrangler.production.jsonc` — production candidate config: Worker `hws-website-production`, assets `./public-production`, `workers_dev: false`, no routes/domains. **Not deployed under STG-02.**
- `public-production/` — production release candidate: index with canonical/OG metadata, no noindex, no preview labels, same accessibility patch; `first-fix.html` carried **byte-identical** to the live page (SHA-256 `9ec4be9ebff5fd71a3dd20a7eaec2e3c0f06fbee641ad16df576e979aa0aa991`) pending founder decision D-B; `_redirects` with production **308** parity incl. proposed `/capabilities → /#capabilities`; `_headers` with HSTS (no noindex); `robots.txt`, `sitemap.xml`, custom 404, `home-social-preview.png` (the existing 1200×630 repo asset, SHA-256 recorded in the STG-02 receipt; it already lives at the repository root on `main` — the release operator copies it into `public-production/` at release build time, because the GitHub write API used for this branch cannot carry binary files).
- `RELEASE-ARCHITECTURE.md` — GitHub→Cloudflare Workers Builds design (NOT connected; requires decision D-F), branch/tag policy, gated manual production promotion, rollback artifacts.
- `CUTOVER-CHECKLIST.md` — gated cutover procedure with mail-DNS invariance diff, zone-custody precondition (D-A) and layered rollback. Prepared only; not executed.
