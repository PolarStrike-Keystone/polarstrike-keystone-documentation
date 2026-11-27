---
description: "Understand Crypto Assets: the lifecycle-tracked certificates, keys, protocols and TLS endpoints Keystone discovered, with their evidence and state."
tags: [Keystone, Crypto Assets, CBOM]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Crypto Assets

Crypto Assets is the cryptographic bill of materials of your estate: every certificate, key, protocol and TLS endpoint Keystone discovered or imported, tracked from first to last observation. Each asset keeps the evidence it was built from, such as the negotiated TLS session, the certificate chain or the key parameters.

In the Keystone navigation, select **Inventory** > **Crypto Assets** (`/console/keystone/assets`). The old `/keystone/certificates` route opens this view filtered to certificates, and `/keystone/assets/<id>` opens one asset.

<figure><picture><source srcset="../.gitbook/assets/keystone-crypto-assets-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-crypto-assets.png" alt="Crypto Assets table with asset, type, state, first seen and last seen"></picture><figcaption><p>Certificates, keys, protocols and endpoints in the inventory.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Asset**, **Type**, **State**, **First seen**, **Last seen** |
| Filters | **Type**, **State**, **Certificate status**, **Matching** |
| Tabs | **Coverage** and **Inventory** |
| Asset sheet | The asset's evidence, for example TLS session, certificate chain and key parameters, and its findings |

Filters can be saved as an inventory view and the table exported to CSV.

## States and badges

| Value | Meaning |
| --- | --- |
| **Awaiting scan** | Coverage exists but no scan has completed |
| `active` | Seen by the latest evidence |
| `gone` | No longer observed by its source; kept for the **Retired (gone) assets** retention window in [Settings](../settings/README.md) |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View assets, save inventory views | `keystone_assets:read` (**Keystone Assets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Related

- [IT Assets](../it-assets/README.md)
- [Findings](../findings/README.md)
- [Generate a report](../reports/generate-a-report.md)
