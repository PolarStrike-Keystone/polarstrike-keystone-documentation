---
description: "Understand the Repositories view: source-level cryptographic findings in repository context, repository scan profiles, and repository bindings for server and CI scanning."
tags: [Keystone, Repositories, Code]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Repositories

Repositories shows cryptography in source code: weak, hardcoded or non-post-quantum algorithms, key material and crypto API use, located in the file and line where they occur. Keystone's native source engine analyzes an HTTPS Git repository, an allowlisted local checkout, or a checkout in your CI pipeline.

In the Keystone navigation, select **Discover** > **Repositories** (`/console/keystone/repositories`).

<figure><picture><source srcset="../.gitbook/assets/keystone-repositories-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-repositories.png" alt="Repositories browser with the file tree, code view and the cryptographic findings of a scanned repository"></picture><figcaption><p>Source-level findings in repository context.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Browse** | The repository file tree, the code view with findings marked on their lines, and the findings table |
| **Scan Profiles** | **Repository scan profiles** for HTTPS Git repositories and allowlisted local checkouts, with **New repository profile** |
| **Repository & CI** | **Repository bindings** (columns **Repository**, **Provider**, **Project key**, **Default branch**, **State**, **Updated**, **Actions**) and **Local and CI scanner**: its packages for Windows and Linux, how to install each, and how to run it |

### Repository traversal policy

| Setting | Options |
| --- | --- |
| **Include paths**, **Exclude paths** | Exclusions take precedence; blank includes every eligible file |
| **Dependency source** | Exclude and report scope, **Analyze with dependency provenance**, or **Reject when present** (`node_modules` and `vendor` are excluded by default) |
| **Generated source** | Analyzed by default, so repository markers cannot hide cryptographic use |
| **Git submodules**, **Git LFS pointers**, **Archives** | Reject, require materialized files, or exclude with coverage evidence |
| **Respect repository .gitignore files** | On or off |

Budgets such as **Maximum files**, **Maximum total bytes**, **Maximum bytes per file**, **Maximum observations**, **Maximum depth** and **Maximum duration (ms)** bound each scan; a reached bound makes coverage partial rather than silently clean.

## States and badges

| Binding state | Meaning |
| --- | --- |
| **Active** | The repository can be scanned. Only an active binding can start a scan. |
| **Access lost**, **Disconnected** | The credential or provider connection no longer works. |
| **Renamed**, **Transferred**, **Archived**, **Deleted** | The provider reports a change to the repository. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Browse code findings | `keystone_findings:read` (**Keystone Findings Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Register bindings and profiles | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Start a repository scan | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Register a repository](register-a-repository.md)
- [Create a scan profile](../scans/create-a-scan-profile.md)

## Related

- [Findings](../findings/README.md)
- [Settings](../settings/README.md)
- [Scans](../scans/README.md)
