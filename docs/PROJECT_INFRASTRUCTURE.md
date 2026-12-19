# HillStreet project infrastructure

HillStreet owns the organization infrastructure and has its own public site. Master Kanor Case and Open Connect are separate applications. Only Open Connect offers paid subscriptions.

| Project | GitHub repository | Canonical public domain | Current Cloudflare Pages | Existing D1 |
| --- | --- | --- | --- | --- |
| HillStreet | `hillstreet-org/hillstreet` | `hillstreet.space` | `hillstreet-app` | `hillstreet-space-db` |
| Master Kanor Case | `hillstreet-org/master-kanor-case` | `masterkanorcase.online` | `master-kanor-case` | `affidavit-db` and `affidavit-staging` |
| Open Connect | `hillstreet-org/open-connect` | `open-connect.site` | `open-connect-app` | `open-connect-db` |

Use lowercase kebab-case with the project prefix for new resources, for example `hillstreet-worker`, `master-kanor-case-worker`, and `open-connect-worker`. Use a `-staging` suffix for staging resources. Record existing names as aliases until the deployed bindings and migration parity have been verified. The inventory above records resources found in the account. It does not establish which deployments bind or write to each database.

## Canonical Cloudflare targets

| Project | Pages frontend | API Worker | D1 operational database | Private object storage | MCP endpoint when enabled |
| --- | --- | --- | --- | --- | --- |
| HillStreet | `hillstreet-app` | `hillstreet-api` | `hillstreet-db` | `hillstreet-storage` | `mcp.hillstreet.space/mcp` (shared portal) |
| Master Kanor Case | `master-kanor-case-app` | `master-kanor-case-api` | `master-kanor-case-db` | `master-kanor-case-storage` | Register a scoped upstream in the shared portal only if the project needs MCP access |
| Open Connect | `open-connect-app` | `open-connect-api` | `open-connect-db` | `open-connect-storage` | `open-connect.site/mcp` (registered upstream) |

The Pages names in this table are the canonical targets. HillStreet's verified production Pages project is `hillstreet-app`; a direct lookup of the former `hillstreet` project name returned 404 on 2026-12-20. Open Connect already matches. Other project rows remain inventory context and are not part of the Public / Admin / App reconciliation. The API and storage names are deployment targets, not claims that each resource is provisioned or bound.

Use separate project D1 bindings, authorization policies, and private storage. Reuse the organization's Zero Trust team and MCP portal. Keep public static site assets in Pages. For private files, verify bucket ownership, tenant access controls, and a restore before binding the application. R2 Standard has an included allowance but can charge overages. Under the US$0 policy, keep R2 provisioning and traffic gated until the account entitlement and an enforceable usage boundary are verified. Workers Free quotas apply across the account. See [Cloudflare pricing](https://developers.cloudflare.com/workers/platform/pricing/) and [Workers limits](https://developers.cloudflare.com/workers/platform/limits/).

The Open Connect repository's Pages configuration explicitly names `open-connect-app`. Cloudflare lists separate existing Workers named `open-connect`, `open-connect-edge`, and `open-connect-status`. The first two have their own `workers.dev` addresses and no listed custom domain or route. Confirm their runtime role and callers before deciding which, if either, should migrate to `open-connect-api`. Keep `open-connect-status` as the status Worker.

For a resource migration, inventory its URLs, routes, service bindings, build settings, OAuth callbacks, environment consumers and deployment credentials. For D1, record the database ID and validate a restore and schema and row parity before rebinding production. Start with one staging consumer and exercise reads, writes, and rollback before any production cutover. Retain the source until every consumer points to the verified target. Use the existing resource when a naming-only change would require a duplicate deployment or introduce unverified cost.

## Project-specific service endpoints

| Service | HillStreet | Master Kanor Case | Open Connect |
| --- | --- | --- | --- |
| Customer app | app.hillstreet.space | app.masterkanorcase.online | app.open-connect.site |
| Staff admin | admin.hillstreet.space | admin.masterkanorcase.online | admin.open-connect.site |
| API | api.hillstreet.space | api.masterkanorcase.online | api.open-connect.site |
| Auth entry | auth.hillstreet.space | auth.masterkanorcase.online | auth.open-connect.site |
| Documentation | docs.hillstreet.space | docs.masterkanorcase.online | docs.open-connect.site |
| Webhooks | hooks.hillstreet.space | hooks.masterkanorcase.online | hooks.open-connect.site |
| Status | status.hillstreet.space | status.masterkanorcase.online | status.open-connect.site |
| Vector index | hillstreet-vector | master-kanor-case-vector | open-connect-vector |

