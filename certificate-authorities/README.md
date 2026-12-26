---
description: "See the certificate authorities Keystone issues replacement certificates through, the kinds it supports, whether each one is enabled and when it was last tested."
tags: [Keystone, Certificate Authorities]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Certificate Authorities

Certificate Authorities lists the authorities Keystone can have replacement certificates signed by, besides the Control Plane's own. Each one keeps its credential in the secret store, never in the authority's settings.

Open **Manage Lifecycle**, then **Certificate Authorities**.

## Read the list

<figure><picture><source srcset="../.gitbook/assets/keystone-cas-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-cas.webp" alt="Certificate Authorities with the Type and Enabled filters, Add certificate authority and each authority with its type, whether it is enabled and its last test"></picture><figcaption><p>Certificate Authorities</p></figcaption></figure>

1. **Type** narrows the list to kinds of authority. See the table below.
2. **Enabled**: **Enabled** authorities can sign new certificates; **Disabled** ones are kept but cannot.
3. **Add certificate authority** registers a new one. See [Register a certificate authority](register-a-ca.md).
4. **Status**: the result of the last test, and when it ran. **Not tested for this configuration** after the settings change.

| Type | Signs certificates through |
| --- | --- |
| **Managed CA** | The Control Plane's own authority, with no outside system. For internal services. |
| **HashiCorp Vault PKI** | A role on a Vault PKI mount, signed in with a Vault token. |
| **Microsoft AD CS** | The certsrv web enrollment page of an Active Directory certificate authority, with an enrollment account. |
| **ACME** | Any ACME v2 certificate authority, proving each name through a DNS or HTTP challenge. |

## Open an authority

<figure><picture><source srcset="../.gitbook/assets/keystone-ca-edit-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-ca-edit.webp" alt="A certificate authority open for editing with its fixed CA type, its Vault URL, mount and role, and More actions"></picture><figcaption><p>Edit certificate authority</p></figcaption></figure>

Select an authority to open it.

1. **CA type** cannot change once the authority exists. To sign through another kind, add a second authority.
2. The connection settings of its kind, such as **PKI mount** and **PKI role** for Vault. Change one and select **Save changes**.
3. **More actions**: **Test**, **Disable** or **Enable**, and **Delete**. See [Test, disable or delete an authority](register-a-ca.md#test-disable-or-delete-an-authority).

Further down, **Vault token**, or the credential of its kind, is a reference to a secret. Leave it unset to keep the current one. Only a person who may read secrets changes the connection settings of an authority that has a credential, because they say where the credential is sent.

Certificates already issued through an authority stay valid when it is disabled. Only new issuance through it stops. An authority that issued a certificate cannot be deleted.

## Who can do what

| To | You need |
| --- | --- |
| See certificate authorities | `keystone_assets:read` |
| Add, change, test, enable, disable and delete them | `keystone_ca:manage` |

Without `keystone_ca:manage`, an authority does not open from the list.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No certificate authorities configured** | None is registered. Keystone can still issue through the Control Plane's own authority. | Add one if your services must trust another authority. |
| **Status** reads **Error**, with a message under the name | The last test could not reach the authority or was refused. | Read the message, then check its address and credential. |
| **The certificate authority configuration is malformed; refresh before editing.** | The authority's stored settings could not be read. | Refresh the page and open it again. |

## Next steps

- [Register a certificate authority](register-a-ca.md)
- [Issue a replacement certificate](../certificate-lifecycle/issue-a-certificate.md)
- [Certificate Lifecycle](../certificate-lifecycle/README.md)
