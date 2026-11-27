---
description: "How Keystone works with the platform and the other products: the scanner role on the composed Node, finding tickets through Management connectors, notifications, scan webhooks and secret references."
tags: [Keystone, Integration, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Working with other products

Keystone keeps its inventory and findings to itself: no other product reads or writes Keystone findings. It works with the rest of PolarStrike through the shared platform: the composed Node, ticketing connectors in the Management catalogue, notifications, webhooks and Core Secrets.

<figure><picture><source srcset=".gitbook/assets/keystone-cross-product-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-cross-product.svg" alt="The composed Node runs the Keystone scanner role next to the Atlas collector, Frontier gateway and engine, Polaris executor and breaker roles. Keystone findings raise tickets through Jira or ServiceNow connectors in the Management catalogue, send notifications and scan webhooks, and use Core Secrets for credentials."></picture><figcaption><p>What Keystone shares with the platform.</p></figcaption></figure>

## The scanner role on the composed Node

**What flows**: the composed `polarstrike-node` binary carries the role runtimes of Atlas, Breaker, Keystone, Frontier and Polaris. A Node runs the roles its Node Policy assigns, so one host can run the Keystone `scanner` role next to the Atlas `collector` and the Frontier `gateway` and `engine` roles.

**Where it appears**: **Infrastructure** > **Scanning Fabric** (scanning components and zones) and the `scanner` section of the Node Policy.

**What it needs**: a license for each product whose role the Node runs, and `nodes:manage`. Keystone scanners have their own default Node group, so they do not take the default slot of Atlas collectors or Frontier gateways.

**Steps**: follow [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md), and the other products' guides for their roles: [Atlas](/docs/atlas), [Frontier](/docs/frontier).

## Tickets from findings

**What flows**: a finding becomes a ticket in Jira or ServiceNow through a ticketing connector installed in the Management catalogue. Keystone records the delivery on the finding and reconciles it without creating duplicates.

**Where it appears**: the finding sheet's **Ticket** section with **Create ticket** and **Reconcile ticket delivery**. The old `/keystone/integrations` route opens the Management integrations catalogue filtered to discovery connectors.

**What it needs**: an enabled Jira or ServiceNow connector and `keystone_findings:manage`. See [Create a ticket for a finding](findings/create-a-ticket.md) and [Integrations](/docs/platform).

## Notifications and webhooks

**What flows**: Keystone raises platform notifications for the events chosen under **Notifications** in Settings, and sends every scan-finished event to the endpoints subscribed on the **Webhooks** tab of Scans.

**Where it appears**: **Settings** > **Notifications**; **Discover** > **Scans** > **Webhooks**.

**What it needs**: notification channels in the platform, see [Notifications](/docs/platform), and `keystone_targets:manage` for webhooks.

## Credentials in Core Secrets

**What flows**: scan profiles, Kubernetes registrations, repository bindings and certificate authorities reference credentials stored in Core Secrets; issued private keys are sealed there.

**What it needs**: the secrets created in the platform, see [Secrets](/docs/platform).

## Related

- [Scanning Fabric](scanning-fabric/README.md)
- [Findings](findings/README.md)
- [Settings](settings/README.md)
- [Platform documentation](/docs/platform)
