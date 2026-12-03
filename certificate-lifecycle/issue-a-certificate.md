---
description: "Issue a strong replacement certificate for a renewal candidate through a configured certificate authority and collect its one-time private key export."
tags: [Keystone, Certificate Lifecycle]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Issue a replacement certificate

Replace an expiring, weak or self-signed certificate with a strong one issued through a configured certificate authority. Keystone generates the key, seals it in shared Secrets and offers the private key export once.

## Before you begin

- `keystone_clm:issue`: [Permissions](../reference/permissions.md).
- The built-in authority, or a configured, enabled one: [Register a certificate authority](../certificate-authorities/register-a-ca.md).
- A renewal candidate from discovery: [Certificate Lifecycle](README.md).

## Issue

1. In the Keystone navigation, select **Manage Lifecycle** > **Certificate Lifecycle**.
2. Under **Renewal candidates**, select **Issue a replacement** on the certificate, or **Request certificate** for a new one.
3. Under **Names**, enter the **Service name** and every other name or address clients reach it by. A replacement starts with the names of the certificate it replaces.
4. Under **Key**, choose **ECDSA P-256** or **ECDSA P-384**.
5. Under **Authority**, choose who signs it. For the **Built-in authority**, choose how long it is valid: 30, 90, 180 or 397 days. Every other authority decides that itself.
6. Select **Issue certificate**, save the one-time export, then select **Done**.

The certificate authenticates a TLS server and nothing else. Clients of the built-in authority must trust the Control Plane's certificate authority.

{% hint style="danger" %}
The private key is exported in the issuance response only once. After you close the dialog, deployment integrations resolve the key from Secrets by reference; nobody can export it again from the Console.
{% endhint %}

{% hint style="success" %}
The certificate appears under **Issued certificates** with **Key custody** **Sealed**. After you deploy it, a scan of the endpoint resolves the original finding.
{% endhint %}

## Recover an ambiguous issuance

If the authority's answer was lost, **Issuance recovery** shows **Finalize safely** or **Resume exact request**. Keystone inspects the authority and recovers the exact prior result; it never resubmits an outcome-ambiguous issuance.

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **The issuing certificate authority is no longer configured.** | The authority was removed. | Register it again or choose another. |
| **Issuance failed** | The authority refused the request. | Read the code shown with the message. |

## Next steps

- [Request a lifecycle operation](request-a-lifecycle-operation.md)
- [Verify a change](../findings/verify-a-change.md)
- [Certificate Authorities](../certificate-authorities/README.md)
