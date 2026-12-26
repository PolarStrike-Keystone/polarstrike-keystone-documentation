---
description: "Hand a finding to the team that rotates the key or reissues the certificate by raising a ticket through a Jira or ServiceNow connector, and follow its delivery on the finding."
tags: [Keystone, Findings, Tickets]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create a ticket for a finding

A ticket hands the fix to whoever owns the system. Keystone raises it through a ticketing connector installed in the Management catalogue, with the finding's severity and the steps of **How to fix it**, and closes it when the finding resolves.

Before you start, you need `keystone_findings:manage` and an enabled Jira or ServiceNow connector. A ticket can be raised for a finding that is **Open** or **Awaiting verification**, once.

## Open the ticket dialog

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-sheet.webp" alt="A finding open in its sheet with its severity, decision, concern and last seen, why it was raised, how to fix it, More actions and Create ticket"></picture><figcaption><p>A finding</p></figcaption></figure>

Open the finding from **Assess & Comply**, then **Findings**.

1. **Why this was raised**: the cause the ticket carries. Read it first, so you know what the owner will see.
2. **How to fix it**: the steps the ticket carries, and what a scan must see for the finding to resolve.
3. **More actions** holds the decisions. Ask for verification here once the owner has made the fix.
4. **Create ticket** opens the ticket dialog.

## Create the ticket

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-ticket-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-ticket.webp" alt="The Create ticket dialog with the finding, the Ticketing system list, the optional note and the Create ticket button"></picture><figcaption><p>Create a ticket</p></figcaption></figure>

1. **Ticketing system**: the connector that raises the ticket.
2. **Note (optional)**: anything the assignee needs that the finding does not already say.
3. **Create ticket** raises it. The Console shows **Ticket created** with the ticket's reference.

The finding then shows a **Ticket** section with the reference and **Open provider ticket**. When the finding resolves, Keystone asks the ticket system to close the ticket, and the section says what became of it: **Closing the ticket**, **Ticket closed** or **Ticket still open**. When the ticket system does not close it, Keystone tries again, with a longer pause each time up to a day. The history of the finding names the first refusal. When the weakness comes back after its ticket was closed, the finding is open again without a ticket, and you can raise a new one.

## Follow the delivery

| The Ticket section says | Means | What to do |
| --- | --- | --- |
| **Ticket already raised: update it in the ticketing system.** | The provider confirmed the ticket. | Follow it in the ticketing system. |
| **Delivery is in progress.** | Keystone is still raising the ticket. | Wait. Keystone does not start a second ticket meanwhile. |
| **The previous attempt was confirmed not delivered.** | The provider did not create the ticket. | Select **Create ticket** again. |
| **The provider may have created the ticket, but Keystone cannot prove the outcome.** | The provider did not answer clearly. | Check the provider for the ticket, then select **Reconcile ticket delivery** in place of **Create ticket**. Keystone checks the attempt instead of raising a duplicate. |

## Who can do what

| To | You need |
| --- | --- |
| Create a ticket and reconcile its delivery | `keystone_findings:manage` |
| Install a ticketing connector | The Management catalogue permissions. See the platform documentation. |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No ticketing connector** in the dialog | No Jira or ServiceNow connector is enabled. | Select **Open the catalogue** and install one, or ask an administrator. |
| **Create ticket** is not available, with a reason | A ticket was already raised, is being delivered, or the finding is not open. | Follow the existing ticket. |
| **This finding changed. Keystone refreshed its current evidence; review it before creating a ticket.** | The finding changed while the dialog was open. | Read the finding again and create the ticket. |
| **Could not create the ticket** | The connector refused the ticket. | Read the reason in the notice, check the connector, and try again. |

## Next steps

- [Verify a change](verify-a-change.md)
- [Working with other technologies](../working-with-other-products.md)
- [Findings](README.md)
