---
description: "Request and decide independent approval for one manual scan of a protected scan profile."
tags: [Keystone, Scans, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Approve a protected scan

A profile with **Require independent approval for each manual scan** is protected. A different operator must approve one scan of the exact target configuration before a deadline. Approvals expire, can be used once, and any target edit invalidates the request.

## Before you begin

- The requester needs `keystone_scans:execute`; the approver needs `keystone_scans:approve` and must be a different person: [Permissions](../reference/permissions.md).
- A protected profile: [Create a scan profile](create-a-scan-profile.md).

## Request approval

1. Open the **Protected scan approvals** panel on the profile's Discover view.
2. Select the protected target and select **Request approval**.
3. Enter the **Operational reason** and the **Use before** deadline, then confirm. The Console shows **Protected scan approval requested**.

## Decide

1. The approver opens the same panel and reads the request.
2. They select **Approve** or **Reject**, enter the **Decision rationale**, and confirm (**Approve once** for an approval).

{% hint style="success" %}
The approval shows `approved`. The requester can now select **Run** once before the deadline.
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **The target changed after this request. Open a new approval for its current version.** | The profile was edited after the request. | Request a new approval. |
| **Approval decision failed** | The decision was refused, for example by the requester deciding their own request. | Ask a different operator with `keystone_scans:approve`. |
| **Approval request failed** | The request was refused. | Read the code shown with the message. |

## Next steps

- [Run a scan](run-a-scan.md)
- [Scans](README.md)
- [Permissions](../reference/permissions.md)
