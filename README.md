---
description: "Learn what Keystone inventories, how it grades cryptographic posture and post-quantum readiness, how the Console is organized, and where to start."
tags: [Keystone, Cryptography]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Keystone overview

Keystone is the cryptographic posture product of PolarStrike. It discovers the certificates, keys, protocols, algorithms and libraries your systems really use, from TLS negotiation on the network to Kubernetes clusters, databases, source code, filesystems, cloud key-management services and secret managers. Posture Rules grade that evidence into findings, a posture score and a quantum-readiness score. Security and PKI teams use Keystone to find weak and expiring cryptography, plan post-quantum migration, prove compliance and replace certificates under governed approval.

## Start here

1. [Before you begin](before-you-begin.md): the license, scanner Node, permissions and authorization Keystone needs.
2. [Quickstart](quickstart.md): scan a network range with the Node's `scanner` role and read the first findings.
3. [Scans](scans/README.md): scan profiles, runs, jobs and protected approvals.
4. [Findings](findings/README.md): the evidence behind each finding and how to decide it.
5. [Scanning Fabric](scanning-fabric/README.md): where scans run and how they reach your networks.

## Prerequisites

| You need | Documented in |
| --- | --- |
| A license that includes Keystone (product key `keystone`, billed by cryptographic assets) | [Licensing](/docs/platform) |
| A Node whose Node Policy runs the `scanner` role, or local execution on the Control Plane | [Scanning Fabric](scanning-fabric/README.md), [Enroll a Node](/docs/platform) |
| Keystone permissions such as `keystone_targets:manage` and `keystone_scans:execute` | [Permissions](reference/permissions.md) |
| Authorization to scan every target you register | [Before you begin](before-you-begin.md) |

## How Keystone works

<figure><picture><source srcset=".gitbook/assets/keystone-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-overview.svg" alt="Scan profiles in the Discover views start scans that run on Nodes with the scanner role or the Control Plane. Results populate IT Assets and Crypto Assets; Posture Rules grade the evidence into findings that drive the Overview scores, Compliance and Reports. Certificate Lifecycle issues replacements through Certificate Authorities."></picture><figcaption><p>From discovery to graded posture and governed lifecycle.</p></figcaption></figure>

1. **Discover**: each Discover view has scan profiles for its surface. Running a profile starts a scan whose jobs a scanner leases and executes. You can also import a CycloneDX CBOM.
2. **Inventory**: results become crypto assets (certificates, keys, protocols, TLS endpoints) attached to IT assets (hosts, services, applications).
3. **Assess**: Posture Rules such as `cert.expired`, `cert.rsa_under_2048` or `pqc.no_hybrid_group` grade the evidence into findings with a severity and a post-quantum axis.
4. **Act**: decide findings, raise tickets, generate reports and run governed lifecycle operations.

## How the Console is organized

| Navigation group | Views |
| --- | --- |
| Overview | [Cryptographic posture](cryptographic-posture/README.md), [Certificate posture](certificate-posture/README.md), [Compliance posture](compliance-posture/README.md) |
| Discover | [Networks](networks/README.md), [Kubernetes Clusters](kubernetes-clusters/README.md), [Databases](databases/README.md), [Repositories](repositories/README.md), [Filesystem](filesystem/README.md), [Cloud KMS](cloud-kms/README.md), [Secret Managers](secret-managers/README.md), [Scans](scans/README.md), [Imports](imports/README.md) |
| Inventory | [IT Assets](it-assets/README.md), [Crypto Assets](crypto-assets/README.md) |
| Assess & Comply | [Findings](findings/README.md), [Posture Rules](posture-rules/README.md), [Reports](reports/README.md) |
| Manage Lifecycle | [Certificate Lifecycle](certificate-lifecycle/README.md), [Certificate Authorities](certificate-authorities/README.md) |
| Infrastructure | [Scanning Fabric](scanning-fabric/README.md) |
| Settings | [Settings](settings/README.md) |

## Related

- [Quickstart](quickstart.md)
- [Working with other products](working-with-other-products.md)
- [Permissions](reference/permissions.md)
- [Error codes](reference/error-codes.md)
