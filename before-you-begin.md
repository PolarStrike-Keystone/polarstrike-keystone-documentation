---
description: "Check the license, scanner Node, network reachability, credentials, authorization and permissions Keystone needs before the first scan."
tags: [Keystone, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Before you begin

Confirm each item below before you follow the [Quickstart](quickstart.md).

## Authorization

Keystone only probes infrastructure you assert you are authorized to scan. Creating a scan profile records that attestation against your identity and the time. Register only targets you are authorized to scan.

## License

Keystone is licensed under the product key `keystone` and billed by cryptographic assets (`crypto_assets`). Discovery never fails a scan at the license limit: assets already stored keep updating, new assets are stored while the limit has room, and the rest are recorded as left out on the job or import result. Without a Keystone license the Control Plane answers `403 FEATURE_NOT_LICENSED`; a hard-locked license answers `423 PRODUCT_HARD_LOCKED`; a soft lock refuses changes with `423 LICENSE_READ_ONLY`. See [Licensing](/docs/platform).

## A scanner

Scans run on a scanner: a Node whose Node Policy includes the `scanner` role, or the Control Plane itself when local execution is enabled for the realm.

- Place a scanner Node inside each network segment you need to reach, see [Enroll a Node](/docs/platform).
- For private ranges, turn on **Allow private and internal targets** in the scanner settings and bind the Node to a network zone, see [Configure scanner Nodes](scanning-fabric/configure-scanner-nodes.md).

## Credentials

Authenticated discovery (databases, Kubernetes, repositories, cloud KMS, secret managers) uses credentials stored as Core Secrets references, never inline values. Create them first, see [Secrets](/docs/platform).

## Permissions

| Task | Permission |
| --- | --- |
| View posture, scans, compliance, settings | `keystone_targets:read` |
| Create and edit scan profiles | `keystone_targets:manage` |
| Run and cancel scans | `keystone_scans:execute` |
| Approve protected scans | `keystone_scans:approve` |
| View inventory, certificates, lifecycle views | `keystone_assets:read` |
| View and decide findings | `keystone_findings:read`, `keystone_findings:manage` |
| View and change Posture Rules | `keystone_rules:read`, `keystone_rules:manage` |
| Scanning Fabric, clusters | `keystone_scanners:read`, `keystone_scanners:manage` |
| Reports | `keystone_reports:read`, `keystone_reports:manage` |
| Imports | `keystone_imports:read`, `keystone_imports:manage` |
| Lifecycle and certificate authorities | `keystone_lifecycle:*`, `keystone_ca:manage`, `keystone_clm:issue` |

The full table with the built-in roles is in [Permissions](reference/permissions.md).

## Related

- [Quickstart](quickstart.md)
- [Scanning Fabric](scanning-fabric/README.md)
- [Permissions](reference/permissions.md)
- [Licensing](/docs/platform)
