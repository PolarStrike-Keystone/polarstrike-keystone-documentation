---
description: "Browse the reachable services Keystone found, domain by domain and host by host, with the cryptography each endpoint really negotiates, and manage the network scan profiles that find them."
tags: [Keystone, Networks, TLS]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Networks

Networks shows the services Keystone reached on the network and the cryptography they really negotiate. Keystone talks to each service the way a client would, including the TLS upgrade of mail, directory, database and messaging protocols, so the evidence is what a client gets.

Open **Discover**, then **Networks**.

| You want to | Read |
| --- | --- |
| See what was found, by domain | [Browse the inventory](#browse-the-inventory) |
| See the hosts of one domain | [Open a domain](#open-a-domain) |
| See the services of one host | [Read a host's endpoints](#read-a-hosts-endpoints) |
| Read the evidence of one service | [Open an endpoint](#open-an-endpoint) |
| Choose what is scanned | [Manage network scan profiles](#manage-network-scan-profiles) |

## Browse the inventory

<figure><picture><source srcset="../.gitbook/assets/keystone-networks-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-networks.webp" alt="The Networks inventory with the Inventory and Scan Profiles tabs, the Zone filter and the network domains with their hosts, endpoints, active inventory and last observation"></picture><figcaption><p>Networks</p></figcaption></figure>

1. **Scan Profiles**: what to scan. See [Manage network scan profiles](#manage-network-scan-profiles). **Inventory**, open here, is what scans found, grouped by domain; hosts reached by address are grouped under **IP addresses**.
2. **Zone** narrows the list to the network zones you pick.
3. Select a domain to see its hosts. See [Open a domain](#open-a-domain).
4. **Active inventory**: how many of the domain's endpoints the latest scans still see. **Endpoints** beside it counts every endpoint ever found.

**Search network hosts** finds a host by its name or address.

## Open a domain

<figure><picture><source srcset="../.gitbook/assets/keystone-networks-hosts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-networks-hosts.webp" alt="The hosts of one network domain with their zone, endpoints, active inventory and last observation, under the Domains path"></picture><figcaption><p>Hosts in a domain</p></figcaption></figure>

1. The path: **Domains**, then the domain. Select **Domains** to go back up.
2. Select a host to see its endpoints. See [Read a host's endpoints](#read-a-hosts-endpoints).

Each host shows its **Zone**, its **Endpoints**, how many of them are in the **Active inventory**, and when it was **Last observed**.

## Read a host's endpoints

<figure><picture><source srcset="../.gitbook/assets/keystone-networks-endpoints-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-networks-endpoints.webp" alt="The endpoints of one host with their port, service, how the service was identified, the observed peer, the application authority and the inventory state"></picture><figcaption><p>Endpoints of a host</p></figcaption></figure>

Each row is one service on the host.

1. The path: **Domains**, the domain, then the host.
2. **Service** narrows the endpoints to the protocols you pick, such as HTTPS, SMTP or LDAP.
3. **Inventory state**: **Active** or **Gone**. A gone endpoint keeps its evidence for the time under **Retired assets** in [Settings](../settings/README.md#notifications-and-retention).
4. Select an endpoint to open it. See [Open an endpoint](#open-an-endpoint).

| Column | Shows |
| --- | --- |
| **Port** | The port the service answered on. |
| **Service** | The protocol Keystone identified. |
| **Identification** | How it was identified, such as by its handshake or its banner. |
| **Observed peer** | The address that answered. |
| **Application authority** | The name the service presented for itself, such as the name in its certificate. |

## Open an endpoint

<figure><picture><source srcset="../.gitbook/assets/keystone-networks-endpoint-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-networks-endpoint.webp" alt="A network endpoint open in its sheet with its exploitability, the Overview, Cryptography and Findings tabs and why it scores as it does"></picture><figcaption><p>An endpoint</p></figcaption></figure>

An endpoint opens as an IT asset: the service and everything it depends on.

1. **Overview**, **Cryptography** and **Findings**: the score, the certificates, protocols and keys the service negotiated, and its findings.
2. **Why this score**: the open findings that make up the exploitability score.

See [IT Assets](../it-assets/README.md) for the whole sheet.

## Manage network scan profiles

<figure><picture><source srcset="../.gitbook/assets/keystone-networks-profiles-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-networks-profiles.webp" alt="Network discovery profiles with Import profile JSON, New network profile, the Scan type and Status filters and each profile with its type, target, ports, schedule and status"></picture><figcaption><p>Network scan profiles</p></figcaption></figure>

Select **Scan Profiles**. A network profile names the domains, hosts, addresses, ranges or Kubernetes clusters to scan, and when.

1. **Import profile JSON** adds a profile exported from another Keystone.
2. **New network profile** creates one. See [Create a scan profile](../scans/create-a-scan-profile.md).
3. **Scan type**: the kind of target, such as **domain**, **host**, **ip**, **cidr** or **kubernetes**. **Status**, beside it, shows enabled or disabled profiles.
4. Select a profile to open it, run it or change it. See [Run a scan](../scans/run-a-scan.md).

## Who can do what

| To | You need |
| --- | --- |
| See the inventory and the profiles | `keystone_assets:read` and `keystone_targets:read` |
| Create, change, import and delete profiles | `keystone_targets:manage` |
| Run a profile | `keystone_scans:execute` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No network observations** | No network scan has run yet. | Create a profile and run it. See [Run a scan](../scans/run-a-scan.md). |
| **This domain has no hosts in the inventory** | Its hosts were removed, or the link belongs to another tenant. | Select **Domains** and pick the domain again. |
| **This host is not in the inventory** | The host was removed, or the link belongs to another tenant. | Go back to the domain. |
| **No endpoints** | The host has no endpoints the scans still see. | Check the profile that covers it still includes it. |

## Next steps

- [Create a scan profile](../scans/create-a-scan-profile.md)
- [Run a scan](../scans/run-a-scan.md)
- [IT Assets](../it-assets/README.md)
