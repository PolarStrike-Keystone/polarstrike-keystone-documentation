---
description: "See the hosts and services that depend on the discovered cryptography, how exploitable each one is, and set the business impact, exposure and data lifetime that weigh its score."
tags: [Keystone, Inventory, IT assets]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# IT Assets

IT Assets lists the hosts and services that use the cryptography Keystone found. Each one has an exploitability score: its open findings, weighted by how much the business depends on it and how exposed it is. Fix the assets at the top of the list first.

Open **Inventory**, then **IT Assets**.

| You want to | Read |
| --- | --- |
| Find the most exploitable assets | [Read the list](#read-the-list) |
| See why an asset scores as it does | [Open an asset](#open-an-asset) |
| Weigh an asset by its importance | [Set the business context](#set-the-business-context) |
| See the cryptography an asset uses | [See an asset's cryptography](#see-an-assets-cryptography) |

## Read the list

<figure><picture><source srcset="../.gitbook/assets/keystone-it-assets-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-it-assets.webp" alt="IT Assets with the Exploitability, Business impact and Exposure filters and each IT asset with its type, business impact, exposure and exploitability"></picture><figcaption><p>IT Assets</p></figcaption></figure>

1. **Exploitability** narrows the list to the levels you pick, from **Critical** to **None**.
2. **Business impact** narrows it to **Critical**, **High**, **Moderate** or **Low**.
3. **Exposure** narrows it to **Internet-facing**, **Perimeter (DMZ)**, **Internal** or **Not assessed**.
4. **Export CSV** downloads the list as it is filtered.
5. Select an asset to open it. See [Open an asset](#open-an-asset).

The list starts with the most exploitable assets. **Search IT assets** finds an asset by its host or service. Tick several assets to set the same business impact on all of them: **Set business impact** then offers **Critical**, **High**, **Moderate** and **Low** above the table.

## Open an asset

<figure><picture><source srcset="../.gitbook/assets/keystone-it-asset-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-it-asset-sheet.webp" alt="An IT asset open in its sheet with its type, state, exploitability and when it was seen, the Overview, Cryptography and Findings tabs, and why it scores as it does"></picture><figcaption><p>An IT asset</p></figcaption></figure>

At the top, **Type**, **State**, **Exploitability**, **Discovered by** and when it was **First seen** and **Last seen**.

1. **Overview**, **Cryptography** and **Findings**: the score and the business context, the objects the asset uses, and its findings.
2. **Why this score**: the score is worked out from the open findings of today's cryptography. Post-quantum findings are assessed on their own, in [Post-quantum migration](../post-quantum-migration/README.md).
3. **Weighted base**: each open finding counts by its severity, such as 25 for a critical finding and 10 for a high one.
4. **Score**: the base, multiplied by the business impact and the exposure, up to 100. The level follows from the score: **critical** from 60, **high** from 30, **medium** from 10, **low** above 0.

Resolving or accepting a finding removes its weight at once.

## Set the business context

<figure><picture><source srcset="../.gitbook/assets/keystone-it-asset-context-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-it-asset-context.webp" alt="The Business context of an IT asset with its business impact, its exposure and how long the data it protects must stay confidential"></picture><figcaption><p>Business context</p></figcaption></figure>

On **Overview**, scroll to **Business context**. A change applies as soon as you choose it, and the score above is worked out again.

1. **Business impact**: **Critical**, **High**, **Moderate** or **Low**. The more the business depends on the asset, the more its findings weigh.
2. **Exposure**: **Internet-facing**, **Perimeter (DMZ)**, **Internal** or **Not assessed**. A note under it says whether a scan or a person set it.
3. **Protected-data lifetime**: how many days the data the asset protects must stay secret. Select **Save**, or **Mark unknown** to clear it. Keystone uses it only to order the post-quantum migration of key establishment; a certificate's expiry never stands in for it.

## See an asset's cryptography

<figure><picture><source srcset="../.gitbook/assets/keystone-it-asset-crypto-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-it-asset-crypto.webp" alt="The Cryptography tab of an IT asset with its endpoint evidence, certificates and other cryptographic objects"></picture><figcaption><p>An IT asset's cryptography</p></figcaption></figure>

Select **Cryptography**, then **Certificates**.

1. **Endpoint evidence**, **Certificates** and **Other objects**: the evidence of the asset's TLS endpoint, the certificates it presented, and its keys and protocols.
2. Each certificate the asset presented, with its role, its public key and the date it is valid until. Select one to open it in [Crypto Assets](../crypto-assets/README.md).

**Findings**, the last tab, lists the asset's findings. Select one to open it beside the asset.

## Who can do what

| To | You need |
| --- | --- |
| See IT assets | `keystone_assets:read` |
| See their findings | `keystone_findings:read` |
| Set the business impact, exposure and protected-data lifetime | `keystone_targets:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No IT assets in scope** | No scan has run yet. | Select **Open network scan profiles** and run a profile. See [Run a scan](../scans/run-a-scan.md). |
| The business context cannot be changed, with a note | Your role cannot change it. | Ask for `keystone_targets:manage`. |
| **Enter a whole number from 1 to 36,500 days** | The protected-data lifetime is not a whole number of days in range. | Enter a number of days from 1 to 36,500. |
| **Exposure** reads **Not assessed** | No scan or person has said how exposed the asset is. | Choose the exposure yourself. |

## Next steps

- [Crypto Assets](../crypto-assets/README.md)
- [Findings](../findings/README.md)
- [Post-quantum migration](../post-quantum-migration/README.md)
