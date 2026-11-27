---
description: "Register a Kubernetes cluster with a managed kubeconfig or an in-cluster ServiceAccount, choose where discovery runs, and start the first discovery."
tags: [Keystone, Kubernetes]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Register a Kubernetes cluster

Registering a cluster records the authorized Kubernetes API identity, where discovery runs, and the bounded discovery policy.

## Before you begin

- `keystone_scanners:manage`, and `keystone_scans:execute` to start discovery: [Permissions](../reference/permissions.md).
- Authorization to scan the cluster: [Before you begin](../before-you-begin.md).
- For **Managed kubeconfig**, the kubeconfig stored as a Core Secret: [Secrets](/docs/platform).
- For **In-cluster ServiceAccount**, a scanner Node running inside the cluster: [Scanning Fabric](../scanning-fabric/README.md).

## Register the cluster

1. In the Keystone navigation, select **Discover** > **Kubernetes Clusters**, then **Register cluster**.
2. Enter **Name** and the **Kubernetes API server** URL (port `6443` is the usual API port).
3. Choose the **Connection mode**: **Managed kubeconfig** with its credential, or **In-cluster ServiceAccount**.
4. Under **Execution placement**, choose a **Network zone**, a **Scanner group** or a **Scanner node**.
5. Optionally turn on **Enable recurring discovery** with a **Cron expression** and **Timezone**, and **Require independent approval for manual scans**.
6. Adjust the API and runtime-probe budgets only if the defaults are too small for the cluster, for example **API page size** (default 500) or **Service probes** (default 64).
7. Select **I attest that this organization is authorized to scan this Kubernetes cluster** and keep **Cluster registration is enabled** on.
8. Select **Register cluster**.

## Grant access and discover

1. Select **Access manifest** on the cluster row and apply the returned **Kubernetes YAML** to the cluster. It creates the ServiceAccount with the read access shown under **Effective access**.
2. Select **Scan now**.

{% hint style="success" %}
**Discovery** shows **Active** and then **Complete**, and **Last evidence** is updated. Kubernetes findings appear in [Findings](../findings/README.md), for example `k8s.pod_certificate_request_quantum_vulnerable_key`.
{% endhint %}

## Troubleshooting

| Symptom or message | Meaning | What to do |
| --- | --- | --- |
| **Discovery** shows **Needs attention** | The last discovery could not complete. | Open the run in [Scans](../scans/README.md) and read the job diagnostics. |
| Job notes a license limit for `crypto_assets` | Control-plane posture was left out at the license limit. | See [Licensing](/docs/platform). |
| **No access manifest returned** | The manifest could not be built. | Refresh and retry. |

## Next steps

- [Run a scan](../scans/run-a-scan.md)
- [Configure scanner Nodes](../scanning-fabric/configure-scanner-nodes.md)
- [Kubernetes Clusters](README.md)
