# HillStreet project infrastructure

HillStreet owns the organization infrastructure and has its own public site. Master Kanor Case and Open Connect are separate applications. Only Open Connect offers paid subscriptions.

| Project | GitHub repository | Canonical public domain | Cloudflare Pages | Existing D1 |
| --- | --- | --- | --- | --- |
| HillStreet | `hillstreet-ph/hillstreet` | `hillstreet.space` | `hillstreet` | `hillstreet-space-db` |
| Master Kanor Case | `hillstreet-ph/master-kanor-case` | `masterkanorcase.online` | `master-kanor-case` | `affidavit-db` and `affidavit-staging` |
| Open Connect | `hillstreet-ph/open-connect` | `open-connect.site` | `open-connect-app` | `open-connect-db` |

Use lowercase kebab-case with the project prefix for new resources, for example `hillstreet-worker`, `master-kanor-case-worker`, and `open-connect-worker`. Use a `-staging` suffix for staging resources. Record existing names as aliases until the deployed bindings and migration parity have been verified. The inventory above records resources found in the account. It does not establish which deployments bind or write to each database.

## Shared organization services

- Cloudflare Zero Trust team: `open-hillstreet`. Use it for owner and staff desktop enrollment and private infrastructure access.
- Identity service: `id.hillstreet.space`. Test Auth0 in staging and explicitly link verified identities to existing application accounts before production cutover.
- MCP portal: `https://mcp.hillstreet.space/mcp`. Open Connect upstream authorization remains unresolved.
- GitHub holds source and release history. Use Docker Hub for built images, Linear for delivery tracking, Sentry for incidents, and Databricks for governed analytics. Keep session and billing entitlement decisions in application services.

## Release checks

- HillStreet: verify public apex and www. Bind app, admin, API, documentation, and webhook hostnames only after their destinations pass routing and authorization tests.
- Master Kanor Case: verify the public landing page on the apex and www. A previous browser check returned 404 while the Pages origin rendered the private review portal. Verify staff authorization independently on the admin host.
- Open Connect: verify customer sign-in and workspace isolation. Test checkout, signed webhooks, renewal, cancellation, and entitlement changes before enabling live payments.
- Supabase migration: verify source export coverage, restore into staging, compare counts and representative reads, run application tests, and record rollback commands before changing production bindings.
