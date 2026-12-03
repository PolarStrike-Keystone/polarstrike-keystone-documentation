---
description: "Generate a Keystone posture report, migration plan or CBOM now, schedule it daily, weekly or monthly, and download past runs."
tags: [Keystone, Reports]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Generate a report

Generate a report on demand, or schedule it so the same report is produced on a fixed cadence.

## Before you begin

- `keystone_reports:manage`, and `keystone_reports:read` to export: [Permissions](../reference/permissions.md).
- Completed scans or imports: [Scans](../scans/README.md).
- Optional report branding: [Settings](../settings/README.md).

## Generate now

1. In the Keystone navigation, select **Assess & Comply** > **Reports**.
2. Under **Report generation & history**, choose the report type: `posture`, `migration_plan` or `cbom`. For `cbom`, choose the CycloneDX version `1.6` or `1.7`.
3. Select **Generate now**. The Console shows **Report generated**. Select a run to open its document, and **Export** for its PDF or its JSON.

## Export without a run

**Export** on the Overview, Compliance posture, Certificate posture and Reports pages offers the page as a PDF, which opens in a new tab and is saved, and the realm's data as a CycloneDX 1.7 or 1.6 CBOM, SARIF 2.1.0 (code findings), CSV (findings, cryptographic inventory) and JSON (posture report, migration plan). A repository page offers its own findings as SARIF or CSV.

## Schedule

1. On **Schedules**, select **Schedule a report**.
2. Under **Report**, choose the report; **Contains** says what it holds. For a CBOM, choose the CycloneDX version.
3. Under **When**, choose **How often** (every day, week or month), the **Day** or **Day of the month**, and the **Time (UTC)**. **Runs** and **Next runs** show the result.
4. Select **Save schedule**. The Console shows **Schedule saved**.

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Choose a report type** | No type selected. | Choose one. |
| **Choose a CycloneDX version** | A CBOM schedule needs a version. | Choose `1.6` or `1.7`. |
| **CycloneDX version applies only to CBOM schedules** | A version was set for another type. | Clear it. |
| **Could not save schedule**, **Report download failed** | The request was refused. | Read the code shown with the message. |

## Next steps

- [Reports](README.md)
- [Compliance posture](../compliance-posture/README.md)
- [Import a CBOM](../imports/import-a-cbom.md)
