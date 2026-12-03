---
description: "Run a scan profile, follow the run and its jobs, read job diagnostics, and cancel an active scan with an operational reason."
tags: [Keystone, Scans]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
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
2. Open the run. **Jobs** lists each job with its **Target / source**, **Work type**, **Outcome** and **What it could not read**.
3. Open a job to read its execution details. Cloud KMS runs also show collection diagnostics.

Results do not wait for the run to end: each job's evidence lands in the surface's **Inventory** tab, **IT Assets** and [Findings](../findings/README.md) when the job finishes, and open pages take it every 8 seconds. An asset a running scan still has to read shows **Being scanned now**.

{% hint style="success" %}
The run ends `completed` when every job read its whole scope, or `partial` when a job stopped short.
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
| **Scan results have to load before a run can be canceled.** | The list is stale. | Select **Try again**, then cancel. |
| **This scan is no longer active** | The run finished before the cancel. | No action. |
| Job result records assets left out | The `crypto_assets` license limit was reached. | See [Licensing](/docs/platform). |

## Next steps

- [Decide a finding](../findings/decide-a-finding.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Scans](README.md)
