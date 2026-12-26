---
description: "See where Keystone scans run: the scanner Nodes and the Control Plane, the networks each can reach, and the network zones that route every scan to a scanner that reaches it."
tags: [Keystone, Scanning Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Scanning Fabric

The Scanning Fabric is where Keystone scans run. A scanner is a Node whose Node Policy has the `scanner` role, or the Control Plane itself when it is allowed to scan. Network zones send each scan to a scanner that can reach its target.

The Keystone Scanner for a developer's computer or a pipeline is not part of the fabric: it scans the code beside it and sends only the result. See [Install the Keystone Scanner](install-the-scanner.md).

Open **Infrastructure**, then **Scanning Fabric**.

| You want to | Read |
| --- | --- |
| See the scanners and what they scan | [Read the fabric](#read-the-fabric) |
| See which networks scanners reach | [See what scanners can reach](#see-what-scanners-can-reach) |
| Open a network zone | [Open a zone](#open-a-zone) |
| Add a zone for a private network | [Create a zone](#create-a-zone) |
| Add a scanner | [Configure scanner Nodes](configure-scanner-nodes.md) |
| Scan code on your computer or in a pipeline | [Install the Keystone Scanner](install-the-scanner.md) |

## Read the fabric

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric.webp" alt="Scanning Fabric on the Fabric tab with Add scanner, the Nodes healthy, Need attention, Offline and Control Plane figures and the topology from networks to the scanners that scan them"></picture><figcaption><p>Scanning Fabric</p></figcaption></figure>

1. **Reachability**: the network zones and the scanners. See [See what scanners can reach](#see-what-scanners-can-reach).
2. **Add scanner**: enroll a scanner Node, or let the Control Plane scan. See [Configure scanner Nodes](configure-scanner-nodes.md).
3. **Nodes healthy**: the scanner Nodes reporting well. **Need attention** and **Offline** beside it count the others.
4. **Control Plane**: **Runs work** when it scans itself, **Stays out** when only Nodes scan.
5. **Topology**: the networks that are scanned, the scanners that run the scans, and the Control Plane they report to. Select an item to open it.

Below, **Nodes** lists the scanner Nodes with their health. **All Nodes** opens them in Infrastructure.

## See what scanners can reach

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-reachability-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric-reachability.webp" alt="The Reachability tab with the Zones and Scanners views, Create zone and each network zone with its reachability, CIDR coverage and region"></picture><figcaption><p>Reachability</p></figcaption></figure>

Select **Reachability**.

1. **Scanners**: each scanner with its build and the address ranges it reports it can reach.
2. **Create zone**: add a zone for a private network. See [Create a zone](#create-a-zone).
3. Select a zone to open it. See [Open a zone](#open-a-zone).
4. **CIDR coverage**: the address ranges the zone covers.

Zones are made as scanners report what they reach: a public zone for the internet, and a private zone for ranges that no zone covers yet. Name them, change their ranges, or add your own.

## Open a zone

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-zone-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric-zone.webp" alt="A network zone open in its sheet with its routing boundary, residency region, CIDR coverage and the scanner Nodes bound to it"></picture><figcaption><p>A network zone</p></figcaption></figure>

1. **Routing boundary**: the zone's kind, **Residency region** and **CIDR coverage**. Ranges of private zones never overlap, so every target has one zone.
2. **Bound scanner nodes**: the scanners that scan targets in a private zone. A public zone uses the Control Plane and needs none.

A zone's residency region feeds **Cryptographic evidence residency** in [Compliance posture](../compliance-posture/README.md).

## Create a zone

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-zone-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric-zone-new.webp" alt="The Create network zone sheet with the zone name, its reachability kind, its CIDR ranges and its residency region"></picture><figcaption><p>Create a network zone</p></figcaption></figure>

Select **Create zone**.

1. **Zone name**, such as **Production private network**.
2. **Reachability kind**: private or public.
3. **CIDR ranges**: one range per line, IPv4 or IPv6. A range that overlaps another private zone is refused.
4. **Residency region**: where the zone's evidence is kept, such as `eu-west`.

Then bind the scanners that reach it. See [Configure scanner Nodes](configure-scanner-nodes.md#bind-it-to-a-zone).

## Who can do what

| To | You need |
| --- | --- |
| See scanners and zones | `keystone_scanners:read` |
| Create and change zones, bind scanners, let the Control Plane scan | `keystone_scanners:manage` |
| Enroll Nodes and change Node Policies | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No scanner nodes bound** | The private zone has no scanner. | Bind one. See [Configure scanner Nodes](configure-scanner-nodes.md#bind-it-to-a-zone). |
| **No Node runs this yet** | No Node has a policy with the `scanner` role. | Enroll one. See [Configure scanner Nodes](configure-scanner-nodes.md). |
| Scans stay queued | No scanner that reaches their targets is online. | Check the Nodes in the target's zone, or let the Control Plane scan. |

## Next steps

- [Configure scanner Nodes](configure-scanner-nodes.md)
- [Scanner capabilities](capabilities.md)
- [Install the Keystone Scanner](install-the-scanner.md)
- [Scans](../scans/README.md)
