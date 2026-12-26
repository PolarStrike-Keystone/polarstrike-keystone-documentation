---
description: "Browse every certificate, key, protocol and endpoint Keystone found or imported, with the evidence each one was built from, the rules it was checked against and the IT assets it protects."
tags: [Keystone, Inventory, Crypto assets]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Crypto Assets

Crypto Assets is the cryptographic inventory of the estate: every certificate, TLS endpoint, key, protocol and code usage that Keystone discovered or imported, from the first time it was seen to the last. Each object keeps the evidence it was built from and the result of every rule it was checked against.

Open **Inventory**, then **Crypto Assets**.

| You want to | Read |
| --- | --- |
| Find a certificate, key or endpoint | [Find an object](#find-an-object) |
| Read the evidence behind an object | [Open an object](#open-an-object) |
| See which rules an object passes or fails | [Read the checks](#read-the-checks) |
| See what depends on an object | [See what an object protects](#see-what-an-object-protects) |

## Find an object

<figure><picture><source srcset="../.gitbook/assets/keystone-crypto-assets-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-crypto-assets.webp" alt="Crypto Assets with the search box, the Type, State and Certificate status filters and each asset with its type, state and when it was first and last seen"></picture><figcaption><p>Crypto Assets</p></figcaption></figure>

1. **Search assets** finds an object by its name, such as a host, a certificate subject or a file.
2. **Type** narrows the list to kinds of object, such as **Certificate**, **TLS endpoint**, **DNS zone**, **KMS key** or **Filesystem cryptographic artifact**.
3. **State**: **Active** or **Gone (not seen in the latest scan)**. A gone object is kept with its evidence for the time under **Retired assets** in [Settings](../settings/README.md#notifications-and-retention).
4. **Certificate status**: **Expired**, **Expiring (30 days or less)**, **Valid** or **No expiry recorded**.
5. Select an object to open it. See [Open an object](#open-an-object).

| Column | Shows |
| --- | --- |
| **Asset** | The object's name: a certificate subject, an endpoint, a zone or a place in the code. |
| **Type** | The kind of object. |
| **State** | Whether the latest scan that covers it still sees it. |
| **First seen** and **Last seen** | When a scan or import first and last reported it. |

## Open an object

<figure><picture><source srcset="../.gitbook/assets/keystone-crypto-asset-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-crypto-asset-sheet.webp" alt="A certificate open in its sheet with its facts, the Cryptography, Checks, Findings and Protection reach tabs, the list of evidence sections and More actions"></picture><figcaption><p>A crypto asset</p></figcaption></figure>

1. The facts of the object. For a certificate: **Type**, **Key**, **Issuer**, **Expires**, **State**, and when it was first and last seen.
2. **Cryptography**, **Checks**, **Findings** and **Protection reach**: the evidence, the rules, the findings and the IT assets behind the object. An object found in code opens on a **Code** tab with the source around it.
3. The evidence sections. For a certificate: its identity, its validation, trust and revocation, where it was observed, every reported field, its key usage, stapled OCSP checks and its names. Select a section to show it.
4. **More actions**: **Findings for this object** opens the findings queue for it. For a KMS key or a database endpoint, **Lifecycle operations** opens the key operations of [Certificate Lifecycle](../certificate-lifecycle/README.md).

For a cloud KMS key without automatic rotation, or for a database endpoint, the sheet also offers **Request lifecycle change**. See [Request a lifecycle operation](../certificate-lifecycle/request-a-lifecycle-operation.md).

## Read the checks

<figure><picture><source srcset="../.gitbook/assets/keystone-crypto-asset-checks-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-crypto-asset-checks.webp" alt="The Checks tab of a crypto asset with the Result, Severity and Area filters and every rule the object was checked against with its result"></picture><figcaption><p>Checks</p></figcaption></figure>

Select **Checks**. Each row is a Posture Rule the object was checked against at its last scan.

1. **Result** narrows the rules to the results you pick. See the table below.
2. **Area** narrows them to a part of cryptography, such as certificates or protocols. **Severity**, beside **Result**, narrows them to the rule's severity.
3. **Result** of the rule for this object. Select a row to open the rule in [Posture Rules](../posture-rules/README.md).

| Result | Means |
| --- | --- |
| **Found** | The rule matched: there is a finding. |
| **Could not be evaluated** | The rule failed to run on this object. |
| **Not determined** | A value the rule needs was not observed. The last column names it. |
| **Excepted** | A scoped exception covers the object. |
| **Passed** | The rule did not match. |

## See what an object protects

<figure><picture><source srcset="../.gitbook/assets/keystone-crypto-asset-reach-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-crypto-asset-reach.webp" alt="The Protection reach tab of a certificate with how many IT assets it protects, their internet exposure, the highest exploitability and the protected IT assets"></picture><figcaption><p>Protection reach</p></figcaption></figure>

Select **Protection reach**. Use it to judge the impact of replacing or revoking the object.

1. **Protected assets**, **Internet exposure** and **Highest exploitability**: how many IT assets depend on the object, whether any of them faces the internet, and the worst exploitability among them.
2. The protected IT assets. Select one to open it in [IT Assets](../it-assets/README.md).

## Who can do what

| To | You need |
| --- | --- |
| See crypto assets and their reach | `keystone_assets:read` |
| See their checks and findings | `keystone_findings:read` |
| Request a lifecycle change | `keystone_lifecycle:request` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Not seen in the latest covering scan. Previously collected evidence remains available.** | The object is **Gone**: the last scan that covers it did not see it. | Nothing, if it was retired. Otherwise check the scan reached it. |
| **No checks yet** | No scan has checked the object since it was found. | Run the scan that covers it. |
| **No protected assets linked** | No IT asset is known to use the object. | Nothing. An imported or stored object often has none. |
| **Object details unavailable** | The object could not be read. | Select **Try again**. |

## Next steps

- [IT Assets](../it-assets/README.md)
- [Findings](../findings/README.md)
- [Certificate posture](../certificate-posture/README.md)
