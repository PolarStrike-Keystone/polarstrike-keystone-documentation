---
description: "See the keys in your cloud key-management services with their protection, rotation and state, and add a profile that reads a service through its API."
tags: [Keystone, Cloud KMS]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Cloud KMS

Cloud KMS lists the keys in your cloud key-management services, with how each is protected, whether it rotates and its state at the provider. Keystone reads key metadata through the provider's API with a read-only credential, and grades it with the Posture Rules.

Open **Discover**, then **Cloud KMS**.

| You want to | Read |
| --- | --- |
| Review your keys | [Read the key inventory](#read-the-key-inventory) |
| Read a service | [Add a cloud KMS profile](#add-a-cloud-kms-profile) |
| Bound how much is read | [Set the collection limits](#set-the-collection-limits) |
| Know what is graded | [What Keystone grades](#what-keystone-grades) |

## Read the key inventory

<figure><picture><source srcset="../.gitbook/assets/keystone-cloud-kms-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-cloud-kms.webp" alt="The Cloud KMS key inventory with the Scan Profiles tab, the search box and filters, and each key with its provider, key class, protection, automatic rotation and provider state"></picture><figcaption><p>Cloud KMS keys</p></figcaption></figure>

**Key inventory** lists every key read. **Search keys, providers, or algorithms** finds a key.

1. **Scan Profiles**: the services read and when. See [Add a cloud KMS profile](#add-a-cloud-kms-profile).
2. **Resource**: **Logical key** or **Key version**. **Provider**, **Protection** and **Inventory state** beside it narrow the list further.
3. Select a key to open it as a crypto asset, with its checks and where it is used. See [Crypto Assets](../crypto-assets/README.md).
4. **Automatic rotation**: **Enabled**, **Disabled**, **Not applicable** for keys that cannot rotate, or **Not reported**.

**Protection** says whether the key is held in a hardware security module or in software. **Provider state** is the key's state at the provider, such as enabled, disabled or pending deletion.

Turning on automatic rotation for a key is a governed lifecycle operation. Open the key and select **Request lifecycle change**. See [Request a lifecycle operation](../certificate-lifecycle/request-a-lifecycle-operation.md).

## Add a cloud KMS profile

<figure><picture><source srcset="../.gitbook/assets/keystone-cloud-kms-profile-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-cloud-kms-profile-new.webp" alt="The New cloud KMS profile sheet with the name of the service to read and the credential that selects it"></picture><figcaption><p>A new cloud KMS profile</p></figcaption></figure>

Select **Scan Profiles**, then **New cloud KMS profile**.

1. **Targets**: the services this profile reads.
2. **Name**: a label for the service, such as its account and region.
3. **Credential**: a read-only credential to the service. The credential selects the provider and its scope, such as an AWS account, an Azure Key Vault or a Google Cloud project.

## Set the collection limits

<figure><picture><source srcset="../.gitbook/assets/keystone-cloud-kms-profile-limits-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-cloud-kms-profile-limits.webp" alt="The collection limits of a cloud KMS profile: key records, collection pages, duration and diagnostics"></picture><figcaption><p>Collection limits</p></figcaption></figure>

1. **Key records (including versions)**: how many keys and versions one scan reads, 100000 at most.
2. **Total collection pages**: how many pages of the provider's API one scan reads.
3. **Duration (ms)**: how long one scan may take.
4. **Collection diagnostics**: how many problems a scan records before it stops listing them.

Blank limits use the defaults. A scan that reaches a limit stops there and reports partial coverage. Then choose when it scans and create it. See [Create a scan profile](../scans/create-a-scan-profile.md).

## What Keystone grades

| Rule | Severity | Raised when |
| --- | --- | --- |
| KMS key is scheduled for deletion | High | The provider will destroy the key when its waiting period ends |
| KMS key automatic rotation disabled | High | An enabled customer-managed key that can rotate does not |
| KMS key has no key material | Medium | Imported material was never imported or has expired |
| KMS key is unavailable | Medium | The custom or external key store behind the key is disconnected |
| KMS key uses a quantum-vulnerable algorithm | Medium | An enabled RSA, elliptic-curve or other classical public-key key |
| KMS key is AES-128 | Low | A symmetric key below the AES-256 that CNSA 2.0 calls for |
| KMS key uses imported key material | Low | The material was made outside the provider |
| KMS key is software-protected, not HSM-backed | Low | An enabled key held in software |
| KMS key disabled | Low | A key that is turned off |

Every rule can be tuned or turned off in [Posture Rules](../posture-rules/README.md).

## Who can do what

| To | You need |
| --- | --- |
| See keys and profiles | `keystone_targets:read` |
| Create and change profiles | `keystone_targets:manage` |
| Run them | `keystone_scans:execute` |
| Request automatic rotation for a key | `keystone_lifecycle:request` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No cloud KMS keys in inventory** | No cloud KMS profile has run yet. | Add a profile and run it. |
| **Automatic rotation** reads **Not reported** | The credential cannot read the key's rotation setting. | Give the credential read access to key rotation. |
| A note says the editable limits were not reported | The Control Plane did not send its cloud KMS limits. | New profiles use its defaults. Set limits later by editing the profile. |

## Next steps

- [Secret Managers](../secret-managers/README.md)
- [Run a scan](../scans/run-a-scan.md)
- [Findings](../findings/README.md)
