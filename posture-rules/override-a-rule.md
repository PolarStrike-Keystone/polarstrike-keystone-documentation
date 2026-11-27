---
description: "Harden a posture rule's severity or disable it for the realm with an audit reason, and restore the shipped default."
tags: [Keystone, Posture Rules]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Override a rule

Severity drives the posture score. Override a rule when your policy treats a weakness more strictly than the shipped default, or disable a rule that does not apply to your estate. Each change is audited and triggers a full-estate re-evaluation.

## Before you begin

- `keystone_rules:manage`: [Permissions](../reference/permissions.md).
- A change ticket or operational reason for the audit record: [Posture Rules](README.md).

## Change the rule

1. In the Keystone navigation, select **Assess & Comply** > **Posture Rules** and find the rule, for example `cert.expiring_30d`.
2. Select **Change** on the row.
3. Choose the new **Severity** or turn **Enabled** off. Protected rules accept a severity at or above their **Severity floor** and an enabled state only.
4. Enter the **Audit reason**, for example the change ticket and why.
5. Confirm. The Console shows **Rule override published and full-estate re-evaluation queued**.

{% hint style="success" %}
The rule shows the new severity, and the **Full-estate re-evaluation** panel shows the replay. Existing findings of the rule are re-graded.
{% endhint %}

## Restore the shipped default

Select **Reset** on the rule and confirm **Restore default**. The realm severity hardening is removed atomically and a full-estate replay restores the shipped grading (**Default rule restored and full-estate re-evaluation queued**).

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Update failed**, **Reset failed** | The change was refused, for example a severity below the floor. | Read the code shown with the message. |
| Re-evaluation failed | The replay worker stopped. | Select **Queue retry**; it resumes from its last checkpoint. |

## Next steps

- [Decide a finding](../findings/decide-a-finding.md)
- [Compliance posture](../compliance-posture/README.md)
- [Posture Rules](README.md)
