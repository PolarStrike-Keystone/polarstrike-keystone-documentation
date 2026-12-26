---
description: "Find the certificates to replace, follow the certificates Keystone issued until a scan proves them deployed, and follow the governed lifecycle operations that change live keys."
tags: [Keystone, Certificate Lifecycle]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Certificate Lifecycle

Certificate Lifecycle, titled **Cryptographic Lifecycle**, is where weak and expiring certificates are replaced and live keys are changed. Keystone issues the replacement through a certificate authority, and every change to live material waits for a second person and ends only when fresh scan evidence proves it.

Open **Manage Lifecycle**, then **Certificate Lifecycle**.

| You want to | Read |
| --- | --- |
| See which certificates to replace | [Find certificates to replace](#find-certificates-to-replace) |
| Follow a certificate Keystone issued | [Follow issued certificates](#follow-issued-certificates) |
| Follow a change to a live key or certificate | [Follow lifecycle operations](#follow-lifecycle-operations) |
| Replace a certificate now | [Issue a replacement certificate](issue-a-certificate.md) |

## Find certificates to replace

<figure><picture><source srcset="../.gitbook/assets/keystone-clm-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clm.webp" alt="Certificate Lifecycle on Renewal candidates, with the Reason and Key algorithm filters and each certificate to replace with its key, signature and expiry"></picture><figcaption><p>Renewal candidates</p></figcaption></figure>

**Renewal candidates** lists the certificates found by scans that should be replaced.

1. **Operations** and **Issued certificates** are the other two views of the page. See [Follow issued certificates](#follow-issued-certificates) and [Follow lifecycle operations](#follow-lifecycle-operations).
2. **Reason**: **Expired**, **Expiring within 30 days**, **Weak key**, **Weak signature** or **Self-signed**.
3. **Key algorithm**: **RSA**, **EC**, **Ed25519**, **Ed448**, **DSA** or **Other**.
4. Select a certificate, then **Issue a replacement**. See [Issue a replacement certificate](issue-a-certificate.md).

The list starts with the certificate that expires first. A certificate leaves it once a scan no longer finds it weak or expiring.

## Follow issued certificates

<figure><picture><source srcset="../.gitbook/assets/keystone-clm-issued-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clm-issued.webp" alt="Issued certificates with Request certificate, the Status and Key algorithm filters and each certificate Keystone issued with its status, key custody, serial and validity"></picture><figcaption><p>Issued certificates</p></figcaption></figure>

Select **Issued certificates**. Each row is a certificate Keystone issued, from the request to its proof on the service.

1. **Request certificate** issues a certificate that replaces nothing.
2. **Status** narrows the list: **Issuing**, **Answer lost**, **Issued**, **Deployed**, **Verified**, **Retired**, **Revoked** or **Failed**.
3. **Key custody**: **Sealed** when Keystone holds the private key in Secrets.
4. **Deployment proof**: **Record deployment** once the certificate is on the service. A scan then has to see it there before it reads **Verified**.

**Issuance recovery** reads **Not needed** unless the authority's answer was lost; see [Recover an interrupted issuance](issue-a-certificate.md#recover-an-interrupted-issuance). **Lifecycle** offers **Retire** for a verified certificate and **Revoke** while it is valid.

A certificate that the Control Plane signed itself is on its revocation list as soon as the operation runs. Clients that ask for it, through the CRL or OCSP address in the certificate, refuse the connection from then on.

## Follow lifecycle operations

A lifecycle operation changes live material: it turns on automatic rotation for a cloud KMS key, rotates a database's TDE master key, or deploys, verifies, retires or revokes a certificate. Each one moves through the same steps: you preview the change and request it with a reason, a second person approves it, Keystone checks it again and executes it once, and fresh evidence verifies it. No one person can take it from request to execution alone. Select **Operations** to follow them, and see [Request a lifecycle operation](request-a-lifecycle-operation.md).

## Who can do what

| To | You need |
| --- | --- |
| See renewal candidates and issued certificates | `keystone_assets:read` |
| See lifecycle operations | `keystone_lifecycle:read` |
| Issue a certificate, or recover an interrupted issuance | `keystone_clm:issue` |
| Record a deployment, retire or revoke a certificate, request or cancel an operation | `keystone_lifecycle:request` |
| Approve an operation | `keystone_lifecycle:approve` |
| Execute, verify, reconcile or roll back an operation | `keystone_lifecycle:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No renewal candidates** | No certificate found by scans is expiring, weak or self-signed, or nothing has been scanned yet. | Check [Scans](../scans/README.md) before reading it as a healthy estate. |
| **Ask the authority** under **Issuance recovery** | The authority's answer was lost and Keystone cannot recover it on its own. | Inspect the request at the authority. Keystone never sends the same request twice. |
| **Revoke** is not available, with a reason | The authority is a Microsoft AD CS, which takes no request to revoke a certificate, or it is no longer registered. | Revoke at the authority itself, or register it again in [Certificate Authorities](../certificate-authorities/README.md). |

## Next steps

- [Issue a replacement certificate](issue-a-certificate.md)
- [Request a lifecycle operation](request-a-lifecycle-operation.md)
- [Certificate Authorities](../certificate-authorities/README.md)
