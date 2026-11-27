---
description: "Generate a Keystone posture report, migration plan or CBOM now, schedule it with a cron expression, and download past runs."
tags: [Keystone, Reports]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Generate a report

Generate a report on demand, or schedule it so the same report is produced on a fixed cadence.

## Before you begin

- `keystone_reports:manage`, and `keystone_reports:read` to download: [Permissions](../reference/permissions.md).
- Completed scans or imports: [Scans](../scans/README.md).
- Optional report branding: [Settings](../settings/README.md).

## Generate now

1. In the Keystone navigation, select **Assess & Comply** > **Reports**.
2. Under **Report generation & history**, choose the report type: `posture`, `migration_plan` or `cbom`. For `cbom`, choose the CycloneDX version `1.6` or `1.7`.
3. Select **Generate now**. The Console shows **Report generated**. For a CBOM, **Export CBOM** downloads it directly.

## Schedule

1. Choose the report type and, for `cbom`, the CycloneDX version.
2. Enter a cron schedule, for example `0 6 * * 1` for every Monday at 06:00.
3. Select **Save schedule**. The Console shows **Schedule saved**.

A CBOM schedule pins its CycloneDX version, so the artifact format cannot change silently later.

{% hint style="success" %}
**Report runs** lists the run with its **Trigger** and **Status**. Select it to download (**Report downloaded**).
{% endhint %}

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Choose a report type** | No type selected. | Choose one. |
| **Enter a cron schedule (e.g. 0 6 * * 1)** | The schedule is empty. | Enter a cron expression. |
| **Choose a CycloneDX version** | A CBOM schedule needs a version. | Choose `1.6` or `1.7`. |
| **CycloneDX version applies only to CBOM schedules** | A version was set for another type. | Clear it. |
| **Could not save schedule**, **Report download failed** | The request was refused. | Read the code shown with the message. |

## Next steps

- [Reports](README.md)
- [Compliance posture](../compliance-posture/README.md)
- [Import a CBOM](../imports/import-a-cbom.md)
