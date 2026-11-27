---
description: "Scan a network range with a Node's scanner role, follow the scan run, and read the first crypto assets and findings."
tags: [Keystone, Quickstart]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Quickstart

This quickstart grades the TLS cryptography of one network range. You confirm a scanner is available, create a network discovery profile, run it, and read the resulting crypto assets and findings.

## Before you begin

- Authorization to scan the range: [Before you begin](before-you-begin.md).
- A license that includes Keystone: [Licensing](/docs/platform).
- A Node with the `scanner` role that can reach the range: [Scanning Fabric](scanning-fabric/README.md).
- `keystone_targets:manage`, `keystone_scans:execute`, `keystone_assets:read` and `keystone_findings:read`: [Permissions](reference/permissions.md).

## Confirm the scanner

1. In the Keystone navigation, select **Infrastructure** > **Scanning Fabric**.
2. On **Reachability**, check that the scanner Node appears under **Scanning components** and that its zone covers the range.

## Create a network profile

1. Select **Discover** > **Networks**, then the **Scan Profiles** tab.
2. Select **New network profile**.
3. Under **Profile**, enter a name.
4. Under **Scope**, add an entry of type CIDR with the value `198.51.100.0/24` and the **Ports** `443, 8443`. Each entry is routed to a scanner independently.
5. Under **How it scans**, keep the defaults, or turn on **Probe the domains named in discovered certificate SANs**.
6. Select **New network profile** to save. Registering the profile records your authorization attestation.

## Run the scan

1. Open the profile and select **Run**. The Console shows **Scan started: a scanner will probe this target**.
2. Select **Discover** > **Scans**. The run moves from `planning` and `queued` to `running`.
3. Open the run to see its **Jobs** and their **Outcome**.

{% hint style="success" %}
The run ends `completed`, or `partial` when a budget was reached. **Discover** > **Networks** > **Inventory** lists the hosts and endpoints with their negotiated cryptography.
{% endhint %}

## Read the results

1. Select **Inventory** > **Crypto Assets** to see the certificates, keys, protocols and TLS endpoints found.
2. Select **Assess & Comply** > **Findings**. Each finding names the rule that fired, for example `cert.expiring_30d` (Certificate expiring within 30 days, `medium`) or `pqc.classical_kx` (Classical-only key exchange, post-quantum relevant).
3. Select **Overview** > **Cryptographic posture** for the **Posture score** and **Quantum readiness**.

## Troubleshooting

| Symptom or code | Meaning | What to do |
| --- | --- | --- |
| Run stays `queued` | No scanner can reach the target's zone. | Check **Reachability** in [Scanning Fabric](scanning-fabric/README.md). |
| Jobs fail on private addresses | The scanner does not allow private targets. | Turn on **Allow private and internal targets**, see [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md). |
| Run `partial` | A collection budget was reached. | Raise the budget in the profile's advanced options. |
| Job result shows assets left out | The `crypto_assets` license limit was reached. | See [Licensing](/docs/platform). |

## Next steps

- [Decide a finding](findings/decide-a-finding.md)
- [Create a scan profile](scans/create-a-scan-profile.md)
- [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md)
- [Working with other products](working-with-other-products.md)
