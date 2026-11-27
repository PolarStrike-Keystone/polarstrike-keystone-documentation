---
description: "Understand the Scanning Fabric: scanner Nodes and the Control Plane as scanners, network zones and reachability, installed collector capabilities, and the scanner settings of a Node Policy."
tags: [Keystone, Scanning Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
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
| **Capabilities** | The capability manifest: **TLS / crypto collectors**, **Network collectors**, **Filesystem / OS collectors**, **Kubernetes collectors**, **Database adapters**, **Cloud KMS adapters**, **Secrets-manager adapters**, with their availability and required access |

CIDRs are mutually exclusive across private zones, so placement never has two valid answers. A zone's residency region feeds **Cryptographic evidence residency** in [Compliance posture](../compliance-posture/README.md).

### Scanner settings in the Node Policy

| Setting | Meaning |
| --- | --- |
| **Concurrency** | Simultaneous probes per scanner |
| **Connections per second, whole scanner** | Rate limit across all targets |
| **Connections per second, per target** | Rate limit per target |
| **Connect timeout (ms)**, **Handshake timeout (ms)** | Probe timeouts |
| **Max attempts** | Retries per probe |
| **Lease batch** | Scan jobs a scanner leases at a time |
| **Poll interval (s)** | How often a scanner asks for new scan jobs |
| **Allow private and internal targets** | Lets the scanner probe private address ranges |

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

- [Scans](../scans/README.md)
- [Enroll a Node](/docs/platform)
- [Working with other products](../working-with-other-products.md)
