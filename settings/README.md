---
description: "Configure Keystone settings: the repository evidence fingerprint key, posture score severity weights, retention windows, notifications and report branding."
tags: [Keystone, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Settings

Keystone Settings hold the realm-wide values that shape scoring, retention, notifications and exported reports.

In the Keystone navigation, open the **Settings** group, then **Settings** (`/console/keystone/settings`).

<figure><picture><source srcset="../.gitbook/assets/keystone-settings-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-settings.png" alt="Keystone Settings with repository scanning, scoring, retention, notifications and report branding sections"></picture><figcaption><p>Keystone Settings.</p></figcaption></figure>

## Sections

| Section | Settings |
| --- | --- |
| **Repository scanning** | **Evidence fingerprint key**: the managed key code scans use to fingerprint secret and private-key evidence without retaining the values. Keystone creates it in the realm. |
| **Scoring** | **Severity weights** for **Critical**, **High**, **Medium** and **Low** behind the posture score |
| **Retention** | **Retention windows** for **Negotiation transcripts**, **Resolved findings** and **Retired (gone) assets**. Assets and open findings are never trimmed. |
| **Notifications** | When Keystone raises a notification |
| **Report branding** | What exported reports carry |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View settings | `keystone_targets:read` (**Keystone Targets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Change settings | `keystone_rules:manage` (**Keystone Rules Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Repository key setting unavailable** | The fingerprint key setting could not be read. | Retry; repository scans that need it fail with `SECRET_REF_001` until it resolves. |

## Related

- [Posture Rules](../posture-rules/README.md)
- [Reports](../reports/README.md)
- [Notifications](/docs/platform)
