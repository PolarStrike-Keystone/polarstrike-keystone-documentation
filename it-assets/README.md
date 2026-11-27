---
description: "Understand IT Assets: the hosts, services and applications that use cryptography, with business impact, exposure and cryptographic exploitability."
tags: [Keystone, IT Assets, Inventory]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# IT Assets

IT Assets lists the hosts, services and applications that depend on the discovered cryptography. Each asset combines its business impact and exposure with the exploitability of its cryptographic objects, so you can fix the weaknesses that matter most first.

In the Keystone navigation, select **Inventory** > **IT Assets** (`/console/keystone/it-assets`). A link of the form `/keystone/it-assets/<id>` opens the asset's sheet.

<figure><picture><source srcset="../.gitbook/assets/keystone-it-assets-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-it-assets.png" alt="IT Assets table with asset type, business impact, exposure and exploitability"></picture><figcaption><p>IT assets found by the network scans.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **IT Asset**, **Type**, **Business impact**, **Exposure**, **Exploitability** |
| Filters | **Exploitability**, **Business impact**, **Exposure**, **Matching** |
| Asset sheet | **Host and service** (**Asset**, **Host**, **Port**, **Type**, **Inventory state**, **Asset ID**), **Assessment** (**Exploitability**, **Cryptographic objects**, **Findings**, **Why this score?**), **Observation history** (**First seen**, **Last seen**, **Discovered by**), **Business context** |

## Set business context

1. Open the asset, or select several rows.
2. Under **Business context**, set **Business impact** and **Exposure**: **Internet-facing**, **Perimeter (DMZ)**, **Internal** or **Not assessed**. You can also set how long the protected data must remain confidential.
3. The exploitability score is recomputed with the new context.

## States and badges

| Value | Meaning |
| --- | --- |
| **Unclassified** | No business impact set |
| **Unmeasured** | No exploitability measured yet |
| **No IT assets in scope** | No profile has run; select **Open network scan profiles** |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View assets | `keystone_assets:read` (**Keystone Assets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Set business impact and exposure | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Related

- [Crypto Assets](../crypto-assets/README.md)
- [Findings](../findings/README.md)
- [Reports](../reports/README.md)
