---
description: "Ask a second person to approve one scan of a protected profile, decide such a request, and run the approved scan before its deadline."
tags: [Keystone, Scans, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Approve a protected scan

Some targets must not be scanned on one person's word, such as a production database or a partner's range. A protected profile lets anyone with the right start a scan only after a different person approves it. An approval works once, expires at its deadline, and stops counting if the profile changes.

1. **Request**: the person who wants to scan gives a reason and a deadline.
2. **Second person**: someone else approves or rejects it, with a rationale.
3. **Scan once**: the approved scan can be started once, before the deadline.

To protect a profile, tick **A second person approves each scan somebody starts** on it. See [Create a scan profile](create-a-scan-profile.md#choose-when-it-scans). Its schedule still runs without approval.

## Find the approvals

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-approval-callout-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-approval-callout.webp" alt="The network scan profiles with the notice that a protected scan is waiting for approval and its Review button"></picture><figcaption><p>A protected scan waiting</p></figcaption></figure>

Open the Discover page of the surface, such as **Networks**, and select **Scan Profiles**. When a profile there is protected, a notice sits above the list.

1. **A protected scan is waiting for approval** when a request needs a decision. Otherwise it reads **Protected profiles need an approval to scan**.
2. **Review**, or **Open approvals** when nothing waits, opens the approvals.

## Ask for an approval

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-approval-request-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-approval-request.webp" alt="The Request a protected scan dialog with the profile, the operational reason and the time the approval must be used before"></picture><figcaption><p>Request a protected scan</p></figcaption></figure>

In the approvals, select **Request approval**.

1. **Profile**: the protected profile to scan.
2. **Operational reason**: why it must be scanned now, such as the change reference. At least 8 characters.
3. **Use before**: the deadline. After it, the approval can no longer be used.

Select **Request approval**. The request reads **Pending** until someone decides it.

## Decide a request

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-approvals-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-approvals.webp" alt="The Protected scan approvals sheet with Request approval and each approval with its profile, state, reason and the time it must be used before"></picture><figcaption><p>Protected scan approvals</p></figcaption></figure>

1. **Request approval** asks for another one.
2. **State** narrows the list to requests in the states you pick. See the table below.
3. Select a pending request to decide it.

**Use before** is the deadline of each request.

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-approval-decide-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-approval-decide.webp" alt="The menu of a pending protected scan approval with Approve and Reject"></picture><figcaption><p>Decide an approval</p></figcaption></figure>

1. **Approve** opens the decision. Give a **Decision rationale** and select **Approve once**.
2. **Reject** refuses it, with a rationale. A decision cannot be changed.

You cannot decide your own request. Once approved, the requester opens the profile and selects **Run** before the deadline. See [Run a scan](run-a-scan.md).

| State | Means |
| --- | --- |
| **Pending** | Waiting for a decision. |
| **Approved** | One scan can be started before the deadline. |
| **Rejected** | Refused, with the rationale. |
| **Used** | The approved scan was started. |
| **Expired** | The deadline passed before it was used. |
| **Stale** | The profile changed after the request, so it no longer counts. |

## Who can do what

| To | You need |
| --- | --- |
| Ask for an approval and run the approved scan | `keystone_scans:execute` |
| Approve or reject a request | `keystone_scans:approve` |
| Protect a profile | `keystone_targets:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A request reads **Stale** | The profile was edited after the request. | Ask for a new approval of the profile as it is now. |
| **Approval decision failed** | The decision was refused, for example because you made the request. | Ask another person with `keystone_scans:approve`. |
| **Request approval** in the dialog stays unavailable | The reason is shorter than 8 characters, or there is no deadline. | Complete both. |
| **Run** still asks for an approval | The approval was used, expired, or is for another profile. | Ask for a new one. |

## Next steps

- [Run a scan](run-a-scan.md)
- [Create a scan profile](create-a-scan-profile.md)
- [Scans](README.md)
