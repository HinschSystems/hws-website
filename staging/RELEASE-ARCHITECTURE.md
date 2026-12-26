# STG-02 — GitHub → Cloudflare Release Architecture (DESIGN — not connected, not enabled)

Status: prepared under WEBSITE-2026-12-22 / STG-02. **Nothing in this document is installed or connected.** Connecting the Cloudflare GitHub App, granting OAuth scopes, or enabling any automatic deployment requires founder decision **D-F** and a separate authorization.

## Environments

| | Staging | Production |
|---|---|---|
| Worker | `hws-website-staging` | `hws-website-production` (does not exist yet) |
| Config | `staging/wrangler.jsonc` | `staging/wrangler.production.jsonc` |
| Assets | `staging/public/` | `staging/public-production/` |
| URL | `hws-website-staging.<account>.workers.dev` | `hinschsystems.com` + `www` (custom domains, release-time only) |
| Indexing | noindex (header + meta) | indexable; canonical/OG/robots/sitemap present |
| Deploy trigger | manual (see below) | manual, gated (see below) |

The two configs name different Workers and different asset directories, and the production config declares `workers_dev: false` and no routes. A staging deploy therefore cannot promote into production by accident: promotion is always a deliberate, separately authorized act against the production config.

## Source of truth and branch policy

- Repository: `HinschSystems/hws-website` (public). `main` remains the live Vercel source until cutover and is not touched by STG-01/STG-02.
- `staging/cloudflare-stg01-20261222` — STG-01 staging implementation (PR #1, open, unmerged).
- `staging/cloudflare-stg02-20261222` — STG-02 candidate (PR stacked on PR #1's branch; review the STG-02 diff against that base).
- Release rule (proposed): a production release is built **only** from a tagged commit on the reviewed candidate branch (tag format `release/YYYY-MM-DD-N`), after PR review approval. The tag, the per-file SHA-256 manifest of the asset directory, and the resulting Cloudflare version ID are recorded in the release receipt.

## Proposed pipeline (Cloudflare Workers Builds) — requires D-F

If the founder authorizes the connection later:

1. In the **verified zone-holding account** (D-A), connect Workers Builds to `HinschSystems/hws-website` for the **staging Worker only**, with:
   - Root directory: `staging/`
   - Build command: none (static assets; a no-op `true` if a command is required)
   - Deploy command: `npx wrangler deploy -c wrangler.jsonc`
   - Production branch control: **no branch auto-deploys production**; branch previews (non-production branches) deploy preview versions of the staging Worker only.
2. Production promotion stays **manual and gated** even with Builds connected: a named operator runs `npx wrangler deploy -c wrangler.production.jsonc` from the tagged release commit, or uses the dashboard upload of the hashed asset bundle, and records the version ID. Workers Builds is *not* configured to deploy the production Worker from any push.
3. Preview safeguards inherited from staging: preview/staging assets carry noindex at header and meta level; production assets are a separate directory that has never contained the noindex files (verified by the release-candidate checks in the STG-02 receipt), so a config mix-up fails loudly (wrong Worker name / wrong directory) rather than silently shipping noindex to production.

## Manual fallback (available today, no new permissions)

Exactly how staging was deployed in STG-01: dashboard → Workers & Pages → `hws-website-staging` → upload the asset ZIP whose SHA-256 is recorded in the receipt → read back the new version ID. The same procedure, against `hws-website-production` in the zone account, is the production fallback if D-F is deferred.

## Rollback artifacts

- Every deploy produces an immutable Cloudflare **version ID**; the previous version remains deployable from the dashboard (Workers → Versions → Deploy) without any code change.
- The release receipt records: git tag + commit SHA, SHA-256 of every file in `public-production/`, the bundle ZIP hash, and the new version ID. The prior bundle is retained in the private release folder.
- DNS-level rollback is a separate, conditional layer — see CUTOVER-CHECKLIST.md; it is **not** assumed valid until zone custody and Vercel retention are verified.

## Permissions / audit scope (for D-F, when decided)

- Cloudflare GitHub App: repository access limited to `HinschSystems/hws-website`; Workers Builds on the staging Worker only.
- No DNS, registrar, zone, or mail permissions are part of this pipeline design.
- Every deployment (manual or Builds) is attributable: GitHub commit SHA ↔ Cloudflare version ID ↔ release receipt entry.
