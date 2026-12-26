---
description: "Add a scanner: enroll a scanner Node or let the Control Plane scan, tune the scanner settings of its Node Policy, and bind it to a network zone."
tags: [Keystone, Scanning Fabric, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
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
| Scan repositories, Db2, Informix or Oracle | [Install what some scans need](#install-what-some-scans-need) |

## Add a scanner

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-add-scanner-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric-add-scanner.webp" alt="The Add scanner sheet with Enroll scanner node and Configure Control Plane"></picture><figcaption><p>Add a scanner</p></figcaption></figure>

Open **Infrastructure**, then **Scanning Fabric**, and select **Add scanner**.

1. **Enroll scanner node**: enroll a host in the network you need to reach. Choose its Node Policy and group, then install it with a one-time token. Enrollment continues in Infrastructure. See [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).
2. **Configure Control Plane**: let the Control Plane scan, or keep scans on Nodes. See [Let the Control Plane scan](#let-the-control-plane-scan).

## Let the Control Plane scan

<figure><picture><source srcset="../.gitbook/assets/keystone-fabric-control-plane-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-fabric-control-plane.webp" alt="The Control Plane scanner sheet with the current eligibility, the two scan placement choices and the Node policy that sets its scanner settings"></picture><figcaption><p>The Control Plane as a scanner</p></figcaption></figure>

1. **Current eligibility**: **Eligible for scans** or **Excluded from scans**, and how many enrolled scanners are online.
2. **Scan placement**: **Control Planes and enrolled scanners**, or **Enrolled scanners only**. The choice counts for every Control Plane with Keystone.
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

## Install what some scans need

The Node package holds everything for most scans. For these, install one more thing on the host that scans, also when that host is the Control Plane:

| To scan | Install on the host |
| --- | --- |
| A repository by its address | Git 2.37 or newer, for all users of the host. Without it the Node still scans folders, and its details under **Reachability**, **Scanners** say that it cannot clone |
| IBM Db2 | The 64-bit IBM Data Server Driver |
| IBM Informix | The 64-bit IBM Informix Client SDK, with its driver registered as `IBM INFORMIX ODBC DRIVER`. On Linux, the package `unixODBC` too |
| Oracle Database | The 64-bit Oracle Instant Client |

A scan that misses one of them says which. The service starts without them.

A Control Plane on Windows does not have the rights to scan Oracle Database and IBM Informix with a login. Keystone gives these scans to a Node by itself, one on Linux first, so install the client there. A Node on Windows can do it too, as long as it runs with its standard account.

A Db2 driver in the standard folder of its installer is found by itself. For another folder, set `IBM_DB_HOME` for the service of the Node, and use the folder of your driver in this example:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo mkdir -p /etc/systemd/system/polarstrike-node.service.d
printf '[Service]\nEnvironment=IBM_DB_HOME=/opt/db2/clidriver\n' | sudo tee /etc/systemd/system/polarstrike-node.service.d/db2.conf
sudo systemctl daemon-reload
sudo systemctl restart polarstrike-node
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
[Environment]::SetEnvironmentVariable('IBM_DB_HOME', 'D:\IBM\clidriver', 'Machine')
```

Then restart the computer, so that its services know the new value.
{% endtab %}
{% endtabs %}

An update of the Node keeps this setting. The account of the Node must be able to read the folder.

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
| A database scan says that a client is missing | The program of the database vendor is not on the host. | [Install it](#install-what-some-scans-need), then scan again. |
| A scanner says that it cannot clone repositories | Git is missing on its host, or older than 2.37. | Install a newer Git for all users of the host, then restart the Node. |

## Next steps

- [Scanning Fabric](README.md)
- [Run a scan](../scans/run-a-scan.md)
- [Compliance posture](../compliance-posture/README.md)
