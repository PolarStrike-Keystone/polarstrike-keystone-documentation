---
description: "Generate a Keystone posture report, migration plan or CBOM now, or schedule it daily, weekly or monthly."
tags: [Keystone, Reports]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Generate a report

Generate a report when you need it, or schedule it so the same report is made on a fixed day and time. Every run is kept in **Report runs**, where you open or download it.

Before you start, you need `keystone_reports:manage` and at least one completed scan or import. The organization name and footer printed on reports are set in [Settings](../settings/README.md#report-branding).

## Generate a report now

<figure><picture><source srcset="../.gitbook/assets/keystone-reports-generate-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-reports-generate.webp" alt="The Generate report sheet with the Report list and the Generate report button"></picture><figcaption><p>Generate a report</p></figcaption></figure>

Open **Overview**, then **Reports**, and select **Generate report**.

1. **Report**: **Posture**, **Migration plan** or **CBOM (CycloneDX)**. For a CBOM, a **CycloneDX version** list appears: choose **1.7**, or **1.6** for a tool that does not read 1.7 yet.
2. **Generate report** makes the report from the current inventory.

The Console shows **Report generated**, and the run appears at the top of **Report runs**. When workers are busy, it says the generation will continue in the background; the run then shows **Pending** or **Running** until it is ready.

## Schedule a report

<figure><picture><source srcset="../.gitbook/assets/keystone-reports-schedule-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-reports-schedule-sheet.webp" alt="The Edit schedule sheet with the report and what it contains, How often, Day and Time (UTC), the runs in words, the next runs, the Enabled switch and Save schedule"></picture><figcaption><p>A report schedule</p></figcaption></figure>

On **Reports**, select **Schedules**, then **Schedule a report**. To change a schedule, select it in the list. Each report can have one schedule.

1. **Contains** says what the chosen **Report** holds, so you can choose without opening one. For a CBOM, choose the **CycloneDX version** too.
2. **When.** **How often** is **Every day**, **Every week** or **Every month**. Choose the **Day** of the week or the **Day of the month** (1 to 28, so every month has it), and the **Time (UTC)**.
3. **Runs** says the schedule back in words, and **Next runs** lists the next three times it will run.
4. **State.** Turn off **Enabled** to pause the schedule without deleting it.
5. **Save schedule** saves it. The Console shows **Schedule saved**.

A schedule made outside the Console, with a cadence the sheet cannot state, reads **Custom schedule**. Choosing a cadence in the sheet replaces it.

## Who can do what

| To | You need |
| --- | --- |
| Generate reports and manage schedules | `keystone_reports:manage` |
| Open and download the reports | `keystone_reports:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Generate report** is not available, with a reason | Your role cannot generate reports. | Ask for `keystone_reports:manage`. See [Permissions](../reference/permissions.md). |
| **Choose a CycloneDX version for the CBOM report** | A CBOM needs a version. | Choose **1.7** or **1.6**. |
| **Correct the schedule before saving.** | A field of the schedule is not valid. | Correct the field the sheet marks. |
| **Report generation failed; the attempt was recorded** | The report could not be made. | Open the failed run to read why, then generate it again. |

## Next steps

- [Reports](README.md)
- [Import a CBOM](../imports/import-a-cbom.md)
- [Settings](../settings/README.md)
