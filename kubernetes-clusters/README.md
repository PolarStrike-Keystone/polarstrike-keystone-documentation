---
description: "Understand Kubernetes Clusters: registered clusters, their connection mode, placement, discovery and control-plane state, and what Keystone inventories inside a cluster."
tags: [Keystone, Kubernetes]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Kubernetes Clusters

Kubernetes Clusters lists the clusters registered for cryptographic discovery. Keystone inventories Services with bounded ClusterIP TLS and STARTTLS proof, pod-certificate requests, ClusterTrustBundles, certificate and trust lifecycle, ingress, gateway and mesh configuration, CNI encryption, metadata-only IPsec key posture, issuers, external-secret and CSI configuration, and long-lived ServiceAccount tokens.

In the Keystone navigation, select **Discover** > **Kubernetes Clusters** (`/console/keystone/clusters`).

<figure><picture><source srcset="../.gitbook/assets/keystone-kubernetes-clusters-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-kubernetes-clusters.png" alt="Kubernetes Clusters list with connection, placement, discovery, namespaces, control plane and last evidence"></picture><figcaption><p>Registered Kubernetes clusters.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Cluster**, **Connection**, **Placement**, **Discovery**, **Namespaces**, **Control plane**, **Last evidence** |
| Row actions | **Scan now**, **Access manifest**, **Edit**, **Delete** |
| Filters | **Connection mode**, **Registration state**, **Discovery state**, **Control-plane state** |

**Access manifest** returns the Kubernetes YAML for the ServiceAccount Keystone needs, its **Effective access** and the **Engine capability-set SHA-256**.

## States and badges

| Filter | Values |
| --- | --- |
| **Connection mode** | **Managed kubeconfig**, **In-cluster ServiceAccount** |
| **Registration state** | **Enabled**, **Disabled** |
| **Discovery state** | **Active**, **Complete**, **Needs attention**, **Never scanned**, **Historical evidence** |
| **Control-plane state** | **Consistent**, **Complete, unreplicated**, **Incomplete**, **Divergent**, **Unconfigured** |

Deleting a cluster removes the registration and schedule. Historical scans, findings and evidence remain attributable.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View clusters | `keystone_scanners:read` (**Keystone Scanners Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Register, edit, delete | `keystone_scanners:manage` (**Keystone Scanners Manage**) | `super_admin`, `realm_owner`, `security_admin` |
| **Scan now** | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Register a Kubernetes cluster](register-a-cluster.md)

## Related

- [Scans](../scans/README.md)
- [Scanning Fabric](../scanning-fabric/README.md)
- [Filesystem](../filesystem/README.md)
