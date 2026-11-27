---
description: "Read Certificate posture: certificate validity, expiry runway, issuing authorities, signature and public-key algorithms, and renewal priority."
tags: [Keystone, Certificates]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Certificate posture

Certificate posture summarizes the certificate inventory: how much of it is valid, how much time each certificate has left, who issued it, and which signature and key algorithms are still in use. Use it to plan renewals before the shrinking CA/Browser Forum lifetimes catch you.

In the Keystone navigation, select **Overview** > **Certificate posture** (`/console/keystone/certificate-posture`).

<figure><picture><source srcset="../.gitbook/assets/keystone-certificate-posture-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-certificate-posture.png" alt="Certificate posture with certificate validity and certificates by time to expiry, issuing authority and signature algorithm"></picture><figcaption><p>Certificate posture for the discovered certificates.</p></figcaption></figure>

## What the view shows

| Panel | Content |
| --- | --- |
| **Certificate validity** | Share of certificates that are valid and not near expiry: **expired**, **expiring ≤30d**, **valid**, **no expiry recorded** |
| **Certificates by time to expiry (count)** | Bucketed to the CA/Browser Forum lifetime schedule: 200 days now, 100 from 2027, 47 from 2029 |
| **Certificates by issuing authority (count)** | Who signed the estate |
| **Certificates by signature algorithm (count)** | What signed each certificate, and where SHA-1 and MD5 signatures survive |
| **Certificates by trust origin (count)** | Publicly issued, issued by an authority you operate, or self-signed |
| **Public keys by algorithm (count)** | The public-key algorithm and size behind each certificate |

The related Posture Rules include `cert.expired` (Certificate expired, `critical`), `cert.expiring_7d`, `cert.expiring_30d` (`medium`), `cert.not_yet_valid`, `cert.rsa_under_2048` (`high`) and `cert.ec_under_256` (`high`).

## States and badges

| Message | Meaning |
| --- | --- |
| **Certificate posture is awaiting inventory** | No certificate chains or expiry evidence have been discovered yet. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `keystone_assets:read` (**Keystone Assets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Related

- [Certificate Lifecycle](../certificate-lifecycle/README.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Posture Rules](../posture-rules/README.md)
