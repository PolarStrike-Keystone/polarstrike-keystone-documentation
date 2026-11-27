---
description: "Understand the Secret Managers view: a metadata-only inventory of secret state, versions, rotation, protection and deletion posture across Vault, OpenBao and cloud secret managers."
tags: [Keystone, Secret Managers]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Secret Managers

Secret Managers inventories secret metadata: names, state, versions, rotation, protection and deletion posture. Secret values are never requested.

In the Keystone navigation, select **Discover** > **Secret Managers** (`/console/keystone/secret-managers`).

<figure><picture><source srcset="../.gitbook/assets/keystone-secret-managers-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-secret-managers.png" alt="Secret Managers metadata inventory with secrets, versions, rotation and deletion posture"></picture><figcaption><p>Metadata-only secret inventory.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Metadata inventory** | Each secret's state, versions, rotation, protection and deletion posture |
| **Scan Profiles** | **Secrets-manager profiles** with **New secrets-manager profile** |

Supported providers are **HashiCorp Vault**, **OpenBao**, **AWS Secrets Manager**, **Azure Key Vault secrets** and **Google Secret Manager**. A profile names the provider API origin and a credential reference; for Azure also the **Azure vault name**. Collection is bounded by **Secrets**, **Versions/secret** and **Vault recursion depth** (default 32).

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `keystone_targets:read` (**Keystone Targets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create and edit profiles | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Run a profile | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Create a scan profile](../scans/create-a-scan-profile.md)
- [Run a scan](../scans/run-a-scan.md)

## Related

- [Cloud KMS](../cloud-kms/README.md)
- [Filesystem](../filesystem/README.md)
- [Findings](../findings/README.md)
