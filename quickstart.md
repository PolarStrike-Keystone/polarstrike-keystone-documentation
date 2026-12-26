---
description: "Scan a network range from a scanner, follow the scan run, and read the first findings."
tags: [Keystone, Quickstart]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Quickstart

This quickstart grades the TLS cryptography of one network range. You check a scanner can reach it, create a network profile, run it, follow the run and read the findings.

Before you start, you need the right to scan the range (see [Before you begin](before-you-begin.md)), a License that includes Keystone, and `keystone_targets:manage`, `keystone_scans:execute` and `keystone_findings:read`.

| You want to | Read |
| --- | --- |
| Check a scanner reaches the range | [Check a scanner](#check-a-scanner) |
| Say what to scan | [Create a network profile](#create-a-network-profile) |
| Start the scan | [Run it](#run-it) |
| Watch it work | [Follow the run](#follow-the-run) |
| See what it found | [Read the findings](#read-the-findings) |

## Check a scanner

<figure><picture><source srcset=".gitbook/assets/keystone-fabric-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-fabric.webp" alt="Scanning Fabric on the Fabric tab with Add scanner, the Nodes healthy, Need attention, Offline and Control Plane figures and the topology from networks to the scanners that scan them"></picture><figcaption><p>Scanning Fabric</p></figcaption></figure>

Open **Infrastructure**, then **Scanning Fabric**.

1. **Reachability**: check a zone covers the range, with a scanner bound to it.
2. **Add scanner**: if none reaches it, add one. See [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md).
3. **Nodes healthy**: at least one scanner Node should be healthy.
4. **Control Plane**: **Runs work** when the Control Plane scans targets it reaches itself.
5. **Topology**: the networks, the scanners that run their scans, and the Control Plane they report to.

## Create a network profile

<figure><picture><source srcset=".gitbook/assets/keystone-network-profile-new-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-network-profile-new.webp" alt="The New network profile sheet with the profile name and the targets to scan, each with its type and ports"></picture><figcaption><p>A new network profile</p></figcaption></figure>

Open **Discover**, then **Networks**. Select **Scan Profiles**, then **New network profile**.

1. **Profile**: a **Name**, such as **Data center TLS**.
2. **Targets**: what to scan.
3. **Type**: **cidr**, then the range, such as `198.51.100.0/24`.
4. **Ports (blank = 443)**: such as `443, 8443`.

A **cidr** target also shows **TLS transport**. Keep its default for ports that start with TLS.

Further down, keep the defaults, tick the attestation that you may scan the range, and create the profile. See [Create a scan profile](scans/create-a-scan-profile.md).

## Run it

<figure><picture><source srcset=".gitbook/assets/keystone-network-profile-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-network-profile-detail.webp" alt="A network scan profile open in its sheet with Run, More actions, its status, schedule and approval setting, and the targets it scans"></picture><figcaption><p>A scan profile</p></figcaption></figure>

Select the profile on **Scan Profiles**.

1. **Run** starts the scan.
2. **More actions** holds **Edit** and the other actions.
3. **Schedule**: **Only when somebody starts it** until you set one.
4. **Manual scans**: a protected profile needs an approval from another person first. See [Approve a protected scan](scans/approve-a-protected-scan.md).
5. The targets it scans.

## Follow the run

<figure><picture><source srcset=".gitbook/assets/keystone-scan-run-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-scan-run.webp" alt="A scan run page with Run record and the run's status, scan types, jobs completed, trigger, start and duration"></picture><figcaption><p>A scan run</p></figcaption></figure>

Open **Discover**, then **Scans**, and select the run.

1. **Run record**: who started it, when, and what it reported.
2. **Jobs completed**: the jobs done out of those planned.
3. **Duration**: how long it has taken.

{% hint style="success" %}
The run ends **Completed**, or **Partial** when it reached a limit. The hosts and endpoints appear in [Networks](networks/README.md), with their negotiated cryptography.
{% endhint %}

## Read the findings

<figure><picture><source srcset=".gitbook/assets/keystone-findings-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/keystone-findings.webp" alt="The Findings queue on the Cryptographic tab with the search box, the Severity, Status, Post-quantum and Surface filters and one row per finding"></picture><figcaption><p>Findings</p></figcaption></figure>

Open **Assess & Comply**, then **Findings**.

1. **Hosts & Filesystems** and the other tabs split findings by where they came from. Network findings are on **Cryptographic**.
2. **Severity**: start with **Critical** and **High**.
3. **Post-quantum**: **Quantum-relevant** keeps what a quantum computer would make worse, such as a classical-only key exchange.
4. **Surface**: **Network** keeps what this scan found.
5. Select a finding to see why it was raised and how to fix it. See [Findings](findings/README.md).

**Search findings** finds one by its title or object.

The **Posture score** and **Quantum readiness** in [Cryptographic posture](cryptographic-posture/README.md) now include the range.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The run stays queued | No scanner reaches the range. | Check **Reachability**. See [Scanning Fabric](scanning-fabric/README.md). |
| Jobs fail on private addresses | The scanner does not probe private ranges. | Turn on **Allow private and internal targets**. See [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md). |
| The run ends **Partial** | A limit was reached. | Open the run and read **What it could not read**. See [Scans](scans/README.md). |

## Next steps

- [Decide a finding](findings/decide-a-finding.md)
- [Create a scan profile](scans/create-a-scan-profile.md)
- [Working with other technologies](working-with-other-products.md)
