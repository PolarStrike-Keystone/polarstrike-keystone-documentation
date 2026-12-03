---
description: "Understand the post-quantum migration dashboard: what to move first, key establishment against signatures, severity, planning horizon, shared boundaries and the migration order."
tags: [Keystone, Post-quantum, Overview]
publishedAt: "2026-12-02"
updatedAt: "2026-12-02"
---

# Post-quantum migration

The post-quantum migration dashboard orders the work of moving the estate to post-quantum cryptography. Each open quantum-relevant finding linked to a crypto asset becomes a migration object: key establishment (confidentiality, exposed to harvest-now, decrypt-later) or a signature (identity and authenticity).

In the Keystone navigation, select **Overview** > **Post-quantum migration** (`/console/keystone/post-quantum-migration`).

## What the view shows

| Panel | Content |
| --- | --- |
| **Migration objects by next stage** | Evidence required, then confidentiality transition, then authenticity transition |
| **Migration objects by kind** | Key establishment, signatures, and objects not yet classified |
| **Migration objects by severity** | The worst finding behind each object |
| **Migration objects by planning horizon** | How long the protected data must stay secret, or how long the certificate stays valid |
| **Shared boundaries** | Objects on the same IT asset, which move together with key establishment first |
| **Migration order** | **Order**, **Migration object**, **Crypto asset**, **Severity**, **Next stage**, **Horizon**, **Protected assets**; **Planning assumptions** lists how the order is decided |

Unknowns are work to resolve, not assumed-safe defaults. The same plan can be generated and scheduled as a report in [Reports](../reports/README.md).

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View the dashboard | `keystone_reports:read` (**Keystone Reports Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |

## Related

- [Findings](../findings/README.md)
- [Cryptographic posture](../cryptographic-posture/README.md)
- [Reports](../reports/README.md)
