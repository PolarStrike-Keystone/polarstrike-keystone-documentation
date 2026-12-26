---
description: "Follow every scan across the surfaces Keystone discovers, open a run and its jobs, see what each job could not read, and get told when a scan finishes."
tags: [Keystone, Scans]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Scans

A scan is one run of a scan profile. The profiles live on each Discover page, such as Networks or Repositories; **Scans** follows the runs of all of them, so you can see what ran, what it reached and what it could not read.

Open **Discover**, then **Scans**.

| You want to | Read |
| --- | --- |
| Understand how a scan runs | [How a scan runs](#how-a-scan-runs) |
| Find a run | [Follow scans](#follow-scans) |
| See how far a run got | [Open a run](#open-a-run) |
| See how the scan of a pipeline was judged | [Read the scan of a pipeline](#read-the-scan-of-a-pipeline) |
| See which targets a run reached | [Read the jobs](#read-the-jobs) |
| Find out why a job stopped short | [Open a job](#open-a-job) |
| Be told when a scan finishes | [Get a webhook when a scan finishes](#get-a-webhook-when-a-scan-finishes) |

## How a scan runs

1. **Scan profile**: what to scan and how. See [Create a scan profile](create-a-scan-profile.md).
2. **Start**: someone selects **Run** on the profile, or its schedule starts it. See [Run a scan](run-a-scan.md).
3. **Approval**: a protected profile waits until a second person approves one scan. See [Approve a protected scan](approve-a-protected-scan.md).
4. **Jobs run**: the run is split into one job per target, each placed on a scanner that can reach it. See [Scanning Fabric](../scanning-fabric/README.md).
5. **Results**: each job stores what it found as soon as it finishes, so results arrive one endpoint, repository or folder at a time.

While a scan runs, every Keystone page shows **Scanning** with the jobs finished of the jobs planned, and the result pages add new rows as they arrive.

## Follow scans

<figure><picture><source srcset="../.gitbook/assets/keystone-scans-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scans.webp" alt="Scan runs with the Webhooks tab, the search box, the Run status, Scan type and Trigger filters and one row per scan"></picture><figcaption><p>Scans</p></figcaption></figure>

1. **Webhooks**: who is told when a scan finishes. See [Get a webhook when a scan finishes](#get-a-webhook-when-a-scan-finishes).
2. **Run status**: **Active**, **Needs attention** or **Completed or canceled**.
3. **Scan type**: **Network**, **Source code**, **Database**, **Filesystem**, **Kubernetes**, **Cloud KMS** or **Secrets manager**.
4. **Trigger**: **Manual**, **Scheduled**, **API**, **CI / client** or **Network discovery**.
5. Select a run to open it. See [Open a run](#open-a-run).

**Search scans** finds a run by its profile, its repository or its ID. **Jobs completed** shows how many of the run's jobs are done. **Needs attention** collects the runs that ended **Partial**, **Failed** or **Skipped**.

| Status | Means |
| --- | --- |
| **Planning**, **Queued**, **Running** | The run is under way. It can be canceled. |
| **Completed** | Every job read its whole scope. A job may still list details it could not decide. |
| **Partial** | At least one job stopped short: it was canceled, hit a time or size limit, or could not read what it was sent to read. |
| **Failed** | The run failed. |
| **Skipped** | None of its jobs could be carried out. |
| **Canceled** | Someone stopped it, with a reason. What it read before stays. |

A run that a pipeline started shows how it was judged instead. See [Read the scan of a pipeline](#read-the-scan-of-a-pipeline).

## Open a run

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-run-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-run.webp" alt="A scan run page with Run record and the run's status, scan types, jobs completed, trigger, start and duration"></picture><figcaption><p>A scan run</p></figcaption></figure>

1. **Run record**: who or what started the run, its timestamps and the counters it reported. See [Read the run record](#read-the-run-record).
2. **Jobs completed**: the jobs done out of the jobs planned, and how many ended short.
3. **Duration**: how long the run took, or has taken so far.

Beside **Run record**, a link opens the profile the run came from. While the run is under way, **Cancel scan** stops it after you give a reason. This also works for a run that a pipeline started: its scanner then ends with 130.

## Read the scan of a pipeline

A run with the trigger **CI / client** was read by a Keystone Scanner in a pipeline or on somebody's computer, so it has no jobs. It has two sections instead.

**Pipeline** says how the result was judged, what the scan could not read, and which gate, branch, commit and pull request it belongs to. It also says whether [Repositories](../repositories/README.md) shows this scan: only a scan of the committed main branch changes what stands there.

**Findings** lists everything this scan found, whatever its branch. Select a finding to see the code around it. You need `keystone_findings:read`.

| Status | Means |
| --- | --- |
| **Waiting for results**, **Receiving results**, **Being judged** | The scan is under way. It can be canceled. |
| **Gate passed** | The pipeline may go on. |
| **Gate failed** | At least one finding is of a kind that the gate of the repository refuses. |
| **Not everything read** | The scan did not read everything, and the gate does not let that pass. |
| **Failed** | There is no result to judge. The page says why and what helps. |
| **Canceled** | Someone stopped it before its result was judged. |

## Read the jobs

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-run-jobs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-run-jobs.webp" alt="The jobs of a scan run with the search box, the Work type and Outcome filters and each job with its target, work type, outcome and what it could not read"></picture><figcaption><p>Jobs of a run</p></figcaption></figure>

Scroll to **Jobs**. Each job is one target of the run.

1. **Search jobs** finds a job by its target, its ID or its diagnostic.
2. **Work type** narrows the jobs to one kind of work, such as reading a TLS endpoint or a repository.
3. **Outcome** narrows them to how they ended.
4. **What it could not read**: the details the job could not decide, even when it completed. See the table below.
5. Select a job to open it. See [Open a job](#open-a-job).

| A job can list | Means |
| --- | --- |
| It refused a full handshake; its protocols and ciphers were read without one | A server that only speaks old protocols. What it offers is still graded. |
| TLS 1.3 suites this scanner cannot offer were not tried | A FIPS scanner cannot offer those suites, so whether the server accepts them is not known. |
| Some older cipher offers got no answer | The server dropped those offers. What it accepted is graded. |
| Read at one of its addresses | The name resolves to several addresses and one was read. |
| Files are not source code, or the project keeps them out | Files outside the languages Keystone reads, or excluded by the project. |
| Places in the code could not be followed to the end | Values whose origin the analyzer could not trace. |
| A file took too long, or ended the program that read it | The rest was read, and the job is **Partial**. The line names the file. Exclude it when it needs no scan, such as a large generated file. |
| The time of the scan was over, or there is more than the scan may read | A limit of the profile ended the job, so it is **Partial**. The line says which limit to raise. |
| Files or folders could not be opened | The account of the scanner may not read them, so the job is **Partial**. |
| **License limit**: crypto assets were not stored | The License has no room for the new systems they were found on. The job read them and its findings stand, but they are not in the inventory. |

## Open a job

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-job-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-job.webp" alt="A scan job open in its sheet with the Execution and diagnostics and Coverage tabs and its execution record with the scanner that ran it and its attempts"></picture><figcaption><p>A scan job</p></figcaption></figure>

1. **Execution & diagnostics** and **Coverage**: why the job ended as it did, and what it reported it read.
2. **Execution record**: the target, the outcome and when the job was created and last updated.
3. **Executor**: the scanner Node that ran the job.
4. **Attempts**: how often a scanner tried it. A job a scanner dropped is handed to another one.

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-job-coverage-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-job-coverage.webp" alt="The Coverage tab of a scan job with what the job reported it read"></picture><figcaption><p>Coverage of a job</p></figcaption></figure>

**Coverage** lists what the job reported it read, such as addresses, files or records, and the limits it reached. A missing counter is not zero, and a completed job does not mean the target is secure.

## Read the run record

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-run-record-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-run-record.webp" alt="The run record of a scan with its identity, its timestamps and the counters the run reported"></picture><figcaption><p>Run record</p></figcaption></figure>

1. **Identity**: the run's status, its source, its trigger and its scan types.
2. **Timestamps**: when it was created, started, last updated and finished.
3. **Reported run counters**: every counter the run reported.

A canceled run adds **Cancellation**: who canceled it and why.

## Get a webhook when a scan finishes

Select **Webhooks**, then **Add webhook**. Give a **Name** and an **Endpoint URL**, tick **Scan finished (any verdict)**, choose the **Authentication**, and select **Add webhook**. Keystone then sends every finished scan, whatever its result, to that address as JSON. Credentials are kept as references to secrets.

**Deliveries** in the row of a webhook shows the last attempts with their time, their result and what the receiver answered. **Send test event** tries the address at once.

## Who can do what

| To | You need |
| --- | --- |
| See runs, jobs and approvals | `keystone_targets:read` |
| Create and change profiles and webhooks | `keystone_targets:manage` |
| Run or cancel a scan, ask for an approval | `keystone_scans:execute` |
| Approve or reject a protected scan | `keystone_scans:approve` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A run ends **Partial** | A job stopped short. | Open the run, filter **Outcome** and read **What it could not read** on each job. |
| A repository or filesystem scan ends **Failed** and its diagnostic names a file | This file ended the process that read it. | Exclude the file in the profile and scan again. |
| The diagnostic says the scan needed more memory | The scan reached its share of the memory of the scanner. | Exclude folders that need no scan, such as generated code, and scan again. |
| The diagnostic begins with **The secret with** | The secret of the scan was deleted or revoked, its time is over, or its fields are not the ones this scan needs. The job is not tried again. | Correct the secret or choose another one in the profile, then start a new scan. |
| **Coverage not reported** | The job reported no structured coverage. | Read its diagnostic, and do not take the run as complete. |
| **Job not available** | The job is no longer in this run. | Close the sheet and refresh the jobs. |

## Next steps

- [Create a scan profile](create-a-scan-profile.md)
- [Run a scan](run-a-scan.md)
- [Scanning Fabric](../scanning-fabric/README.md)
