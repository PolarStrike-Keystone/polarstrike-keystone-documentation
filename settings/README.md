---
description: "Set how Keystone scores, decides and notifies in a tenant, how long it keeps history, and what its exported reports carry."
tags: [Keystone, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Settings

Keystone Settings hold the values that shape the whole tenant: the evidence key for source code, the weights behind the posture score, what a finding does after it is graded, notifications, retention and report branding. Each section is saved on its own.

Open **Settings**, then **Settings**.

| You want to | Read |
| --- | --- |
| Weigh severities in the posture score | [Scoring](#scoring) |
| Change what a finding sets off | [Action policy](#action-policy) |
| Choose notifications and retention | [Notifications and retention](#notifications-and-retention) |
| Brand exported reports | [Report branding](#report-branding) |

## Scoring

<figure><picture><source srcset="../.gitbook/assets/keystone-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-settings.webp" alt="Keystone Settings with the list of sections, the evidence key of Repository scanning and the severity weights of Scoring"></picture><figcaption><p>Settings</p></figcaption></figure>

1. The sections, grouped under **Scanning**, **Decisions** and **Data**. Select one to go to it.
2. **Evidence key**: under **Repository scanning**, the key that fingerprints secrets found in source code, so that no secret is kept. Keep it stable: new key material changes every fingerprint.
3. **Severity weights**: what one asset of each severity costs in the posture score, relative to the others. The score charges each asset for its worst open finding.

Change a value, then save the section. Quantum readiness has no weight: an asset is exposed or it is not.

## Action policy

<figure><picture><source srcset="../.gitbook/assets/keystone-settings-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-settings-actions.webp" alt="The Action policy settings with the In force, Versions, Simulations and Deliveries views and the policy in force with its rules per channel"></picture><figcaption><p>Action policy</p></figcaption></figure>

The action policy says what a finding does after it is graded: which notifications it sends, which tickets it opens, which lifecycle changes it requests and which gates it fails. A tenant version can tighten the protected defaults, never hide one.

1. **In force**: the policy that applies now, and how many rules it has for each channel.
2. **Versions**: stage a new version with **Stage version**, then simulate it and activate it.
3. **Simulations**: every simulation. A version is activated only from its newest simulation, while it is less than 24 hours old and covers every rule and event.
4. **Deliveries**: the notifications, tickets and lifecycle changes sent. They retry on their own; one that failed for good waits for an operator.
5. **Policy**: **Protected defaults**, or the tenant version in force over them.

## Notifications and retention

<figure><picture><source srcset="../.gitbook/assets/keystone-settings-notifications-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-settings-notifications.webp" alt="The Notifications and Retention settings of Keystone"></picture><figcaption><p>Notifications and retention</p></figcaption></figure>

1. **Minimum severity**: notify about findings at this severity and above.
2. **Certificate expiry warning**: how many days before a certificate expires to notify.
3. **Notify on scan failure**: also notify when a scan could not be read to the end, including a scanner that stops reporting.
4. **Scan records**: how many days scans and what they recorded are kept. **Resolved findings** and **Retired assets** below it set the same for their history.

Keystone removes what is older several times a day. The audit log has a record **Old history removed** with what went, how many and the days that were set.

| Setting | What goes | What stays |
| --- | --- | --- |
| **Scan records** | Scans with their jobs, the handshakes and other results they recorded, and what the rules concluded about them, counted from the day of the scan | The last scan of each target and repository, the newest record of each asset at each place, the record that shows where a certificate was last served, the last place of each finding in code and files, and a scan that is still at work. An old scan that holds one of these stays with only this part |
| **Resolved findings** | The finding, its history, its places in code and files and what action policies decided about it, counted from the day it was resolved. The posture trend is kept as long | A finding whose ticket is still open in a connected ticketing system, or for which an action still waits |
| **Retired assets** | Crypto assets and IT assets that scans no longer find, with their records, counted from the day a scan last saw them. The shortest time is 31 days, because the license counts the systems of the last 30 days | An asset while one of its findings is kept, one whose replacement certificate is not in place yet, and one whose key Keystone changed |

Findings that are open, accepted or suppressed always stay, and so does every asset that scans still find. A finding under an exception is suppressed, so it stays as long as the exception. Reports that are finished and assessments keep their own copy of what they name, so they read the same afterwards. When a weakness comes back after its finding was removed, it opens a new finding.

## Report branding

<figure><picture><source srcset="../.gitbook/assets/keystone-settings-branding-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-settings-branding.webp" alt="The Report branding settings with the organization name and footer printed on every export"></picture><figcaption><p>Report branding</p></figcaption></figure>

1. **Organization name**: printed on every exported posture report and CBOM of the tenant.
2. **Report footer**: printed at the foot of each page, such as **Confidential**.

See [Reports](../reports/README.md).

## Who can do what

| To | You need |
| --- | --- |
| See settings | `keystone_targets:read` |
| Change settings and the action policy | `keystone_rules:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A section's save is not available, with a reason | You can see settings but not change them. | Ask for `keystone_rules:manage`. |
| A version cannot be activated | Its newest simulation is older than 24 hours or does not cover every rule and event. | Simulate it again. |

## Next steps

- [Posture Rules](../posture-rules/README.md)
- [Reports](../reports/README.md)
- [Cryptographic posture](../cryptographic-posture/README.md)
