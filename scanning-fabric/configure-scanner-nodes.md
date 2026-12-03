---
description: "Enroll a scanner Node, give its Node Policy the scanner role, tune its probe limits, and bind it to a network zone."
tags: [Keystone, Scanning Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Configure scanner Nodes

Place a scanner Node inside each network segment Keystone must reach. The Node takes the `scanner` role from its Node Policy and leases scan jobs routed to its zone.

## Before you begin

- `keystone_scanners:manage`, and `nodes:manage` for the Node Policy: [Permissions](../reference/permissions.md).
- A host in the network segment and permission to enroll Nodes: [Enroll a Node](/docs/platform).
- A license that includes Keystone: [Licensing](/docs/platform).

## Enroll the scanner

1. In the Keystone navigation, select **Infrastructure** > **Scanning Fabric**, then **Add scanner**.
2. Choose **Scanner node** and select **Enroll scanner node**.
3. Choose the Node Policy and group, then install the Node on the host with the one-time token, see [Enroll a Node](/docs/platform).

To scan from the Control Plane itself instead, choose **This Control Plane** and select **Configure Control Plane**.

## Tune the scanner role

In the Node Policy, open the Keystone `scanner` section and set:

1. **Concurrency** and the connection rates **Connections per second, whole scanner** and **Connections per second, per target**.
2. **Connect timeout (ms)**, **Handshake timeout (ms)** and **Max attempts**.
3. **Lease batch** and **Poll interval (s)**.
4. **Allow private and internal targets** when the scanner must probe RFC 1918 ranges.
5. **Directories profiles may read** when host profiles name directories or locations of your own. The places Keystone knows on each operating system need no entry.

Save and publish the Node Policy.

{% hint style="warning" %}
High **Concurrency** or connection rates can trip intrusion prevention or rate limits on the targets. Start low and raise the limits after the first scans.
{% endhint %}

## Bind it to a zone

1. On **Reachability**, open or create the network zone that covers the segment's CIDRs and set its **Residency region**.
2. Under **Bound scanner nodes**, select **Add scanner node** and choose the Node.

{% hint style="success" %}
The Node appears under **Scanning components** with reachability evidence, and new scans of entries in the zone are leased by it.
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Enter a whole number** | A numeric scanner setting is not an integer. | Correct it. |
| **Zone not available** | The zone directory changed. | Refresh the zone list. |
| Scans stay `queued` | No scanner in the entries' zone is online. | Check the Node and its binding. |

## Next steps

- [Run a scan](../scans/run-a-scan.md)
- [Scanning Fabric](README.md)
- [Compliance posture](../compliance-posture/README.md)
