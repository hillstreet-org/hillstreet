# HillStreet Agency production setup

Verified October 26, 2026 (Asia/Manila).

## Live website and repository

- Website: https://hillstreet.space/
- DNS contains a proxied `www` CNAME to `hillstreet.pages.dev`, but the Pages project's current custom-domain inventory does not include `www.hillstreet.space`; therefore the live www redirect/serving behavior is not verified. Do not treat the DNS record alone as proof that the hostname is attached to Pages.
- Public organization repository: https://github.com/hillstreet-org/hillstreet
- Cloudflare Pages project: `hillstreet-app`, connected to `hillstreet-org/hillstreet`, production branch `main`, output `site`, root functions directory.
- Production build command: npm test && npm run build. Automatic production deployments are enabled. The deployment-check branch supports preview builds.
- Verified application commit: 57bb6a5928212e2d1a2fdd81b0b02c80c9dff06e. Production deployment ID: 2f47f281-ab0e-4bf1-9c89-f9664358c12f.

The website is separate from Open-Connect. No marketplace resources or unrelated app services are included.

## Application integrations

Supabase: open-platform / huadtiuuoiriqrjpjxhr. The dedicated public.hillstreet_website_inquiries table has RLS enabled and no anonymous read/write or submission RPC access. The Cloudflare contact endpoint validates fields, enforces the 16 KiB request size limit and applies an atomic limit of three inquiries per IP hash per ten minutes. Request IDs prevent duplicate submissions. The encrypted Supabase server key is bound only to Pages Functions, not shipped in browser code.

Sentry: hillstreet organization, hillstreet project. Browser error reporting is configured for production and preview. Contact form values are not deliberately attached to events. Session replay and performance tracing are not enabled. Sentry ingestion was verified earlier with HTTP 200.

Inquiries are stored in Supabase for review. Automatic email delivery is not configured; Google Workspace Admin is intentionally pending at the user's request.

## Cloudflare security

- Apex `hillstreet.space` is a Pages custom domain on `hillstreet-app`. DNS also has a proxied `www` CNAME to `hillstreet.pages.dev`, but `www.hillstreet.space` is absent from the project's custom-domain list; serving and redirect behavior for www is unverified.
- SSL mode: Full (strict); minimum TLS 1.2; TLS 1.3 remains enabled.
- Always Use HTTPS enabled. Development Mode disabled.
- Cloudflare Free Managed Ruleset executes for the apex and www hosts.
- Two host-scoped custom firewall rules block secret/admin probes and restrict methods to GET, HEAD, OPTIONS, plus POST /api/contact.
- Canonical-host redirect sends www to https://hillstreet.space.
- The site build generates CSP hashes for inline scripts, disallows arbitrary scripts and framing, and restricts network connections to the site and Sentry. HSTS covers the hostname without preload or includeSubDomains and is enabled at the Cloudflare edge as well as in the site headers. MIME sniffing is disabled. API responses are not cached.
- Existing platform DDoS protection is enabled; no paid security plan was purchased.

Ruleset IDs for maintenance:

- Custom firewall: f816d42c454a4c9d8162efaa0182932e
- Managed firewall entrypoint: 982ce693814042f09090c8ae44fa1aae
- Canonical-host redirect: 498f23f616fd4948803d80437c4acc23

Inspect the current rules before future updates; do not overwrite unrelated rules. The general list-zones connector call returned an invalid-token error, but targeted domain DNS, Pages, zone settings and ruleset operations succeeded using the renewed HillStreet connection.

## Verification

- Seven automated tests, local build and GitHub CI passed.
- Production apex HTTP 200, HTTP-to-HTTPS 301, and www-to-apex 301 with path/query preservation.
- Production contact request HTTP 201, exactly one confirmed database record, synthetic record deleted after verification.
- Earlier idempotency and atomic rate-limit tests passed.
- Secret-path probe and disallowed HTTP method returned 403.
- Privacy page HTTP 200 and unknown page HTTP 404.
- Browser at 390px: hero rendered, zero broken images, video readyState 4, privacy link present, mobile menu opened and closed, Contact navigation scrolled to the section. No page errors or console errors were reported by the final browser checks.
- All original MX, SPF, DMARC and verification TXT records were re-read and preserved. Only the two website DNS records were changed.

