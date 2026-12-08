---
description: "See the secrets in your secret managers by their metadata only: state, versions, rotation and scheduled deletion. Secret values are never requested."
tags: [Keystone, Secret Managers]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Secret Managers

Secret Managers lists the secrets in your secret managers by their metadata: whether each is enabled, whether it rotates, how many versions it has and whether it is scheduled for deletion. Keystone never requests a secret's value.

Open **Discover**, then **Secret Managers**.

## Read the inventory

<figure><picture><source srcset="../.gitbook/assets/keystone-secret-managers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-secret-managers.webp" alt="The Secret Managers metadata inventory with the Scan Profiles tab, the search box and each secret with its provider, scope, provider state, rotation, versions, scheduled deletion and coverage"></picture><figcaption><p>Secret Managers</p></figcaption></figure>

**Metadata inventory** lists every secret read. **Search names, providers, scopes, or identifiers** finds a secret, and **Provider**, **Scope** and **Inventory state** narrow the list.

1. **Scan Profiles**: the secret managers read and when. See [Add a secrets-manager profile](#add-a-secrets-manager-profile).
2. Select a secret to open it as a crypto asset. See [Crypto Assets](../crypto-assets/README.md).
3. **Rotation**: whether the secret rotates. **Rotation period** beside it says how often.

**Scheduled deletion** is when the provider will delete the secret, if it is scheduled. **Coverage** reads **Complete**, or **Partial** when the scan could not read every secret in its scope.

## Add a secrets-manager profile

<figure><picture><source srcset="../.gitbook/assets/keystone-secret-manager-profile-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-secret-manager-profile-new.webp" alt="The New secrets-manager profile sheet with the provider API origin, the provider, the inventory label, the execution namespace and the metadata roots"></picture><figcaption><p>A new secrets-manager profile</p></figcaption></figure>

Select **Scan Profiles**, then **New secrets-manager profile**.

1. **Provider API origin**: the address of the secret manager's API, such as `https://vault.example.com`.
2. **Provider**: **HashiCorp Vault**, **OpenBao**, **AWS Secrets Manager**, **Azure Key Vault secrets** or **Google Secret Manager**.
3. **Inventory label**: a name for what is read. It becomes **AWS region**, **Azure vault name** or **GCP project** for those providers.
4. **Execution namespace**: for Vault and OpenBao, the namespace the credential must belong to before Keystone reads anything.
5. **KV metadata roots (optional)**: for Vault and OpenBao, the paths to read under each key-value mount, one per line. Blank reads every mount from its root.

## Set the credential and limits

<figure><picture><source srcset="../.gitbook/assets/keystone-secret-manager-profile-limits-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-secret-manager-profile-limits.webp" alt="The credential and collection limits of a secrets-manager profile: secrets, versions per secret and recursion depth"></picture><figcaption><p>Credential and limits</p></figcaption></figure>

1. **Credential**: one that reads names, states, versions and rotation. Never one that reads secret values.
2. **Secrets**: how many secrets one scan reads.
3. **Versions/secret**: how many versions of each secret it reads.
4. **Vault recursion depth**: how deep it follows folders in Vault and OpenBao.

The other limits bound pages, response sizes, timeouts and the problems recorded. Blank limits use the defaults. Then choose when it scans and create it. See [Create a scan profile](../scans/create-a-scan-profile.md).

## Who can do what

| To | You need |
| --- | --- |
| See secrets and profiles | `keystone_targets:read` |
| Create and change profiles | `keystone_targets:manage` |
| Run them | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No secret metadata in inventory** | No secrets-manager profile has run yet. | Add a profile and run it. |
| **Coverage** reads **Partial** | The credential could not list every secret, or the scan reached a limit. | Check the credential's read access and the profile's limits. |
| **Rotation** reads **Not reported** | The provider did not say whether the secret rotates. | Check the credential can read rotation settings. |

## Next steps

- [Cloud KMS](../cloud-kms/README.md)
- [Filesystem](../filesystem/README.md)
- [Findings](../findings/README.md)
