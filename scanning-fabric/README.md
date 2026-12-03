---
description: "Understand the Scanning Fabric: scanner Nodes and the Control Plane as scanners, network zones and reachability, installed collector capabilities, and the scanner settings of a Node Policy."
tags: [Keystone, Scanning Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Scanning Fabric

The Scanning Fabric is where Keystone scans run. A scanner is a Node whose Node Policy includes the `scanner` role, or the Control Plane itself when local execution is enabled. Network zones route each scan entry to a scanner that can reach it, and the capability manifest shows which collectors and adapters are installed. Nodes and their enrollment are managed in Infrastructure.

In the Keystone navigation, select **Infrastructure** > **Scanning Fabric** (`/console/keystone/infrastructure/nodes`). The old `/keystone/zones` route opens the **Reachability** tab.

<figure><picture><source srcset="../.gitbook/assets/keystone-scanning-fabric-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-scanning-fabric.png" alt="Scanning Fabric reachability tab with scanning components and network zones"></picture><figcaption><p>Scanning components and network zones.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| **Add scanner** | **Scanner node** (**Enroll scanner node**: choose its policy and group, then install with a one-time token) or **This Control Plane** (**Configure Control Plane**: review local scan eligibility for the realm) |
| **Reachability** | **Scanning components** (the server and enrolled scanner Nodes with their build and reachability evidence) and **Network zones**: **Zone**, **Reachability**, **CIDR coverage**, **Region**; each zone's **Routing boundary**, **Residency region** and **Bound scanner nodes** |

Zones are made as scanners report what they reach: a public zone for the internet, and a private zone per scanner for the ranges no zone covers yet. Name them, change their coverage, or add your own. CIDRs are mutually exclusive across private zones, so placement never has two valid answers. A zone's residency region feeds **Cryptographic evidence residency** in [Compliance posture](../compliance-posture/README.md).

### Scanner settings in the Node Policy

| Setting | Meaning | Default on a scanner Node | Default on this Control Plane |
| --- | --- | --- | --- |
| **Concurrency** | Simultaneous probes per scanner | 24 | 32 |
| **Connections per second, whole scanner** | Rate limit across all targets | 100 | 100 |
| **Connections per second, per target** | Rate limit per target | 10 | 10 |
| **Connect timeout (ms)**, **Handshake timeout (ms)** | Probe timeouts | 10000 | 10000 |
| **Max attempts** | Retries per probe | 3 | 3 |
| **Lease batch** | Scan jobs a scanner leases at a time | 24 | 32 |
| **Poll interval (s)** | How often a scanner asks for new scan jobs | 5 | 2 |
| **Allow private and internal targets** | Lets the scanner probe private address ranges |
| **Directories profiles may read** | Directories host profiles may name besides the places Keystone knows |

Keystone scanner Nodes have their own default Node group, separate from the defaults of other products.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View scanners, zones, capabilities | `keystone_scanners:read` (**Keystone Scanners Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create zones, bind Nodes, change local execution | `keystone_scanners:manage` (**Keystone Scanners Manage**) | `super_admin`, `realm_owner`, `security_admin` |
| Edit the scanner settings of a Node Policy | `nodes:manage` (**Nodes Manage**) | `super_admin`, `realm_owner`, `node_operator` |

## Tasks

- [Configure scanner Nodes](configure-scanner-nodes.md)

## Troubleshooting

| Code or message | Meaning | What to do |
| --- | --- | --- |
| `SCANNER_REQUIRES_NODE_IDENTITY` | A scanner-only route was called without a Node client certificate. | Only enrolled Nodes over mutual TLS can lease scan jobs. |
| **No scanner nodes bound** | The private zone has no scanner. | Select **Add scanner node** on the zone. |
| **Capability manifest was empty** | No scanner reported its capabilities. | Check that a scanner is online. |

## Related

- [Scanner capabilities](capabilities.md)

- [Scans](../scans/README.md)
- [Enroll a Node](/docs/platform)
- [Working with other products](../working-with-other-products.md)
