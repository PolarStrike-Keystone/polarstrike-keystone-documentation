---
description: "Read a finding's evidence and accept the risk, suppress it until a date, or return it to the open queue, with a recorded reason."
tags: [Keystone, Findings]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Decide a finding

Every decision on a finding is recorded with your identity and a reason. Read the evidence first: the observed object, the policy that raised the finding, and the affected asset.

## Before you begin

- `keystone_findings:manage`: [Permissions](../reference/permissions.md).
- An open finding: [Findings](README.md).
- The owner of the affected system: [IT Assets](../it-assets/README.md).

## Review the evidence

1. In the Keystone navigation, select **Assess & Comply** > **Findings** and open the finding.
2. Read **Why this was raised**: the policy that matched and the observed values it matched on.
3. Search **Observed evidence** for the fields that matter, for example the negotiated protocol or the key size.
4. Read **Proposed fix** and select **Open crypto asset** to see every service that uses the object.

## Decide

{% tabs %}
{% tab title="Accept risk" %}
1. Select **Accept risk**.
2. In **Accept this risk**, enter the **Reason** and select **Accept risk**.
{% endtab %}
{% tab title="Suppress" %}
1. Select **Suppress**.
2. In **Suppress until**, choose **7 days**, **30 days**, **90 days (one quarter)** or **180 days**, enter the **Reason** and select **Suppress**.
3. The finding returns to the queue after the chosen date. There is no indefinite suppression.
{% endtab %}
{% tab title="Reopen" %}
1. Select **Reopen** on an accepted or suppressed finding.
2. In **Return to the open queue**, enter the **Reason** and confirm.
{% endtab %}
{% endtabs %}

To decide several findings, select them in the queue and use the toolbar actions.

{% hint style="success" %}
The **Status** column shows the new status, and **History** records the decision with your reason.
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **One or more findings changed. Keystone refreshed the current evidence; review it before deciding again.** | The evidence or status changed since you opened it. | Review and decide again. |
| **Revoke governed rule exceptions before changing their finding decisions.** | A rule exception covers the finding. | Revoke it in [Posture Rules](../posture-rules/README.md). |
| **Could not update** | The decision was refused. | Read the code shown with the message. |

## Next steps

- [Create a ticket for a finding](create-a-ticket.md)
- [Verify a change](verify-a-change.md)
- [Findings](README.md)
