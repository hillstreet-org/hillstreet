# Public, Admin, and App interface standard

This document defines the canonical interface naming convention for the eligible general-purpose HillStreet projects:

- HillStreet
- Open Connect
- Open Box
- Open System

Gambling, trading, personal-case, and restricted-client projects are outside this standard and must retain their separately approved architecture and controls.

## Canonical interface names

For a project using `<domain>` as its public domain:

| Interface | Canonical hostname | Intended audience |
|---|---|---|
| Public | `<domain>` | Unauthenticated public visitors |
| Admin | `admin.<domain>` | Authorized owners and administrators |
| App | `app.<domain>` | Authenticated customers and end users |

The customer-facing interface is named **App**. Do not introduce **Portal** as a new product or navigation label.

## Domain inventory

| Project | Public domain | Admin hostname | App hostname |
|---|---|---|---|
| HillStreet | `hillstreet.space` | `admin.hillstreet.space` | `app.hillstreet.space` |
| Open Connect | `open-connect.site` | `admin.open-connect.site` | `app.open-connect.site` |
| Open Box | `open-box.space` | `admin.open-box.space` | `app.open-box.space` |
| Open System | `open-system.space` | `admin.open-system.space` | `app.open-system.space` |

This is the target naming inventory, not a statement that every hostname is currently provisioned, routed, deployed, or authenticated successfully. Verify DNS, Cloudflare custom-domain/Worker bindings, Pages project ownership, TLS, and application behavior independently before marking a hostname live.

## Migration and compatibility rules

1. Treat existing DNS records, Worker routes, Pages custom domains, and Clerk production instances as production dependencies.
2. Do not create or change production DNS, Worker routes, Pages custom domains, Clerk domains, redirect URLs, or authentication settings until the current owner, dependencies, and rollback path have been verified.
3. Where a legacy customer hostname such as `portal.<domain>` exists, preserve it during migration. Do not remove or repoint it until the replacement App hostname has passed DNS/TLS, unauthenticated access, sign-in, sign-out, session, authorization, and customer-data-isolation tests.
4. Prefer reusing the existing application and hosting resources. Do not create duplicate Workers, Pages projects, Clerk applications, or databases merely to implement the naming convention.
5. Enforce owner/admin authorization server-side. Hiding an Admin link or route in the browser is not an authorization boundary.
6. Keep customer data isolated by tenant/account and never grant customer sessions owner privileges.
7. Document the verified hostname, owning resource, test evidence, and rollback procedure in the relevant project runbook.

## Release acceptance checklist

- [ ] Public, Admin, and App hostnames resolve to the intended existing resources.
- [ ] TLS is valid for each hostname.
- [ ] Pages project and Git source ownership are confirmed, or Worker custom-domain/route ownership is confirmed.
- [ ] Clerk production domain and allowed redirect/origin settings match the intended application.
- [ ] Anonymous requests cannot access protected Admin or App data.
- [ ] Only authorized owners can access Admin operations.
- [ ] Customer sessions cannot access another customer's records or owner operations.
- [ ] Legacy Portal compatibility remains intact until all replacement tests pass.
- [ ] Rollback steps are documented and verified.
- [ ] No unapproved paid resources or plan changes are introduced.

## Operational policy

Use the canonical organization `hillstreet-org` for active repositories in this project scope. Preserve existing project boundaries, secrets, customer data, and production resources. Prefer reversible pull requests and documented validation over direct production changes.

Related implementation tracker: [HillStreet issue #134](https://github.com/hillstreet-org/hillstreet/issues/134).
