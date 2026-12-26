---
description: "Read the certificate inventory at a glance: how much is valid, what to renew first, how much time each certificate has left, who issued it, and which signature and key algorithms are still in use."
tags: [Keystone, Certificates]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Certificate posture

Certificate posture summarizes every certificate Keystone found: how much of it is valid, what needs replacing first, how much time each certificate has left, who issued it, and which algorithms sign and protect it. Use it to plan renewals before the shorter certificate lifetimes of the coming years catch you out.

Open **Overview**, then **Certificate posture**.

## Read validity and the renewal queue

<figure><picture><source srcset="../.gitbook/assets/keystone-certificate-posture-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-certificate-posture.webp" alt="Certificate posture with the certificate validity score, the renewal queue, and certificates by time to expiry and by issuing authority"></picture><figcaption><p>Certificate posture</p></figcaption></figure>

1. **Certificate validity** is the share of certificates that are valid and not near expiry, out of 100. Below the bar, **expired**, **expiring in 30 days** and **valid** each open those certificates in [Crypto Assets](../crypto-assets/README.md). Certificates without an expiry date count as **no expiry recorded**.
2. **Renewal queue** lists the certificates to replace first: expired, expiring, with a weak key or signature, or self-signed, soonest expiry first. Select one to open it. **Certificate Lifecycle** opens the full list, where you issue replacements. See [Certificate Lifecycle](../certificate-lifecycle/README.md).
3. **Certificates by time to expiry (count)** groups certificates by the time they have left, in steps that follow the shrinking maximum lifetime of public certificates: 200 days now, 100 days from 2027 and 47 days from 2029. **Renewals** opens Certificate Lifecycle.
4. **Certificates by issuing authority (count)** shows who signed the certificates. One authority holding most of them is a risk of its own on renewal day. **Authorities** opens [Certificate Authorities](../certificate-authorities/README.md).

**Export**, at the top right, downloads the page as a PDF or the tenant's data. See [Reports](../reports/README.md#export-a-page-or-the-data).

## Read algorithms and trust

<figure><picture><source srcset="../.gitbook/assets/keystone-certificate-posture-keys-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-certificate-posture-keys.webp" alt="Certificates by signature algorithm and by trust origin, and public keys by algorithm"></picture><figcaption><p>Algorithms and trust</p></figcaption></figure>

Scroll down.

1. **Certificates by signature algorithm (count)**: what signed each certificate. An algorithm that is no longer collision-resistant, such as SHA-1 or MD5, shows in the high severity colour.
2. **Certificates by trust origin (count)**: **Publicly issued**, **Certificate authority** (issued by an authority you operate) or **Self-signed**. Select a part of the legend to hide it.
3. **Public keys by algorithm (count)**: the algorithm and size of the public key behind each certificate and endpoint, such as RSA-2048 or EC-256.

## Who can do what

| To | You need |
| --- | --- |
| See certificate posture | `keystone_assets:read` |
| Open the renewal queue and replace certificates | `keystone_assets:read`, then see [Certificate Lifecycle](../certificate-lifecycle/README.md#who-can-do-what) |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Certificate posture is awaiting inventory** | No certificate has been discovered yet. | Select **Add a scan target** and scan a network. See [Quickstart](../quickstart.md). |
| **No certificate needs replacing.** | No certificate is expired, expiring, weak or self-signed. | Nothing to do. |
| **Issuer not reported** in the renewal queue | The scan did not read the issuer of that certificate. | Scan the endpoint again. |
| **No subject or SAN** | The certificate names no subject or alternative name. | Open it to see what else identifies it. |

## Next steps

- [Certificate Lifecycle](../certificate-lifecycle/README.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Posture Rules](../posture-rules/README.md)
