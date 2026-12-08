---
description: "Add a scanner: enroll a scanner Node or let the Control Plane scan, tune the scanner settings of its Node Policy, and bind it to a network zone."
tags: [Keystone, Scanning Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Configure scanner Nodes

Place a scanner Node inside each network Keystone must reach. The Node takes the `scanner` role from its Node Policy and runs the scans sent to its zone. The Control Plane can scan too, for targets it reaches itself.

Before you start, you need `keystone_scanners:manage`, and `nodes:manage` to enroll Nodes and change Node Policies.

| You want to | Read |
| --- | --- |
| Enroll a scanner Node | [Add a scanner](#add-a-scanner) |
| Let the Control Plane scan | [Let the Control Plane scan](#let-the-control-plane-scan) |
| Tune how a scanner probes | [Tune the scanner settings](#tune-the-scanner-settings) |
| Send a private network's scans to it | [Bind it to a zone](#bind-it-to-a-zone) |

## Add a scanner

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-add-scanner-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric-add-scanner.webp" alt="The Add scanner sheet with Enroll scanner node and Configure Control Plane"></picture><figcaption><p>Add a scanner</p></figcaption></figure>

Open **Infrastructure**, then **Scanning Fabric**, and select **Add scanner**.

1. **Enroll scanner node**: enroll a host in the network you need to reach. Choose its Node Policy and group, then install it with a one-time token. Enrollment continues in Infrastructure.
2. **Configure Control Plane**: let the Control Plane scan, or keep scans on Nodes. See [Let the Control Plane scan](#let-the-control-plane-scan).

## Let the Control Plane scan

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-control-plane-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric-control-plane.webp" alt="The Control Plane scanner sheet with the current eligibility, the two scan placement choices and the Node policy that sets its scanner settings"></picture><figcaption><p>The Control Plane as a scanner</p></figcaption></figure>

1. **Current eligibility**: **Eligible for scans** or **Excluded from scans**, and how many enrolled scanners are online.
2. **Scan placement**: **Include this Control Plane as an eligible scanner**, or **Route scans to enrolled scanner nodes only**.
3. **Scanner settings**: the Node Policy whose scanner settings the Control Plane uses.

**Save eligibility** applies the choice. Keeping scans on Nodes when none is online asks you to confirm that scans may wait.

## Tune the scanner settings

The scanner settings live in each Node Policy, on its Keystone section. Open **Infrastructure**, then **Node Policies**, and open the policy.

| Setting | Means | Default |
| --- | --- | --- |
| **Concurrency** | Simultaneous probes per scanner | 24 |
| **Connections per second, whole scanner** | Connection rate across all targets; 0 is unlimited | 100 |
| **Connections per second, per target** | Connection rate per host, however many scans name it; 0 is unlimited | 10 |
| **Connect timeout (ms)** and **Handshake timeout (ms)** | How long a probe waits | 10000 |
| **Max attempts** | Tries per probe | 3 |
| **Lease batch** | Scan jobs a scanner takes at a time | 24 |
| **Poll interval (s)** | How often a scanner asks for new scan jobs | 5 |
| **Allow private and internal targets** | Lets the scanner probe private address ranges | Off |
| **Directories profiles may read** | Directories host profiles may name, besides the places Keystone knows | None |

Save and publish the Node Policy.

{% hint style="warning" %}
High **Concurrency** or connection rates can trip intrusion prevention or rate limits on the targets. Start low and raise the limits after the first scans.
{% endhint %}

## Bind it to a zone

Open **Reachability**, then the private zone that covers the Node's network. See [Open a zone](README.md#open-a-zone). Under **Bound scanner nodes**, choose the Node in **Add scanner node**, then select **Bind node**.

{% hint style="success" %}
The Node appears under **Bound scanner nodes**, and new scans of targets in the zone run on it.
{% endhint %}

## Who can do what

| To | You need |
| --- | --- |
| Bind scanners and let the Control Plane scan | `keystone_scanners:manage` |
| Enroll Nodes and change Node Policies | `nodes:manage` |
| See scanners and zones | `keystone_scanners:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enroll scanner node** is not available, with a reason | You cannot enroll Nodes. | Ask for `nodes:manage`. |
| **Enter a whole number** | A scanner setting is not a whole number. | Correct it. |
| Scans stay queued | No scanner in the targets' zone is online. | Check the Node and its binding, or let the Control Plane scan. |

## Next steps

- [Scanning Fabric](README.md)
- [Run a scan](../scans/run-a-scan.md)
- [Compliance posture](../compliance-posture/README.md)
