---
description: "See the keys, certificates, trust stores and cryptographic settings kept on your hosts, host by host and file by file, and choose what scanner Nodes read on them."
tags: [Keystone, Filesystem, Hosts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Filesystem

Filesystem, titled **Hosts & Filesystems**, shows the cryptography kept on your hosts: keys, certificates, trust stores, keystores, cryptographic policy, the TLS and SSH settings of services, hardware security modules and secrets-manager clients. Scanner Nodes read their own hosts with a host profile.

Open **Discover**, then **Filesystem**.

| You want to | Read |
| --- | --- |
| Compare hosts | [Read the hosts](#read-the-hosts) |
| Explore one host | [Open a host](#open-a-host) |
| List a host's findings | [Read its findings](#read-its-findings) |
| Choose what Nodes read | [Add a host profile](#add-a-host-profile) |

## Read the hosts

<figure><picture><source srcset="../.gitbook/assets/keystone-filesystem-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-filesystem.webp" alt="Hosts and Filesystems with the Scan Profiles tab, the search box and each scanned host with its scanned directories, files with cryptography, cryptographic objects and when it was last observed"></picture><figcaption><p>Hosts and Filesystems</p></figcaption></figure>

**Hosts** lists every host a scan has read. **Search hosts** finds a host by its name or a scanned directory.

1. **Scan Profiles**: what Nodes read and when. See [Add a host profile](#add-a-host-profile).
2. Select a host to open it. See [Open a host](#open-a-host).
3. **Files with cryptography**: the files that hold or configure cryptography.
4. **Cryptographic objects**: the keys, certificates and settings in those files. **Last observed** beside it is the last scan.

## Open a host

<figure><picture><source srcset="../.gitbook/assets/keystone-filesystem-host-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-filesystem-host.webp" alt="A scanned host with its findings by severity, cryptographic objects and last scan, the explorer of its scanned directories and the Files and Findings views"></picture><figcaption><p>A scanned host</p></figcaption></figure>

1. **Findings**: the host's findings, then how many of each severity, its **Cryptographic objects** and its **Last scan**.
2. **Scan profiles** opens the host profiles.
3. The explorer, one folder per scanned directory. Select a folder or a file; **Go to file** finds one by its path.
4. **Files** and **Findings**: what is in the place you chose, or its findings. For a file, **Text** shows its content, read from the host when you open it, with secrets blanked.
5. A folder or file with its **Worst severity** and its **Findings**. Select it to open it.

## Read its findings

<figure><picture><source srcset="../.gitbook/assets/keystone-filesystem-host-findings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-filesystem-host-findings.webp" alt="The findings on a scanned host with the Severity filter and each finding with its file, severity and when it was found"></picture><figcaption><p>Findings on a host</p></figcaption></figure>

Select **Findings**.

1. **Severity** narrows the findings.
2. **File**: where the finding is, inside its scanned directory.
3. Select a finding to open it.

<figure><picture><source srcset="../.gitbook/assets/keystone-filesystem-finding-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-filesystem-finding.webp" alt="A host finding with where the file is, what was found and how to fix it"></picture><figcaption><p>A host finding</p></figcaption></figure>

1. **Where**: the file, the crypto asset and IT asset it belongs to, the host, the scanned directory, what it is and whether it matters for post-quantum.
2. **What was found**: what the scanner read, such as a key without a passphrase.
3. **How to fix**: the change, the state to reach and the steps.

**Open the finding record** opens it in [Findings](../findings/README.md) to decide it or create a ticket.

## Add a host profile

<figure><picture><source srcset="../.gitbook/assets/keystone-filesystem-profile-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-filesystem-profile-new.webp" alt="The New host profile sheet with what each Node reads, the places it reads and the places of your own to add per operating system"></picture><figcaption><p>A new host profile</p></figcaption></figure>

Select **Scan Profiles**, then **New host profile**.

1. **What is read**: each Node reads the places of its own operating system that exist on it, and nothing else.
2. **Read**: **Where cryptography is configured and kept**, or **Directories I name** to read only those directories and everything beneath them.
3. **Places**: the kinds of place to read, such as certificates and trust stores, SSH, web servers and proxies, databases, VPN, message brokers, containers and secrets managers. One profile serves every operating system.
4. **More on Linux**: places of your own, and the same for Windows and macOS. `*` is any name and `**` any depth.

Under **Nodes**, **Run on** is **Every scanner Node** or **Nodes I choose**. A Node reads a place of your own only under the directories its Node Policy allows. See [Configure scanner Nodes](../scanning-fabric/configure-scanner-nodes.md). Then choose when it scans and create it. See [Create a scan profile](../scans/create-a-scan-profile.md).

## Who can do what

| To | You need |
| --- | --- |
| See hosts and their files | `keystone_targets:read` |
| See host findings | `keystone_findings:read` |
| Create and change host profiles | `keystone_targets:manage` |
| Run them | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No host has been scanned** | No host profile has run yet. | Add a host profile and run it. |
| A place of your own was not read | The Node Policy does not allow that directory. | Add it to the directories the Node may read. See [Configure scanner Nodes](../scanning-fabric/configure-scanner-nodes.md). |
| The run reads partial | The scan reached a limit, such as the number of directories or its time. | Raise the limit on the profile, or narrow what it reads. |

## Next steps

- [Findings](../findings/README.md)
- [Scanning Fabric](../scanning-fabric/README.md)
- [Crypto Assets](../crypto-assets/README.md)
