---
description: "After the owner changes a service, request verification and let a fresh scan confirm whether the original finding is resolved."
tags: [Keystone, Findings, Verification]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Verify a change

A fix is confirmed only by fresh evidence. Marking a finding for verification records that work was done; the next scan that observes the same asset decides whether the finding is resolved.

## Before you begin

- `keystone_findings:manage` and `keystone_scans:execute`: [Permissions](../reference/permissions.md).
- The owner's confirmation of what changed on which service: [IT Assets](../it-assets/README.md).
- The scan profile that covers the asset: [Scans](../scans/README.md).

## Request verification

1. Open the finding from **Assess & Comply** > **Findings**.
2. Select **Request verification**.
3. In **Request verification**, enter the **Reason**, for example the change ticket and what was changed, and select **Await verification**.

The finding moves to `remediation_pending`.

## Rescan

1. Run the scan profile that covers the asset, see [Run a scan](../scans/run-a-scan.md).
2. When the run completes, open the finding again.

{% hint style="success" %}
If the new observation no longer matches the rule, the finding is `resolved` and **History** records the evidence that resolved it.
{% endhint %}

If the exposure remains, the finding returns to `open` with the new evidence. Compare **Observed evidence** before and after, and go back to the owner with it.

## Troubleshooting

| Symptom | Meaning | What to do |
| --- | --- | --- |
| The finding stays `remediation_pending` | No scan has observed the asset since. | Check that the profile covers the asset and that the run reached it. |
| The run is `partial` | A budget stopped collection before the asset. | Raise the budget and rescan. |

## Next steps

- [Decide a finding](decide-a-finding.md)
- [Run a scan](../scans/run-a-scan.md)
- [Generate a report](../reports/generate-a-report.md)
