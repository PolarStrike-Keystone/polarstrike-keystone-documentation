---
description: "Register a certificate authority for Keystone to issue replacement certificates through, with its credential kept in the secret store, then test it."
tags: [Keystone, Certificate Authorities]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Register a certificate authority

Register an authority when your services must trust certificates from it rather than from the Control Plane. Each kind has its own settings, and every credential is a reference to a secret, never typed into the form.

Before you start, you need `keystone_ca:manage`. Store the authority's credential as a secret first, and make sure the Control Plane can reach the authority over the network.

## Add the authority

<figure><picture><source srcset="../.gitbook/assets/keystone-ca-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-ca-add.webp" alt="The Add a certificate authority sheet with HashiCorp Vault PKI chosen as the CA type, the name, the Vault address, mount and role, and Add certificate authority"></picture><figcaption><p>Add a certificate authority</p></figcaption></figure>

Open **Manage Lifecycle**, then **Certificate Authorities**, and select **Add certificate authority**.

1. **CA type**: the kind of authority. Its settings appear under **Connection** once you choose it.
2. **Name**: how the authority is shown when you issue a certificate, such as the issuing CA it stands for.
3. The address of the authority, such as the **Vault URL**.
4. The rest of the settings of its kind, such as the **PKI mount** and **PKI role** for Vault. Further down, a credential reference and **Enabled (available for issuance)**.
5. **Add certificate authority** registers it.

| Type | Settings to have ready |
| --- | --- |
| **HashiCorp Vault PKI** | **Vault URL**, **PKI mount**, **PKI role**, and the **Vault token** as a secret. A **Namespace (Enterprise)** if you use one. |
| **Microsoft AD CS** | **Enrollment base URL (certsrv)**, **Enrollment username**, **Certificate template**, and the **Enrollment password** as a secret. |
| **ACME** | **ACME directory URL**, **Account contact email**, **Challenge type**, **Challenge responder URL**, and the account and responder credentials as one secret. You also accept the authority's terms of service. |

Every kind also takes an **Additional trusted CA bundle (PEM)** when the authority's own address uses a certificate the Control Plane does not trust yet. Paste the certificates, or select **Choose a file** below the field to read them from a file on your computer.

## Test, disable or delete an authority

<figure><picture><source srcset="../.gitbook/assets/keystone-ca-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-ca-actions.webp" alt="The More actions menu of a certificate authority with Test, Disable and Delete"></picture><figcaption><p>Test, disable or delete</p></figcaption></figure>

Select the authority in the list, then **More actions**.

1. **Test** reaches the authority with the stored credential. The result shows under **Status** in the list.
2. **Disable** keeps the authority but stops new issuance through it. **Enable** takes it back.
3. **Delete** removes an authority that never issued a certificate, after you confirm. One that did stays for the record of its certificates, so disable it instead.

{% hint style="success" %}
The authority reads **Enabled** with a healthy **Status**, and it appears under **Signed by** when you issue a certificate. See [Issue a replacement certificate](../certificate-lifecycle/issue-a-certificate.md).
{% endhint %}

## Who can do what

| To | You need |
| --- | --- |
| Add, change, test, enable, disable and delete authorities | `keystone_ca:manage` |
| Issue a certificate through one | `keystone_clm:issue` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Add certificate authority** is not available, with a reason | A required setting or the credential is missing. | Complete every field marked required and choose the secret. |
| **Test** leaves **Status** at **Error** | The authority could not be reached, or it refused the credential. | Check the address, the trusted CA bundle and the secret. |
| A message that the address **cannot be used** | It is not an HTTPS address, its name is not known, or it is a link-local or cloud metadata address, such as `169.254.169.254`. | Enter the address of the authority itself. An address inside your network is allowed. |
| The authority is missing under **Signed by** | It is disabled. | Select it, then **More actions** and **Enable**. |
| **Revoke** is not available on its certificates | Microsoft AD CS takes no request to revoke a certificate. | Revoke it in the console of the Windows certificate authority. |

## Next steps

- [Issue a replacement certificate](../certificate-lifecycle/issue-a-certificate.md)
- [Certificate Authorities](README.md)
- [Certificate Lifecycle](../certificate-lifecycle/README.md)