The hostnames are targets unless identified as live elsewhere in this inventory. Use distinct identity client registrations and API audiences per project. The existing id.hillstreet.space identity issuer can remain shared. Preserve each project's callback URLs, roles, sessions and user mappings. Protect staff admin with Cloudflare Access and check project roles in the backend. Require signature verification, replay checks and idempotent handling on webhook routes. Keep each project's index private to its backend, with tenant checks before retrieval. Match the embedding model and index dimension and verify account Free entitlement before activation.

Use source-controlled documentation published with Pages for custom docs hostnames on the zero-dollar plan. GitBook Free can use a GitBook-hosted URL where available. A custom GitBook domain requires a plan that includes it. Only Open Connect should have checkout, billing webhooks and subscription entitlements.

## Identity ownership and project isolation

Cloudflare Access owns staff and desktop access. Keep the existing HillStreet login method until an alternative passes an Access test and owner recovery is confirmed. Customer authentication belongs to the application identity provider. Use the deployed HillStreet Identity service as the first-party issuer for the zero-dollar rollout, with distinct named OAuth clients, exact callback URLs, and application sessions. Configure separate token audiences for each API or MCP resource. Project owner and staff roles are scoped to that project. Map existing user IDs by verified issuer and subject before a migration; do not grant membership from an email string alone.

| Project | OAuth web client | API audience | Dedicated MCP hostname target |
| --- | --- | --- | --- |
| HillStreet | hillstreet-app | https://api.hillstreet.space | mcp.hillstreet.space (organization portal, with a separate HillStreet upstream registration if needed) |
| Master Kanor Case | master-kanor-case-app | https://api.masterkanorcase.online | mcp.masterkanorcase.online |
| Open Connect | open-connect-app | https://api.open-connect.site | mcp.open-connect.site |

The dedicated hostnames are rollout targets. Preserve Open Connect's current upstream at open-connect.site/mcp until the replacement works. Scope each upstream's tokens and tool authorization to its project. Keep staff access, customer access, and agent credentials independently revocable. The shared portal can aggregate approved upstreams without merging their data stores or permissions.

The inspected Auth0 tenant is in a trial and lists an existing HillStreet web application. Reuse it for a staging evaluation only until its post-trial entitlement is verified. If Auth0 is adopted as the production issuer, create separate project client registrations and API resources. If Auth0 is also used for staff Access login, register a distinct confidential OIDC client for the Cloudflare Access callback and test it without replacing the current login method.

## Shared organization services

- Cloudflare Zero Trust team: `open-hillstreet`. Use it for owner and staff desktop enrollment and private infrastructure access.
- Identity service: `id.hillstreet.space`. Test Auth0 in staging and explicitly link verified identities to existing application accounts before production cutover.
- MCP portal: `https://mcp.hillstreet.space/mcp`. Open Connect upstream authorization remains unresolved.
- GitHub holds source and release history. Use Docker Hub for built images, Linear for delivery tracking, Sentry for incidents, and Databricks for governed analytics. Keep session and billing entitlement decisions in application services.

## Release checks

- HillStreet: verify public apex and www. Bind app, admin, API, documentation, and webhook hostnames only after their destinations pass routing and authorization tests.
- Master Kanor Case: verify the public landing page on the apex and www. A previous browser check returned 404 while the Pages origin rendered the private review portal. Verify staff authorization independently on the admin host.
- Open Connect: verify customer sign-in and workspace isolation. Test checkout, signed webhooks, renewal, cancellation, and entitlement changes before enabling live payments.
- Supabase migration: pause website writes before the final export and staging restore, verify source export coverage, restore into staging, compare counts and representative reads, run application tests, and record rollback commands before changing production bindings; retain inquiries accepted after the export and before cutover for rollback replay.
