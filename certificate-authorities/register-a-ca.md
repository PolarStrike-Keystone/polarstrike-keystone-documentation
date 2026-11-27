---
description: "Connect a certificate authority to Keystone with its template fields and a secret-store credential reference, test it, and enable it for issuance."
tags: [Keystone, Certificate Authorities]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Register a certificate authority

Register the authority Keystone should issue replacement certificates through. Each kind has its own template; secret fields are always references to the secret store.

## Before you begin

- `keystone_ca:manage`: [Permissions](../reference/permissions.md).
- For external kinds, the authority's credential stored as a Core Secret: [Secrets](/docs/platform).
- Network access from the Control Plane to the authority: [Certificate Authorities](README.md).

## Add the authority

1. In the Keystone navigation, select **Manage Lifecycle** > **Certificate Authorities**, then **Add certificate authority**.
2. Under **Authority**, choose the **CA type**: **Control Plane CA**, **HashiCorp Vault PKI**, **Microsoft AD CS** or the ACME type (`acme`).
3. Under **Connection**, enter a **Name**, for example the issuing CA it represents, and complete the template fields for the kind, such as the Vault mount and role, the AD CS certsrv endpoint, or the ACME directory and challenge responder.
4. Choose the credential reference for each secret field.
5. Keep **Enabled (available for issuance)** on and select **Add certificate authority**.

## Test it

Select **Test** on the row. Kinds with a live reachability test check the connection with the stored credential.

{% hint style="success" %}
The authority shows **Enabled** and a healthy **Status**, and appears in the authority list when you issue a certificate.
{% endhint %}

## Troubleshooting

| Symptom | Meaning | What to do |
| --- | --- | --- |
| **Test** fails | The authority or credential was refused. | Check the endpoint and the secret reference. |
| Deleting an authority | New issuance through it stops; issued certificates are unaffected. | Confirm only when no renewal depends on it. |

## Next steps

- [Issue a replacement certificate](../certificate-lifecycle/issue-a-certificate.md)
- [Certificate Lifecycle](../certificate-lifecycle/README.md)
- [Certificate Authorities](README.md)
