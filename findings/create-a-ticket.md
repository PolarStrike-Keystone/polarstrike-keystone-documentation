---
description: "Hand a finding to the team that rotates the key or reissues the certificate by raising a Jira or ServiceNow ticket, and reconcile its delivery."
tags: [Keystone, Findings, Tickets]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a ticket for a finding

A ticket hands remediation to whoever rotates the key or reissues the certificate. Keystone raises it through a ticketing connector installed in the Management catalogue and records the delivery on the finding.

## Before you begin

- `keystone_findings:manage`: [Permissions](../reference/permissions.md).
- An enabled Jira or ServiceNow connector in the Management catalogue: [Integrations](/docs/platform).
- An open finding: [Findings](README.md).

## Create the ticket

1. Open the finding from **Assess & Comply** > **Findings**.
2. Select **Create ticket**.
3. In **Create ticket**, choose the **Ticketing system** connector.
4. Add a **Note (optional)** with anything the assignee needs that the finding does not already say.
5. Select **Create ticket**. The Console shows **Ticket created**.

{% hint style="success" %}
The **Ticket** section of the finding shows the ticket with **Open provider ticket**.
{% endhint %}

## Reconcile a delivery

If the provider did not confirm the ticket, select **Reconcile ticket delivery**. Keystone checks the delivery attempt instead of raising a duplicate ticket. Reload the finding first if the Console asks for the current delivery attempt version.

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **No ticketing connector** | No Jira or ServiceNow connector is enabled. | Select **Open the catalogue** and install one. |
| **This finding changed. Keystone refreshed its current evidence; review it before creating a ticket.** | The finding changed while the dialog was open. | Review and create the ticket again. |
| **Could not create the ticket** | The connector refused the ticket. | Read the code shown with the message. |

## Next steps

- [Verify a change](verify-a-change.md)
- [Working with other products](../working-with-other-products.md)
- [Findings](README.md)
