---
description: "Check the License, the scanner, network reach, credentials, permission to scan and your role before the first Keystone scan."
tags: [Keystone, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Before you begin

Keystone connects to the systems you name and reads their cryptography. Check each item below before you follow the [Quickstart](quickstart.md).

## Permission to scan

Scan only what you are allowed to scan. When you save a scan profile, you confirm that your organization is authorized to scan every target in it, and Keystone records who confirmed it and when. Ask the owner of each network, cluster, database or account first.

## A License that includes Keystone

Keystone is licensed by the number of cryptographic assets it keeps. When the License limit is reached, scans still run to the end: assets already in the inventory keep updating, and the findings of new ones still count, but new assets beyond the limit are not stored. The scan job says how many were left out. See [Import a license](/docs/platform/administration/import-a-license.md) and [Licensing states](/docs/platform/concepts/licensing-states.md).

## A scanner that can reach the targets

Scans run on a scanner: a Node whose Node Policy gives it the `scanner` role, or the Control Plane itself when it is allowed to scan for the realm.

- Put a scanner Node inside each network you need to reach. See [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md).
- To reach private address ranges, turn on **Allow private and internal targets** in the scanner settings of the Node Policy. See [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md).
- Public targets on the internet need no setup beyond a scanner with internet access.

## Credentials for the systems that need them

Networks, repositories you can read without signing in and files on a Node's own disk need no credential. Databases with sign-in checks, Kubernetes clusters, private repositories, cloud key services, secret managers and external certificate authorities do. Keystone never stores a credential itself: you store it as a secret in the platform first, then choose it in the profile. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).

## A role with the right permissions

| To | You need |
| --- | --- |
| See the posture pages, scans and settings | `keystone_targets:read` |
| Create and change scan profiles | `keystone_targets:manage` |
| Start and cancel scans | `keystone_scans:execute` |
| Approve a protected scan | `keystone_scans:approve` |
| See the inventory and certificates | `keystone_assets:read` |
| See and decide findings | `keystone_findings:read`, `keystone_findings:manage` |
| See and change Posture Rules | `keystone_rules:read`, `keystone_rules:manage` |
| See and manage scanners and clusters | `keystone_scanners:read`, `keystone_scanners:manage` |

Every permission, and which built-in role holds it, is in [Permissions](reference/permissions.md).

## Next steps

- [Quickstart](quickstart.md)
- [Scanning Fabric](scanning-fabric/README.md)
- [Permissions](reference/permissions.md)
