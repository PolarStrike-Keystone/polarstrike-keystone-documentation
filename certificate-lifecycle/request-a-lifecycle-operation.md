---
description: "Preview and request a governed lifecycle operation, such as enabling cloud KMS key rotation or rotating a database TDE master key, then approve, execute and verify it."
tags: [Keystone, Certificate Lifecycle, Governance]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Request a lifecycle operation

Lifecycle operations change live cryptographic material, so they are governed: one operator requests, a different operator approves, and Keystone verifies the result independently against fresh evidence.

## Before you begin

- The requester needs `keystone_lifecycle:request`; the approver needs `keystone_lifecycle:approve`; execution needs `keystone_lifecycle:execute`: [Permissions](../reference/permissions.md).
- The target in the inventory, for example a key in [Cloud KMS](../cloud-kms/README.md) or a database in [Databases](../databases/README.md).
- A change ticket and maintenance window for the audit record: [Certificate Lifecycle](README.md).

## Preview and request

1. Open the operation from the asset or from **Manage Lifecycle** > **Certificate Lifecycle**.
2. Select **Preview operation** and read the planned change.
3. Enter the **Change reason** (minimum 8 characters). It becomes part of the durable operation record.
4. For `kms_enable_rotation`, set the **Rotation period (days)** under **Automatic-rotation schedule**.
5. For `tde_rotate_master_key`, complete **Database safety preconditions**: **Backup verified at** (a backup verified in the last 24 hours), **Maintenance window**, **Backup / restore receipt**, **Recovery runbook**, and select **I verified access to the protector, wallet, keyring, keystore, or equivalent recovery material** and **I reviewed every HA, replica, and failover member covered by this change**.
6. Select **Request approval**. The operation is `pending_approval`.

## Approve, execute and verify

1. A different operator reviews the request and approves it.
2. An operator with `keystone_lifecycle:execute` executes it. Keystone checks the preconditions again immediately before execution.
3. Keystone verifies the change with fresh evidence. The operation ends `verified`, or `failed` with the reason.

{% hint style="warning" %}
A TDE master-key rotation changes how the database protects data at rest. Keep the verified backup and recovery material until the operation is `verified`.
{% endhint %}

{% hint style="success" %}
The operation shows `verified`, and the asset's evidence reflects the new rotation setting or key.
{% endhint %}

## Troubleshooting

| Code or message | Meaning | What to do |
| --- | --- | --- |
| `KEYSTONE_TDE_ROTATION_REFUSED` | The database refused the TDE rotation. | Read the message, fix the database state and request again. |
| "the database still reports the key it had before this rotation, so the rotation did not take effect; a new rotation can be requested" | Verification found no change. | Request a new rotation. |
| `indeterminate` state | The provider outcome is unknown. | Reconcile the operation instead of requesting it again. |
| `CONFLICT` | The operation changed state since you loaded it. | Refresh and retry. |

## Next steps

- [Issue a replacement certificate](issue-a-certificate.md)
- [Cloud KMS](../cloud-kms/README.md)
- [Certificate Lifecycle](README.md)
