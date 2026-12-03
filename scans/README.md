---
description: "Understand Keystone scans: scan profiles per surface, scan runs and jobs, triggers, statuses, protected approvals and scan-finished webhooks."
tags: [Keystone, Scans]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Scans

A scan is one execution of a scan profile. Each Discover view (Networks, Kubernetes Clusters, Databases, Repositories, Filesystem, Cloud KMS, Secret Managers) keeps the profiles for its surface; the Scans view monitors executions across every surface, traces each run to its profile, and lets you investigate incomplete work.

In the Keystone navigation, select **Discover** > **Scans** (`/console/keystone/scans`).

<figure><picture><source srcset="../.gitbook/assets/keystone-scans-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scans.png" alt="Scan runs list with profile, scan type, status, job outcomes, trigger and timing"></picture><figcaption><p>Scan runs across every surface.</p></figcaption></figure>

## How a scan runs

<figure><picture><source srcset="../.gitbook/assets/keystone-scan-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scan-flow.svg" alt="A scan profile is run by a manual, scheduled, API or CI trigger; protected profiles need approval from another operator; the scan run plans jobs that a scanner leases and executes; results become inventory and graded findings."></picture><figcaption><p>The path of a scan.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Runs** | **Profile**, **Started from**, **Scan type**, **Status**, **Jobs completed**, **Trigger**, **Created**, **Duration**. A run that is still going has **Cancel scan** on its page. |
| **Webhooks** | Subscriptions that receive every **Scan finished (any verdict)** event. They are not filtered by action policies. |

Opening a run (`/console/keystone/scans/<scan id>`) shows the **Run record** and its **Jobs**: **Target / source**, **Work type**, **Outcome**, **What it could not read**. Jobs update automatically, oldest first. Opening a job shows its execution details and coverage.

## Results as they arrive

Each job stores what it found as soon as it finishes, so a run's results come in one endpoint, repository or directory at a time. You do not wait for the whole run.

| Where | What you see while a scan runs |
| --- | --- |
| Page bar of every Keystone page | **Scanning \| N of M**: jobs finished of jobs planned, across the running scans. It opens **Scans**. |
| Inventory, IT Assets, Findings and the other result pages | New rows and findings appear every 8 seconds. |
| An open IT asset or crypto asset | **Scan: Being scanned now** while a running scan still has to read it. More findings may arrive. |
| A repository in **Repositories** | **Being scanned now** next to its figures while its code is read. |

| Scan type | Surface |
| --- | --- |
| **Network** | Hosts, domains, discovery and TLS endpoints |
| **Source code** | Repository and source-directory profiles |
| **Database** | Database listeners and managed database posture |
| **Filesystem** | Cryptographic material and configuration at rest |
| **Kubernetes** | Registered clusters and namespace-level discovery |
| **Cloud KMS** | Cloud key-management accounts and key posture |
| **Secrets manager** | Secret-manager metadata and configuration posture |

Triggers are **Manual**, **Scheduled**, **API**, **CI / client** and **Network discovery**.

## States and badges

| Run status | Meaning |
| --- | --- |
| `planning`, `queued`, `running` | Active; can be cancelled |
| `completed` | Every job read its whole scope. Some jobs may list details they could not decide under **What it could not read** |
| `partial` | At least one job stopped short: cancelled, cut off by a time or size limit, or unable to read what it was sent to read |
| `failed` | The run failed |
| `canceled` | Cancelled with an operational reason; completed evidence stays auditable |

Job outcomes are counted as completed (and, of those, how many have limits), `partial`, `failed`, `skipped` and `canceled`.

| Limit a completed job can list | Meaning |
| --- | --- |
| It refused a full handshake; its protocols and ciphers were read without one | A legacy-only server. Its protocols and ciphers are still graded |
| TLS 1.3 suites this scanner cannot offer (ChaCha20-Poly1305, AES-CCM) were not tried | The FIPS scanner does not offer these suites, so whether the server accepts them is not known |
| Some older cipher offers got no answer, Some protocol versions got no clear answer | The server dropped those offers. What it did accept is graded |
| Read at one of its N addresses | The name resolves to several addresses and one was read |
| N files are not source code, or the project keeps them out | Files outside the languages Keystone reads, or excluded by the project |
| N places in the code could not be followed to the end | Values whose origin the analyzer could not trace |
| N new crypto assets were not stored: the license limit is reached | The job read them and its findings stand, but they are not in the inventory |

| Protected approval | Meaning |
| --- | --- |
| `pending` | Waiting for another operator |
| `approved` | Can be used once before its deadline |
| `rejected` | Refused with a rationale |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View runs, jobs, approvals | `keystone_targets:read` (**Keystone Targets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create and edit profiles, webhooks | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Run, cancel, request approval | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Approve or reject a protected scan | `keystone_scans:approve` (**Keystone Scans Approve**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Create a scan profile](create-a-scan-profile.md)
- [Run a scan](run-a-scan.md)
- [Approve a protected scan](approve-a-protected-scan.md)

## Related

- [Scanning Fabric](../scanning-fabric/README.md)
- [Findings](../findings/README.md)
- [Error codes](../reference/error-codes.md)
