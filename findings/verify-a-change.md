---
description: "After the owner changes a service, request verification on its findings and let the next scan confirm whether each one is resolved."
tags: [Keystone, Findings, Verification]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Verify a change

Only fresh evidence confirms a fix. Requesting verification records that the work was done; the next complete scan that sees the same object decides whether the finding is resolved.

Before you start, you need `keystone_findings:manage`, and `keystone_scans:execute` to run the scan yourself. Ask the owner what changed, on which service.

## Request verification

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-actions.webp" alt="The More actions menu of a finding with Copy finding ID, Accept risk, Suppress, Request verification and Open crypto asset"></picture><figcaption><p>More actions</p></figcaption></figure>

Open the finding, then select **More actions**.

1. **Accept risk** records a decision not to fix. See [Decide a finding](decide-a-finding.md).
2. **Suppress** takes the finding out of the queue until a date.
3. **Request verification** opens the verification dialog.
4. **Open crypto asset** shows every service that uses the object, so you can check the owner changed all of them.

To ask for several findings at once, tick them in the queue and select **Request verification** above the table.

## Record the fix

<figure><picture><source srcset="../.gitbook/assets/keystone-finding-verify-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-finding-verify.webp" alt="The Request verification dialog with the finding, the Reason field and the Await verification button"></picture><figcaption><p>Request verification</p></figcaption></figure>

1. **Reason**: what was changed and its reference, for example the change number and the new certificate.
2. **Await verification** records it. The finding moves to **Awaiting verification**.

## Let a scan decide

Run the scan profile that covers the object, or wait for its schedule. See [Run a scan](../scans/run-a-scan.md). When the run completes, open the finding again:

| The finding is now | Means | What to do |
| --- | --- | --- |
| **Resolved** | The scan saw the object and the rule no longer matches. **History** records the evidence that resolved it. | Nothing. A ticket raised for it is closed. |
| **Open** | The scan still sees the weakness. **Evidence** shows what it saw this time. | Compare the evidence with the owner and fix what is left. |
| **Awaiting verification** | No complete scan has seen the object since. | Check that the profile covers the object, and that the run reached it. |

## Who can do what

| To | You need |
| --- | --- |
| Request verification | `keystone_findings:manage` |
| Run the scan | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The finding stays **Awaiting verification** after a scan | The run did not reach the object, or it ended **Partial**. | Open the run and read **Coverage** for the job. See [Run a scan](../scans/run-a-scan.md). |
| **Request verification** is not in **More actions** | The finding is not open. | Reopen it first if the fix needs a new check. |

## Next steps

- [Run a scan](../scans/run-a-scan.md)
- [Decide a finding](decide-a-finding.md)
- [Generate a report](../reports/generate-a-report.md)
