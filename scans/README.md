---
description: "Understand Keystone scans: scan profiles per surface, scan runs and jobs, triggers, statuses, protected approvals and scan-finished webhooks."
tags: [Keystone, Scans]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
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
| **Runs** | **Profile / repository**, **Scan type**, **Status**, **Job outcomes**, **Trigger**, **Timing**; row action **Cancel scan** |
| **Webhooks** | Subscriptions that receive every **Scan finished (any verdict)** event. They are not filtered by action policies. |

Opening a run (`/console/keystone/scans/<scan id>`) shows the **Run record** and its **Jobs**: **Job ID**, **Target / source**, **Work type**, **Outcome**, **Diagnostic**. Jobs update automatically, oldest first.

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
| `completed` | All jobs finished |
| `partial` | Some jobs reached a budget or partially failed; coverage is partial, not clean |
| `failed` | The run failed |
| `canceled` | Cancelled with an operational reason; completed evidence stays auditable |

Job outcomes are counted as completed, `partial`, `failed`, `skipped` and `canceled`.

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