## Pending work deliberately separated from the launch

Google Workspace Admin remains deferred. Current mail DNS still contains Google MX plus registrar forwarding MX records, SPF for both providers, monitoring-only DMARC, and no TXT at the default google._domainkey selector. Confirm actual mail routing and the intended DKIM selector/key in Google Admin before changing these records or enforcing DMARC rejection.

DNSSEC is active. The registry DS matches Cloudflare, and both Cloudflare and Google public resolvers return authenticated answers. See DOMAIN-SECURITY.md for the verified record and recovery details. No agent registrar credentials were used or nameservers changed.

The captured core application remains compiled React code; the original editable React source components and source maps were not exposed by the source website. Integration code, contact backend, tests and build configuration are editable in this repository.


## Pages reconciliation addendum (2026-12-19)

Cloudflare read-back confirms that the production Pages project is `hillstreet-app`, connected to `hillstreet-org/hillstreet` on `main`. The apex and `www` custom domains are active. The recorded production deployment `c6472d5b-3b4e-4a83-9e0f-505b3d2a6229` completed successfully for commit `ecea0919f1438a5f8f20811f6bafa2c4ca8efa3d` on 2026-12-17; the current latest-deployment pointer is a queued preview for a Dependabot branch, not evidence of a new production release. The customer App hostname `app.hillstreet.space` is not configured in DNS or Pages custom domains. Cloudflare's Pages custom-domain inventory reports `admin.hillstreet.space` as deactivated on `hillstreet-app`; separately, the account-level Workers Custom Domain inventory reports `admin.hillstreet.space` attached to `hillstreet-portals`. The zone Worker route inventory contains `portal.hillstreet.space/*` for `hillstreet-portals` but no `admin.hillstreet.space/*` route pattern. These are distinct Cloudflare routing mechanisms: the Worker Custom Domain is the Admin attachment, while the Pages custom-domain entry is deactivated. The checked-in `portals/wrangler.toml` declares both Admin and Portal hostnames, but the live account inventory confirms different mechanisms: Admin via Worker Custom Domain and Portal via the zone route pattern. Keep both live endpoints until the replacement App/Admin paths pass routing, sign-in, session, authorization, isolation, and rollback tests. No production routing or authentication changes were made during this reconciliation.


## Public / Admin / App reconciliation update (2026-12-24)

A fresh direct Cloudflare Pages project read confirms project `hillstreet-app`, Git source `hillstreet-org/hillstreet`, production branch `main`, and custom-domain inventory containing `hillstreet.space` but not `www.hillstreet.space`. The zone DNS inventory contains a proxied `www` CNAME to `hillstreet.pages.dev`, while the Pages API reports the `www` custom-domain status as `pending` (`verification_data` is `active`). The earlier Verification section records a successful www-to-apex 301 with path/query preservation; that is historical test evidence, not a fresh 2026-12-25 smoke test. Retain the historical result, but rerun the live redirect check before treating the current Pages custom-domain state as resolved. The apex DNS CNAME points to `hillstreet.pages.dev` and the project lists the apex domain. The account-level Workers Custom Domain inventory confirms `admin.hillstreet.space` attached to `hillstreet-portals`; the zone route inventory separately confirms `portal.hillstreet.space/*` to that Worker. The Pages custom-domain entry for Admin remains deactivated. `app.hillstreet.space` remains absent from DNS and Pages custom domains. The canonical production deployment pointer remains the successful 2026-12-17 deployment for main commit `ecea0919f1438a5f8f20811f6bafa2c4ca8efa3d`; the latest preview pointer is a skipped/idle branch preview, not a production deployment. No production DNS, Worker, Pages or Clerk changes were made.
