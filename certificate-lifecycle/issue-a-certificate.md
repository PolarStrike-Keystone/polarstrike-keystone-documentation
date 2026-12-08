---
description: "Replace a weak, expiring or self-signed certificate with a strong one issued through a certificate authority, save its private key once, and record the deployment so a scan can prove it."
tags: [Keystone, Certificate Lifecycle, Certificates]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Issue a replacement certificate

Keystone generates a new key, has a certificate authority sign a TLS server certificate for it, and seals the key in Secrets. You deploy it on the service yourself; a fresh scan then proves it is there.

Before you start, you need `keystone_clm:issue`, and `keystone_lifecycle:request` to record the deployment. To sign with your own authority rather than the Control Plane's, register it first. See [Register a certificate authority](../certificate-authorities/register-a-ca.md).

## Issue the replacement

<figure><picture><source srcset="../.gitbook/assets/keystone-clm-issue-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clm-issue.webp" alt="The Replace a certificate sheet with the certificate it replaces, the service name and other names, the key algorithm, the Authority section and Issue certificate"></picture><figcaption><p>Replace a certificate</p></figcaption></figure>

Open **Manage Lifecycle**, then **Certificate Lifecycle**. On **Renewal candidates**, select the certificate, then **Issue a replacement**. To issue a certificate that replaces nothing, select **Request certificate** on **Issued certificates** instead.

1. **Replaces**: the certificate being replaced, with its issuer, key and expiry.
2. **Names**: the **Service name** and the **Other names** clients reach the service by. A replacement starts with the names of the certificate it replaces. Every name is in the certificate.
3. **Key**: the **Algorithm**, **ECDSA P-256** or **ECDSA P-384**.
4. **Authority**, further down the sheet: **Signed by** the **Built-in authority** or a certificate authority you registered. For the built-in authority, **Valid for** sets how long the certificate lasts; any other authority decides that itself.
5. **Issue certificate** issues it.

Keystone then shows the **Certificate (PEM)** and the private key. Save both, tick **I have saved the private key.** and select **Done**.

{% hint style="danger" %}
The private key is shown once. After you close the dialog nobody can export it from the Console again; deployment tools fetch it from Secrets by reference.
{% endhint %}

The certificate authenticates a TLS server and nothing else. Clients of a certificate from the built-in authority must trust the Control Plane's certificate authority.

## Record the deployment

<figure><picture><source srcset="../.gitbook/assets/keystone-clm-record-deployment-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clm-record-deployment.webp" alt="The Record certificate deployment dialog with the scan workspace link, when the deployment completed, its change reference, the audit reason and Preview deployment"></picture><figcaption><p>Record certificate deployment</p></figcaption></figure>

Deploy the certificate and its key on the service through your usual change process. Then, on **Issued certificates**, select **Record deployment** on its row.

1. **Open scan workspace**: run a complete scan of the service after the deployment. Only scan evidence proves the certificate is there; this form never does.
2. **Deployment completed at**: when the certificate went live. Only scans from that moment on count.
3. **Change or delivery reference**: the change number or delivery receipt. Never paste a key, token or password.
4. **Audit reason**: why you record it, at least 8 characters.
5. **Preview deployment** shows the endpoints that will be checked. Then **Request approval** sends it to a second person.

Once approved and executed, the certificate reads **Deployed**. When the fresh scan sees it on every endpoint the old one was on, it reads **Verified** and the finding against the old certificate is resolved. See [Request a lifecycle operation](request-a-lifecycle-operation.md).

## Recover an interrupted issuance

If the authority's answer was lost, the certificate reads **Indeterminate** and **Issuance recovery** offers **Finalize safely** or **Resume exact request**. Keystone then reads the authority and keeps the exact certificate it issued the first time, with the key it already sealed. It never sends a second request that could issue a second certificate. Give a **Reconciliation reason** of at least 8 characters, then select **Finalize issuance** or **Resume issuance**.

## Who can do what

| To | You need |
| --- | --- |
| Issue a certificate, or recover an interrupted issuance | `keystone_clm:issue` |
| Record a deployment | `keystone_lifecycle:request` |
| Approve the deployment | `keystone_lifecycle:approve` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Issue certificate** is not available, with a reason | A name is missing or not valid, or your role cannot issue. | Correct the names, or ask for `keystone_clm:issue`. |
| **The other authorities could not be read, so only the built-in one can be chosen.** | The list of registered authorities did not load. | Close the sheet and open it again, or issue through the built-in authority. |
| The certificate reads **Failed** | The authority refused the request. | Read the reason under the status, correct it at the authority, then issue again. |
| **Provider recovery required** | Keystone cannot recover the lost answer on its own. | Inspect the request at the authority. |
| It stays **Deployed** after a scan | The scan did not see the new certificate on every endpoint. | Check each endpoint serves it, then run a complete scan again. |

## Next steps

- [Request a lifecycle operation](request-a-lifecycle-operation.md)
- [Certificate Authorities](../certificate-authorities/README.md)
- [Certificate Lifecycle](README.md)
