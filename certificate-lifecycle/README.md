---
description: "Understand Certificate Lifecycle: renewal candidates, managed certificate issuance with sealed private keys, and governed lifecycle operations with approval, execution and independent verification."
tags: [Keystone, Certificate Lifecycle]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Certificate Lifecycle

Certificate Lifecycle, titled **Cryptographic Lifecycle**, covers certificate issuance, key rotation, approval and independent verification. It lists the certificates that should be replaced, issues strong replacements through a configured certificate authority, and runs governed lifecycle operations that a second operator approves and Keystone verifies against fresh evidence.

In the Keystone navigation, select **Manage Lifecycle** > **Certificate Lifecycle** (`/console/keystone/clm`).

<figure><picture><source srcset="../.gitbook/assets/keystone-certificate-lifecycle-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-certificate-lifecycle.png" alt="Cryptographic Lifecycle with renewal candidates and issued certificates"></picture><figcaption><p>Renewal candidates and issued certificates.</p></figcaption></figure>

## What the view shows

| Section | Content |
| --- | --- |
| **Renewal candidates** | Certificates that should be replaced (expiring, weak key, weak signature or self-signed): **Subject**, **Key**, **Signature**, **Expires**, with **Issue** or **Replace** |
| **Issued certificates** | Managed replacements: **Subject**, **Key algo**, **Status**, **Key custody**, **Serial**, **Valid until**, **Issued**, **Replacement**, **Issuance recovery**, **Deployment proof**, **Lifecycle** |
| Lifecycle operations | Governed operations with their preview, approval, execution, verification and rollback |

Private keys of issued certificates are sealed in shared Secrets and exported in the issuance response only once.

### Governed operation kinds

| Kind | Meaning |
| --- | --- |
| `kms_enable_rotation` | Turn on automatic rotation for a cloud KMS key, with an approved cadence that is read back during verification |
| `tde_rotate_master_key` | Rotate a database TDE master key, after database safety preconditions |
| `certificate_deploy` | Deploy an issued certificate to its endpoints |
| `certificate_verify` | Verify the deployed certificate with fresh evidence |
| `certificate_retire` | Retire a certificate |
| `certificate_revoke` | Revoke a certificate through its authority |

<figure><picture><source srcset="../.gitbook/assets/keystone-lifecycle-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-lifecycle-flow.svg" alt="A lifecycle operation moves from pending_approval to approved, executing, applied, verifying and verified; it can become indeterminate or failed, and rollback moves through rollback_pending, rolling_back and rolled_back."></picture><figcaption><p>Governed lifecycle operation states.</p></figcaption></figure>

## States and badges

| State | Meaning |
| --- | --- |
| `pending_approval` | Requested; waits for an independent approver |
| `approved`, `executing`, `applied` | Approved and being applied |
| `indeterminate` | The provider outcome is unknown; Keystone does not retry blindly |
| `verifying`, `verified` | Independent verification against fresh evidence |
| `failed` | The operation or its verification failed |
| `rollback_pending`, `rolling_back`, `rolled_back` | Rollback of an applied change |
| `canceled` | Cancelled before execution |

| Key custody | Meaning |
| --- | --- |
| **Sealed**, **Sealed for recovery** | The private key is held in Secrets |
| **Not sealed** | No private key is held |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View the view, preview operations | `keystone_assets:read`, `keystone_lifecycle:read` | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Issue a certificate | `keystone_clm:issue` (**Keystone Certificates Issue**) | `super_admin`, `realm_owner`, `security_admin` |
| Request or cancel an operation | `keystone_lifecycle:request` (**Keystone Lifecycle Request**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Approve an operation | `keystone_lifecycle:approve` (**Keystone Lifecycle Approve**) | `super_admin`, `realm_owner`, `security_admin` |
| Execute, reconcile, verify, roll back | `keystone_lifecycle:execute` (**Keystone Lifecycle Execute**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Issue a replacement certificate](issue-a-certificate.md)
- [Request a lifecycle operation](request-a-lifecycle-operation.md)

## Related

- [Certificate Authorities](../certificate-authorities/README.md)
- [Certificate posture](../certificate-posture/README.md)
- [Findings](../findings/README.md)
