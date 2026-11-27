---
description: "Understand the Cloud KMS view: key inventory, rotation and policy posture for AWS KMS, Azure Key Vault and Google Cloud KMS accounts."
tags: [Keystone, Cloud KMS]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Cloud KMS

Cloud KMS inventories the keys in your cloud key-management services and grades their rotation and policy posture. A cloud KMS profile is a label plus a credential reference; Keystone reads key metadata, versions and rotation settings through the provider API.

In the Keystone navigation, select **Discover** > **Cloud KMS** (`/console/keystone/cloud-kms`).

<figure><picture><source srcset="../.gitbook/assets/keystone-cloud-kms-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-cloud-kms.png" alt="Cloud KMS key inventory with keys, rotation state and policy posture"></picture><figcaption><p>Cloud key inventory.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Key inventory** | Each key with its provider, key spec and usage (for example `SYMMETRIC_DEFAULT`, `ENCRYPT_DECRYPT`), rotation state and collection diagnostics |
| **Scan Profiles** | **Cloud KMS profiles** with **New cloud KMS profile** |

Providers are AWS KMS (`aws_kms`), Azure Key Vault (`azure_key_vault`) and Google Cloud KMS (`gcp_cloud_kms`). Collection is bounded by **Key records (including versions)** (default 100000), **Total collection pages** (default 2000), **Duration (ms)** (default 600000) and **Collection diagnostics** (default 256).

Turning on automatic rotation for a key (`kms_enable_rotation`) is a governed lifecycle operation, see [Certificate Lifecycle](../certificate-lifecycle/README.md).

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `keystone_targets:read` (**Keystone Targets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create and edit profiles | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Run a profile | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Create a scan profile](../scans/create-a-scan-profile.md)
- [Request a lifecycle operation](../certificate-lifecycle/request-a-lifecycle-operation.md)

## Related

- [Secret Managers](../secret-managers/README.md)
- [Scans](../scans/README.md)
- [Findings](../findings/README.md)
