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
