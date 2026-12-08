---
description: "Register a Kubernetes cluster for Keystone to scan: its API server, how Keystone connects, which scanner runs discovery, its discovery budgets and its schedule."
tags: [Keystone, Kubernetes]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Register a Kubernetes cluster

Registering a cluster records that you may scan it, how Keystone reaches its API, and how far discovery may go. Discovery only reads; it changes nothing in the cluster.

Before you start, you need `keystone_scanners:manage`, and the right to scan the cluster. See [Before you begin](../before-you-begin.md). For **Managed kubeconfig**, store the kubeconfig as a secret first. For **In-cluster ServiceAccount**, enroll a scanner Node inside the cluster first. See [Configure scanner Nodes](../scanning-fabric/configure-scanner-nodes.md).

| You want to | Read |
| --- | --- |
| Name the cluster and say how Keystone reaches it | [Name the cluster and choose how to reach it](#name-the-cluster-and-choose-how-to-reach-it) |
| Limit how much discovery reads | [Set the discovery budgets](#set-the-discovery-budgets) |
| Schedule discovery and register the cluster | [Choose when it runs and register](#choose-when-it-runs-and-register) |
| Give Keystone read access and run discovery | [Grant access and discover](#grant-access-and-discover) |

## Name the cluster and choose how to reach it

<figure><picture><source srcset="../.gitbook/assets/keystone-clusters-register-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clusters-register.webp" alt="The Register Kubernetes cluster sheet with the cluster's name and API server, how Keystone connects to it and which scanner runs its discovery"></picture><figcaption><p>Register a cluster</p></figcaption></figure>

Open **Discover**, then **Kubernetes Clusters**, and select **Register cluster**.

1. **Cluster identity**: give the cluster a **Name**.
2. **Kubernetes API server**: its HTTPS address, such as `https://api.example.com:6443`. Paths and embedded credentials are refused.
3. **Connection and placement**: credentials stay in the secret store.
4. **Connection mode**: **Managed kubeconfig**, then choose the **Kubeconfig secret**; or **In-cluster ServiceAccount**, then choose the scanner Node inside the cluster.
5. **Execution placement**: **Automatic reachability placement** lets Keystone pick a scanner that can reach the API. A **Specific scanner node** or a **Scanner group** pins it. **Network zone** is optional.

## Set the discovery budgets

<figure><picture><source srcset="../.gitbook/assets/keystone-clusters-register-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clusters-register-policy.webp" alt="The discovery policy of a new Kubernetes cluster, with the budgets and timeouts that override the scanner policy"></picture><figcaption><p>Discovery policy</p></figcaption></figure>

1. **Discovery policy**: limits for this cluster only. Blank ones follow the scanner's Node Policy.
2. **API page size**: how many objects to read per request, 500 by default. Below it, the pages and items per resource, the probes of services and mesh endpoints, and the timeouts.

Change a budget only when discovery of a large cluster stops at it. A discovery that reaches a limit stops there and reports what it did not read.

## Choose when it runs and register

<figure><picture><source srcset="../.gitbook/assets/keystone-clusters-register-lifecycle-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clusters-register-lifecycle.webp" alt="The lifecycle controls of a new Kubernetes cluster with recurring discovery, approval for manual scans, the authorization attestation and Register cluster"></picture><figcaption><p>Lifecycle controls</p></figcaption></figure>

1. **Enable recurring discovery**: run it on a schedule, with a **Cron expression** such as `0 3 * * *` and a **Timezone** such as `UTC`.
2. **Require independent approval for manual scans**: a second person approves each scan somebody starts. See [Approve a protected scan](../scans/approve-a-protected-scan.md).
3. **I attest that this organization is authorized to scan this Kubernetes cluster**: required. Your name and the time are recorded.
4. **Register cluster** saves it. Keep **Cluster registration is enabled** ticked to scan it.

## Grant access and discover

For an in-cluster scanner, open the cluster, select **More actions**, then **Access manifest**. Apply the YAML in the cluster: it gives the scanner Node's service account read access and nothing more. Then select **Scan now**.

{% hint style="success" %}
**Discovery** reads **Active**, then **Complete**, and **Last evidence** shows the time. What it found appears in [Crypto Assets](../crypto-assets/README.md) and [Findings](../findings/README.md).
{% endhint %}

## Who can do what

| To | You need |
| --- | --- |
| Register, change and delete clusters | `keystone_scanners:manage` |
| Scan a cluster | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Register cluster** is not available, with a reason | A required field is missing, or the attestation is not ticked. | Complete what the reason names. |
| The API server address is refused | It is not an HTTPS address, or it has a path or credentials in it. | Enter only `https://`, the host and the port. |
| **Discovery** reads **Needs attention** | The last discovery could not finish. | Open its run in [Scans](../scans/README.md) and read the job. |

## Next steps

- [Kubernetes Clusters](README.md)
- [Run a scan](../scans/run-a-scan.md)
- [Configure scanner Nodes](../scanning-fabric/configure-scanner-nodes.md)
