---
description: "Understand the Networks view: reachable hosts and services, their negotiated TLS and protocol cryptography, discovered domains, and network discovery profiles."
tags: [Keystone, Networks, TLS]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Networks

Networks shows the reachable services Keystone found and the cryptography they really negotiate. Keystone performs real TLS and protocol negotiation, including STARTTLS on mail, LDAP, database and messaging listeners, so the evidence reflects what a client would get. Network discovery profiles define which hosts, domains and ranges are probed.

In the Keystone navigation, select **Discover** > **Networks** (`/console/keystone/networks`). The old `/keystone/targets` route opens this view.

<figure><picture><source srcset="../.gitbook/assets/keystone-networks-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-networks.png" alt="Networks inventory listing hosts with their network boundary, endpoints, active inventory and last observation"></picture><figcaption><p>Hosts discovered by the network scan.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Inventory** | **Domains**, then hosts with **Host / address**, **Zone**, **Endpoints**, **Active inventory**, **Last observed**. Opening a host lists its endpoints: **Port**, **Service**, **Identification**, **Observed peer**, **Application authority**, **Inventory state**. |
| **Scan Profiles** | **Network discovery profiles** with **Name**, **Engine**, **Type**, **Target**, **Ports**, **Status**; **New network profile**, **Import scan profile** |

### Network profile entries

A network profile holds one or more entries; each is routed to a scanner independently, so a CIDR and a single host can sit in the same profile. Entry types are `host`, `domain`, `cidr` and `ip`, with optional **Ports** (for example `443, 8443`) and **TLS transport** (**Direct TLS** or a STARTTLS transport; an explicit transport requires exactly one port).

Options under **How it scans** include **Discover common subdomains**, **Enumerate authenticated DNSSEC NSEC names**, **Probe the domains named in discovered certificate SANs**, passive DNS providers (**SecurityTrails**, **VirusTotal**), **Require independent approval for each manual scan** and **Scheduled rescan** (**Cron**, **Timezone**, for example `0 3 * * *` in `UTC`).

Opening a service's cryptography shows **Checks**: every rule that applied, and whether it was found, passed, or could not be told and what was missing. **Observed values** lists everything the scanner read, whatever the protocol.

Every protocol the scanner identifies has rules for the protection it should have: cleartext listeners (Telnet, HTTP, WinRM, Redfish, NFS, message brokers, databases, SIP, log collectors, TFTP), mail, news, directory and XMPP servers without a TLS upgrade, VNC sign-ins, SMB encryption, IKEv1, OpenVPN, WireGuard, IPMI, RADIUS and time. Rules that grade network evidence include `transport.application_tls13_required` (Service negotiated TLS below its protocol minimum, `high`), `smtp.starttls_inside_tls`, `ldap.plain_sasl_without_tls`, `rdp.nla_optional` and `pqc.no_hybrid_group` (No hybrid post-quantum key exchange).

## States and badges

| Message | Meaning |
| --- | --- |
| **No network profiles** | No profile exists yet. |
| **This host is not in the inventory** | The host was removed, or the link belongs to another realm. |
| **No endpoints** | The host has no visible endpoints any more. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View the inventory | `keystone_assets:read` (**Keystone Assets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create and edit profiles | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Run a profile | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Create a scan profile](../scans/create-a-scan-profile.md)
- [Run a scan](../scans/run-a-scan.md)

## Related

- [Scans](../scans/README.md)
- [IT Assets](../it-assets/README.md)
- [Scanning Fabric](../scanning-fabric/README.md)
