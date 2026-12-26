---
description: "What Keystone finds, how it grades cryptography and post-quantum readiness, how its pages are organized, and where to start."
tags: [Keystone, Cryptography]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Keystone overview

Keystone finds the cryptography your systems really use: certificates, keys, protocols, cipher suites, algorithms and libraries, on the network, in Kubernetes clusters, databases, source code, files on disk, cloud key services and secret managers. Posture Rules grade what it finds into findings and two scores, so security and PKI teams can fix weak and expiring cryptography first, plan the move to post-quantum cryptography and show auditors the evidence.

1. **Discover.** A scan profile says what to scan and how. Each surface (networks, clusters, databases, repositories, hosts, cloud key services, secret managers) keeps its own profiles. You can also import an inventory another tool made.
2. **Inventory.** What a scan finds becomes crypto assets (a certificate, a key, a TLS endpoint, a protocol) attached to the IT assets that use them (a host, a service, a repository).
3. **Grade.** Posture Rules compare the evidence with what is safe today and what is safe against a future quantum computer. A rule that matches opens a finding.
4. **Act.** Accept a risk, suppress it until a fix is scheduled, hand it to the owner as a ticket, or issue a replacement certificate.
5. **Verify.** Only a fresh scan closes a finding: nobody marks it fixed by hand.

| You want to | Read |
| --- | --- |
| Check what Keystone needs before the first scan | [Before you begin](before-you-begin.md) |
| Scan a network and read the first results | [Quickstart](quickstart.md) |
| Read the scores and where the risk is | [Cryptographic posture](cryptographic-posture/README.md) |
| Plan the move to post-quantum cryptography | [Post-quantum migration](post-quantum-migration/README.md) |
| Decide what to scan and start a scan | [Create a scan profile](scans/create-a-scan-profile.md), [Run a scan](scans/run-a-scan.md) |
| Work through the findings | [Findings](findings/README.md) |
| Replace a weak or expiring certificate | [Issue a replacement certificate](certificate-lifecycle/issue-a-certificate.md) |
| Decide where scans run | [Scanning Fabric](scanning-fabric/README.md) |

## Find your way around

<figure><picture><source srcset=".gitbook/assets/keystone-navigation-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-navigation.webp" alt="The Keystone section menu open, listing Overview, Discover, Inventory, Assess & Comply, Manage Lifecycle, Infrastructure and Settings, beside the pages of the Discover section"></picture><figcaption><p>Keystone's sections</p></figcaption></figure>

1. The section menu. Select the section name at the left of the bar under the search box to switch section.
2. The pages of the section you are in. The page you are on is underlined.

| Section | Pages |
| --- | --- |
| **Overview** | [Cryptographic posture](cryptographic-posture/README.md), [Certificate posture](certificate-posture/README.md), [Compliance posture](compliance-posture/README.md), [Post-quantum migration](post-quantum-migration/README.md), [Reports](reports/README.md) |
| **Discover** | [Networks](networks/README.md), [Kubernetes Clusters](kubernetes-clusters/README.md), [Databases](databases/README.md), [Repositories](repositories/README.md), [Filesystem](filesystem/README.md), [Cloud KMS](cloud-kms/README.md), [Secret Managers](secret-managers/README.md), [Scans](scans/README.md), [Imports](imports/README.md) |
| **Inventory** | [IT Assets](it-assets/README.md), [Crypto Assets](crypto-assets/README.md) |
| **Assess & Comply** | [Findings](findings/README.md), [Posture Rules](posture-rules/README.md) |
| **Manage Lifecycle** | [Certificate Lifecycle](certificate-lifecycle/README.md), [Certificate Authorities](certificate-authorities/README.md) |
| **Infrastructure** | [Scanning Fabric](scanning-fabric/README.md) |
| **Settings** | [Settings](settings/README.md) |

You see only the pages your role lets you open. See [Permissions](reference/permissions.md).

## What you need

| You need | Read |
| --- | --- |
| A License that includes Keystone | [Import a license](/docs/platform/administration/import-a-license.md) |
| A Node with the `scanner` role, or the Control Plane allowed to scan | [Scanning Fabric](scanning-fabric/README.md) |
| A role with the Keystone permissions for your work | [Permissions](reference/permissions.md) |
| Permission from the owner to scan every target you add | [Before you begin](before-you-begin.md) |

## Next steps

- [Before you begin](before-you-begin.md)
- [Quickstart](quickstart.md)
- [Working with other technologies](working-with-other-products.md)
