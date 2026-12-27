---
description: "Create a scan profile: what to scan, how to scan it over the scanner's own policy, when it runs, and whether each scan needs a second person's approval."
tags: [Keystone, Scans, Scan profiles]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Create a scan profile

A scan profile says what Keystone scans and when. Each Discover page keeps the profiles of its own surface; the steps here use a network profile, and the other surfaces follow the same sheet with their own targets.

Before you start, you need `keystone_targets:manage`, and the right to scan every target you add. A target that needs signing in, such as a database or a private repository, needs its credential stored as a secret first. See [Before you begin](../before-you-begin.md).

| You want to | Read |
| --- | --- |
| Name the profile and add its targets | [Add the targets](#add-the-targets) |
| Change timeouts or discovery for this profile | [Choose how it scans](#choose-how-it-scans) |
| Scan on a schedule, or protect the profile | [Choose when it scans](#choose-when-it-scans) |
| Profiles of the other surfaces | [Other surfaces](#other-surfaces) |

## Add the targets

<figure><picture><source srcset="../.gitbook/assets/keystone-network-profile-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-network-profile-new.webp" alt="The New network profile sheet with the profile name and the targets to scan, each with its type and ports"></picture><figcaption><p>A new network profile</p></figcaption></figure>

Open **Discover**, then **Networks**. Select **Scan Profiles**, then **New network profile**.

1. **Profile**: the **Name**, such as the network segment it covers.
2. **Targets**: what it scans. Each target is placed on a scanner that can reach it, so a range and a single host can sit in the same profile.
3. **Type**: **domain**, **host**, **ip**, **cidr** or **kubernetes**, then the domain, host, address, range or API server itself.
4. **Ports (blank = 443)**: the ports to try, such as `443, 8443`.

For a **host**, **ip** or **cidr** target, **TLS transport** also appears: how to start TLS on a port that does not begin with it, such as a mail or directory port that upgrades. A chosen transport takes exactly one port.

**Add another** adds a target.

**Never connect to** takes the addresses, ranges and names that no scan of this profile connects to, also when a certificate or a domain leads there. A name covers itself only, not the names below it.

## Choose how it scans

<figure><picture><source srcset="../.gitbook/assets/keystone-network-profile-how-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-network-profile-how.webp" alt="How a new network profile scans, over the scanner's own policy: timeouts and how domains are discovered"></picture><figcaption><p>How it scans</p></figcaption></figure>

Scroll to **How it scans**. Anything left blank follows the scanner's own Node Policy.

1. **How it scans**: settings for this profile only, over the scanner's policy.
2. **Connect timeout (ms)** and **Handshake timeout (ms)**: how long to wait for a service.
3. **Discover common subdomains**: also try the usual names under each domain. **Enumerate authenticated DNSSEC NSEC names** and passive DNS candidates find more names inside the domains you own.

Further down, **Probe the domains named in discovered certificate SANs** adds every other name on the certificates of the scan as a target and scans it. It goes one step only: the certificates of these targets add nothing more. A wildcard name is not a host and is left out.

## Choose when it scans

<figure><picture><source srcset="../.gitbook/assets/keystone-network-profile-when-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-network-profile-when.webp" alt="When a new network profile scans: by itself on a schedule or only when started, whether a second person approves each scan, and Create profile"></picture><figcaption><p>When it scans</p></figcaption></figure>

1. **When it scans**: by itself, or only when somebody starts it.
2. **Runs**: **When started**, **Every hour**, **Every day**, **Every week** or **Every month**. A schedule then asks for the **Day**, the time **At** and the **Time zone**. The first scan starts at the next chosen time.
3. **A second person approves each scan somebody starts**: protects the profile. See [Approve a protected scan](approve-a-protected-scan.md). Its schedule still runs on its own.
4. **Create profile** saves it. Your name and the time are recorded as the authorization to scan it.

To bring a profile from another Keystone, select **Import profile JSON** instead. Under **Profile file**, select **Choose a file** and choose the exported file, or drop it there. Then select **Import as disabled**. Every profile can also be exported, cloned as disabled, changed or deleted from its sheet.

## Other surfaces

| Surface | Button | Targets |
| --- | --- | --- |
| [Databases](../databases/README.md) | **New database profile** | A **Database endpoint** with its engine, or a **Managed provider inventory**, with an optional **Credential**. |
| [Repositories](../repositories/README.md) | **New repository profile** | A **Source repository**: an HTTPS Git address or an allowed local checkout, with an optional **Credential**. |
| [Filesystem](../filesystem/README.md) | **New host profile** | The folders that Nodes read on their own hosts, with limits. |
| [Cloud KMS](../cloud-kms/README.md) | **New cloud KMS profile** | A name and the **Credential** with read-only access to the key service. |
| [Secret Managers](../secret-managers/README.md) | **New secrets-manager profile** | The address of the secret manager and a **Credential** that reads names and versions, never values. |

Kubernetes clusters have a page of their own. See [Register a cluster](../kubernetes-clusters/register-a-cluster.md).

## Who can do what

| To | You need |
| --- | --- |
| Create, import, change and delete profiles | `keystone_targets:manage` |
| Run them | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Create profile** is not available, with a reason | A required field is missing or not valid. | Correct the field the reason names. |
| A port error under **Ports (blank = 443)** | A port is not a number from 1 to 65535, or a TLS transport has more than one port. | Correct the ports. |
| The import is refused | The file is not a Keystone scan profile, or it is over 1 MB. | Export the profile again and import that file. |

## Next steps

- [Run a scan](run-a-scan.md)
- [Approve a protected scan](approve-a-protected-scan.md)
- [Scans](README.md)
