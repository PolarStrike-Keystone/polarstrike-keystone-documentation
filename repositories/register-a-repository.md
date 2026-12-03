---
description: "Bind a GitHub, GitLab, Azure DevOps, Bitbucket Cloud or generic Git repository to Keystone and scan it on the server, a scanner Node or in CI."
tags: [Keystone, Repositories]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Register a repository

A repository binding gives a repository a stable project key, a provider identity and a credential, so Keystone can scan it on the server or a scanner Node, and so CI scans of the same repository land in the same place.

## Before you begin

- `keystone_targets:manage`, and `keystone_scans:execute` to start a scan: [Permissions](../reference/permissions.md).
- For a private repository, an installed provider connection or a credential in Core Secrets: [Secrets](/docs/platform).
- The evidence fingerprint key, which Keystone creates in the realm: [Settings](../settings/README.md).

## Register the binding

1. In the Keystone navigation, select **Discover** > **Repositories**, then the **Repository & CI** tab.
2. Select **Register repository**.
3. Choose the provider: **GitHub**, **GitLab**, **Azure DevOps**, **Bitbucket Cloud** or **Generic Git**.
4. Enter the repository URL and the **Default branch** (or keep **Provider default**). Select **Suggest key** for a **Project key**.
5. Choose the credential: **Public repository / no credential**, **Installed provider connection**, or **Core Secrets credential** (**HTTP Basic / provider token** or **Bearer token**).
6. Optionally tighten the budgets (**Maximum files**, **Maximum total bytes**, **Maximum duration (ms)**) and the traversal policy.
7. Select **Register repository**. The Console shows **Repository binding created**.

## Scan it

Select the scan action on the binding row and confirm with **Start scan**. The Console shows the scan started for the project key, and the run appears in [Scans](../scans/README.md) with the trigger **Repository binding**.

To scan in CI instead, open **Local and CI scanner** on the same tab. It lists the published scanner packages (MSI and ZIP for Windows, deb, rpm and tar.gz for Linux) and the command that installs each one. An administrator publishes them under **System** > **Software** as component `cli`, SKU `keystone`. The scanner analyzes the existing checkout with the same native engine, and the API credential stays outside the project file. Those runs show the trigger **CI / client**.

{% hint style="success" %}
The **Browse** tab shows the repository's file tree with findings on their lines, and **Assess & Comply** > **Findings** > **Code** lists them.
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Repository binding could not be saved** | The request was refused. | Read the code shown with the message. |
| **Repository scan could not be started** | The binding is not **Active**, or no scanner is available. | Check the binding state and [Scanning Fabric](../scanning-fabric/README.md). |
| **Project key disambiguated from an existing repository** | The suggested key was taken. | Keep the adjusted key or enter another. |
| Run failure classified as `secret-reference` (`SECRET_REF_001`) | The evidence fingerprint key or credential reference did not resolve. | Check the reference in [Settings](../settings/README.md) or Secrets. |

## Next steps

- [Decide a finding](../findings/decide-a-finding.md)
- [Run a scan](../scans/run-a-scan.md)
- [Repositories](README.md)
