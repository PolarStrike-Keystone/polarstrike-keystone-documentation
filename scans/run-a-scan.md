---
description: "Start a scan from its profile, follow the run as its jobs finish, and cancel a run that must stop."
tags: [Keystone, Scans]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Run a scan

Running a profile starts a scan run. Keystone splits it into one job per target, places each job on a scanner that can reach the target, and stores each job's results as soon as it finishes.

Before you start, you need `keystone_scans:execute` and a profile. See [Create a scan profile](create-a-scan-profile.md). A protected profile also needs an approved request. See [Approve a protected scan](approve-a-protected-scan.md).

| You want to | Read |
| --- | --- |
| Start a scan from its profile | [Start the run](#start-the-run) |
| Watch the run until it ends | [Follow the run](#follow-the-run) |
| See what each target's job could read | [Check what each job reached](#check-what-each-job-reached) |
| Stop a run that is still going | [Cancel a run](#cancel-a-run) |

## Start the run

<figure><picture><source srcset="../.gitbook/assets/keystone-network-profile-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-network-profile-detail.webp" alt="A network scan profile open in its sheet with Run, More actions, its status, schedule and approval setting, and the targets it scans"></picture><figcaption><p>A scan profile</p></figcaption></figure>

Open the Discover page of the surface, such as **Networks**, select **Scan Profiles**, then the profile.

1. **Run** starts the scan. For a Kubernetes target it reads **Discover**.
2. **More actions**: **Edit**, **Clone as disabled**, **Export JSON** and **Delete**.
3. **Schedule**: when the profile runs by itself, or **Only when somebody starts it**.
4. **Manual scans**: **Start without approval**, or **Each needs an approval from another person** for a protected profile.
5. The targets the profile scans, with their type, ports and credential.

Only one scan of a profile runs at a time. While it runs, the sheet shows **Scanning** with how many targets it has read.

## Follow the run

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-run-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-run.webp" alt="A scan run page with Run record and the run's status, scan types, jobs completed, trigger, start and duration"></picture><figcaption><p>A scan run</p></figcaption></figure>

Open **Discover**, then **Scans**, and select the run. It reads **Planning**, then **Queued** and **Running**.

1. **Run record**: who started it, when, and the counters it reported.
2. **Jobs completed**: how many of its jobs are done.
3. **Duration**: how long it has run so far.

Results do not wait for the end of the run. Each job's evidence reaches the Discover page, **IT Assets**, **Crypto Assets** and **Findings** when the job finishes, and an object a running scan still has to read shows **Being scanned now**.

## Check what each job reached

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-run-jobs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-run-jobs.webp" alt="The jobs of a scan run with the search box, the Work type and Outcome filters and each job with its target, work type, outcome and what it could not read"></picture><figcaption><p>Jobs of a run</p></figcaption></figure>

1. **Search jobs** finds the job of one target.
2. **Work type** narrows the jobs to one kind of work.
3. **Outcome** shows the jobs that ended short.
4. **What it could not read**: what a job could not decide. A finding is only cleared by a job that saw the object.
5. Select a job to read why it ended as it did. See [Open a job](README.md#open-a-job).

The run ends **Completed** when every job read its whole scope, or **Partial** when one stopped short.

## Cancel a run

While a run is under way, open it and select **Cancel scan**. Give the **Operational reason**, such as the change or incident reference, and confirm. What the run read before stays, with the cancellation record. This also works for a run that a pipeline started, until its result is complete.

## Who can do what

| To | You need |
| --- | --- |
| Run or cancel a scan | `keystone_scans:execute` |
| See runs and jobs | `keystone_targets:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Run** is not available: **This profile is disabled: enable it before running a scan.** | The profile is disabled. | Select **More actions**, then **Edit**, and enable it. |
| **Run** is not available: a scan of this profile is running | One scan of a profile runs at a time. | Wait for it, or cancel it on **Scans**. |
| The run stays **Queued** | No scanner can reach the targets' zone. | Check what scanners can reach in [Scanning Fabric](../scanning-fabric/README.md#see-what-scanners-can-reach). |
| A job lists that crypto assets were not stored | The License has no room for the new systems they were found on. | Its findings stand. Raise the License limit, then run the scan again to keep the assets too. |

## Next steps

- [Decide a finding](../findings/decide-a-finding.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Scans](README.md)
