---
description: "See the Kubernetes clusters Keystone is allowed to scan, how it reaches each one, and the certificates, mesh, ingress and secret integrations its discovery found."
tags: [Keystone, Kubernetes]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Kubernetes Clusters

Kubernetes Clusters lists the clusters Keystone is allowed to scan. For each one, discovery reads the cluster's certificates and trust bundles, its certificate manager, ingress and gateway TLS, service mesh and network encryption, secret integrations and service account tokens, namespace by namespace.

Open **Discover**, then **Kubernetes Clusters**.

## Read the list

<figure><picture><source srcset="../.gitbook/assets/keystone-clusters-register-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-clusters-register.webp" alt="The Register Kubernetes cluster sheet with the cluster's name and API server, how Keystone connects to it and which scanner runs its discovery"></picture><figcaption><p>Register a cluster</p></figcaption></figure>

**Register cluster** adds a cluster. See [Register a cluster](register-a-cluster.md).

1. **Cluster identity**: the cluster is known by its API server address, the boundary of what Keystone may scan.
2. **Kubernetes API server**: the HTTPS address of the cluster's API.
3. **Connection and placement**: how Keystone reaches the cluster, and which scanner does it.
4. **Connection mode**: **Managed kubeconfig**, a kubeconfig kept as a secret, or **In-cluster ServiceAccount**, a scanner Node running inside the cluster.
5. **Execution placement**: **Automatic reachability placement**, a **Specific scanner node** or a **Scanner group**.

Once clusters are registered, the list shows each **Cluster** with its **Connection**, **Placement**, **Discovery** state, **Namespaces**, **Control plane** state and **Last evidence**. Four filters narrow it:

| Filter | Choices |
| --- | --- |
| **Connection mode** | **Managed kubeconfig**, **In-cluster ServiceAccount** |
| **Registration state** | **Enabled**, **Disabled** |
| **Discovery state** | **Active**, **Complete**, **Needs attention**, **Never scanned**, **Needs a new scan** (the registration changed after the last scan, or that scan could not identify the cluster) |
| **Control-plane state** | **Consistent**, **Complete, unreplicated**, **Incomplete**, **Divergent**, **Unconfigured** |

## Open a cluster

Select a cluster to open it. **Scan now** starts its discovery. **More actions** offers **Access manifest**, **Edit** and **Delete**.

| Section | Shows |
| --- | --- |
| **Registration** | **Status**, **Discovery**, **API server**, **Connection**, **Credential**, **Execution placement**, **Network zone**, **Schedule**, **Manual approval** and when it was authorized. |
| Latest discovery | **Scan state**, **API reachability**, the **Collector job** and when it was **Observed**, with **Collector coverage**. |
| **Control-plane configuration** | The API server, signer, encryption at rest and etcd settings read on the control-plane Nodes, and whether they agree. |
| **Namespace inventory** | For each namespace, its runtime, workloads, TLS and certificates, ingress and mesh, secret integrations and legacy service account tokens. |

**Access manifest** gives the least-privilege access rules to apply in the cluster for an in-cluster scanner Node, with **Copy YAML** and **Download YAML**. It holds no token, key or secret.

## Who can do what

| To | You need |
| --- | --- |
| See clusters and their evidence | `keystone_scanners:read` |
| Register, change and delete clusters | `keystone_scanners:manage` |
| Scan a cluster | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Kubernetes clusters are registered** | No cluster was registered yet. | Select **Register cluster**. |
| **Enable this cluster registration before scanning.** | The cluster is disabled. | Select **More actions**, then **Edit**, and enable it. |
| **No namespace inventory reported** | Discovery did not report namespaces. It does not mean the cluster has none. | Read **Collector coverage** and the scan's job. |
| **Control-plane state** reads **Divergent** | The control-plane Nodes are not configured alike. | Compare the Nodes under **Control-plane configuration**. |

## Next steps

- [Register a cluster](register-a-cluster.md)
- [Run a scan](../scans/run-a-scan.md)
- [Scanning Fabric](../scanning-fabric/README.md)
