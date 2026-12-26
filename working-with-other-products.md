---
description: "How Keystone works with the platform and the other technologies: the scanner role on the composed Node, credentials in Core Secrets, tickets through Management connectors, notifications and scan webhooks."
tags: [Keystone, Integration, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Working with other technologies

Keystone keeps its inventory and findings to itself: no other technology reads or writes them. It works with the rest of PolarStrike through the shared platform: the composed Node, Core Secrets, ticketing connectors from the Management catalog, notifications and webhooks.

| You want to | Read |
| --- | --- |
| Run scanners on the Nodes other technologies use | [The scanner role on the composed Node](#the-scanner-role-on-the-composed-node) |
| Hand a finding to another team | [Tickets from findings](#tickets-from-findings) |
| Tell people about results | [Notifications and webhooks](#notifications-and-webhooks) |
| Keep credentials out of Keystone | [Credentials in Core Secrets](#credentials-in-core-secrets) |

1. **Node**: the scanner role runs on the same composed Node as the roles of other technologies.
2. **Secrets**: profiles, clusters, repositories and authorities name credentials kept in Core Secrets.
3. **Findings**: only Keystone reads and changes its findings.
4. **Tickets**: a finding becomes a ticket through a connector installed from the Management catalog.
5. **Notify**: platform notifications and scan webhooks tell people about results.

## The scanner role on the composed Node

<figure><picture><source srcset=".gitbook/assets/keystone-fabric-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-fabric.webp" alt="Scanning Fabric on the Fabric tab with Add scanner, the Nodes healthy, Need attention, Offline and Control Plane figures and the topology from networks to the scanners that scan them"></picture><figcaption><p>Scanning Fabric</p></figcaption></figure>

Every host runs the one composed Node. Its Node Policy decides which roles it runs, so one host can run the Keystone `scanner` role beside the `collector` role of Atlas or the `gateway` and `engine` roles of Frontier. Each role needs a License for its technology.

1. **Reachability**: the zones whose scans the scanners run.
2. **Add scanner**: enrollment continues in Infrastructure, with the Nodes of the other technologies.
3. **Nodes healthy**: the Nodes whose policy has the `scanner` role.
4. **Control Plane**: whether the Control Plane scans too.
5. **Topology**: the networks, the scanners and the Control Plane.

Scanner Nodes have their own default Node group, so they never take the default of another technology. See [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md).

## Tickets from findings

<figure><picture><source srcset=".gitbook/assets/keystone-finding-ticket-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-finding-ticket.webp" alt="The Create ticket dialog with the finding, the Ticketing system list, the optional note and the Create ticket button"></picture><figcaption><p>Create a ticket</p></figcaption></figure>

A finding becomes a ticket through a ticketing connector installed and enabled in the Management catalog. Keystone records the delivery on the finding and never raises the same ticket twice.

1. **Ticketing system**: the connector that raises the ticket.
2. **Note (optional)**: what the assignee needs that the finding does not say.
3. **Create ticket** raises it.

You need `keystone_findings:manage`. See [Create a ticket for a finding](findings/create-a-ticket.md).

## Notifications and webhooks

<figure><picture><source srcset=".gitbook/assets/keystone-settings-notifications-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-settings-notifications.webp" alt="The Notifications and Retention settings of Keystone"></picture><figcaption><p>Notifications and retention</p></figcaption></figure>

Keystone raises platform notifications for the results chosen in its Settings, through the channels your administrator set up.

1. **Minimum severity**: notify about findings at this severity and above.
2. **Certificate expiry warning**: notify this many days before a certificate expires.
3. **Notify on scan failure**: notify when a scan could not be read to the end.
4. **Negotiation transcripts**: how long the records of scans are kept. See [Settings](settings/README.md#notifications-and-retention).

To send every finished scan to another system, add a webhook on the **Webhooks** tab of Scans. See [Scans](scans/README.md#get-a-webhook-when-a-scan-finishes).

## Credentials in Core Secrets

Scan profiles, Kubernetes clusters, repositories and certificate authorities name credentials kept in Core Secrets, never the values themselves. A private key Keystone issues is sealed there too, and shown to you once. Create the secrets in the platform first, then choose them in Keystone.

## Who can do what

| To | You need |
| --- | --- |
| Create tickets from findings | `keystone_findings:manage` |
| Add scan webhooks | `keystone_targets:manage` |
| Change notification settings | `keystone_rules:manage` |
| Enroll Nodes and change Node Policies | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Ticketing system** lists nothing | No ticketing connector is installed and enabled. | Ask your administrator to install one from the Management catalog. |
| A Node does not run the scanner role | Its Node Policy has no `scanner` role, or the License lacks Keystone. | Add the role to its policy. See [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md). |
| A credential cannot be chosen | The secret does not exist in the tenant, or you cannot read it. | Create it in the platform, or ask for access. |

## Next steps

- [Scanning Fabric](scanning-fabric/README.md)
- [Findings](findings/README.md)
- [Settings](settings/README.md)
