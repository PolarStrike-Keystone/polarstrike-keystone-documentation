---
description: "Understand Keystone reports: the posture report, the post-quantum migration plan and CBOM exports, report history and schedules."
tags: [Keystone, Reports, CBOM]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Reports

Reports turn the graded inventory into deliverables. Keystone generates three report types: the posture report, the post-quantum migration plan and a CBOM export in CycloneDX. The live migration order is the [Post-quantum migration](../post-quantum-migration/README.md) dashboard.

In the Keystone navigation, select **Overview** > **Reports** (`/console/keystone/reports`).

<figure><picture><source srcset="../.gitbook/assets/keystone-reports-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-reports.png" alt="Reports view with the post-quantum migration graph and report generation history"></picture><figcaption><p>Migration graph and report history.</p></figcaption></figure>

## Report types

| Type | `report_type` | Content |
| --- | --- | --- |
| Posture report | `posture` | Posture score, findings and exposure by IT asset |
| Migration plan | `migration_plan` | Evidence-gated post-quantum migration order for key establishment and signatures |
| CBOM | `cbom` | The cryptographic inventory as CycloneDX `1.6` or `1.7` |

## What the view shows

| Element | Content |
| --- | --- |
| IT asset ranking | **IT asset**, **Exploitability**, **Business impact**, **Exposure** |
| **Report runs** | **Generate now**, **Export** (PDF, CycloneDX, SARIF, CSV, JSON), and the runs with **Report**, **Trigger**, **Status**, **Requested** |
| **Schedules** | **Report**, **Runs** (for example "Every Monday at 06:00 UTC"), **State**; **Schedule a report** |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View and export reports | `keystone_reports:read` (**Keystone Reports Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Generate and schedule | `keystone_reports:manage` (**Keystone Reports Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

## Tasks

- [Generate a report](generate-a-report.md)

## Related

- [Compliance posture](../compliance-posture/README.md)
- [Crypto Assets](../crypto-assets/README.md)
- [Settings](../settings/README.md)
