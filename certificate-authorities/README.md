---
description: "Understand Certificate Authorities: the issuance authorities Keystone issues replacement certificates through, their kinds and credential references."
tags: [Keystone, Certificate Authorities]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Certificate Authorities

Certificate Authorities lists the issuance authorities Keystone issues replacement certificates through, with their trust and credential references. The issuance credential is held by reference in the secret store, never stored inline.

In the Keystone navigation, select **Manage Lifecycle** > **Certificate Authorities** (`/console/keystone/certificate-authorities`).

<figure><picture><source srcset="../.gitbook/assets/keystone-certificate-authorities-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-certificate-authorities.png" alt="Certificate Authorities list with name, type, enabled state, status and actions"></picture><figcaption><p>Configured certificate authorities.</p></figcaption></figure>

## Authority kinds

| Kind | Name | How it issues |
| --- | --- | --- |
| `internal` | Control Plane CA | The built-in PolarStrike CA issues immediately, with no external system. For internal and private-PKI certificates. |
| `vault-pki` | HashiCorp Vault PKI | Signs the CSR with a Vault PKI secrets engine role on a mount, authenticating with a Vault token. |
| `ad-cs` | Microsoft AD CS | Enrolls against a certsrv Web Enrollment endpoint that permits HTTPS Basic authentication. |
| `acme` | ACME (any ACME CA) | Orders and revokes with any RFC 8555 ACME v2 CA through DNS-01 or HTTP-01 challenges. |

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Name**, **Type**, **Enabled**, **Status**, **Actions** |
| Filter | **Managed** or **External** |
| Actions | **Add certificate authority**, **Test**, **Delete** |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View authorities | `keystone_assets:read` (**Keystone Assets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Add, update, test, remove | `keystone_ca:manage` (**Keystone Certificate Authorities Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Register a certificate authority](register-a-ca.md)

## Related

- [Certificate Lifecycle](../certificate-lifecycle/README.md)
- [Settings](../settings/README.md)
- [Secrets](/docs/platform)
