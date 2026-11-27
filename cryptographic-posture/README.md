---
description: "Read the Keystone posture dashboard: the posture score, quantum readiness, open findings by severity, the risk heatmap, exploitable objects and trends."
tags: [Keystone, Posture]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Cryptographic posture

The Cryptographic posture view is the Keystone home page. It shows current cryptographic risk, coverage and remediation priorities: two headline scores, the open findings behind them, where they concentrate, and how the scores have moved.

In the Keystone navigation, select **Overview** > **Cryptographic posture** (`/console/keystone`).

<figure><picture><source srcset="../.gitbook/assets/keystone-cryptographic-posture-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-cryptographic-posture.png" alt="Keystone Overview with the posture score, quantum readiness, open findings by severity and the cryptographic inventory by kind"></picture><figcaption><p>The posture dashboard after the first network scans.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| **Posture score** | Classic cryptographic risk, weighted by each asset |
| **Quantum readiness** | Share of the inventory with no harvest-now-decrypt-later exposure |
| **Open findings by severity (count)** | **critical**, **high**, **medium**, **low**, with the post-quantum axis (**quantum-exposed**, **quantum-safe**) in parallel |
| **Cryptographic inventory** | Active assets by kind: **Certificates**, **TLS endpoints**, **Keys**, **Protocols**, **Algorithms & libraries** |
| **Cryptographic risk heatmap** | Open findings by severity per **Networks**, **Databases** and **Repositories** |
| **Exploitable cryptographic objects** | Open findings ranked by exploitability: **Severity**, **Object**, **Rule**, **Axis**, **Last seen**, with **View all findings** |
| Tabs | **Dashboards** and **Trends** (how the two scores have moved; `/keystone/analytics` opens this tab) |

The severity weights behind the posture score are set in [Settings](../settings/README.md).

## States and badges

| Message | Meaning |
| --- | --- |
| **Posture is awaiting evidence** | No scope or discovery yet. The view guides you through **Scope**, **Discover** and **Grade**, with **Add a scan target**. |
| **Nothing exploitable** | No open findings. This is only meaningful once a scan has graded the estate. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `keystone_targets:read` (**Keystone Targets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| See findings in the panels | `keystone_findings:read` (**Keystone Findings Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Tasks

- [Run a scan](../scans/run-a-scan.md)
- [Decide a finding](../findings/decide-a-finding.md)
- [Generate a report](../reports/generate-a-report.md)

## Related

- [Findings](../findings/README.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Certificate posture](../certificate-posture/README.md)
