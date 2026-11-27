---
description: "Understand the Filesystem view: bounded host and filesystem discovery of keys, certificates, trust stores, crypto policy, service TLS, hardware providers and secrets-manager clients."
tags: [Keystone, Filesystem, Hosts]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Filesystem

Filesystem, titled **Hosts & Filesystems**, shows cryptographic material and configuration at rest. A host and filesystem profile points a scanner at an authorized directory, a mounted host root or the local host root, and Keystone inventories keys, certificates, trust stores, OS crypto policy, service TLS configuration (for example OpenSSL, OpenSSH, nginx, Apache, HAProxy, Envoy and Java security settings), HSM and TPM providers, installed crypto packages, and metadata-only secrets-manager client configuration.

In the Keystone navigation, select **Discover** > **Filesystem** (`/console/keystone/filesystem`).

<figure><picture><source srcset="../.gitbook/assets/keystone-filesystem-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-filesystem.png" alt="Hosts and Filesystems inventory of keys, certificates and configuration found at rest"></picture><figcaption><p>Cryptographic material found at rest.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Inventory** | Material and configuration found per host and path |
| **Findings** | Filesystem findings (`/keystone/filesystem-findings` opens **Findings** on the **Hosts & Filesystems** tab) |
| **Scan Profiles** | **Host and filesystem scan profiles** with **New host/filesystem profile** |

Profiles are bounded by **Directories** (default budget 250000), **Candidate files**, **Evidence artifacts**, **Directory depth** (default 128), **Duration (ms)**, **Coverage samples**, **Config bytes/file**, **Package DB bytes**, **Package records** and **Installed packages**. A reached bound makes coverage partial.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `keystone_targets:read` (**Keystone Targets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create and edit profiles | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Run a profile | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| See filesystem findings | `keystone_findings:read` (**Keystone Findings Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Tasks

- [Create a scan profile](../scans/create-a-scan-profile.md)
- [Run a scan](../scans/run-a-scan.md)

## Related

- [Findings](../findings/README.md)
- [Scanning Fabric](../scanning-fabric/README.md)
- [Crypto Assets](../crypto-assets/README.md)
