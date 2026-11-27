---
description: "Run a scan profile, follow the run and its jobs, read job diagnostics, and cancel an active scan with an operational reason."
tags: [Keystone, Scans]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Run a scan

Running a profile creates a scan run. Keystone plans jobs for each entry and a scanner in the right zone leases and executes them.

## Before you begin

- `keystone_scans:execute`: [Permissions](../reference/permissions.md).
- A scan profile: [Create a scan profile](create-a-scan-profile.md).
- A scanner that can reach the entries: [Scanning Fabric](../scanning-fabric/README.md).
- For a protected profile, an approved request: [Approve a protected scan](approve-a-protected-scan.md).

## Start the run

1. Open the profile from the **Scan Profiles** tab of its Discover view.
2. Select **Run** (**Discover** for a Kubernetes profile). The Console shows **Scan started: a scanner will probe this target**.

## Follow the run

1. Select **Discover** > **Scans**. The run appears with status `planning`, then `queued` and `running`.
2. Open the run. **Jobs** lists each job with its **Target / source**, **Work type** and **Outcome**.
3. For a failed or partial job, read the **Diagnostic**. Cloud KMS runs also show collection diagnostics.

{% hint style="success" %}
The run ends `completed` or `partial`. The surface's **Inventory** tab and [Findings](../findings/README.md) show the new evidence.
{% endhint %}

## Cancel an active scan

1. Select **Cancel scan** on the run row or the run page.
2. In **Cancel active scan**, enter the **Operational reason**, for example the change or incident reference and why the scan must stop.
3. Confirm. The Console shows **Scan canceled**. Select **Keep running** to leave it.

Completed evidence and the cancellation record remain auditable. Runs managed by scanner automation (CI) are cancelled through the automation API, not this page.

## Troubleshooting

| Symptom or message | Meaning | What to do |
| --- | --- | --- |
| Run stays `queued` | No scanner can lease jobs for the entries' zone. | Check **Reachability** in [Scanning Fabric](../scanning-fabric/README.md). |
| **Refresh scan results successfully before canceling a run.** | The list is stale. | Refresh, then cancel. |
| **This scan is no longer active** | The run finished before the cancel. | No action. |
| Job result records assets left out | The `crypto_assets` license limit was reached. | See [Licensing](/docs/platform). |

## Next steps

- [Decide a finding](../findings/decide-a-finding.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Scans](README.md)
