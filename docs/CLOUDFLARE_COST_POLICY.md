# Cloudflare cost policy

This policy applies to HillStreet and all project zones and services managed in the HillStreet account.

- Maximum authorized Cloudflare service spend is US$0. Keep Website, Workers and Zero Trust on Free plans. A deployment must verify that its resources fit the active free entitlements and documented quotas.
- Stop or queue provisioning when a feature requires a paid plan, payment activation, metered overages, or an unverified entitlement. Changes to purchases, upgrades and billable add-ons require explicit owner authorization.
- Review subscription and usage screens before deploying features that meter consumption. Keep the default budget alert enabled. A budget alert is informational. Any available product-specific spending limit has to be verified independently.
- Keep account billing privileges with the owner and use project-scoped deployment credentials for routine work. Record the plan, expected quota consumption, and observed status in the deployment review.
- Preserve public pages, OAuth redirects, webhooks, APIs, and MCP traffic. Features that can challenge or alter those requests need a compatible scope and an end-to-end smoke test.
- Open Connect may charge its customers for subscriptions. Customer billing does not authorize Cloudflare infrastructure spend. HillStreet and Master Kanor Case have no customer subscription plans.
