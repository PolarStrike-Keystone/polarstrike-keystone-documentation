---
description: "Every permission Keystone checks, its risk level, what it allows, which navigation items need it, and which built-in roles hold it."
tags: [Keystone, Permissions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Permissions

Keystone checks one permission for each request. The Console hides navigation items you cannot open, and an action you cannot perform is unavailable with a reason that names the permission. Administrators assign permissions through roles.

## Navigation

| Navigation item | Permission to open it |
| --- | --- |
| **Cryptographic posture**, **Compliance posture** | `keystone_targets:read` |
| **Certificate posture** | `keystone_assets:read` |
| **Post-quantum migration**, **Reports** | `keystone_reports:read` |
| **Networks**, **Databases** | `keystone_assets:read` |
| **Kubernetes Clusters** | `keystone_scanners:read` |
| **Repositories** | `keystone_findings:read` |
| **Filesystem**, **Cloud KMS**, **Secret Managers**, **Scans** | `keystone_targets:read` |
| **Imports** | `keystone_imports:read` |
| **IT Assets**, **Crypto Assets** | `keystone_assets:read` |
| **Findings** | `keystone_findings:read` |
| **Posture Rules** | `keystone_rules:read` |
| **Certificate Lifecycle**, **Certificate Authorities** | `keystone_assets:read` |
| **Scanning Fabric** | `keystone_scanners:read` |
| **Settings** | `keystone_targets:read` |

## Permission catalog

| Permission | Label | Risk | Allows |
| --- | --- | --- | --- |
| `keystone_targets:read` | Keystone Targets Read | medium | View scan profiles, scans, posture, compliance and settings |
| `keystone_targets:manage` | Keystone Targets Manage | high | Create, edit and delete scan profiles and repository bindings; set IT asset context; webhooks |
| `keystone_scans:execute` | Keystone Scans Execute | high | Start and cancel scans; request protected approvals |
| `keystone_scans:approve` | Keystone Scans Approve | critical | Independently approve or reject protected scans |
| `keystone_assets:read` | Keystone Assets Read | medium | View the crypto asset inventory (CBOM), certificates and negotiation evidence |
| `keystone_lifecycle:read` | Keystone Lifecycle Read | medium | View and preview governed lifecycle operations |
| `keystone_lifecycle:request` | Keystone Lifecycle Request | high | Request or cancel a governed lifecycle operation |
| `keystone_lifecycle:approve` | Keystone Lifecycle Approve | critical | Independently approve governed lifecycle operations |
| `keystone_lifecycle:execute` | Keystone Lifecycle Execute | critical | Execute, reconcile, verify or roll back governed operations |
| `keystone_ca:manage` | Keystone Certificate Authorities Manage | critical | Register, update, test and remove certificate authorities |
| `keystone_clm:issue` | Keystone Certificates Issue | critical | Issue replacement certificates through an authority |
| `keystone_findings:read` | Keystone Findings Read | medium | View graded findings and code evidence |
| `keystone_findings:manage` | Keystone Findings Manage | high | Accept, suppress and request verification of findings; create tickets |
| `keystone_rules:read` | Keystone Rules Read | medium | View the posture rulepack and action policy |
| `keystone_rules:manage` | Keystone Rules Manage | high | Author, override and disable rules; frameworks; settings |
| `keystone_scanners:read` | Keystone Scanners Read | medium | View scanner Nodes, zones, capabilities and Kubernetes clusters |
| `keystone_scanners:manage` | Keystone Scanners Manage | high | Register clusters, manage zones and scanner bindings |
| `keystone_reports:read` | Keystone Reports Read | medium | View and download reports and CBOM exports |
| `keystone_reports:manage` | Keystone Reports Manage | medium | Generate and schedule reports and CBOM exports |
| `keystone_imports:read` | Keystone Imports Read | medium | View import sources and history |
| `keystone_imports:manage` | Keystone Imports Manage | high | Upload CBOMs and delete sources |
| `keystone_keys:rotate` | Keystone Keys Rotate (Legacy) | critical | Kept for older roles only; lifecycle operations use the four lifecycle permissions |

## Built-in roles

| Role | Keystone permissions |
| --- | --- |
| **Super Admin**, **Realm Owner**, **Security Administrator** | All Keystone permissions |
| **Security Analyst** | `keystone_targets:read`, `keystone_targets:manage`, `keystone_scans:execute`, `keystone_assets:read`, `keystone_lifecycle:read`, `keystone_lifecycle:request`, `keystone_findings:read`, `keystone_findings:manage`, `keystone_rules:read`, `keystone_scanners:read`, `keystone_reports:read`, `keystone_reports:manage`, `keystone_imports:read`, `keystone_imports:manage` |
| **Auditor** | Read permissions |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A navigation item is missing | Your roles lack the permission to open it. | Ask your administrator for the permission in the Navigation table. |
| An action is unavailable, with a reason | Your roles lack the permission it names. | Ask your administrator for that permission. |
| You can request a lifecycle operation but not approve it | Approval needs `keystone_lifecycle:approve`, held apart on purpose. | Ask a second person who holds it. |

## Next steps

- [Before you begin](../before-you-begin.md)
- [Error codes](error-codes.md)
- [Findings](../findings/README.md)
