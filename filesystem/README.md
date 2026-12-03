---
description: "Understand the Filesystem view: bounded host and filesystem discovery of keys, certificates, trust stores, crypto policy, service TLS, hardware providers and secrets-manager clients."
tags: [Keystone, Filesystem, Hosts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Filesystem

Filesystem, titled **Hosts & Filesystems**, shows cryptographic material and configuration at rest: keys, certificates, trust stores, OS crypto policy, service TLS configuration (for example OpenSSL, OpenSSH, nginx, Apache, HAProxy, Envoy and Java security settings), HSM and TPM providers, installed crypto packages, and metadata-only secrets-manager client configuration. A host profile says what Nodes read on their hosts.

In the Keystone navigation, select **Discover** > **Filesystem** (`/console/keystone/filesystem`).

<figure><picture><source srcset="../.gitbook/assets/keystone-filesystem-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-filesystem.png" alt="Hosts and Filesystems inventory of keys, certificates and configuration found at rest"></picture><figcaption><p>Cryptographic material found at rest.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Hosts** | Every scanned host with **Scanned directories**, **Files with cryptography**, **Cryptographic objects** and **Last observed**. Opening a host shows its directories and files as a tree; a file shows the cryptography in it and its findings, and each opens in its sheet |
| **Scan Profiles** | **Host scan profiles** with **New host profile** |

What was found is graded on **Findings** > **Hosts & Filesystems**.

## What a host profile reads

| Choice | What each Node reads |
| --- | --- |
| **Where cryptography is configured and kept** | The **Places** you keep checked, in the locations of the Node's own operating system, and any location you add for Linux, Windows or macOS. `*` is any name and `**` any depth. |
| **Directories I name** | Those directories and everything beneath them |

Places cover certificates and trust stores, SSH, cryptographic policy and libraries, web servers and proxies, databases, mail and directory services, VPN, message brokers, Kubernetes and containers, secrets managers, and installed cryptographic packages. One profile serves every operating system: a Linux Node reads `/etc/ssh`, a Windows Node `C:\ProgramData\ssh`. A place that is not on a host is no failure.

**Run on** is every scanner Node, or Nodes you choose. A Node reads the places Keystone knows without further settings. It reads a location or directory of your own only under **Directories profiles may read** in its Node Policy. See [Configure scanner Nodes](../scanning-fabric/configure-scanner-nodes.md).

Limits such as **Directories** (default 250000), **Candidate files**, **Directory depth** (default 128) and **Duration (ms)** bound each scan. A reached limit makes coverage partial.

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
