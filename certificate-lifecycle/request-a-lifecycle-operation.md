---
description: "Request a governed change to live keys, such as automatic rotation of a cloud KMS key or a database's TDE master key, have a second person approve it, and follow it until fresh evidence verifies it."
tags: [Keystone, Certificate Lifecycle, Lifecycle operations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Request a lifecycle operation

A lifecycle operation changes live cryptographic material, so it is governed: one person requests it, a different person approves it, and Keystone ends it only when fresh evidence shows the change took effect. Certificate deployments, retirements and revocations follow the same steps.

| You want to | Read |
| --- | --- |
| Turn on key rotation or rotate a TDE master key | [Request the operation](#request-the-operation) |
| See which operations wait for you | [Follow the operations](#follow-the-operations) |
| Understand where an operation stands | [Read the states](#read-the-states) |
| Approve, execute or verify an operation | [Move an operation on](#move-an-operation-on) |

## Request the operation

Open the object in [Crypto Assets](../crypto-assets/README.md): a cloud KMS key without automatic rotation, or a database endpoint. Select **Request lifecycle change**.

1. **Preview**: enter the **Change reason**, at least 8 characters, then select **Preview operation** to see the exact change the provider will make. For a KMS key, set the **Rotation period (days)** under **Automatic-rotation schedule**; the default is 365. For a TDE master key, complete **Database safety preconditions**: **Backup verified at** (a backup verified in the last 24 hours), **Maintenance window**, **Backup / restore receipt** and **Recovery runbook**, and confirm you can reach the recovery material and reviewed every replica and failover member.
2. **Request**: select **Request approval**. The operation waits for a second person.
3. **Approve**: a different person approves it. Keystone does not let the requester approve their own operation.
4. **Execute**: Keystone checks the preconditions again, then makes the change once.
5. **Verify**: Keystone reads the provider or database again, or for a certificate a fresh scan, and compares what it sees with what was approved.

{% hint style="warning" %}
A TDE master-key rotation changes how the database protects its data. Keep the verified backup and the recovery material until the operation reads **Verified**.
{% endhint %}

## Follow the operations

<figure><picture><source srcset="../.gitbook/assets/keystone-clm-operations-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clm-operations.webp" alt="Lifecycle operations with the Operation and State filters and each operation with its subject, state, attempts and the step it waits for"></picture><figcaption><p>Lifecycle operations</p></figcaption></figure>

Open **Manage Lifecycle**, then **Certificate Lifecycle**, and select **Operations**.

1. **Operation**: **Enable KMS rotation**, **Rotate TDE master key**, **Deploy and verify certificate**, **Verify certificate deployment**, **Retire certificate** or **Revoke certificate**.
2. **State** narrows the list to where operations stand. See [Read the states](#read-the-states).
3. **Next step**: what the operation waits for, such as **Approve** or **Verify**. **None** when it is finished.
4. Select an operation to open it. See [Move an operation on](#move-an-operation-on).

**Subject** opens the key, database or certificate the operation changes. **Attempts** counts how often Keystone tried to execute it.

## Read the states

<figure><picture><source srcset="../.gitbook/assets/keystone-clm-operations-state-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clm-operations-state.webp" alt="The State filter of lifecycle operations open with every state an operation can be in"></picture><figcaption><p>Operation states</p></figcaption></figure>

1. **Pending approval**: requested, waiting for a second person. **Approved**, **Executing** and **Applied** follow.
2. **Indeterminate**: the provider's answer was lost, so Keystone does not know whether the change happened. It never tries again blindly; someone has to **Reconcile** it.
3. **Verified**: fresh evidence shows the change took effect. **Verifying** comes just before it, and **Failed** when the operation or its check failed.
4. **Rollback pending**: an applied KMS rotation is being undone. **Rolling back** and **Rolled back** follow. **Canceled** means it was stopped before it ran.

## Move an operation on

Select an operation. Its sheet shows the **Control record** (state, who requested and approved it, when), the **Reason**, the **Approved change and recovery plan**, the **Transition history**, and the receipts of each step: **Execution receipt**, **Independent verification** and **Rollback receipt**.

The step it waits for is the main button of the sheet: **Approve**, **Execute**, **Verify** or **Reconcile**. **Cancel** and **Roll back** are under **More actions**. Each one asks for an **Audit reason** of at least 8 characters before it runs.

{% hint style="info" %}
A receipt from the provider says what it did. It is not proof. Only **Independent verification**, read afresh, ends an operation as **Verified**.
{% endhint %}

## Who can do what

| To | You need |
| --- | --- |
| See operations | `keystone_lifecycle:read` |
| Request or cancel an operation | `keystone_lifecycle:request` |
| Approve an operation | `keystone_lifecycle:approve` |
| Execute, verify, reconcile or roll back | `keystone_lifecycle:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Separation of duties requires a different operator to approve this request.** | You requested the operation. | Ask another person with `keystone_lifecycle:approve`. |
| **Request lifecycle change** is not on the object | It is not a KMS key without automatic rotation or a database endpoint, or it is gone. | Nothing. Only those objects can be changed this way. |
| **Enter a rotation period within the allowed range.** | The rotation period is outside what the cloud provider accepts. | Enter a number of days in the range the field names. |
| The operation reads **Indeterminate** | The provider did not confirm the change. The sheet names the cause, such as a credential without the right to change the key. | Fix the cause, then select **Reconcile**. Do not request the change again before that. |
| The operation reads **Failed** after **Verify** | The database or provider still shows the old key or setting. | Read the reason in the sheet, fix the cause and request a new operation. |

## Next steps

- [Issue a replacement certificate](issue-a-certificate.md)
- [Cloud KMS](../cloud-kms/README.md)
- [Certificate Lifecycle](README.md)
